# WinBox CLI over MAC Connection

> 🆕 **New in 4.0** — this transport did not exist in 3.x. It shares the whole `ITikConnection` surface and the O/R mapper with the binary API, so switching to it is one `TikConnectionType` value. See [Connection types & capabilities](Connection-types-and-capabilities) for what it can and cannot do.

WinBox CLI over MAC (`TikConnectionType.WinboxCliMac`) is the same encrypted WinBox terminal CLI as
[WinBox CLI](WinBox-CLI-connection), but the WinBox M2 protocol travels over the **MAC layer
(UDP port 20561, `client_type=0x0f90`)** instead of TCP 8291 — so it works **without an IP route** to
the router. It combines the strengths of the MAC-Telnet and WinBox transports:

* **Recovery / bootstrap** — like [MAC-Telnet](MAC-Telnet-connection), reach a router with no usable IP
* **Encrypted** — like [WinBox CLI](WinBox-CLI-connection), the session is EC-SRP5 + AES-128-CBC end to end (MAC-Telnet is plain text after auth)

Internally it is the **full WinBox protocol tunnelled over the MAC reliable stream**: the EC-SRP5
handshake and the chunked AES frames are identical to the TCP transport — only the carrier differs
(MAC DATA packets instead of a TCP socket). After auth it opens the WinBox `mepty` terminal handler
and drives the RouterOS CLI with the same shared CLI layer as every other CLI transport.

## Router prerequisites

Enable the MAC WinBox server (this is **separate** from the MAC-Telnet server):

```
/tool/mac-server/mac-winbox set allowed-interface-list=all
```

Or restrict to an interface list:

```
/tool/mac-server/mac-winbox set allowed-interface-list=management
```

The router's MAC address is discovered automatically via **MNDP** (see [MNDP](MNDP)).

## Connecting to a router that has no IP address

The MAC transports work without an IP route to the router — and without the router having an address at
all. Name it by MAC and give no host:

```cs
var setup = new TikConnectionSetup(TikRouterAddress.FromMac("AA:BB:CC:DD:EE:FF"), "admin", "");
using (var conn = setup.CreateWinboxCliMacConnection())
{
    // ...
}
```

Two things follow from there being no IP anywhere: the **MAC must be given** (MNDP answers "what is the
MAC of the router at *this address*", which a MAC-only session cannot ask), and the **local interface is
found by trying** each eligible adapter until the router answers — allow for that in `ConnectTimeout` on
a machine with many adapters.

Giving both coordinates is the fastest form — the host names the local interface, the MAC identifies the
router, nothing is discovered:

```cs
var setup = new TikConnectionSetup(
    TikRouterAddress.FromHostAndMac("192.168.88.1", "AA:BB:CC:DD:EE:FF"), "admin", "");
```

See [MAC-Telnet connection](MAC-Telnet-connection) for the same options on the other MAC transport.

## The type you get: `ITikMacCliConnection`

`setup.CreateWinboxCliMacConnection()` returns **`ITikMacCliConnection`**, one of the [typed connection interfaces](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first) — so what
this transport can do is answered by the compiler rather than by a runtime check.

```cs
using tik4net;
using tik4net.WinboxCliMac;

using ITikMacCliConnection connection = new TikConnectionSetup(HOST, USER, PASS).CreateWinboxCliMacConnection();
```

It is composed of `ITikCliConnection` plus `ITikMacLayerConnection`. Everything the CLI family has, plus `RouterMac` for reaching a router with no IP address.

## Basic usage

```cs
using System.Linq;
using tik4net;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

// MNDP discovers the router MAC automatically (takes up to 5 s)
using (var conn = setup.Create(TikConnectionType.WinboxCliMac))
{
    var ifaces = conn.LoadAll<tik4net.Objects.Interface.Interface>().ToList();
    Console.WriteLine($"Found {ifaces.Count} interfaces");
}
```

## Bypass MNDP with a known MAC address

MNDP discovery waits up to 5 seconds. If you already know the router's MAC address, skip the wait by
setting `RouterMac` — this also noticeably speeds up the connection:

```cs
using tik4net;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");
using (var conn = setup.CreateWinboxCliMacConnection(routerMac: "AA:BB:CC:DD:EE:FF"))
{
    // ...
}
```

## Using `TikConnectionSetup`

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

// MNDP-based (default)
using (var conn = setup.CreateWinboxCliMacConnection())
{
    // ...
}

// known MAC (skips MNDP) + async
using (var conn = await setup.CreateWinboxCliMacConnectionAsync(routerMac: "AA:BB:CC:DD:EE:FF"))
{
    // ...
}
```

## Transient login refusals are retried automatically

RouterOS refuses roughly **0.5–1 % of WinBox logins that use correct credentials**, answering the
EC-SRP5 handshake with `invalid user name or password (6)`. It is the router's own doing — replaying the
identical client key immediately afterwards is accepted — so `Open()` retries 3 times, 100 ms apart. A
genuinely wrong password still fails, just ~200 ms later and with three `login failure` lines in the
router's log. Full measurement and the diagnostic trace channel:
[WinBox CLI connection](WinBox-CLI-connection#transient-login-refusals-are-retried-automatically).

## Thread safety and connection reuse

**Reuse the connection** — opening one per command is pure overhead here (the EC-SRP5/login handshake and terminal negotiation dominate), and an open connection costs the router a session either way.

**Calling it from several threads is safe; the commands simply do not overlap.** This transport drives a single request/reply terminal, so commands issued from several threads queue behind one another. That is by design, not a limitation waiting to be lifted — a gate that failed to hold here would not raise an error, it would interleave two commands' bytes and hand each caller a plausible answer built from the other's. When you need genuinely concurrent commands on one connection, use `Api`/`ApiSsl`, `Rest`, or a native WinBox transport — or simply open a second connection.

**One case to plan around:** a monitor (`LoadListenWithCallback` / `ExecuteWithCallback`) running on this connection can miss a change you make over the *same* connection. Its poll worker holds the terminal on its own cadence, so the change may fall between two polls — measured on Telnet and WinBox CLI, a listen missed it 3 times in 4. Drive such a change from a second connection. Full contract: [Threading and concurrency](Threading-and-concurrency).

## Capability

CRUD, **Listen** and **Safe Mode** — like all CLI transports, WinBox-CLI-MAC reports
`Crud | Listen | SafeMode | RawCommand`, so the callback-based async APIs work in addition to synchronous
CRUD, and [Safe Mode](Safe-Mode) /
[raw CLI pass-through](Command-translation-on-non-API-transports#raw-command-pass-through-createrawcommand)
are available. A terminal has no server push, so a continuous async monitor is emulated by **polling** a one-shot
snapshot on a background worker:

| Call shape | Example | How it works |
|---|---|---|
| **Streaming monitor** | `/interface/monitor-traffic`, `/tool/profile` | re-issues `:put [… <once> as-value]` (snapshot modifier per command) every ~500 ms and pushes each polled record to your row callback |
| **Finite command** | `/ping`, `/tool/traceroute` | runs once (its own `count`/`duration` bounds it), emits the rows, completes |
| **Change listen** | `conn.LoadListenWithCallback<Interface>(onChange, onDeleted, …)` | polls the table and diffs by `.id` — a changed row fires `onChange`, a vanished `.id` fires `onDeleted` |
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
pattern (`Listen`) does cover **`/tool/torch`**, though, via a dedicated `freeze-frame-interval`+`proplist`
builder (its usual `once`/`as-value` snapshot form prints nothing) — see
[Command translation](Command-translation-on-non-API-transports#async--listen--monitor-on-cli). A poll
costs about the same here as over the TCP [WinBox CLI](WinBox-CLI-connection) (see the timing note
below), so the reason to prefer another transport for high-rate monitoring is the CLI family's polling
emulation itself, not the MAC layer — the [SSL API](SSL-connection) streams rather than polls.

## Dropped sessions and automatic reconnect

**An idle console is logged out after roughly 30 seconds** — the router's own rule, the same as
[MAC-Telnet](MAC-Telnet-connection#idle-sessions-and-automatic-reconnect), and it applies however
briefly the connection has been open. It is not announced: no error comes back, the UDP socket stays
open, and the router's log records nothing, so the session simply goes silent.

tik4net handles it for you: when a command's bytes are never acknowledged, the connection **re-opens the
session and re-issues the command once**, so such a command costs a few extra seconds (the retransmit
window plus a fresh EC-SRP5 login) instead of failing. You do not need a keepalive of your own, and
should not build one — inventing idle traffic was measured four different ways on a MAC console and
every one of them made the session die sooner.

Shorter quiet stretches are safe. The MAC layer expects every unprompted router write to be
acknowledged — a logged event, or a [Safe Mode](Safe-Mode) rollback on a different connection — so the
connection services itself while idle rather than leaving the socket unread between commands. A Safe
Mode rollback therefore does not disturb a held console.

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "");
using (var conn = setup.CreateWinboxCliMacConnection(routerMac: "AA:BB:CC:DD:EE:FF"))
{
    var a = conn.LoadAll<Interface>();
    Thread.Sleep(TimeSpan.FromMinutes(5));   // the console is long gone
    var b = conn.LoadAll<Interface>();       // reconnects transparently and succeeds
}
```

Three things to know about it:

* **Retrying is safe here, and not by assumption.** The MAC layer acknowledges the byte stream, so a
  command the router never acknowledged cannot have reached the console — it cannot have half-executed. The
  retry fires only on that condition, never on a command that was taken and answered slowly. A long-running
  command is therefore never cut short.
* **Safe Mode suppresses it.** Inside [Safe Mode](Safe-Mode), losing the session is precisely the event you
  asked to be protected by (the router rolls your changes back), and a new session would not hold Safe Mode
  anyway. There you get a `TikConnectionSessionClosedException` instead — see
  [Exception handling](Exception-handling). The same applies once a monitor has already delivered rows to
  your callback: re-running would emit them twice, so the exception is reported instead.
* **The TCP [WinBox CLI](WinBox-CLI-connection) has none of this**, and needs none: TCP has no
  per-message acknowledgement to notice the absence of, and a router that drops the connection sends a
  FIN/RST that surfaces as an ordinary I/O error.

## Notes

* **Encrypted** end to end (EC-SRP5 + AES-128-CBC) — unlike MAC-Telnet, which is plain text after auth.
* The MAC WinBox server (`/tool/mac-server/mac-winbox`) is independent of the MAC-Telnet server
  (`/tool/mac-server`); enable the one you need.
* **Comparable to TCP per command, but connecting costs more.** Measured on RouterOS 7.23.2, a small
  read is ~193 ms here against ~216 ms over the TCP [WinBox CLI](WinBox-CLI-connection); opening the
  connection is ~1 s either way *provided* `RouterMac` is set, because MNDP discovery otherwise adds up
  to 5 s. Prefer TCP when an IP route is available — it needs no MAC-layer server and no discovery — but
  not on the assumption that commands are slower over MAC.
* **The MAC layer underneath is a single cumulative byte stream** with per-packet ACKs and oldest-first retransmission — shared with [MAC-Telnet](MAC-Telnet-connection#protocol-details-worth-knowing) and [WinBox Native MAC](WinBox-Native-MAC-connection), and worth reading about there, because it explains both the per-frame cost and why one lost datagram holds up everything behind it. Because the acknowledgement is cumulative, nothing sent past an unacknowledged packet can be processed either, so as of 4.0 the terminal stops its background polling while the stream is blocked and resumes the moment the router catches up — your command still goes out as issued.
* Requires RouterOS 6.43+ (EC-SRP5). The MAC transport does not implement the legacy MD5 path.

## Acknowledgements

Builds on the same WinBox protocol research as the TCP transport
([subixonfire/winbox-terminal-protocol](https://github.com/subixonfire/winbox-terminal-protocol), MIT)
and the MAC-layer framing / EC-SRP5-over-MAC work behind the [MAC-Telnet](MAC-Telnet-connection)
transport.

## See also

* [WinBox-CLI-connection](WinBox-CLI-connection) — same CLI over TCP 8291 (faster, needs an IP route)
* [WinBox-Native-MAC-connection](WinBox-Native-MAC-connection) — structured native M2 CRUD over the MAC layer (no terminal)
* [MAC-Telnet-connection](MAC-Telnet-connection) — plain-text Layer-2 CLI (UDP 20561), and its
  [troubleshooting section](MAC-Telnet-connection#troubleshooting-mac-layer-transports-time-out-while-every-ip-transport-works)
  for MAC-layer login timeouts — it applies to this transport too (shared MAC layer; here the symptom is
  usually `MAC-WinBox: bad challenge (none)`)
* [RoMON connection](RoMON-connection) — WinBox CLI MAC to a RoMON agent, and on to routers beyond it
* [MNDP](MNDP) — router discovery without a connection
