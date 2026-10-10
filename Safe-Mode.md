# Safe Mode

RouterOS **Safe Mode** is a safety net for risky configuration changes. While safe mode is active every
configuration change is recorded, and if the session that owns safe mode **disconnects without committing**,
RouterOS automatically **rolls back** all those changes. This is exactly what saves you when a firewall or
interface change locks you out of the router — drop the connection and the box reverts itself.

tik4net exposes the four RouterOS safe-mode verbs through `ITikSafeModeConnection`, implemented by every
transport that can bind safe mode to a session (`Api`/`ApiSsl`, the CLI family incl. SSH, and native
WinBox — not `Rest`):

```cs
void SafeModeTake();      // /safe-mode/take    — enter safe mode, bound to THIS connection
void SafeModeRelease();   // /safe-mode/release — keep the changes and leave safe mode (commit)
void SafeModeUnroll();    // /safe-mode/unroll  — discard the changes now (rollback); see below for older RouterOS
bool SafeModeGet();       // is safe mode currently held by this connection? (client-side tracked)
```

These live on **`ITikSafeModeConnection`**, and you get one of two ways:

```cs
using tik4net.Api;

// Transport known here, so the factory hands back a type that already has Safe Mode.
using var conn = setup.CreateApiConnection();     // ITikApiConnection
conn.SafeModeTake();

// Transport chosen at runtime — pattern-match for the facet.
using var any = setup.Create(transportFromConfig);
if (any is ITikSafeModeConnection safe)
    safe.SafeModeTake();
```

`ITikApiConnection`, `ITikCliConnection` and the other
[typed connection interfaces](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first)
include `ITikSafeModeConnection` wherever the transport has safe mode, which is why the first form above
needs no cast.

There is deliberately **no** `connection.SafeModeTake()` shim on a plain `ITikConnection`: a call that
compiled everywhere and worked in most places is the shape worth avoiding. A REST connection is not an
`ITikSafeModeConnection` at all, so the mistake is a compile error rather than a runtime one;
`finally { if (conn is ITikSafeModeConnection s && s.SafeModeGet()) … }` is the pattern for a connection
you did not name.

The most important behaviour needs **no method call at all**: if you take safe mode and the connection drops
before `SafeModeRelease()`, RouterOS rolls everything back on its own. `SafeModeUnroll()` is the *explicit*,
on-demand version of that rollback (without disconnecting).

> ⏱️ **The disconnect rollback is not immediate — allow a few seconds.** RouterOS keeps the safe-mode owner
> alive until a connection-tracking timeout, so the rollback lands ~2–3 s after even a clean `Close()`, and
> minutes after a hard network loss. Two consequences worth knowing up front: a check made straight after
> the disconnect can still see the un-rolled-back state, and the rollback disturbs **other** live sessions
> when it lands, not when the connection closed. See
> [the gotchas below](#how-routeros-safe-mode-behaves-and-its-gotchas).

## Transport support

Safe mode only makes sense on a **persistent, session-oriented** channel, because the whole mechanism hinges on
"the session that took safe mode is still alive".

| Transport | Safe mode | Mechanism |
|-----------|:---------:|-----------|
| `Api` / `ApiSsl` | ✅ take / release / unroll | scriptable `/safe-mode/take|release|unroll` over the binary API session (RouterOS 7.18+) |
| `Telnet` | ✅ take / release / unroll | terminal control keys: **Ctrl+X** takes, a second **Ctrl+X** commits — on **any** RouterOS. Unroll uses the scriptable **`/safe-mode/unroll`** (RouterOS 7.18+); on an older router it closes the connection, which unrolls (below) |
| `Ssh` | ✅ take / release / unroll | the same, over the SSH shell |
| `MacTelnet` | ✅ take / release / unroll | the same, over the MAC-layer terminal |
| `WinboxCli` / `WinboxCliMac` | ✅ take / release / unroll | the same, over the encrypted WinBox terminal |
| `WinboxNative` / `WinboxNativeMac` | ✅ take / release | native M2 `toggleSafeMode` commands (handler `[17]`, take `0x80003` / release `0x80005`). **No in-place unroll** — to roll back, drop the connection without releasing. RouterOS 7.18+ |
| `Rest` / `RestSsl` | ❌ | stateless — verified: `/safe-mode/take` returns OK but the change is **never rolled back** after the HTTP request ends, so there is no protection. Throws `TikConnectionCapabilityNotSupportedException` |

```cs
if (connection.Supports(TikConnectionCapability.SafeMode))
{
    // SafeModeTake/Release/Unroll/Get are available
}
```

On the CLI transports RouterOS replaces the `>` in the shell prompt with a `<SAFE>` token while safe mode is
held — `[admin@MikroTik] <SAFE> ` on current RouterOS, `[admin@MikroTik] <SAFE> >` on some earlier versions.
tik4net recognises both transparently, so all your normal commands keep working between `SafeModeTake()` and
`SafeModeRelease()`.

> **Why Ctrl+X on the CLI instead of `/safe-mode/take`?** The control keys work on every RouterOS version,
> including those older than 7.18 where the scriptable `/safe-mode` commands do not exist. The binary-API and
> native-WinBox paths use the scriptable mechanism because they have no terminal to send keystrokes to.
>
> `SafeModeUnroll()` is the exception: it uses the scriptable `/safe-mode/unroll` on the CLI too. A router
> without it (RouterOS 6, and 7.x before 7.18) has no way to unroll in place: the terminal's discard key,
> **Ctrl+D**, unrolls **and ends the session** (measured on 6.49.13 and 7.24.4). So there `SafeModeUnroll()`
> closes the connection, which unrolls the changes at once; `IsOpened` is `false` afterwards, and you open a
> new connection to continue.
>
> **Closing a terminal connection that holds Safe Mode unrolls at once.** Inside Safe Mode RouterOS answers
> `/quit` with *"Quitting will unroll changes. Quit? [y/N]"* instead of quitting; the CLI transports answer
> `y` when they close, which is the rollback a dropped session gets anyway.

## Example: commit (keep the changes)

Make a batch of changes under the safety net, then commit so they become permanent:

```cs
using tik4net.Api;

var setup = new TikConnectionSetup(HOST, USER, PASS);

// CreateApiConnection returns ITikApiConnection, which IS an ITikSafeModeConnection.
using (ITikApiConnection connection = setup.CreateApiConnection())
{
    connection.SafeModeTake();   // ← from here, every change is reversible
    try
    {
        // ... risky changes — e.g. tighten the firewall ...
        connection.CreateCommandAndParameters("/ip/firewall/filter/add",
            "chain", "input",
            "action", "drop",
            "src-address", "10.0.0.0/8").ExecuteNonQuery();

        // still reachable? good — make it permanent
        connection.SafeModeRelease();   // ← changes are now kept; a later disconnect won't undo them
    }
    catch
    {
        // Do NOT release. SafeModeUnroll() discards immediately, or just let the using-block
        // close the connection — either way RouterOS rolls everything back.
        connection.SafeModeUnroll();
        throw;
    }
}
```

## Example: automatic rollback (lockout protection)

If anything goes wrong — an exception, a lost link, the process dies — simply **never call
`SafeModeRelease()`**. When the connection drops, RouterOS reverts every change made since `SafeModeTake()`:

```cs
string ruleId;
using (ITikApiConnection connection = setup.CreateApiConnection())
{
    connection.SafeModeTake();
    ruleId = connection.CreateCommandAndParameters("/ip/firewall/filter/add",
        "chain", "input",
        "action", "drop",
        "src-address", "0.0.0.0/0")     // oops — this would lock everyone out
        .ExecuteScalar();

    // We deliberately do NOT release and just leave the using-block:
    // Dispose() closes the connection, the safe-mode owner is gone,
    // and RouterOS rolls the firewall rule back on its own.
}

// Reconnect and wait for the rollback to land. It is NOT immediate even on a clean close —
// RouterOS keeps the owner alive until a connection-tracking timeout, so allow a few seconds
// (measured ~2-3 s on 7.23.2). Checking once, straight away, can still see the rule.
using (ITikConnection check = setup.Create(TikConnectionType.Api))
{
    for (int i = 0; i < 10; i++)
    {
        var found = check.CreateCommandAndParameters("/ip/firewall/filter/print", TikSpecialProperties.Id, ruleId)
                         .ExecuteList();
        if (!found.Any()) break;    // rolled back
        Thread.Sleep(1000);
    }
}
```

## Example: explicit rollback without disconnecting

`SafeModeUnroll()` reverts the changes immediately and, on RouterOS 7.18+, keeps the connection usable — handy to
abandon a failed attempt and retry on the same session (not available on native WinBox; on an older router a
terminal transport closes the connection to unroll):

```cs
using ITikApiConnection conn = setup.CreateApiConnection();   // a type that HAS Safe Mode

conn.SafeModeTake();
try
{
    ApplyRiskyConfig(conn);
    if (!StillReachable(conn))
        conn.SafeModeUnroll();   // back to the pre-take state, connection stays open
    else
        conn.SafeModeRelease();
}
finally
{
    if (conn.SafeModeGet())      // still holding it? (e.g. an exception slipped through)
        conn.SafeModeUnroll();
}
```

## How RouterOS safe mode behaves (and its gotchas)

Understanding the router-side model explains the edge cases you will meet:

* **Owned by one session at a time.** Safe mode has a single owner (`/safe-mode/print` shows `owner` =
  `api`/`console`/`winbox`, the `user`, and `enabled`/`current`). A second `SafeModeTake()` from anyone else is
  refused — tik4net surfaces it as a `TikCommandException` ("Safe mode is already held by another session").
  Over a terminal transport RouterOS asks a question at that point (unroll / release / abort); tik4net declines it,
  so the other session's safe mode is left as it was and the terminal is back at its prompt. A session left inside
  that question takes its next command as the answer, and on RouterOS 6 one that ends there stops the router's
  console from serving new logins until a reboot.
* **Rollback is triggered by the owner session ending — but it is not immediate.** Even on a clean
  `Close()` it lands **~2–3 seconds later** (measured on RouterOS 7.23.2: 2136 / 2141 / 2150 / 2142 /
  3198 ms across five runs), because RouterOS keeps the owner alive until a connection-tracking timeout
  rather than reverting on the socket closing. On a hard network loss the same mechanism takes far
  longer — a few minutes. So a `Close()` followed immediately by a read on another connection can still
  see the un-rolled-back state; poll for the change to disappear rather than assuming it is gone.
* **A terminal `Close()` in safe mode can take up to 3 seconds.** Over Telnet, MAC-Telnet and WinBox CLI, `/quit` in safe mode
  makes RouterOS ask whether to unroll; tik4net answers yes and keeps the connection open until the router has
  ended the session (well under a second as a rule, 3 s at most). Closing at once raced the router reading that
  answer, and on RouterOS 6 a session that ends inside the question stops the console from serving new logins
  until a reboot.
* **The rollback reaches other sessions, not just the owner's.** It is a router-wide operation, and
  RouterOS announces it on any console that is open at the time. That is harmless to your code: a
  [WinBox-CLI-MAC](WinBox-CLI-MAC-connection#dropped-sessions-and-automatic-reconnect) console held on a
  *different* connection services itself while idle, so it acknowledges the announcement on a carrier
  that requires acknowledgement and keeps its session. Worth knowing when diagnosing by hand, because the
  delay above makes the effect land late: a console dies a couple of seconds *after* the connection that
  caused it closed, so the operation that appears to fail is an unrelated later one.
* **The lock can linger after a drop — the key gotcha.** When the owning session disconnects *without*
  releasing, RouterOS rolls the changes back but may keep the **lock itself held by that now-dead session** until
  the timeout expires. A new connection then sees `enabled=true` and gets
  *"Safe Mode is taken by current user in another session"* when it tries to take it. This is normal RouterOS
  behaviour, not a tik4net bug — it is the same lock you would see in WinBox/console after an unclean exit.
* **~100-action history limit.** Safe mode tracks at most ~100 actions; exceeding the limit ends safe mode and
  **keeps** the changes (no rollback). Keep safe-mode batches small.

### Workaround — clearing a stuck safe-mode lock

A `release` from **any fresh session of the same user** clears a stale lock (it commits the dead session's
already-rolled-back — i.e. empty — change set and drops the `enabled` flag). First inspect, then clear:

```cs
// Inspect — is a lock held, and by whom?
using (var conn = new TikConnectionSetup(HOST, USER, PASS).Create(TikConnectionType.Api))
{
    var st = conn.CreateCommand("/safe-mode/print").ExecuteSingleRow();
    // st["enabled"], st["owner"], st["user"], st["current"]

    // Clear it: a release from a fresh session releases the stale hold. Harmless if nothing is held.
    conn.CreateCommand("/safe-mode/release").ExecuteNonQuery();
}
```

Equivalent from a terminal / WinBox console: open a new session and press **Ctrl+X** twice (take, then release),
or run `/safe-mode/release`. If `release` is refused because the lock is owned elsewhere, take it over first with
`/safe-mode/take` (`=on-error=unroll` to discard whatever the dead session staged) and then `release`:

```cs
conn.CreateCommandAndParameters("/safe-mode/take", "on-error", "unroll").ExecuteNonQuery();
conn.CreateCommand("/safe-mode/release").ExecuteNonQuery();
```

> tik4net's own test suite clears any stale lock this way (a `/safe-mode/release` from a throwaway API
> connection) before each safe-mode test — see `SafeModeTest.OnInitialize`.

## Notes

* `SafeModeGet()` reflects **this connection's** state, tracked client-side (`true` after take, `false` after
  release/unroll). It does not query the router; use `/safe-mode/print` for the router-side view.
* `SafeModeTake/Release/Unroll` throw `TikConnectionCapabilityNotSupportedException` on transports that cannot
  bind safe mode to a connection (`Rest`), and `SafeModeUnroll` additionally throws `NotSupportedException` on
  `WinboxNative` (no in-place unroll there — drop the connection to roll back).

# Links
* [How to use tik4net](How-to-use-tik4net-library)
* [CRUD examples for all APIs](CRUD-examples-for-all-APIs)
* [SafeModeTest.cs](https://github.com/danikf/tik4net/blob/master/tik4net.tests/SafeModeTest.cs) in sources
* [MikroTik docs — Safe Mode](https://help.mikrotik.com/docs/spaces/ROS/pages/8978498/Console#Console-SafeMode)
