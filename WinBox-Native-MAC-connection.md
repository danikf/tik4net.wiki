# WinBox Native (M2) over MAC Connection

> 🔷 **Beta** — ships in [`v4.0.0-beta2`](https://github.com/danikf/tik4net/releases/tag/v4.0.0-beta2): the 4.0 public API is frozen — what remains before 4.0.0 stable is fixes, not renames. See [Connection types & capabilities](Connection-types-and-capabilities).

> ⚠️ **Experimental**, for the same specific reason as [WinBox Native](WinBox-Native-connection):
> **the translation between RouterOS API syntax and the WinBox M2 protocol is not a straightforward
> one.** M2 addresses everything by number, and the API name ↔ WinBox key mapping is reconstructed from
> the router's own `.jg` catalog rather than being a published contract — see
> [The mapping problem](WinBox-Native-connection#the-mapping-problem-api-names--winbox-keys) for what
> that involves and where it can still fall short. An exotic table or verb may need a
> [session mapping](WinBox-Native-connection#session-mappings). On top of that this transport rides the
> **MAC layer**, which is slower and lossier than TCP (UDP with per-packet ACKs).
>
> **For production work use [WinBox CLI over MAC](WinBox-CLI-MAC-connection)** — the proven
> transport on the same encrypted channel and the same MAC carrier, which drives the router's own CLI and
> so needs no name mapping at all. The two are interchangeable at the `ITikConnection` level, so moving
> between them is a one-line change.

WinBox **Native over MAC** (`TikConnectionType.WinboxNativeMac`) is the same **structured M2 CRUD** engine as
[WinBox Native](WinBox-Native-connection) — `getall` / `get` / `set` / `add` / `remove` / `move` handlers, no
CLI screen-scraping — but the M2 messages travel over the **MAC layer (UDP port 20561,
`client_type=0x0f90`)** instead of TCP 8291, so it works **without an IP route** to the router.

It is to [WinBox Native](WinBox-Native-connection) exactly what
[WinBox CLI over MAC](WinBox-CLI-MAC-connection) is to [WinBox CLI](WinBox-CLI-connection): identical
protocol above the channel, only the carrier differs. Authentication is the same **EC-SRP5 + AES-128-CBC**
handshake, tunnelled in MAC DATA packets (the MAC transport does not implement the legacy MD5 path, so it
requires RouterOS 6.43+).

## Router prerequisites

Enable the MAC WinBox server (this is **separate** from the MAC-Telnet server):

```
/tool/mac-server/mac-winbox set allowed-interface-list=all
```

The router's MAC address is discovered automatically via **MNDP** (see [MNDP](MNDP)); set `RouterMac` to
skip the discovery wait (below).

## Connecting to a router that has no IP address

The MAC transports work without an IP route to the router — and without the router having an address at
all. Name it by MAC and give no host:

```cs
var setup = new TikConnectionSetup(TikRouterAddress.FromMac("AA:BB:CC:DD:EE:FF"), "admin", "");
using (var conn = setup.CreateWinboxNativeMacConnection())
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

## The type you get: `ITikWinboxNativeMacConnection`

`setup.CreateWinboxNativeMacConnection()` returns **`ITikWinboxNativeMacConnection`**, one of the [typed connection interfaces](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first) — so what
this transport can do is answered by the compiler rather than by a runtime check.

```cs
using tik4net;
using tik4net.WinboxNativeMac;

using ITikWinboxNativeMacConnection connection = new TikConnectionSetup(HOST, USER, PASS).CreateWinboxNativeMacConnection();
```

It is composed of `ITikWinboxNativeConnection` plus `ITikMacLayerConnection`. There is no `ITikRawSentenceConnection` and no `ITikCliCompletion`: native M2 has numeric handler/field keys, not a command language, so the raw level does not exist here.

Inheriting `ITikWinboxNativeConnection` also brings `UseGuiNames` and `CatalogHandlerCount` — see [The type you get](WinBox-Native-connection#the-type-you-get-itikwinboxnativeconnection) on the TCP page for what they do and for where the pre-`Open` mapping settings live.

## Basic usage

```cs
using System.Linq;
using tik4net;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

// MNDP discovers the router MAC automatically (takes up to 5 s)
using (var conn = setup.Create(TikConnectionType.WinboxNativeMac))
{
    var ifaces = conn.LoadAll<tik4net.Objects.Interface.Interface>().ToList();
    foreach (var i in ifaces)
        conn.CreateCommandAndParameters("/interface/set", ".id", i.Id, "comment", "managed").ExecuteNonQuery();
}
```

## Bypass MNDP with a known MAC address

MNDP discovery waits up to 5 seconds and is environment-sensitive (it relies on Layer-2 broadcast reaching
the host). If you already know the router's MAC, skip the wait — and avoid discovery failures — by setting
`RouterMac`:

```cs
using tik4net;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");
using (var conn = setup.CreateWinboxNativeMacConnection("AA:BB:CC:DD:EE:FF"))
{
    // ...
}
```

`TikConnectionSetup.CreateWinboxNativeMacConnection` is the supported way to build this transport — its
`configure` callback exposes the same knobs as the TCP native transport (`RouterMac`, `ConnectTimeout`,
`CatalogCachePath`) and the [session mappings](WinBox-Native-connection#session-mappings), all of which
must be set **before** the connection opens (which is exactly when the callback runs):

```cs
using tik4net;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (var conn = setup.CreateWinboxNativeMacConnection("AA:BB:CC:DD:EE:FF", c =>
{
    c.ConnectTimeout   = 15000;
    c.CatalogCachePath = @"C:\ProgramData\myapp\winbox-cache";
    // WinBox menu:  PPP ▸ Secrets ▸ (window) PPP Secret     API path: /ppp/secret
    c.PathAlias("/ppp/secret", "/ppp/secrets/ppp-secret");
}))
{
    // ...
}

// async
using (var conn2 = await setup.CreateWinboxNativeMacConnectionAsync("AA:BB:CC:DD:EE:FF"))
{
    // ...
}
```

## The API ↔ WinBox mapping

This is **identical** to the TCP native transport — handler/field numbers are read live from the `.jg`
catalog the router advertises (cached under `CatalogCachePath`), and only the stable English text bridge is
shipped. The mapping problem, how tik4net solves it, the session overrides, the catalog cache, the
[coverage of what native maps today](WinBox-Native-connection#coverage--what-native-maps-today), and the
error-translation table are all documented once on the
[WinBox Native](WinBox-Native-connection#the-mapping-problem-api-names--winbox-keys) page — everything there
applies here unchanged.

> The only practical difference is **catalog load cost**: the `.jg` set is fetched over the MAC channel at
> connect time (more round-trips than TCP). It is best-effort — if a slow/lossy MAC link can't complete the
> load, the built-in seeds and normalizer still resolve common paths, and an unresolved path throws the usual
> guiding `TikNoSuchCommandException`. A warm on-disk cache (shared with the TCP native transport, keyed by
> each plugin's version-stamped name) removes the cost on subsequent connects — so where the link is slow it
> is worth warming the cache over TCP once, or pointing `CatalogCachePath` at a directory that already has it.
> Check [`CatalogHandlerCount`](WinBox-Native-connection#checking-the-catalog-actually-loaded) if you need to
> know whether a given connect got the full catalog or fell back to the seeds — it matters more here than on
> TCP, because this is the link most likely to interrupt the load.

## Transient login refusals are retried automatically

RouterOS refuses roughly **0.5–1 % of WinBox logins that use correct credentials**, answering the
EC-SRP5 handshake with `invalid user name or password (6)`. It is the router's own doing — replaying the
identical client key immediately afterwards is accepted — so `Open()` retries 3 times, 100 ms apart. A
genuinely wrong password still fails, just ~200 ms later and with three `login failure` lines in the
router's log. Full measurement and the diagnostic trace channel:
[WinBox CLI connection](WinBox-CLI-connection#transient-login-refusals-are-retried-automatically).

## Thread safety

Safe from several threads, and commands overlap exactly as on the TCP native transport — the M2 channel
is multiplexed by request id, so a running monitor does not block CRUD calls on other threads. See
[WinBox Native → Thread safety](WinBox-Native-connection#thread-safety) for what that does and does not
buy you, and [Threading and concurrency](Threading-and-concurrency) for the contract shared by every
transport.

The MAC layer carries a single cumulative byte stream underneath, so a lost packet still stalls everything
behind it until the retransmission gets through — concurrency hides latency here, it does not remove the
per-packet ACK cost. For high-rate concurrent work prefer the TCP transport when an IP route exists.

## Dropped sessions and automatic reconnect

**An idle session is dropped after roughly 30 seconds** — the router's own rule, the same one the
[WinBox CLI over MAC](WinBox-CLI-MAC-connection#dropped-sessions-and-automatic-reconnect) and
[MAC-Telnet](MAC-Telnet-connection#idle-sessions-and-automatic-reconnect) transports live with, and it
applies to a structured-M2 session just as it does to a console. It is not announced: no error comes
back, the UDP socket stays open, and the session simply stops answering.

tik4net handles it for you. When a request's bytes are never acknowledged, the connection **re-opens
the session and re-issues the read once**, so such a read costs a few extra seconds (the retransmit
window plus a fresh EC-SRP5 login and catalog load) instead of failing after the full `ReceiveTimeout`.
Do not build a keepalive of your own — inventing idle traffic was measured four different ways on a MAC
session and every one of them made it die sooner.

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "");
using (var conn = setup.CreateWinboxNativeMacConnection("AA:BB:CC:DD:EE:FF"))
{
    var a = conn.LoadAll<Interface>();
    Thread.Sleep(TimeSpan.FromMinutes(5));   // the session is long gone
    var b = conn.LoadAll<Interface>();       // reconnects transparently and succeeds
}
```

Three things to know about it:

* **Reads only.** A `Save`, `Add`, `Delete` or `Move` is never re-issued. "The router never took these
  bytes" is a statement about the carrier, and re-adding a row on the strength of it would be a guess;
  a read is idempotent, so re-running one is not a second execution. A write that hits a dropped
  session raises `TikConnectionSessionClosedException` — and because the bytes were provably never
  acknowledged, that exception means the write **did not run**, which is what makes it safe for you to
  retry yourself.
* **Safe Mode suppresses it.** Inside [Safe Mode](Safe-Mode), losing the session is precisely the event
  you asked to be protected by (the router rolls your changes back), and a new session would not hold
  Safe Mode anyway. There you get the exception instead — see [Exception handling](Exception-handling).
* **The TCP [WinBox Native](WinBox-Native-connection) transport has none of this**, and needs none: TCP
  has no per-message acknowledgement to notice the absence of, and a router that drops the connection
  sends a FIN/RST that surfaces as an ordinary I/O error.

## Capability

CRUD, **Listen** and **Safe Mode** (`Crud | Listen | SafeMode`) — same as the TCP native transport. The callback-based async
APIs (`ExecuteWithCallback` / `LoadWithCallback` / `LoadListenWithCallback`) work and cover streaming monitors, async lists, and
change-listen exactly as described on [WinBox Native](WinBox-Native-connection#capability). Polling over the
MAC layer is slow (per-packet ACKs) — prefer the TCP native transport or the [SSL API](SSL-connection) for
high-rate monitoring when an IP route is available.

```cs
bool hasCrud     = conn.Supports(TikConnectionCapability.Crud);     // true
bool hasListen   = conn.Supports(TikConnectionCapability.Listen);   // true
bool hasSafeMode = conn.Supports(TikConnectionCapability.SafeMode); // true
```

## Safe Mode

Supported via the same native M2 commands as the TCP transport: `SafeModeTake()` / `SafeModeRelease()` work
over the MAC channel (`SafeModeUnroll()` throws — native WinBox has no in-place unroll; drop the connection
to roll back). See [Safe Mode](Safe-Mode).

## Notes

* **Encrypted** end to end (EC-SRP5 + AES-128-CBC) — unlike MAC-Telnet, which is plain text after auth.
* The MAC WinBox server (`/tool/mac-server/mac-winbox`) is independent of the MAC-Telnet server
  (`/tool/mac-server`); enable the one you need.
* **Slower and lossier than TCP** — every M2 frame is carried in MAC DATA packets with per-packet ACKs, and
  the `.jg` catalog load adds round-trips. Set `RouterMac` to skip MNDP, and use the TCP
  [WinBox Native](WinBox-Native-connection) transport whenever an IP route is available.
* **The MAC layer underneath is a single cumulative byte stream** with per-packet ACKs and oldest-first retransmission — shared with [MAC-Telnet](MAC-Telnet-connection#protocol-details-worth-knowing) and [WinBox Native MAC](WinBox-Native-MAC-connection), and worth reading about there, because it explains both the per-frame cost and why one lost datagram holds up everything behind it.
* Requires RouterOS 6.43+ (EC-SRP5). The MAC transport does not implement the legacy MD5 path.

## Acknowledgements

Combines the WinBox M2 mapping research behind [WinBox Native](WinBox-Native-connection) with the MAC-layer
framing / EC-SRP5-over-MAC work behind the [MAC-Telnet](MAC-Telnet-connection) and
[WinBox CLI over MAC](WinBox-CLI-MAC-connection) transports.

## See also

* [WinBox-Native-connection](WinBox-Native-connection) — same structured M2 CRUD over TCP 8291 (faster, needs an IP route)
* [WinBox-CLI-MAC-connection](WinBox-CLI-MAC-connection) — terminal-driven WinBox CLI over the MAC layer
* [MAC-Telnet-connection](MAC-Telnet-connection) — plain-text Layer-2 CLI (UDP 20561), and its
  [troubleshooting section](MAC-Telnet-connection#troubleshooting-mac-layer-transports-time-out-while-every-ip-transport-works)
  for MAC-layer login timeouts — it applies to this transport too (shared MAC layer)
* [Safe-Mode](Safe-Mode) — rollback protection (supported on this transport)
* [MNDP](MNDP) — router discovery without a connection
* [Roadmap-4x](Roadmap-4x) — transport roadmap
