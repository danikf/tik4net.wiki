# WinBox CLI Connection

> 🆕 **New in 4.0** — this transport did not exist in 3.x. It shares the whole `ITikConnection` surface and the O/R mapper with the binary API, so switching to it is one `TikConnectionType` value. See [Connection types & capabilities](Connection-types-and-capabilities) for what it can and cannot do.

WinBox CLI (`TikConnectionType.WinboxCli`) connects to a MikroTik router over the **encrypted WinBox
channel on TCP port 8291** — the same port and protocol the WinBox application uses — and drives the
RouterOS CLI through the WinBox terminal (`mepty`) handler. This is useful when:

* **WinBox port is the only one open** — many hardened routers expose only 8291
* **You want encryption without enabling API-SSL / certificates** — WinBox encrypts out of the box
* **Telnet is disabled** and you don't want to depend on an external SSH library

Authentication uses **EC-SRP5** (Elliptic-Curve Secure Remote Password) with an **AES-128-CBC**
encrypted session — the same mechanism as the WinBox application (with a legacy MD5 fallback for
RouterOS older than 6.43). After auth, tik4net opens a terminal session and drives it with the **same
CLI layer used by the Telnet and MAC-Telnet transports**, so all CRUD operations work identically.

## Router prerequisites

None beyond the default — the `winbox` service is enabled on stock RouterOS. Verify with:

```
/ip/service/print
```

The `winbox` row should be enabled (default port 8291).

## The type you get: `ITikCliConnection`

`setup.CreateWinboxCliConnection()` returns **`ITikCliConnection`**, one of the [typed connection interfaces](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first) — so what
this transport can do is answered by the compiler rather than by a runtime check.

```cs
using tik4net;
using tik4net.WinboxCli;

using ITikCliConnection connection = new TikConnectionSetup(HOST, USER, PASS).CreateWinboxCliConnection();
```

It is composed of `ITikConnection`, `ITikConnectionCapabilities`, `ITikRawSentenceConnection`, `ITikSafeModeConnection`, `ITikCancellationModeConnection` and `ITikCliCompletion`. The same type as Telnet and SSH — one CLI family, differing only in carrier.

## Basic usage

```cs
using System.Linq;
using tik4net;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (var conn = setup.Create(TikConnectionType.WinboxCli))
{
    var ifaces = conn.LoadAll<tik4net.Objects.Interface.Interface>().ToList();
    Console.WriteLine($"Found {ifaces.Count} interfaces");
}
```

## Using `TikConnectionSetup`

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (var conn = setup.CreateWinboxCliConnection())
{
    var identity = conn.CreateCommand("/system/identity/print").ExecuteScalar();
    Console.WriteLine(identity);
}

// async
using (var conn = await setup.CreateWinboxCliConnectionAsync())
{
    // ...
}
```

## Login timeout

`ConnectTimeout` (default **15 s**) bounds the whole login: the TCP connect handshake, the EC-SRP5
authentication, and the wait for the RouterOS shell prompt. An unreachable or black-holed host therefore
fails within that window rather than after the OS default (~21 s on Windows). It is separate from the
per-command `ReceiveTimeout` (default 30 s). Lower it on the setup instance when you wrap the connect
in your own retry loop so a stuck login fails fast enough to retry (`WinboxCliConnection` has nothing to
configure beyond `ConnectTimeout`, so `TikConnectionSetup.ConnectTimeout` already covers it —
`CreateWinboxCliConnection()` does not take a `configure` callback):

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "") { ConnectTimeout = TimeSpan.FromSeconds(10) };
using (var conn = setup.CreateWinboxCliConnection()) { /* ... */ }
```

## Transient login refusals are retried automatically

RouterOS refuses roughly **0.5–1 % of WinBox logins that use correct credentials**, answering the
EC-SRP5 handshake with `invalid user name or password (6)` and logging a matching
`login failure … via winbox`. Measured on 7.23.2; it affects all four WinBox transports, because they
share one handshake — and [MAC-Telnet](MAC-Telnet-connection#transient-login-refusals-are-retried-automatically)
too, which carries the same EC-SRP5 handshake and is refused the same way, only reporting it later and
as terminal text.

It really is the router's own doing, not a malformed request from the client: replaying the **identical**
client key immediately after a refusal is accepted (9 out of 9 in testing), and the same credentials work
50 ms later. The binary API shows nothing comparable (0 refusals in 400 logins).

Since a genuinely wrong password produces the *same* message, only persistence tells the two apart, so
`Open()` retries **3 times, 100 ms apart**, building a fresh channel each time. What this means for you:

* Correct credentials — you see nothing; a refusal costs ~100 ms.
* **Wrong** credentials — the failure still surfaces as `TikConnectionLoginRefusedException`
  (a `TikConnectionLoginException`, so existing catch blocks are unaffected), but ~200 ms later
  than before, and the router logs **three** `login failure` lines instead of one.

Nothing else is retried: a socket error, a broken handshake and a mismatching confirmation digest all
propagate on the first attempt. To see the retries when diagnosing, install a
[wire trace](Communication-debugging) and watch the `login` channel — the retry is otherwise silent by design.

## Thread safety and connection reuse

**Reuse the connection** — opening one per command is pure overhead here (the EC-SRP5/login handshake and terminal negotiation dominate), and an open connection costs the router a session either way.

**Calling it from several threads is safe; the commands simply do not overlap.** This transport drives a single request/reply terminal, so commands issued from several threads queue behind one another. That is by design, not a limitation waiting to be lifted — a gate that failed to hold here would not raise an error, it would interleave two commands' bytes and hand each caller a plausible answer built from the other's. When you need genuinely concurrent commands on one connection, use `Api`/`ApiSsl`, `Rest`, or a native WinBox transport — or simply open a second connection.

**One case to plan around:** a monitor (`LoadListenWithCallback` / `ExecuteWithCallback`) running on this connection can miss a change you make over the *same* connection. Its poll worker holds the terminal on its own cadence, so the change may fall between two polls — measured on Telnet and WinBox CLI, a listen missed it 3 times in 4. Drive such a change from a second connection. Full contract: [Threading and concurrency](Threading-and-concurrency).

## Capability

CRUD, **Listen** and **Safe Mode** — WinBox CLI reports `Crud | Listen | SafeMode | RawCommand`, like all CLI
transports (Telnet, MAC-Telnet, WinBox-CLI-MAC), so the callback-based async APIs work in addition to
synchronous CRUD, and [Safe Mode](Safe-Mode) /
[raw CLI pass-through](Command-translation-on-non-API-transports#raw-command-pass-through-createrawcommand)
are available. A terminal has no server push, so a continuous async monitor is emulated by **polling** a one-shot
snapshot on a background worker:

| Call shape | Example | How it works |
|---|---|---|
| **Streaming monitor** | `/interface/monitor-traffic`, `/tool/profile` | re-issues `:put [… <once> as-value]` (snapshot modifier per command) every ~500 ms and pushes each polled record to your row callback |
| **Finite command** | `/ping`, `/tool/traceroute` | runs once (its own `count`/`duration` bounds it), emits the rows, completes |
| **Change listen** | `conn.LoadListenWithCallback<Interface>(onChange, onDeleted, …)` | polls the table and diffs snapshots by `.id` — a changed row fires `onChange`, a vanished `.id` fires `onDeleted` |
| **Async list** | `cmd.LoadWithCallback<Interface>(…)` on a `/print` | runs the read on a background thread, emits each row, completes |

```cs
bool hasCrud     = conn.Supports(TikConnectionCapability.Crud);     // true
bool hasListen   = conn.Supports(TikConnectionCapability.Listen);   // true
bool hasSafeMode = conn.Supports(TikConnectionCapability.SafeMode); // true
bool hasAsync    = conn.Supports(TikConnectionCapability.AsyncCommands);  // true
bool hasCancel   = conn.Supports(TikConnectionCapability.CancelInFlight); // false — permanently
```

**`AsyncCommands`** is reported: `ExecuteListAsync` / `ExecuteScalarAsync` / `ExecuteNonQueryAsync` are a
real async path, not a blocking call pushed onto a thread-pool thread. The terminal client does not await
the socket directly — a receive deadline that fires part-way through an encrypted frame would leave the
stream unrecoverably desynchronized, so it takes a frame only once the channel reports one is arriving and
awaits a short interval otherwise. The effect is the one that matters: a command waiting thirty seconds for
the router holds no thread for those thirty seconds. Opening the connection is the exception and stays on a
worker — the EC-SRP5 handshake is synchronous. **`CancelInFlight` is not, and never will be** — a RouterOS terminal answers with an
unframed byte stream, so a read abandoned mid-command would leave output that the *next* command reads as its
own. Your `CancellationToken` is honoured before dispatch (nothing is sent) and, after dispatch, once the
response has been drained; to trade the connection for a prompt return instead, set
`TikConnectionSetup.CancellationMode = TikCancellationMode.AbandonAndClose`. See
[ADO.NET-like API](ADO.NET-like-API#what-the-cancellationtoken-actually-does).

`TikConnectionCapability.Streaming` (`ExecuteListWithDuration`) is **not** reported — use the API transport
for that (a blocking read within one command exchange isn't possible over a terminal). That is only
about `ExecuteListWithDuration`: a **one-shot** monitor read — `ToolPing.Execute`,
`ToolTraceroute.Execute`, `GetInterfaceMonitorTrafficSnapshot` — is an ordinary bounded `LoadList`
and works here, so don't gate on `Streaming` for those. The async monitor
pattern (`Listen`) does cover **`/tool/torch`**, though: its usual `once`/`as-value` snapshot form prints
nothing, so it's driven by a dedicated `freeze-frame-interval`+`proplist` builder instead — see
[Command translation](Command-translation-on-non-API-transports#async--listen--monitor-on-cli).

## Notes

* The connection is **fully encrypted** (EC-SRP5 + AES-128-CBC) end to end — unlike Telnet and
  MAC-Telnet, which carry the terminal in plain text after auth.
* RouterOS 6.43+ uses EC-SRP5; older firmware falls back to legacy MD5 auth automatically. The terminal
  session itself requires the encrypted (EC-SRP5) channel — terminal-over-legacy throws
  `NotSupportedException` (a non-issue for any modern router).
* CRUD goes through the RouterOS CLI (`print as-value`), so behaviour matches the other CLI transports,
  including the same handling of comments, ordering and `.id` values.
* This is the **terminal-driven** WinBox mode. There is also a **[native-M2 mode](WinBox-Native-connection)**
  (`WinboxNative` — structured CRUD via WinBox handlers, no terminal) and a **[MAC-layer variant](WinBox-CLI-MAC-connection)**;
  all three share the same WinBox M2 channel and auth.

## Acknowledgements

The WinBox implementation builds on protocol research by the MikroTik reverse-engineering community:

* **[subixonfire/winbox-terminal-protocol](https://github.com/subixonfire/winbox-terminal-protocol)** (MIT) —
  primary reference for Curve25519 EC-SRP5 authentication, AES-128/HMAC stream-key derivation, the M2
  message (TLV) format and the `mepty` terminal handler.

## See also

* [WinBox-Native-connection](WinBox-Native-connection) — structured M2 CRUD over the same channel (no terminal)
* [MAC-Telnet-connection](MAC-Telnet-connection) — Layer-2 CLI (UDP 20561), same EC-SRP5 auth
* [RoMON connection](RoMON-connection) — WinBox CLI to a RoMON agent, and on to routers beyond it
* [SSL-connection](SSL-connection) — encrypted binary API connection
