# Safe Mode

RouterOS **Safe Mode** is a safety net for risky changes: while it is held, every configuration change is recorded,
and if the connection that took it **drops before you commit**, RouterOS rolls all of them back. It is what saves
you when a firewall or interface change locks you out — the router reverts itself.

```cs
using tik4net;
using tik4net.Api;

using (ITikApiConnection connection = new TikConnectionSetup(HOST, USER, PASS).CreateApiConnection())
{
    connection.SafeModeTake();                  // from here, every change is reversible
    try
    {
        connection.CreateCommandAndParameters("/ip/firewall/filter/add",
            "chain", "input", "action", "drop", "src-address", "10.0.0.0/8").ExecuteNonQuery();

        connection.SafeModeRelease();           // still reachable — keep the changes
    }
    catch
    {
        connection.SafeModeUnroll();            // or just let the connection close: RouterOS rolls back
        throw;
    }
}
```

| Method | Does |
|---|---|
| `SafeModeTake()` | enter Safe Mode, bound to this connection |
| `SafeModeRelease()` | keep the changes and leave Safe Mode (commit) |
| `SafeModeUnroll()` | discard the changes now (rollback) |
| `IsSafeModeHeld` | whether **this connection** holds Safe Mode (tracked by the client) |

The methods are on `ITikSafeModeConnection`, which `ITikApiConnection`, `ITikCliConnection` and the WinBox-native
interfaces include — so a typed factory gives them to you directly. For a connection chosen at run time:

```cs
using var connection = setup.Create(transportFromConfig);
if (connection is ITikSafeModeConnection safe)
    safe.SafeModeTake();
```

## Transport support

| Transport | Take / release | Unroll in place | Needs |
|---|---|---|---|
| `Api`, `ApiSsl` | ✅ | ✅ | RouterOS 7.18+ |
| `Telnet`, `MacTelnet`, `WinboxCli`, `WinboxCliMac` | ✅ (Ctrl+X, any RouterOS) | ✅ 7.18+; before that the unroll closes the connection | — |
| `Ssh` | ✅ | ✅ 7.18+; before that the unroll closes the connection | — |
| `WinboxNative`, `WinboxNativeMac` | ✅ | — the unroll closes the connection, which rolls back | — |
| `Rest`, `RestSsl` | — | — | stateless: there is no session to bind Safe Mode to; the methods do not exist on `ITikRestConnection` |

* Where the unroll cannot be done in place (a console transport on a router before 7.18, and WinBox native),
  `SafeModeUnroll()` closes the connection, which rolls back; `IsOpened` is `false` afterwards, so open a new one to
  continue.
* `Supports(TikConnectionCapability.SafeMode)` answers for the transport, not for the router. Over `Api` and `ApiSsl`
  a router before 7.18 refuses `SafeModeTake()` with `TikNoSuchCommandException`, whose message names the 7.18 floor.
* A take while this connection holds Safe Mode, and a release or unroll while it holds none, do nothing and send
  nothing, on every transport.
* Closing a console connection that holds Safe Mode rolls back, and waits up to 3 s for the router to end the session.

## Automatic rollback

The most important behaviour needs no call at all — **never release**, and a lost link, a crash or a plain
`Dispose` rolls everything back:

```cs
using (ITikApiConnection connection = setup.CreateApiConnection())
{
    connection.SafeModeTake();
    connection.CreateCommandAndParameters("/ip/firewall/filter/add",
        "chain", "input", "action", "drop").ExecuteNonQuery();   // would lock everyone out
}   // not released: RouterOS rolls the rule back
```

**The rollback is not immediate.** RouterOS keeps the session alive for a few seconds after a clean close, and for
minutes after a lost link. A check made straight afterwards can still see the change — poll until it is gone.

## Explicit rollback without disconnecting

```cs
using ITikApiConnection connection = setup.CreateApiConnection();

connection.SafeModeTake();
try
{
    ApplyRiskyConfig(connection);
    if (StillReachable(connection)) connection.SafeModeRelease();
    else connection.SafeModeUnroll();          // back to the state before Take; the connection stays open
}
finally
{
    if (connection.IsSafeModeHeld)            // an exception slipped through
        connection.SafeModeUnroll();
}
```

## RouterOS behaviour to know

* **One owner at a time.** A `SafeModeTake()` while another session holds Safe Mode throws `TikCommandException`
  ("already held by another session"); the other session is left alone.
* **The lock can outlive a dropped session.** RouterOS rolls the changes back but may keep the lock until its
  timeout; a new take then fails with *"Safe Mode is taken by current user in another session"*. See below.
* **The rollback is router-wide** — it is announced on every console open at the time.
* **About 100 actions at most.** Beyond that RouterOS ends Safe Mode and **keeps** the changes. Keep batches small.
* **One connection, one Safe Mode.** Do not take and release it from two threads; every command sent while it is
  held is part of it.
* On the MAC-layer transports a dropped session is **not** reopened while Safe Mode is held — you get
  `TikConnectionSessionClosedException`, and the router rolls back.

### Clearing a stuck lock

A release from any fresh session of the same user clears a stale lock (the changes are already rolled back):

```cs
using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    var state = connection.CreateCommand("/safe-mode/print").ExecuteSingleRow();   // enabled, owner, user
    connection.CreateCommand("/safe-mode/release").ExecuteNonQuery();              // harmless if nothing is held
}
```

If the release is refused because another session owns the lock, take it over first, discarding what it staged:

```cs
connection.CreateCommandAndParameters("/safe-mode/take", "on-error", "unroll").ExecuteNonQuery();
connection.CreateCommand("/safe-mode/release").ExecuteNonQuery();
```

From a console: open a new session and press **Ctrl+X** twice.

## See also

* [Connection types & capabilities](Connection-types-and-capabilities#capability-matrix) — `SafeMode` per transport
* [Exception handling](Exception-handling)
* [MikroTik documentation — Safe Mode](https://help.mikrotik.com/docs/spaces/ROS/pages/8978498/Console#Console-SafeMode)
