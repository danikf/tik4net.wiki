# Connection types & capabilities

tik4net talks to a RouterOS device through one of several **transports**, all hidden behind the same
[`ITikConnection`](ADO.NET-like-API) interface. You pick the transport when you open the connection:

```cs
var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    // ... same API regardless of the transport ...
}
```

Not every transport can do everything the binary API can. A transport **declares** the set of features it
supports as [`TikConnectionCapability`](#capabilities) flags, and the library is **fail-closed**: a feature
that the active transport does not declare throws
[`TikConnectionCapabilityNotSupportedException`](#checking-capabilities-at-runtime) instead of silently
misbehaving.

> 🔷 **Beta** — ships in [`v4.0.0-beta2`](https://github.com/danikf/tik4net/releases/tag/v4.0.0-beta2): the 4.0 public API is frozen — what remains before 4.0.0 stable is fixes, not renames. `Api` / `ApiSsl` are fully stable and predate 4.0.

## Connection types

| `TikConnectionType` | Transport | Port | Notes |
|---|---|---|---|
| [`Api`](How-to-use-tik4net-library) / [`ApiSsl`](SSL-connection) | Binary MikroTik API protocol | 8728 / 8729 | Reference transport. The only one with the full feature set (tagged concurrency, streaming, raw sentences, Safe Mode). |
| [`Rest`](REST-connection) / `RestSsl` | HTTP REST API (RouterOS 7.1+) | 80 / 443 | Stateless request/reply. CRUD, polled `Listen`, real in-flight cancellation; no server push, no streaming, no session-bound Safe Mode, and the router buffers the whole response. |
| [`Telnet`](Telnet-connection) | Plain-text CLI over TCP | 23 | CLI family. |
| [`Ssh`](SSH-connection) | Encrypted CLI over an SSH shell | 22 | CLI family. Separate `tik4net.ssh` package. |
| [`MacTelnet`](MAC-Telnet-connection) | Layer-2 CLI over UDP | 20561 | CLI family. No IP route needed (EC-SRP5 auth). |
| [`WinboxCli`](WinBox-CLI-connection) | Encrypted CLI over the WinBox channel | 8291 | CLI family. EC-SRP5 + AES, no certificates. |
| [`WinboxCliMac`](WinBox-CLI-MAC-connection) | Encrypted WinBox CLI over the MAC layer | 20561 | CLI family. No IP route needed. |
| [`WinboxNative`](WinBox-Native-connection) ⚠️ | Structured CRUD via native WinBox M2 calls | 8291 | No terminal; EC-SRP5 + AES. **Experimental** — see below. |
| [`WinboxNativeMac`](WinBox-Native-MAC-connection) ⚠️ | Native WinBox M2 CRUD over the MAC layer | 20561 | No IP route needed. **Experimental** — see below. |

The CLI family (`Telnet` / `Ssh` / `MacTelnet` / `WinboxCli` / `WinboxCliMac`) drives the router's textual
command shell. `WinboxNative` issues structured WinBox M2 calls instead of a terminal. Both emulate live
change notifications (Listen) by polling + diffing, so they report `Listen` even though only the binary API
gets it natively.

⚠️ The two **native WinBox** transports are **experimental**, and for one specific reason: M2 addresses
every field by number, and the RouterOS-name ↔ WinBox-key mapping is reconstructed from the router's own
`.jg` catalog rather than being a published contract. Common tables work; an exotic table or verb may need
a session mapping. For production work over the WinBox channel prefer
[`WinboxCli`](WinBox-CLI-connection) / [`WinboxCliMac`](WinBox-CLI-MAC-connection), which drive the
router's own CLI and need no mapping at all — they are interchangeable at the `ITikConnection` level.

> **How does the same `ExecuteList` / `Save` call work over a terminal or M2 instead of the binary API?**
> See [Command translation on non-API transports](Command-translation-on-non-API-transports) — what gets
> translated into what, and in which layer.

## Configuring a connection: `TikConnectionSetup`

[`TikConnectionSetup`](How-to-use-tik4net-library) is the entry point for opening a connection with
options — one object carrying the router coordinates plus every connection option, and one
`Create(TikConnectionType)` (plus `CreateAsync` / `CreateUnopened`) that applies them and opens the
transport you name.

There are two ways to name the transport, and they are for different situations:

| | Use when | Import needed |
|---|---|---|
| `setup.Create(TikConnectionType.Telnet)` | the transport is chosen at **runtime** — from config, a command-line switch, a test matrix | none |
| `setup.CreateTelnetConnection()` | the transport is known when you write the code | **`using tik4net.Telnet;`** |

The per-transport factories are extension methods living in the namespace of the transport they create —
`CreateApiConnection` in `tik4net.Api`, `CreateWinboxNativeConnection` in `tik4net.WinboxNative`,
`CreateSshConnection` in `tik4net.Ssh` (the satellite package), and so on. **They will not appear in
IntelliSense until you import that namespace**, which is the one cost of keeping each transport's entry
point next to the transport itself. Both routes apply exactly the same options and end at the same code.

```cs
var setup = new TikConnectionSetup(host, user, pass)
{
    ConnectTimeout = TimeSpan.FromSeconds(5),
    ReceiveTimeout = TimeSpan.FromSeconds(30),
    AllowInvalidCertificate = false,
};
using var conn = setup.Create(TikConnectionType.ApiSsl);
```

### Where the router is: `TikRouterAddress`

The first constructor argument is a `TikRouterAddress` — a host name / IP address, a MAC address, or
both. A bare string converts implicitly and is read for what it looks like, so ordinary code is
unchanged; the named factories say it outright:

<!-- no-compile: five alternative constructor calls listed side by side, not statements -->
```cs
new TikConnectionSetup("192.168.88.1", "admin", "")                                   // a host
new TikConnectionSetup("AA:BB:CC:DD:EE:FF", "admin", "")                              // a MAC
new TikConnectionSetup(TikRouterAddress.FromHost("192.168.88.1"), "admin", "")
new TikConnectionSetup(TikRouterAddress.FromMac("AA:BB:CC:DD:EE:FF"), "admin", "")
new TikConnectionSetup(TikRouterAddress.FromHostAndMac("192.168.88.1", "AA:BB:CC:DD:EE:FF"), "admin", "")
```

Which coordinate is **required** depends on the transport, so it is checked when the connection is
created rather than when the setup is built:

| | host | MAC |
|---|---|---|
| IP transports (`Api`, `ApiSsl`, `Rest`, `RestSsl`, `Telnet`, `Ssh`, `WinboxCli`, `WinboxNative`) | required | not used |
| MAC-layer transports (`MacTelnet`, `WinboxCliMac`, `WinboxNativeMac`) | optional — selects the local interface, and lets MNDP find the MAC | identifies the router; required when there is no host |

A MAC-only setup handed to an IP transport throws at `Create` with a message naming the missing
coordinate. A MAC-only setup on a MAC transport is the router-with-no-IP case — see
[MAC-Telnet connection](MAC-Telnet-connection#connecting-to-a-router-that-has-no-ip-address).

Some options are universal — every transport has somewhere to put them, so they live directly on
[`ITikConnection`](ADO.NET-like-API). Others only mean something to a subset of transports, and each of
those declares its interest by implementing a small interface; `TikConnectionSetup.ApplyTo` applies the
option only when the connection implements the matching interface, so there is no case where a value is
set here and silently dropped.

| Option | Applies via | Default | Transports |
|---|---|---|---|
| `Port` | passed to `Open` | transport default (API 8728/8729, REST 80/443, …) | all |
| `ConnectTimeout` | `ITikConnection.ConnectTimeout` | 15 s | all |
| `ReceiveTimeout` | `ITikConnection.ReceiveTimeout` | 30 s | all |
| `SendTimeout` | `ITikConnection.SendTimeout` | 30 s | `Api`/`ApiSsl`, `Telnet`, `WinboxCli`, `WinboxNative` (TCP socket); `Rest`/`RestSsl` fold it into one per-request bound with `ReceiveTimeout`. **Ignored** by `MacTelnet`, `WinboxCliMac`, `WinboxNativeMac` and `Ssh` — see below |
| `Encoding` | `ITikConnection.Encoding` | UTF-8 | all |
| `DebugEnabled` | `ITikConnection.DebugEnabled` | `null` = transport default | all |
| `AllowInvalidCertificate` | `ITikTlsConnection` | `false` since 4.0 | `Api`/`ApiSsl`, `Rest`/`RestSsl` |
| `CertificateValidationCallback` | `ITikTlsConnection` | `null` | `Api`/`ApiSsl`, `Rest`/`RestSsl` |
| `RouterMac` | `ITikMacLayerConnection` | the address's MAC, else `null` (MNDP discovery) | `MacTelnet`, `WinboxCliMac`, `WinboxNativeMac` |
| `CancellationMode` | `ITikCancellationModeConnection` | `Cooperative` | `Telnet`, `Ssh`, `MacTelnet`, `WinboxCli`, `WinboxCliMac` |
| `SendTagWithSyncCommand` | `ITikTaggedConnection.SendTagWithSyncCommand` | `true` since 4.0 | `Api`/`ApiSsl` only |

### Two options that not every transport can act on

Every transport **accepts** every option in the table; that is what makes a configuration portable. Two of
them cannot always be acted on, and it is worth knowing which rather than discovering it:

* **`SendTimeout`** bounds how long a *write* may block. That only means something where there is a blocking
  write. The MAC-layer transports (`MacTelnet`, `WinboxCliMac`, `WinboxNativeMac`) write UDP datagrams, which
  are handed to the network stack and do not wait for the far end; `Ssh` has one operation timeout in
  SSH.NET and no separate write deadline. On those four the value is stored and never used. It is ignored
  silently rather than throwing, because a setter that rejected an inapplicable value would make one
  configuration object usable for one transport only.
* **The `CancellationToken` on `OpenAsync`** reaches as far as the transport's connect sequence allows:
  `Api`/`ApiSsl` and `Rest`/`RestSsl` await the whole thing, so cancelling aborts the attempt; the CLI family
  covers the **login exchange** but not the synchronous socket connect ahead of it; `WinboxNative`/
  `WinboxNativeMac` check it before starting and cannot honour it afterwards, because the EC-SRP5 handshake
  and catalog fetch have no awaitable form. On every transport an already-cancelled token stops the open
  before a socket is opened. `ConnectTimeout` is the bound that always applies.

`ApplyTo(ITikConnection)` is the piece that does the applying, and it is public so that satellite
transport packages (`tik4net.ssh`) can configure their own connection type exactly the way the built-in
ones are configured, rather than copying each property by hand.

[`ConnectionFactory`](How-to-use-tik4net-library) remains as a shorter front for the same machinery: its
`OpenConnection` overloads build a `TikConnectionSetup` internally, so a connection from either route is
configured by the same code. What differs is what the caller can say. The short overloads take a host, a
user and a password, so a connection they return carries **transport defaults and no options**; the
`OpenConnection(type, setup)` / `CreateConnection(type, setup)` overloads take a setup and apply it in
full. Prefer `TikConnectionSetup` directly in new code — the overloads exist so that code already written
around `ConnectionFactory` can state an option without being restructured. A unit-test matrix
(`tik4net.unittests/Connection/TikConnectionSetupOptionMatrixTests.cs`) checks that every option in the
table above reaches every transport listed for it.

## The typed connection interfaces — ask the compiler first

**Prefer these to a runtime capability check.** Each transport family has an interface that carries
exactly what that transport can do, and the transport's own factory returns it — so Safe Mode, tagging,
TLS, Tab-completion and the raw dialect are plain members: IntelliSense lists them, and a transport that
lacks one **does not compile** rather than throwing at run time.

```cs
using tik4net;
using tik4net.Telnet;

var setup = new TikConnectionSetup(HOST, USER, PASS);
using ITikCliConnection cli = setup.CreateTelnetConnection();

cli.SafeModeTake();                 // a member here — no cast, no check
IReadOnlyList<string> verbs = cli.CompleteCli("/interface ");
// cli.SendTagWithSyncCommand      // does not exist on a CLI connection, and will not compile
```

| Interface | Transports | Composed of |
|---|---|---|
| `ITikApiConnection` | `Api`, `ApiSsl` | `ITikConnection`, `ITikConnectionCapabilities`, `ITikRawSentenceConnection`, `ITikSafeModeConnection`, `ITikTaggedConnection`, `ITikTlsConnection` |
| `ITikRestConnection` | `Rest`, `RestSsl` | `ITikConnection`, `ITikConnectionCapabilities`, `ITikTlsConnection` |
| `ITikCliConnection` | `Telnet`, `Ssh`, `WinboxCli` | `ITikConnection`, `ITikConnectionCapabilities`, `ITikRawSentenceConnection`, `ITikSafeModeConnection`, `ITikCancellationModeConnection`, `ITikCliCompletion` |
| `ITikMacCliConnection` | `MacTelnet`, `WinboxCliMac` | `ITikCliConnection` + `ITikMacLayerConnection` |
| `ITikWinboxNativeConnection` | `WinboxNative` | `ITikConnection`, `ITikConnectionCapabilities`, `ITikSafeModeConnection` |
| `ITikWinboxNativeMacConnection` | `WinboxNativeMac` | `ITikWinboxNativeConnection` + `ITikMacLayerConnection` |

The composition is the documentation. `ITikRestConnection` is the thinnest of them and **its thinness is
the information**: REST is stateless, so there is no session to bind Safe Mode to, and it has a request
shape rather than a command language, so neither raw level is offered. Those members are absent rather
than present-and-throwing.

### The facets

The parts a transport can reasonably lack are their own interfaces, which is what makes the composition
above meaningful:

| Facet | What it adds |
|---|---|
| `ITikRawSentenceConnection` | `CallCommandSync` — the [low level](Low-level-API), in the transport's own language |
| `ITikSafeModeConnection` | `SafeModeTake` / `Release` / `Unroll` / `Get` — see [Safe Mode](Safe-Mode) |
| `ITikTaggedConnection` | `SendTagWithSyncCommand` — per-command `.tag`, binary API only |
| `ITikCliCompletion` | the router's own Tab-completion |
| `ITikTlsConnection` | `AllowInvalidCertificate` and the rest of the TLS options |
| `ITikMacLayerConnection` | `RouterMac` — reaching a router with no IP address |
| `ITikCancellationModeConnection` | `CancellationMode` — what a mid-command cancel costs on a terminal |

**Only the first three have a capability flag, and that is the rule rather than an accident.** A facet
covering a *feature* a transport cannot perform gets a flag as well — `RawCommand`, `SafeMode`, `Tagging` —
because code holding a connection chosen at run time has to be able to ask before it casts. A facet
covering a *setting* that is meaningless elsewhere gets no flag: there is no operation to attempt, and the
cast succeeding is already the answer.

The inverse is deliberate too. `Crud`, `Listen`, `Streaming`, `AsyncCommands` and `CancelInFlight` are
flags with **no** facet, because those members sit on `ITikConnection` / `ITikCommand` for every transport
and one that cannot honour them fails at run time. A facet moves a failure to compile time; a flag
describes one that cannot be moved there.

### When you still need `Supports`

**The type says what the transport implements; `Supports` says what this router allows.** Those are two
different questions and the second one does not go away — Safe Mode over native WinBox needs RouterOS
7.18+, and REST needs 7.1+ before anything works at all. Keep checking `Supports` when the answer depends
on the box rather than on the transport you chose, and use it — or pattern matching — when the transport
comes from a config file and there is no static type to hand back. See
[checking capabilities at runtime](#checking-capabilities-at-runtime).

## Capabilities

| Flag | Meaning |
|---|---|
| `Crud` | Create / read / update / delete of RouterOS records (`LoadAll`, `Save`, `Delete`). Every transport. |
| `Listen` | Live `/path/listen` change notifications and async loads (`LoadWithCallback` / `LoadListenWithCallback` / `ExecuteWithCallback`). Native on the API; emulated by poll+diff on CLI / WinBox. Also covers the async monitor pattern for streaming-monitor commands (`/tool/torch`, `/interface/monitor-traffic`, …) — genuinely supported on WinBox Native via its `.jg` `query` windows (typed M2 fields, not text), and on all four CLI transports via a dedicated `freeze-frame-interval`+`proplist` builder for `torch` specifically, since its usual `once`/`as-value` snapshot form prints nothing (see [Command translation](Command-translation-on-non-API-transports#async--listen--monitor-on-cli)). |
| `Streaming` | Streaming reads on a single command execution — `ExecuteListWithDuration`/`ExecuteListUntilDone` (blocking), and, on **`net8.0`**, their `IAsyncEnumerable<ITikReSentence>` counterparts `ExecuteListWithDurationAsync`/`ExecuteListUntilDoneAsync` — where the caller says how long to keep one command exchange open. Binary API only; use the async pattern (`Listen`) elsewhere. **This is not what a one-shot monitor needs.** `ToolPing.Execute`, `ToolTraceroute.Execute` and `InterfaceMonitorTraffic.GetSnapshot` are ordinary bounded reads (`LoadList` with a `count`/`once`) and work on every transport that has `Crud` — don't gate them on `Streaming`. |
| `Tagging` | Per-command `.tag` multiplexing of concurrent **synchronous** commands on one channel — `ITikTaggedConnection.SendTagWithSyncCommand`. Binary API only; the other transports correlate replies by their own means and never implemented this meaningfully. |
| `SafeMode` | Connection-bound RouterOS Safe Mode (`SafeModeTake` / `SafeModeRelease` / `SafeModeUnroll` / `SafeModeGet`) — see [Safe Mode](Safe-Mode). Requires a persistent, session-bound channel. |
| `AsyncCommands` | The Task-based command surface — `ExecuteListAsync` / `ExecuteScalarAsync` / `ExecuteNonQueryAsync` / … , each taking a `CancellationToken`, as extension methods on `ITikCommand`. Declared only where a command waiting for the router occupies no thread while it waits; tik4net never wraps a blocking call in `Task.Run` to claim it. The API, REST, Telnet and SSH await the socket itself; the terminal transports over WinBox and the MAC layer await a readiness signal instead, because a deadline firing part-way through a frame would desynchronize their stream. See [ADO.NET-like API](ADO.NET-like-API#task-based-commands-executeasync). |
| `CancelInFlight` | A token cancelled **after** the command was dispatched really stops the wait *and leaves the connection usable*. Without it the token still works before dispatch and between monitor rows, but a mid-command cancel is deferred to the next safe point — the library never abandons a read it cannot resynchronize. |
| `RawCommand` | The transport has a **command language a caller can write**, so a command can be sent in it unchanged, bypassing the structured builder and the O/R mapper. One flag, two entry points: `CreateRawCommand` at the `ITikCommand` level, and `ITikRawSentenceConnection.CallCommandSync` one level down, which answers with `!re`/`!done` sentences directly. The language is the transport's own — API sentence words on `Api`/`ApiSsl`, a verbatim CLI line on the five CLI transports (`:put [/interface print as-value]`) — and nothing is translated on the way out, which is what makes the level able to reach scripting, `/export` and menus tik4net has no entity for. Both entry points raise a `TikCommandTrapException` when the router reports an error instead of returning the error text as a value. REST and WinBox native do not report it: an HTTP request shape and numeric M2 handler/field keys are not a language. |

## Capability matrix

| Transport | Crud | Listen | Streaming | Tagging | SafeMode | RawCommand | AsyncCommands | CancelInFlight |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| [`Api`](How-to-use-tik4net-library) / [`ApiSsl`](SSL-connection) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅⁵ | ✅⁵ |
| [`Rest`](REST-connection) / `RestSsl` | ✅ | ✅¹ | — | — | — | — | ✅³ | ✅³ |
| [`Telnet`](Telnet-connection) | ✅ | ✅ | — | — | ✅ | ✅⁶ | ✅⁴ | —⁴ |
| [`Ssh`](SSH-connection) | ✅ | ✅ | — | — | ✅ | ✅⁶ | ✅⁴ | —⁴ |
| [`MacTelnet`](MAC-Telnet-connection) | ✅ | ✅ | — | — | ✅ | ✅⁶ | ✅⁴ | —⁴ |
| [`WinboxCli`](WinBox-CLI-connection) | ✅ | ✅ | — | — | ✅ | ✅⁶ | ✅⁴ | —⁴ |
| [`WinboxCliMac`](WinBox-CLI-MAC-connection) | ✅ | ✅ | — | — | ✅ | ✅⁶ | ✅⁴ | —⁴ |
| [`WinboxNative`](WinBox-Native-connection) | ✅ | ✅ | — | — | ✅ | — | ✅² | ✅² |
| [`WinboxNativeMac`](WinBox-Native-MAC-connection) | ✅ | ✅ | — | — | ✅ | — | ✅² | ✅² |

¹ Polled, like every non-API transport — but with one extra caveat that is REST's alone: **the rows of an
async monitor arrive when the command ends, not as the router produces them.** RouterOS buffers the whole HTTP
response, so an async `/ping count=20` delivers nothing for 20 seconds and then all 20 replies at once. Give a
REST monitor an explicit bound, and see [REST connection](REST-connection#listen-and-async-monitors) before
relying on the timing.

² WinBox native's `Execute*Async` surface awaits the same reader loop that dispatches M2 replies by request
id — so an async command holds a registration, not a thread. Its
`CancelInFlight` covers two cases with different strength, and the **stronger** one is why the flag is here:

* **A streaming window** — torch, ping, scan, traceroute, bandwidth-test — is stopped by sending the window's
  own `cancelcmd`, which is exactly what WinBox sends when you close that window. The router stops. The
  router's `.jg` catalog declares one `cancelcmd` per `startcmd` for every streaming window (68 pairs on
  RouterOS 7.23.2), so this is the protocol's own stop, the M2 counterpart of the API's `/cancel tag=N`.
* **An ordinary round trip** (`getall`/`set`/`add`) has no cancel verb. Cancelling frees the caller and drops
  the request's registration while the router finishes the work — the same guarantee REST gives (footnote ³).
  It is safe because replies are dispatched by request id: the late reply is identified and discarded, never
  handed to the command that asked next.

One caveat worth knowing: translating a referenced record between its friendly name and its numeric id (for
example `interface=ether1` on a write, or decoding a reference field back to a name) can still issue a
synchronous `getall` and block the awaiting thread for that one round trip. It is cached per handler for the
connection's lifetime, and it does not happen when you address records by `.id`.

³ REST implements the async surface natively (`HttpClient` is async to the bottom) and is the cleanest
cancellation story of all the transports: a cancelled token aborts the HTTP request, and since nothing is
shared between requests, nothing that follows can be desynchronized. **What it does not do is stop the
router** — RouterOS runs the command to the end and its REST session stays busy meanwhile, so cancelling a long
monitor frees the caller, not the box. See [REST connection](REST-connection#task-based-commands-executeasync).

⁴ The CLI family awaits its terminal socket, so `Execute*Async` is real there — but `CancelInFlight` is a
**permanent** ❌, not a backlog entry. A RouterOS terminal answers with an unframed byte stream: no sentence
boundary, no request id, nothing to skip to. A read abandoned mid-command would leave output that the *next*
command reads as its own — and that does not throw, it returns the wrong answer. So your token is never handed
to the read: it is honoured before dispatch, and a cancel after dispatch surfaces once the response has been
drained. The call is correct, but no faster than the command. If you would rather lose the connection than
wait, say so once:

```cs
using tik4net.Telnet;   // the per-transport factories live in their transport's namespace

var setup = new TikConnectionSetup(host, user, pass)
{
    CancellationMode = TikCancellationMode.AbandonAndClose,   // default: Cooperative
};
using var conn = setup.CreateTelnetConnection();
```

`AbandonAndClose` cuts the read **and closes the connection** — it cannot be reused afterwards, which is the
point: a close is honest, a silent desynchronization is not.

⁵ The binary API is the only transport where cancelling is the **protocol's own operation** rather than an
abandon one hopes is safe. `ExecuteListAsync` and friends run over a single reader that dispatches each
sentence to the tag that asked for it, so an async command holds no thread; a cancelled token makes the client
send `/cancel tag=N`, the router answers the cancelled command with `!trap interrupted` + `!done`, both are
consumed, and the very same connection answers the next command normally. Async commands are therefore always
tagged, whatever `SendTagWithSyncCommand` says — an untagged command has no name for `/cancel` to address.
Note what is cancelled: the router stops the command, unlike REST (footnote ³), where only the caller is freed.

⁶ **Native syntax, sent unchanged.** On a terminal transport the raw levels take RouterOS CLI text and put that exact line on the wire — no path rewriting, no `where` building, no `proplist`. `CallCommandSync` joins several rows with a space, so `CallCommandSync(":put [/interface print", "as-value]")` and the one-piece spelling are the same command; `CreateRawCommand` takes the line whole and offers `wrapAsValue` to add the `:put [ … as-value]` for you. Remember that RouterOS prints nothing for a bare `print as-value` typed at a terminal, so a read has to be wrapped one way or the other if you want records back; output without record structure comes back as the `ret` word of a single `!done` rather than being guessed at. A router error in the output raises `TikCommandTrapException` on both levels instead of being returned as a value.

> **Need streaming monitors, tagged async or raw sentences? Use `Api` / `ApiSsl`.** It is the only transport
> that supports the full set.

This table is checked against the code: `ConnectionCapabilityMatrixTests` in `tik4net.unittests` asserts the
same set for every transport and runs in CI, so a transport cannot quietly gain or lose a flag without the
build going red and pointing here.

## Using one connection from several threads

Not a capability flag, but the same kind of question. Two groups:

| | Transports | Behaviour |
|---|---|---|
| **Concurrent** | `Api`, `ApiSsl`, `Rest`, `RestSsl`, `WinboxNative`, `WinboxNativeMac` | several commands may be in flight on one connection; each caller gets its own reply |
| **Serialized** | `Telnet`, `Ssh`, `MacTelnet`, `WinboxCli`, `WinboxCliMac` | they drive a single request/reply terminal, so commands queue |

On the **binary API** this needs the `.tag` word on every synchronous command, so the router can tell
which caller a reply belongs to — `SendTagWithSyncCommand` on `ITikTaggedConnection` (there is no plain-
`ITikConnection` extension method for it). It defaults to `true` since 4.0, so multi-threaded use of one
`Api`/`ApiSsl` connection needs no setup. Only turn it off if you specifically need the untagged wire
format and are not sharing the connection across threads:

```cs
((ITikTaggedConnection)connection).SendTagWithSyncCommand = false;   // API only — opts into the untagged wire format
```

Without the tag, concurrent synchronous commands cross-deliver rows between callers. The other
concurrent transports correlate replies by their own means and need no setting.

Whether concurrency is *faster* depends on round-trip latency, not on the flag: it pays off where a round
trip is expensive (WinBox over the MAC layer most of all) and can cost slightly more than it saves on a
transport whose round trip is already about a millisecond.

### The rest of the contract

Calling from several threads is **safe on every transport** — the serialized ones queue whole commands
internally rather than interleaving them. Three things are not covered by that, on any transport:

* **A monitor observing a change you make yourself.** `LoadListenWithCallback` / `ExecuteWithCallback` alongside ordinary
  commands never corrupts anything, but on the serialized transports the monitor's worker occupies the
  terminal on its own cadence, and a change made over the *same* connection may go unreported — measured on
  Telnet and WinBox CLI, a listen missed it 3 times in 4, and triggering harder made it worse. Make the
  change over a **second connection**, or use the binary API, where the tag makes the two independent.
* **Closing.** `Close()` and `Dispose()` tear the channel down under whatever is using it, and they do
  **not** wait for a running command — deliberately, because a caller closing a connection to escape a stuck
  command would be defeated by a Close that blocked for `ReceiveTimeout` first. A command in flight at that
  moment therefore fails, with a `TikConnectionNotOpenException` saying the connection was closed underneath
  it (the underlying socket exception is kept as `InnerException`). **What nobody can tell you is whether the
  router ran it** — the bytes may have reached the router before the socket went, so treat an interrupted
  write as *unknown*, not as failed. Finish or cancel outstanding work first if that distinction matters.
* **[Safe Mode](Safe-Mode).** It is connection-wide router state, not a per-command option: do not drive
  `SafeModeTake`/`SafeModeRelease` from two threads, and remember that every command issued while it is held
  takes part in it.

The [O/R mapper](High-level-API-with-O-R-mapper) follows the connection, and its
[change tracking](Change-tracking) is per connection and safe for distinct entities. Saving *the same*
entity object from two threads is not — for the ordinary reason that two threads are then editing one
object.

### There is a throughput ceiling, and it is shared

Threads make the *client* faster; they do not make the router faster, and past a point they make it
slower. Measured on a lab router (RouterOS 7.23.2, virtualized), a burst of a couple of hundred
commands runs at about a **1 ms** round trip and then hits a wall: round trips snap to **20 ms and
worse** and stay there for as long as the load continues. This is the router's behaviour, not the
library's — it happens on the binary API and on WinBox alike, over TCP and over the MAC layer.

The important part is that **the ceiling is aggregate, not per connection**. Driving the same work
over more connections does not get more through; it reaches the wall sooner and then the connections
queue behind each other:

| connections | commands before the wall (each) | combined |
|---|---|---|
| 1 | 216 | 216 |
| 2 | ~66 | ~133 |
| 4 | 31 | 124 |

So the thing to do is **pace bulk work, not parallelize it**. The budget refills once the load stops
— a short pause every so often keeps you in the fast regime, whereas opening a second connection to
go faster achieves the opposite.

On TCP transports the slowdown is lumpy rather than smooth (one delayed reply holds up the replies
behind it), so a busy connection can go quiet for seconds at a time. Give commands a timeout that can
sit through that; a request that times out under this load has usually not been lost, just delayed.

How hard the ceiling bites will depend on your router and, if it is virtualized, on the resources it
has been given — the numbers above are one lab router's, not a specification.

## Checking capabilities at runtime

This is the fallback, not the default — when you name the transport in your code, use
[its typed interface](#the-typed-connection-interfaces--ask-the-compiler-first) instead and let the
compiler answer. What follows is for the two cases the type cannot cover: a transport chosen at run time,
and a capability that depends on the router's RouterOS version rather than on the transport.

Test support before using a feature with the `Supports` extension:

```cs
if (connection.Supports(TikConnectionCapability.Streaming))
{
    // safe to call ExecuteListWithDuration / torch / monitor-traffic
}
```

Or guard your own entry point and let it throw `TikConnectionCapabilityNotSupportedException` (a
`TikConnectionException`, carrying the missing flag in `ex.Capability`) when the transport cannot do what
follows:

```cs
connection.Require(TikConnectionCapability.SafeMode, "lockout-protected change");
```

When the transport comes from configuration, `setup.Create(type)` returns a plain `ITikConnection` — it
has no static type to hand back — so pattern-match to reach a facet:

```cs
using var conn = setup.Create(transportFromConfig);
if (conn is ITikSafeModeConnection safe)
    safe.SafeModeTake();
```

> **Fail-closed:** a connection that does not implement `ITikConnectionCapabilities` is treated as supporting
> **nothing**. Every built-in transport declares its capabilities explicitly (the binary API declares the full
> set), so this only affects custom third-party `ITikConnection` implementations — they must declare a
> capability to be allowed to use it.
