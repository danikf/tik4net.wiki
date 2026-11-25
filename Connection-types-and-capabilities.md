# Connection types & capabilities

Which of the 11 transports to use, and what each one can do. All of them sit behind the same `ITikConnection`,
so you pick one with a `TikConnectionType` value and the rest of your code stays the same. How to open one and
set its options is on [Connecting to a router](Connecting-to-a-router).

```cs
var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Ssh))   // or Api, Rest, MacTelnet, …
{
    // the same code whatever the transport
}
```

## Connection types

| `TikConnectionType` | Transport | Port | Page |
|---|---|---|---|
| `Api` / `ApiSsl` | binary MikroTik API (TLS for `ApiSsl`) — the full feature set | TCP 8728 / 8729 | [API connection](API-connection) |
| `Rest` / `RestSsl` | HTTP REST API, RouterOS 7.1+ | TCP 80 / 443 | [REST connection](REST-connection) |
| `Telnet` | console over plain TCP | TCP 23 | [Telnet](Telnet-connection) |
| `Ssh` | console over SSH (package `tik4net.ssh`: reference it, nothing to register) | TCP 22 | [SSH](SSH-connection) |
| `WinboxCli` | console over the encrypted WinBox channel | TCP 8291 | [WinBox CLI](WinBox-CLI-connection) |
| `MacTelnet` | console over the MAC layer — no IP needed | UDP 20561 | [MAC-Telnet](MAC-Telnet-connection) |
| `WinboxCliMac` | encrypted WinBox console over the MAC layer | UDP 20561 | [WinBox CLI over MAC](WinBox-CLI-MAC-connection) |
| `WinboxNative` ⚠️ | structured WinBox calls, no console | TCP 8291 | [WinBox native](WinBox-Native-connection) |
| `WinboxNativeMac` ⚠️ | structured WinBox calls over the MAC layer | UDP 20561 | [WinBox native over MAC](WinBox-Native-MAC-connection) |

* The five console transports share one implementation — see [CLI transports](CLI-transports).
* The three MAC-layer ones share addressing and behaviour — see [MAC-layer transports](MAC-layer-transports).
* Any CLI or WinBox transport can also reach a router behind another MikroTik — see [RoMON](RoMON-connection).
* ⚠️ **WinBox native is experimental**: its field names are reconstructed from the router's own catalog, not
  from a published contract. For production work over the WinBox channel use `WinboxCli` / `WinboxCliMac`.

## Choosing a transport

* The `api` or `api-ssl` service is on → **`Api` / `ApiSsl`**. Fastest, and the only one with every capability.
* Only the web service is reachable, or you front the router with HTTPS → **`RestSsl`**.
* Only SSH is allowed → **`Ssh`**. Only port 8291 is open → **`WinboxCli`** (encrypted, no certificates).
* The router has no IP address, or you cannot route to it → **`MacTelnet`** or **`WinboxCliMac`** on the same
  segment, or a CLI / WinBox transport through a [RoMON](RoMON-connection) agent.
* The transport comes from configuration → `setup.Create(type)` or a
  [connection string](Connecting-to-a-router#from-a-connection-string).

## Router side: services and policies

| Transport | Service on the router | User group policy | A missing policy: exception and router text |
|---|---|---|---|
| `Api`, `ApiSsl` | `api`, `api-ssl` | `api` | `TikConnectionLoginRefusedException`, `std failure: not allowed (9)` |
| `Rest`, `RestSsl` | `www`, `www-ssl` | `rest-api` | `TikConnectionLoginException`, `HTTP 401` — like a wrong password |
| `Telnet` | `telnet` | `telnet` | `TikConnectionLoginException`, `Login failed, incorrect username or password` — like a wrong password |
| `MacTelnet` | `/tool mac-server` | **`telnet`** | the same |
| `Ssh` | `ssh` | `ssh` | `TikConnectionLoginException`, `Permission denied (password)` — like a wrong password |
| `WinboxCli`, `WinboxNative` | `winbox` | `winbox` | `TikConnectionLoginRefusedException`, `std failure: not allowed (9)` |
| `WinboxCliMac`, `WinboxNativeMac` | `/tool mac-server mac-winbox` | `winbox` | the same |

Every transport also needs `read` (and `write` to change anything). If a login fails with a password you are sure of,
check the policy first.

## What crosses the network in clear

| Transport | Password in transit | Session in transit | Router authenticated |
|---|---|---|---|
| `Api` | **clear** (RouterOS before 6.43: an MD5 challenge) | **clear** | no |
| `ApiSsl` | inside TLS | encrypted | by certificate — the OS trust store or `CertificateFingerprint`; **no** with `AllowInvalidCertificate` |
| `Rest` | **clear** (HTTP Basic) | **clear** | no |
| `RestSsl` | inside TLS | encrypted | by certificate, as `ApiSsl` |
| `Telnet` | **clear** | **clear** | no |
| `Ssh` | inside SSH | encrypted | by host key only with `SshHostKeyFingerprint`; **no** without it |
| `MacTelnet` | never sent (EC-SRP5) | **clear** | no |
| `WinboxCli`, `WinboxCliMac`, `WinboxNativeMac` | never sent (EC-SRP5) | encrypted | by the password (EC-SRP5 proves the router knows it) |
| `WinboxNative` | never sent (EC-SRP5) | encrypted | by the password; with `AllowLegacyWinboxLogin` on a pre-6.43 router: an MD5 challenge, session **clear**, no |

* "Router authenticated: no" means that a man in the middle can pose as the router: on `Api`, `Rest` and `Telnet` it
  reads the password anyway; on unpinned `Ssh` and on `ApiSsl` / `RestSsl` with `AllowInvalidCertificate` it receives
  it.
* Through a [RoMON](RoMON-connection) agent, the agent logs in to the target itself and sees the session in clear;
  the leg to the agent is as private as the transport chosen for it.
* Commands, values and the router's answers are in the session column: a secret you write (a PPP password, a Wi-Fi
  key) crosses in clear wherever the session does.

## The typed connection interfaces — ask the compiler first

Each transport's factory returns an interface that has exactly what that transport can do, so a missing
feature is a compile error instead of a runtime one:

```cs
using tik4net;
using tik4net.Telnet;

using ITikCliConnection cli = new TikConnectionSetup(HOST, USER, PASS).CreateTelnetConnection();
cli.SafeModeTake();                                  // a member — no cast, no check
IReadOnlyList<string> words = cli.CompleteCli("/interface ");
// cli.SendTagWithSyncCommand                        // API only: does not compile
```

| Interface | Transports | Adds to `ITikConnection` |
|---|---|---|
| `ITikApiConnection` | `Api`, `ApiSsl` | raw sentences, Safe Mode, tagging, TLS options |
| `ITikRestConnection` | `Rest`, `RestSsl` | TLS options |
| `ITikCliConnection` | `Telnet`, `Ssh`, `WinboxCli` | raw console lines, Safe Mode, cancellation mode, Tab completion, `CliReadPageSize`, `CliFieldSeparator`, `CatalogCachePath` |
| `ITikMacCliConnection` | `MacTelnet`, `WinboxCliMac` | `ITikCliConnection` + `RouterMac` |
| `ITikWinboxNativeConnection` | `WinboxNative` | Safe Mode, `UseGuiNames`, `CatalogHandlerCount`, the name mappings (`PathAlias`, `PathOverride`, `FieldOverride`), `CatalogCachePath`, `AllowLegacyWinboxLogin` |
| `ITikWinboxNativeMacConnection` | `WinboxNativeMac` | `ITikWinboxNativeConnection` + `RouterMac` |

### The facets

The pieces those interfaces are made of, for pattern matching a connection chosen at run time:

| Facet | Adds |
|---|---|
| `ITikRawSentenceConnection` | `CallCommandSync` / `CallCommandAsync` — the [low level](Low-level-API) — and the `CreateRawCommand` extension |
| `ITikSafeModeConnection` | `SafeModeTake` / `Release` / `Unroll` / `Get` — [Safe Mode](Safe-Mode) |
| `ITikTaggedConnection` | `SendTagWithSyncCommand` — [API only](API-connection#several-threads-on-one-connection) |
| `ITikCliCompletion` | `CompleteCli` — the router's Tab completion |
| `ITikTlsConnection` | `AllowInvalidCertificate`, `CertificateValidationCallback`, `CertificateFingerprint` |
| `ITikMacLayerConnection` | `RouterMac` |
| `ITikCancellationModeConnection` | `CancellationMode` |
| `ITikCliPagedReadConnection`, `ITikCliFieldSeparatorConnection` | `CliReadPageSize`, `CliFieldSeparator` |
| `ITikSshKeyConnection` | `SshPrivateKey`, `SshHostKeyFingerprint` |
| `ITikCatalogCacheConnection` | `CatalogCachePath` |
| `ITikWinboxLegacyLoginConnection` | `AllowLegacyWinboxLogin` — [routers before 6.43](WinBox-Native-connection#routers-before-643) |

The last five are settings. `TikConnectionSetup` applies them when it creates the connection, so set them there; the
typed interfaces carry those of their family as members, for a caller who changes one afterwards:

```cs
using ITikCliConnection cli = new TikConnectionSetup(HOST, USER, PASS).CreateTelnetConnection();
cli.CliReadPageSize = 50;                            // a member — no cast
```

The SSH key (`ITikSshKeyConnection`) is the exception: only SSH has one, it takes effect at `Open`, and it is set
through `TikConnectionSetup`.

The type and `Supports` both answer what the **transport** implements, not what this router's version allows. A
version floor — Safe Mode over the API needs RouterOS 7.18+, REST needs 7.1+ — shows up as an
exception from the call; see [RouterOS versions](RouterOS-versions#what-each-transport-needs).

## Capabilities

| Flag | Means |
|---|---|
| `Crud` | load, save, delete records — every transport |
| `Listen` | callback monitors and change notifications ([Monitors and streaming](Monitors-and-streaming)); pushed on the API, polled elsewhere |
| `Streaming` | `ExecuteListWithDuration` and its `IAsyncEnumerable` form, and rows streamed as they come — API only. `ExecuteListUntilDone` runs everywhere; its `IAsyncEnumerable` form needs `AsyncCommands` and is streamed only on the API |
| `Tagging` | concurrent synchronous commands correlated by `.tag` — API only |
| `SafeMode` | [Safe Mode](Safe-Mode), bound to the connection's session |
| `RawCommand` | commands in the transport's own language, sent unchanged ([Low-level API](Low-level-API), [CLI raw commands](CLI-raw-commands)) |
| `AsyncCommands` | the `…Async` methods occupy no thread while waiting ([Async and cancellation](Async-and-cancellation)) |
| `CancelInFlight` | a cancel after sending ends the wait at once and leaves the connection usable |
| `MenuSchema` | [`DescribeMenu`](Describing-menus) |
| `FieldLabels` | fields resolved by their WinBox labels — WinBox native only |
| `StructuredWrites` | a field written as structured data, not as text — matters for `tcp-flags` ([TikField](Value-lists-and-negated-matchers#value-lists-tikvaluelistt)); WinBox native only |

## Capability matrix

| Transport | Crud | Listen | Streaming | Tagging | SafeMode | RawCommand | AsyncCommands | CancelInFlight | FieldLabels | MenuSchema | StructuredWrites |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| [`Api`](API-connection) / [`ApiSsl`](API-connection) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | — |
| [`Rest`](REST-connection) / `RestSsl` | ✅ | ✅¹ | — | — | — | — | ✅ | ✅² | — | ✅ | — |
| [`Telnet`](Telnet-connection) | ✅ | ✅ | — | — | ✅ | ✅ | ✅ | —³ | — | ✅ | — |
| [`Ssh`](SSH-connection) | ✅ | ✅ | — | — | ✅ | ✅ | ✅ | —³ | — | ✅ | — |
| [`MacTelnet`](MAC-Telnet-connection) | ✅ | ✅ | — | — | ✅ | ✅ | ✅ | —³ | — | ✅ | — |
| [`WinboxCli`](WinBox-CLI-connection) | ✅ | ✅ | — | — | ✅ | ✅ | ✅ | —³ | — | ✅ | — |
| [`WinboxCliMac`](WinBox-CLI-MAC-connection) | ✅ | ✅ | — | — | ✅ | ✅ | ✅ | —³ | — | ✅ | — |
| [`WinboxNative`](WinBox-Native-connection) | ✅ | ✅ | — | — | ✅ | — | ✅ | ✅⁴ | ✅ | ✅ | ✅ |
| [`WinboxNativeMac`](WinBox-Native-MAC-connection) | ✅ | ✅ | — | — | ✅ | — | ✅ | ✅⁴ | ✅ | ✅ | ✅ |

¹ A REST monitor's rows arrive all at once when the command ends — RouterOS buffers the whole response.
² The wait ends, but the router finishes the command.
³ A cancel after sending waits for the reply to end; `CancellationMode.AbandonAndClose` closes the connection instead.
⁴ A streaming window (torch, ping, …) is stopped on the router; an ordinary call is finished by the router.

Details per transport: [Async and cancellation](Async-and-cancellation#what-the-cancellationtoken-does) and
[Monitors and streaming](Monitors-and-streaming#per-transport). The matrix is checked against the code by a unit
test in CI.

Several threads on one connection: the API, REST and WinBox native run commands concurrently; the console
transports queue them — see [Threading and concurrency](Threading-and-concurrency).

## Checking capabilities at runtime

When the transport comes from configuration, `setup.Create(type)` returns a plain `ITikConnection`. Ask it:

```cs
if (connection.Supports(TikConnectionCapability.Streaming))
{
    // ExecuteListWithDuration is available
}

connection.Require(TikConnectionCapability.SafeMode, "lockout-protected change");   // throws if missing

if (connection is ITikSafeModeConnection safe)       // or reach the facet directly
    safe.SafeModeTake();
```

* A missing capability throws `TikConnectionCapabilityNotSupportedException` (its `Capability` names the flag).
* **Fail-closed:** a connection that does not declare its capabilities is treated as supporting nothing. This
  matters only for your own transport — see [Writing your own transport](Writing-your-own-transport).

## See also

* [Connecting to a router](Connecting-to-a-router) — the setup and its options
* [Command translation on non-API transports](Command-translation-on-non-API-transports) — how the same call runs on a console, over REST or WinBox
* [RouterOS versions](RouterOS-versions) — what each transport needs on the router
