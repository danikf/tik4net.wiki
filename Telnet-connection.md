# Telnet Connection

> 🆕 **New in 4.0** — this transport did not exist in 3.x. It shares the whole `ITikConnection` surface and the O/R mapper with the binary API, so switching to it is one `TikConnectionType` value. See [Connection types & capabilities](Connection-types-and-capabilities) for what it can and cannot do.

Telnet (`TikConnectionType.Telnet`) connects to a MikroTik router over **plain-text TCP port 23** and drives
the RouterOS CLI through an interactive terminal session. It gives you full CRUD when the binary API and SSH
are unavailable, e.g. on locked-down or legacy setups where only Telnet is enabled.

It uses the same CLI layer as the [SSH](SSH-connection) and [MAC-Telnet](MAC-Telnet-connection) transports
(`print as-value` parsing, paging prevention, VT100 handling), so all CRUD operations behave identically.

> ⚠️ **Telnet is unencrypted.** Credentials and all traffic travel in clear text. Prefer
> [SSH](SSH-connection), [WinBox CLI](WinBox-CLI-connection) or the [SSL API](SSL-connection) on any network
> you do not fully trust. Telnet is also disabled by default on modern RouterOS.

## Router prerequisites

Enable the Telnet service on the router (disabled by default on recent RouterOS):

```
/ip/service set telnet disabled=no
```

## The type you get: `ITikCliConnection`

`setup.CreateTelnetConnection()` returns **`ITikCliConnection`**, one of the [typed connection interfaces](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first) — so what
this transport can do is answered by the compiler rather than by a runtime check.

```cs
using tik4net;
using tik4net.Telnet;

using ITikCliConnection connection = new TikConnectionSetup(HOST, USER, PASS).CreateTelnetConnection();
```

It is composed of `ITikConnection`, `ITikConnectionCapabilities`, `ITikRawSentenceConnection`, `ITikSafeModeConnection`, `ITikCancellationModeConnection` and `ITikCliCompletion`. The last two are what a terminal has and the other transports do not: the router's own Tab-completion (`CompleteCli`), and a say in what a mid-command cancel costs.

Commands can be written in the API dialect, which tik4net translates into a command line, or in native RouterOS CLI syntax, sent unchanged — see [CLI raw commands](CLI-raw-commands).

## Basic usage

```cs
using tik4net;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (var conn = setup.Create(TikConnectionType.Telnet))
{
    var ifaces = conn.LoadAll<tik4net.Objects.Interface.Interface>().ToList();
    Console.WriteLine($"Found {ifaces.Count} interfaces");
}
```

## Using `TikConnectionSetup`

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (var conn = setup.CreateTelnetConnection())
{
    var identity = conn.CreateCommand("/system/identity/print").ExecuteScalar();
    Console.WriteLine(identity);
}
```

## Thread safety and connection reuse

**Reuse the connection** — opening one per command is pure overhead here (the EC-SRP5/login handshake and terminal negotiation dominate), and an open connection costs the router a session either way.

**Calling it from several threads is safe; the commands simply do not overlap.** This transport drives a single request/reply terminal, so commands issued from several threads queue behind one another. That is by design, not a limitation waiting to be lifted — a gate that failed to hold here would not raise an error, it would interleave two commands' bytes and hand each caller a plausible answer built from the other's. When you need genuinely concurrent commands on one connection, use `Api`/`ApiSsl`, `Rest`, or a native WinBox transport — or simply open a second connection.

**One case to plan around:** a monitor (`LoadListenWithCallback` / `ExecuteWithCallback`) running on this connection can miss a change you make over the *same* connection. Its poll worker holds the terminal on its own cadence, so the change may fall between two polls — measured on Telnet and WinBox CLI, a listen missed it 3 times in 4. Drive such a change from a second connection. Full contract: [Threading and concurrency](Threading-and-concurrency).

## Capability

CRUD, **Listen** and **Safe Mode** — Telnet reports `Crud | Listen | SafeMode`, like the other CLI
transports. A terminal has no server push, so the callback-based async APIs (`LoadWithCallback`,
`LoadListenWithCallback`, `ExecuteWithCallback`) run on a background worker — a continuous monitor by **polling** a
one-shot snapshot, a finite one (`ping`, `traceroute`) by streaming the bare interactive command's rows as
the router prints them
(see the [MAC-Telnet](MAC-Telnet-connection#capability) page for the per-call-shape breakdown — the
behaviour is identical).

```cs
bool hasCrud     = conn.Supports(TikConnectionCapability.Crud);     // true
bool hasListen   = conn.Supports(TikConnectionCapability.Listen);   // true
bool hasSafeMode = conn.Supports(TikConnectionCapability.SafeMode); // true
bool hasAsync    = conn.Supports(TikConnectionCapability.AsyncCommands);  // true
bool hasCancel   = conn.Supports(TikConnectionCapability.CancelInFlight); // false — permanently
```

**`AsyncCommands`** is reported: the terminal client awaits its socket, so `ExecuteListAsync` /
`ExecuteScalarAsync` / `ExecuteNonQueryAsync` are a real async path, not a blocking call pushed onto a
thread-pool thread. **`CancelInFlight` is not, and never will be** — a RouterOS terminal answers with an
unframed byte stream, so a read abandoned mid-command would leave output that the *next* command reads as its
own. Your `CancellationToken` is honoured before dispatch (nothing is sent) and, after dispatch, once the
response has been drained; to trade the connection for a prompt return instead, set
`TikConnectionSetup.CancellationMode = TikCancellationMode.AbandonAndClose`. See
[ADO.NET-like API](ADO.NET-like-API#what-the-cancellationtoken-actually-does).

`TikConnectionCapability.Streaming` (`ExecuteListWithDuration`) is **not** reported — use the API transport
for that (a blocking read within one command exchange isn't possible over a terminal). That is only about
`ExecuteListWithDuration`: a **one-shot** monitor read — `ToolPing.Execute`, `ToolTraceroute.Execute`,
`GetInterfaceMonitorTrafficSnapshot` — is an ordinary bounded `LoadList` and works here, so don't gate on
`Streaming` for those. The async monitor
pattern (`LoadWithCallback`/`ExecuteWithCallback`, `Listen`) does cover **`/tool/torch`**, though: its usual `once`/
`as-value` snapshot form prints nothing, so it's driven by a dedicated `freeze-frame-interval`+`proplist`
builder instead — see [Command translation](Command-translation-on-non-API-transports#async--listen--monitor-on-cli).

## See also

* [SSH-connection](SSH-connection) — encrypted CLI over an SSH shell (TCP 22)
* [MAC-Telnet-connection](MAC-Telnet-connection) — Layer-2 CLI (no IP route needed)
* [WinBox-CLI-connection](WinBox-CLI-connection) — encrypted CLI over the WinBox channel
* [Connection types & capabilities](Connection-types-and-capabilities) — full capability matrix
