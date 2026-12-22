# WinBox native connection

`TikConnectionType.WinboxNative` talks to the router over the **encrypted WinBox channel on TCP 8291** the way
the WinBox application does — with structured calls (`getall`, `set`, `add`, …) instead of a console. There is no
text to parse, and values arrive typed.

> ⚠️ **Experimental.** WinBox addresses tables and fields by number, and tik4net reconstructs the mapping from API
> names from the router's own catalog — there is no published contract. Common tables work; an unusual table or
> verb may need a [session mapping](#session-mappings). **For production work use
> [WinBox CLI](WinBox-CLI-connection)** — the same channel and encryption, driving the router's own console, with no
> mapping to get wrong. Switching between them is one line.

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Interface;
using tik4net.WinboxNative;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (ITikWinboxNativeConnection connection = setup.CreateWinboxNativeConnection())
{
    foreach (var iface in connection.LoadAll<Interface>())
        Console.WriteLine(iface.Name);
}
```

## Native or WinBox CLI?

| | WinBox native | [WinBox CLI](WinBox-CLI-connection) |
|---|---|---|
| How it works | structured WinBox calls | the router's console over the same channel |
| Names | mapped from the router's `.jg` catalog | none needed |
| Coverage | common tables; some need a mapping | every command the console accepts |
| Filtered reads | the whole table is read, then filtered locally | filtered by the router |
| Concurrent commands on one connection | yes | no — queued |
| Maturity | experimental | production |

## Router prerequisites

None on a stock router — the `winbox` service is on by default. The user's group needs the `winbox` policy.

## What you get: `ITikWinboxNativeConnection`

`CreateWinboxNativeConnection()` returns `ITikWinboxNativeConnection`: `ITikConnection` plus Safe Mode, and five
members of its own:

| Member | Use |
|---|---|
| `UseGuiNames` | accept WinBox's screen names for paths and fields — see [GUI-like syntax](WinBox-Native-GUI-syntax) |
| `CatalogHandlerCount` | how many field maps the router's catalog supplied — see [Catalog cache](#catalog-cache) |
| `PathAlias(apiPath, winboxMenuPath)` | map an API path to the labels of its WinBox window — see [Session mappings](#session-mappings) |
| `PathOverride(apiPath, handler)` | pin an API path to an M2 handler number — the escape hatch when no label works |
| `FieldOverride(apiPath, apiName, key)` | pin one field of a path to its M2 key |

* There is no low level here (`CallCommandSync`, `CreateRawCommand`): WinBox has no command language, so the
  connection does not implement `ITikRawSentenceConnection`, which both hang off, and neither compiles. Use the
  [ADO.NET-like](ADO.NET-like-API) level or the [O/R mapper](High-level-API-with-O-R-mapper).
* Settings that must be in place before the connection opens — the session mappings — go in the `configure`
  callback of `CreateWinboxNativeConnection`.
* Login retries, the 100-session limit and timeouts are those of every WinBox transport — see
  [The WinBox channel](WinBox-CLI-connection#the-winbox-channel).

## Routers before 6.43

WinBox logs in with EC-SRP5 and encrypts the session on RouterOS 6.43 and later. Older routers have only an MD5
challenge–response login, and **the session after it is not encrypted**. tik4net uses it only when you ask:

```cs
using tik4net;
using tik4net.WinboxNative;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "")
{
    AllowLegacyWinboxLogin = true,   // the session is in clear: a pre-6.43 router on a network you trust only
};
using ITikWinboxNativeConnection connection = setup.CreateWinboxNativeConnection();
```

* Without it, a router that does not answer the EC-SRP5 login — or stays silent — fails `Create` with
  `TikConnectionLoginException` naming EC-SRP5 and this option. Nothing falls back on its own: an attacker who drops
  the EC-SRP5 reply would otherwise turn the session into clear text.
* With it, the same silence selects the clear-text login, so set it only for a router that needs it.
* WinBox native over TCP only. The WinBox CLI transports cannot open a terminal on such a session, and the MAC-layer
  transports have no legacy login. RouterOS before 6.43 is below the 6.49 tik4net supports.
* Connection-string key: `allowLegacyWinboxLogin=true`.

## Session mappings

When a path or field does not resolve, teach the connection, before it opens:

```cs
using ITikWinboxNativeConnection connection = setup.CreateWinboxNativeConnection(c =>
{
    // 1) preferred: a path by the labels WinBox shows (PPP ▸ Secrets → window "PPP Secret")
    c.PathAlias("/ppp/secret", "/ppp/ppp-secret");

    // 2) accept WinBox screen names ("MAC Address", "/IP/Firewall/Filter")
    c.UseGuiNames = true;

    // 3) escape hatches: a field's numeric key, a path's raw handler
    c.FieldOverride("/ip/hotspot/user", "mac-address", 0x1);
    c.PathOverride("/tool/sniffer", new[] { 27, 101 });
});
```

* **`PathAlias` survives RouterOS upgrades** — it pins the label, and the number behind it is still read from the
  router. `FieldOverride` / `PathOverride` pin numbers that can move between versions: re-check them after an
  upgrade.
* A **menu-label path** is the window's breadcrumb plus its record label, lower-case with dashes:

| WinBox shows | Menu-label path | API path |
|---|---|---|
| IP ▸ DNS ▸ Static → *DNS Static Entry* | `/ip/dns/dns-static-entry` | `/ip/dns/static` |
| PPP ▸ Secrets → *PPP Secret* | `/ppp/ppp-secret` | `/ppp/secret` |
| System ▸ Resources → *Resources* | `/system/resources/resources` | `/system/resource` |

* Finding the numbers: the `.jg` files (WinBox's own under `%APPDATA%\MikroTik\WinBox\<version>\`, or tik4net's cache)
  are JavaScript object literals — a window's `path:[a,b]` is the handler, a field's `id:'s10006'` the key `0x10006`.
* Entity properties can carry their WinBox label (`[TikProperty(…, WinboxLabel = "New Packet Mark")]`), which then
  names the field directly — see [Custom entities](High-level-API-custom-entities).

## Catalog cache

The router's `.jg` catalog (about 1 MB) is fetched on the first connect and cached:

```cs
var setup = new TikConnectionSetup(HOST, USER, PASS)
{
    CatalogCachePath = @"C:\ProgramData\myapp\winbox-cache",   // default %LOCALAPPDATA%\tik4net; null = nothing on disk
};
```

* The default is `tik4net` under the user's local application data: `%LOCALAPPDATA%\tik4net` on Windows,
  `$XDG_DATA_HOME/tik4net` or `~/.local/share/tik4net` on Linux and macOS — a directory of the user's own, since the
  catalog decides which M2 key a field is written to. MikroTik WinBox's own cache is not read or written.
* A cold connect takes about ten seconds, a warm one a few hundred milliseconds.
* Files are named by the router's version-stamped plugin names, so upgrades need no invalidation, routers on the
  same build share them, and deleting the directory is always safe.
* Which plugins exist is asked on every connect (it depends on the installed packages). A path whose package is not
  installed throws `TikNoSuchCommandException`, as the router would.
* **An open needs the catalog.** One the router cannot deliver — no plugin list and none remembered, nothing that
  parses, or a session that stops answering during the fetch — fails the open with `TikConnectionLoginException`
  naming the reason, after the connection has tried again on a new session; what it fetched before is cached, so each
  attempt starts further on. A connection never opens on built-in names alone, where counters would read `0` and
  monitors would be unknown. A plugin that arrives and does not parse is left out; the wire trace's `wbx.catalog`
  channel names it.

## What works

* Reading and writing the common menus (`/interface`, `/ip`, `/ipv6`, `/routing`, `/system`, `/tool`, `/ppp`,
  bridge, CAPsMAN/WiFi, …), interface subtypes (`/interface/vlan`, …) and singletons. Values agree with the binary
  API on every path it reaches; a field native has no counterpart for reads as absent, never as wrong.
* A row's `.id` is the one the API prints, so it addresses the same row over any transport — a file's included,
  which RouterOS 7.21+ names `**…` from its name.
* Typed values: addresses and ranges, MACs, enums, interface references (by name), lists, ports and ranges,
  negated values, bitmasks such as `tcp-flags` and user-group `policy`, upload/download pairs of `/queue/simple`.
* Actions with a WinBox window: `/tool/wol` (`ExecuteWol`), `/system/reboot`, ….
* Monitors through WinBox's own windows — torch, ping, traceroute, profile — typed, with a cancel that stops the
  router. A ping's time and round trips read as the API prints them, to the microsecond (`465us`, `1ms52us`). `monitor-traffic` is served from the interface list.
* Concurrent commands on one connection — a running monitor does not block CRUD on another thread. Open the
  connection from one thread, then share it.

## What does not

* **No server-side filter.** A filtered read fetches the whole table and filters locally — slow on large tables
  (firewall, connection tracking). Use the API, REST or a CLI transport for those.
* **Creating interfaces of a subtype** (`/interface/vlan add`, …) is refused by the router over native; create
  them over API/CLI, then read and change them here.
* **Verbs no WinBox window has**, such as writing to the log (`LogInfo` and friends), throw `NotSupportedException`;
  **fields no window has** (e.g. OSPF instance `use-dn`) and **fields the window marks read-only** are refused by name,
  as the API's `unknown parameter` trap. So is an argument a snapshot monitor (`/interface/monitor-traffic`,
  `/interface/ethernet/monitor`) does not take.
* Four read-only radio tables (signal strength, tx-power) cannot be encoded.
* `/routing/bgp/advertisements` has no window; on RouterOS 6, neither has `/ip/accounting/uncounted`.
* `SafeModeUnroll` closes the connection, which rolls back (WinBox has no in-place unroll). No `Streaming`, `Tagging`
  or `RawCommand`.

## Troubleshooting

| Exception | Means | Do |
|---|---|---|
| `TikPathNotMappedException` (a `TikNoSuchCommandException`) | tik4net could not address the path; nothing was sent | add a `PathAlias`, or use WinBox CLI |
| `TikCommandTrapException` "unknown parameter …", with a `WinboxFieldResolutionException` as `InnerException` | a write names a field no WinBox window of the path has, or one the window marks read-only; nothing was sent. The API answers the same | fix the name; if the router has the field, add a `FieldOverride` (the inner message says how). If the API takes a field native marks read-only, report it |
| `WinboxFieldResolutionException` | a value could not be decoded or encoded (e.g. a duration in an unknown form), or a field could not be resolved for a read | add a `FieldOverride`, or report it |
| `TikCommandTrapException` naming a value | a reference names nothing real (a mistyped interface), checked before sending | fix the value |
| `TikAlreadyHaveSuchItemException`, `TikNoSuchItemException`, `TikCommandTrapException` | the router refused, as over the API | |
| `TikConnectionLoginException` "closed before sending anything" | the router's 100-session limit | see [The WinBox channel](WinBox-CLI-connection#the-winbox-channel) |

A value tik4net decoded only as raw text is reported on the `wbx.codec` channel of a
[wire trace](Communication-debugging#byteframe-level-wire-tracing-tikwiretrace) — please report it.

## How names are resolved

Each table and field has three names: the API's (`/ppp/secret`, `mac-address`), WinBox's on screen (*PPP Secret*,
*MAC Address*) and the wire's numbers (`[20,12]`, `0xFF0001`). The numbers change between RouterOS versions, so
tik4net never ships them: it reads them from the router's own `.jg` catalog for its version, and ships only the
stable text bridge between API names and WinBox labels. When that bridge has no entry, the connection throws
rather than guesses — which is what the session mappings above fix.

## See also

* [WinBox native — GUI-like syntax](WinBox-Native-GUI-syntax) — addressing by WinBox's screen names
* [WinBox native over MAC](WinBox-Native-MAC-connection) — the same with no IP needed
* [WinBox CLI connection](WinBox-CLI-connection) — the production alternative on the same channel
* [RoMON connection](RoMON-connection) · [MCP server](MCP-server) — the raw WinBox trace

## Acknowledgements

The WinBox protocol mapping was reconstructed from MikroTik's own **webfig** client (`master*.js`, which speaks the
same protocol as JSON) and the community work credited on [WinBox CLI](WinBox-CLI-connection#acknowledgements).
