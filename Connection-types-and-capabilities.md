# Connection types & capabilities

tik4net talks to a RouterOS device through one of several **transports**, all hidden behind the same
[`ITikConnection`](ADO.NET-like-API) interface. You pick the transport when you open the connection:

```cs
using (ITikConnection connection = ConnectionFactory.CreateConnection(TikConnectionType.Api))
{
    connection.Open(HOST, USER, PASS);
    // ... same API regardless of the transport ...
}
```

Not every transport can do everything the binary API can. A transport **declares** the set of features it
supports as [`TikConnectionCapability`](#capabilities) flags, and the library is **fail-closed**: a feature
that the active transport does not declare throws
[`TikConnectionCapabilityNotSupportedException`](#checking-capabilities-at-runtime) instead of silently
misbehaving.

> `Api` / `ApiSsl` are fully stable. Every other transport below ships in [`v4.0.0-alpha`](https://github.com/danikf/tik4net/releases/tag/v4.0.0-alpha) — tested and functional, but the API may still change before the final 4.0 release.

## Connection types

| `TikConnectionType` | Transport | Port | Status | Notes |
|---|---|---|---|---|
| [`Api`](How-to-use-tik4net-library) / [`ApiSsl`](SSL-connection) | Binary MikroTik API protocol | 8728 / 8729 | Stable | Reference transport. Full feature set (tagged async, streaming, raw sentences, Safe Mode). |
| [`Rest`](REST-connection) / `RestSsl` | HTTP REST API (RouterOS 7.1+) | 80 / 443 | 🆕 4.0.0-alpha | Stateless request/reply. CRUD, polled `Listen`, and the only transport so far with a native `Execute*Async` surface and real in-flight cancellation; no server push, no session-bound Safe Mode. |
| [`Telnet`](Telnet-connection) | Plain-text CLI over TCP | 23 | 🆕 4.0.0-alpha | CLI family. |
| [`Ssh`](SSH-connection) | Encrypted CLI over an SSH shell | 22 | 🆕 4.0.0-alpha | CLI family. Separate `tik4net.ssh` package. |
| [`MacTelnet`](MAC-Telnet-connection) | Layer-2 CLI over UDP | 20561 | 🆕 4.0.0-alpha | CLI family. No IP route needed (EC-SRP5 auth). |
| [`WinboxCli`](WinBox-CLI-connection) | Encrypted CLI over the WinBox channel | 8291 | 🆕 4.0.0-alpha | CLI family. EC-SRP5 + AES, no certificates. |
| [`WinboxCliMac`](WinBox-CLI-MAC-connection) | Encrypted WinBox CLI over the MAC layer | 20561 | 🆕 4.0.0-alpha | CLI family. No IP route needed. |
| [`WinboxNative`](WinBox-Native-connection) | Structured CRUD via native WinBox M2 calls | 8291 | 🆕 4.0.0-alpha ⚠️ | No terminal; EC-SRP5 + AES. |
| [`WinboxNativeMac`](WinBox-Native-MAC-connection) | Native WinBox M2 CRUD over the MAC layer | 20561 | 🆕 4.0.0-alpha ⚠️ | No IP route needed. |

The CLI family (`Telnet` / `Ssh` / `MacTelnet` / `WinboxCli` / `WinboxCliMac`) drives the router's textual
command shell. `WinboxNative` issues structured WinBox M2 calls instead of a terminal. Both emulate live
change notifications (Listen) by polling + diffing, so they report `Listen` even though only the binary API
gets it natively.

> **How does the same `ExecuteList` / `Save` call work over a terminal or M2 instead of the binary API?**
> See [Command translation on non-API transports](Command-translation-on-non-API-transports) — what gets
> translated into what, and in which layer.

## Capabilities

| Flag | Meaning |
|---|---|
| `Crud` | Create / read / update / delete of RouterOS records (`LoadAll`, `Save`, `Delete`). Every transport. |
| `Listen` | Live `/path/listen` change notifications and async loads (`LoadAsync` / `LoadListenAsync` / `ExecuteAsync`). Native on the API; emulated by poll+diff on CLI / WinBox. Also covers the async monitor pattern for streaming-monitor commands (`/tool/torch`, `/interface/monitor-traffic`, …) — genuinely supported on WinBox Native via its `.jg` `query` windows (typed M2 fields, not text), and on all four CLI transports via a dedicated `freeze-frame-interval`+`proplist` builder for `torch` specifically, since its usual `once`/`as-value` snapshot form prints nothing (see [Command translation](Command-translation-on-non-API-transports#async--listen--monitor-on-cli)). |
| `Streaming` | **Blocking, synchronous** streaming reads on a single command execution — i.e. `ExecuteListWithDuration`, where the caller says how long to keep one command exchange open. Binary API only; use the async pattern (`Listen`) elsewhere. **This is not what a one-shot monitor needs.** `ToolPing.Execute`, `ToolTraceroute.Execute` and `InterfaceMonitorTraffic.GetSnapshot` are ordinary bounded reads (`LoadList` with a `count`/`once`) and work on every transport that has `Crud` — don't gate them on `Streaming`. |
| `RawSentences` | Direct access to raw `!re` / `!done` / `!trap` sentences below the O/R mapper. |
| `Tagging` | Per-command `.tag` multiplexing of concurrent commands on one channel (`CallCommandAsync`). |
| `SafeMode` | Connection-bound RouterOS Safe Mode (`SafeModeTake` / `SafeModeRelease` / `SafeModeUnroll` / `SafeModeGet`) — see [Safe Mode](Safe-Mode). Requires a persistent, session-bound channel. |
| `AsyncCommands` | The Task-based command surface — `ExecuteListAsync` / `ExecuteScalarAsync` / `ExecuteNonQueryAsync` / … , each taking a `CancellationToken`, as extension methods on `ITikCommand`. Declared only where the I/O is genuinely awaited; tik4net never wraps a blocking call in `Task.Run` to claim it. See [ADO.NET-like API](ADO.NET-like-API#task-based-commands-executeasync). |
| `CancelInFlight` | A token cancelled **after** the command was dispatched really stops the wait *and leaves the connection usable*. Without it the token still works before dispatch and between monitor rows, but a mid-command cancel is deferred to the next safe point — the library never abandons a read it cannot resynchronize. |
| `RawCommand` | Raw command pass-through (`CreateRawCommand`) — send a payload in the transport's own dialect (API sentence / verbatim CLI line) verbatim, bypassing the builder/mapper. See [Command translation](Command-translation-on-non-API-transports#raw-command-pass-through-createrawcommand). Distinct from `RawSentences` (reading raw response sentences). |

## Capability matrix

| Transport | Crud | Listen | Streaming | RawSentences | Tagging | SafeMode | RawCommand | AsyncCommands | CancelInFlight |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| [`Api`](How-to-use-tik4net-library) / [`ApiSsl`](SSL-connection) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅⁵ | ✅⁵ |
| [`Rest`](REST-connection) / `RestSsl` | ✅ | ✅¹ | — | — | — | — | — | ✅³ | ✅³ |
| [`Telnet`](Telnet-connection) | ✅ | ✅ | — | — | — | ✅ | ✅ | ✅⁴ | —⁴ |
| [`Ssh`](SSH-connection) | ✅ | ✅ | — | — | — | ✅ | ✅ | ✅⁴ | —⁴ |
| [`MacTelnet`](MAC-Telnet-connection) | ✅ | ✅ | — | — | — | ✅ | ✅ | ✅⁴ | —⁴ |
| [`WinboxCli`](WinBox-CLI-connection) | ✅ | ✅ | — | — | — | ✅ | ✅ | ✅⁴ | —⁴ |
| [`WinboxCliMac`](WinBox-CLI-MAC-connection) | ✅ | ✅ | — | — | — | ✅ | ✅ | ✅⁴ | —⁴ |
| [`WinboxNative`](WinBox-Native-connection) | ✅ | ✅ | — | — | — | ✅ | — | —² | — |
| [`WinboxNativeMac`](WinBox-Native-MAC-connection) | ✅ | ✅ | — | — | — | ✅ | — | —² | — |

¹ Polled, like every non-API transport — but with one extra caveat that is REST's alone: **the rows of an
async monitor arrive when the command ends, not as the router produces them.** RouterOS buffers the whole HTTP
response, so an async `/ping count=20` delivers nothing for 20 seconds and then all 20 replies at once. Give a
REST monitor an explicit bound, and see [REST connection](REST-connection#listen-and-async-monitors) before
relying on the timing. Up to and including 4.0.0, `Rest`/`RestSsl` reported no `Listen` at all and every
`LoadAsync`/`LoadListenAsync`/`ExecuteAsync` threw `TikConnectionCapabilityNotSupportedException`.

² **Not yet, rather than never.** The `Execute*Async` surface was rolled out one transport at a time and
WinBox native has not been converted; it throws `TikConnectionCapabilityNotSupportedException` instead of
blocking a thread and calling it asynchronous. Its M2 request ids make both flags reachable later.

³ REST implements the async surface natively (`HttpClient` is async to the bottom) and is the cleanest
cancellation story of all the transports: a cancelled token aborts the HTTP request, and since nothing is
shared between requests, nothing that follows can be desynchronized. **What it does not do is stop the
router** — RouterOS runs the command to the end and its REST session stays busy meanwhile, so cancelling a long
monitor frees the caller, not the box. See [REST connection](REST-connection#task-based-commands-executeasync).

⁵ The binary API is the only transport where cancelling is the **protocol's own operation** rather than an
abandon one hopes is safe. `ExecuteListAsync` and friends run over a single reader that dispatches each
sentence to the tag that asked for it, so an async command holds no thread; a cancelled token makes the client
send `/cancel tag=N`, the router answers the cancelled command with `!trap interrupted` + `!done`, both are
consumed, and the very same connection answers the next command normally. Async commands are therefore always
tagged, whatever `SendTagWithSyncCommand` says — an untagged command has no name for `/cancel` to address.
Note what is cancelled: the router stops the command, unlike REST (footnote ³), where only the caller is freed.

⁴ The CLI family awaits its terminal socket, so `Execute*Async` is real there — but `CancelInFlight` is a
**permanent** ❌, not a backlog entry. A RouterOS terminal answers with an unframed byte stream: no sentence
boundary, no request id, nothing to skip to. A read abandoned mid-command would leave output that the *next*
command reads as its own — and that does not throw, it returns the wrong answer. So your token is never handed
to the read: it is honoured before dispatch, and a cancel after dispatch surfaces once the response has been
drained. The call is correct, but no faster than the command. If you would rather lose the connection than
wait, say so once:

```cs
var setup = new TikConnectionSetup(host, user, pass)
{
    CancellationMode = TikCancellationMode.AbandonAndClose,   // default: Cooperative
};
using var conn = setup.CreateTelnetConnection();
```

`AbandonAndClose` cuts the read **and closes the connection** — it cannot be reused afterwards, which is the
point: a close is honest, a silent desynchronization is not.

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

On the **binary API** this requires opting in — set `connection.SendTagWithSyncCommand = true` before
using one connection from several threads, so every synchronous command carries the `.tag` word the
router echoes back. It defaults to `false`, and without it concurrent synchronous commands cross-deliver
rows between callers. The other concurrent transports correlate replies by their own means and need no
setting.

```cs
connection.SendTagWithSyncCommand = true;   // API only; harmless elsewhere
```

Whether concurrency is *faster* depends on round-trip latency, not on the flag: it pays off where a round
trip is expensive (WinBox over the MAC layer most of all) and can cost slightly more than it saves on a
transport whose round trip is already about a millisecond.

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

Test support before using a feature with the `Supports` extension:

```cs
if (connection.Supports(TikConnectionCapability.Streaming))
{
    // safe to call ExecuteListWithDuration / torch / monitor-traffic
}
```

Or guard an entry point and let it throw `TikConnectionCapabilityNotSupportedException` (a
`TikConnectionException`) when unsupported:

```cs
connection.Require(TikConnectionCapability.SafeMode, "lockout-protected change");
connection.SafeModeTake();
```

Invoking an unsupported feature directly throws the same exception:

```cs
try
{
    // Rest does not support Safe Mode
    restConnection.SafeModeTake();
}
catch (TikConnectionCapabilityNotSupportedException ex)
{
    // ex.Capability == TikConnectionCapability.SafeMode
}
```

> **Fail-closed:** a connection that does not implement `ITikConnectionCapabilities` is treated as supporting
> **nothing**. Every built-in transport declares its capabilities explicitly (the binary API declares the full
> set), so this only affects custom third-party `ITikConnection` implementations — they must declare a
> capability to be allowed to use it.
