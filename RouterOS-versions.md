# RouterOS versions

Which RouterOS versions tik4net is tested on, what each transport needs, and how one codebase works across
RouterOS 6.49 and 7.x. Read it before pointing tik4net at a router that is not on the current RouterOS 7.

**In short:** tik4net never asks the router for its version to decide what to send. It reads what the router
actually has, and falls back where a version answers differently.

## Tested versions

| RouterOS | What runs there |
|---|---|
| **7.25.3** (stable) | the full integration suite on all 11 transports, for every non-trivial change |
| **7.21.5** (long-term) | the version-sensitive tests on every transport, and an audit of every mapped menu against the binary API |
| **6.49.21** (long-term) | a smoke subset and the version-sensitive tests on the 9 transports RouterOS 6 has (no REST), the menu audit, [RoMON](RoMON-connection) relaying |

Other versions are expected to work where they answer like their neighbours, but are not tested.

**RouterOS 6 means 6.49.21 or later.** 6.49.21 is the oldest 6.x release with the fixes for the SSH
vulnerabilities published in September 2026 (CVE-2026-67277, CVE-2026-67279, CVE-2026-86060 — every 6.x before
it is affected). tik4net is tested on it and reads older 6.x the same way, but an older RouterOS 6 router should be
upgraded rather than managed as it is.

## What each transport needs

| Transport | Minimum |
|---|---|
| `Api` | any RouterOS with the API; both login forms ([API connection](API-connection#login)) |
| `ApiSsl` | the `api-ssl` service with a certificate |
| `Rest`, `RestSsl` | **RouterOS 7.1+** — on an older router the open throws `TikConnectionProtocolMismatchException` |
| `Telnet`, `Ssh` | any |
| `WinboxCli` | RouterOS 6.43+ — the console needs the encrypted login |
| `MacTelnet`, `WinboxCliMac`, `WinboxNativeMac` | RouterOS 6.43+ |
| `WinboxNative` | any — 6.43+ logs in encrypted, older firmware with the legacy login; the router's own catalog is downloaded on connect |

Two features have floors of their own:
* [Safe Mode](Safe-Mode) over the API needs 7.18+ (the scriptable `/safe-mode`); WinBox native takes and releases it
  on any version. Over the console transports take and release work on any version, but an unroll that keeps the connection needs 7.18+ — before
  that `SafeModeUnroll` closes the connection.
* [Describing menus](Describing-menus) over the API and REST needs RouterOS 7.

## Renamed fields

A few fields have another name on RouterOS 6 than on 7 — `/ip/service` `address` → `available-from`,
`/tool/e-mail` `address` → `server`. The entity property reads either, and saves under the name it was read under.
The list is on [Entity reference](Entity-reference#notes-shared-by-several-entities).

* **Load before saving to an older router**, or set `ValidateWrites` — an entity that was never loaded is saved
  under the first name, which the other version refuses.
* **A filter uses one name**, the one you write:

```cs
using tik4net.Objects.Ip;

// RouterOS 7 calls it routing-table, RouterOS 6 routing-mark — ask which this router has
var route = connection.DescribeMenu("/ip/route");
string field = route.ReadableFields?.Contains("routing-table") == true ? "routing-table" : "routing-mark";
var main = connection.LoadList<IpRoute>(connection.CreateParameter(field, "main", TikCommandParameterFormat.Filter));
```

* A filter on a field the menu does not have throws `TikUnknownFieldException` before anything is sent — except where
  the router cannot describe the menu (RouterOS 6 over the API, a menu without `get`), where the transport's own
  answer stands.

## Fields and values a version does not have

* A field the router did not print reads **absent** ([TikField](TikField)), never as an invented default. A loaded
  entity saves only what changed, so reading from RouterOS 6 and saving back never writes a 7.x-only field.
* An entity saved **without** loading sends every field it holds; a 7.x-only one is refused by RouterOS 6
  (`unknown parameter`).
* An enum value tik4net does not know is kept as the router's word (`Unparsed`) — a newer router never breaks a
  read, and a save leaves it as it was.
* To require a field: `EnsureStrict(TikStrictness.Absent)` after the load ([TikField](Communication-debugging#checking-what-a-load-met)).

## Which releases have a menu or field

Menus and fields that are not in every tested release carry `MinRouterOs` / `MaxRouterOs` (shown in the
[entity reference](Entity-reference)). The mapper does not act on them; they document, and gate tests:

```cs
using tik4net.Objects;
using tik4net.Objects.Ip.Firewall;

bool hasRealm = TikRouterOsRange.Has<FirewallFilter>(new Version(6, 49, 13), nameof(FirewallFilter.Realm));   // false
```

## A menu that changes shape

`/interface/ovpn-server/server` is one unnamed server on RouterOS 6 and a list on RouterOS 7. The entity maps the 7.x
list; on 6.x the one server reads with a `null` `Id` and cannot be saved through the entity — use the
[ADO.NET-like API](ADO.NET-like-API) there.

## Copying between versions

[`SaveListDifferences`](High-level-API-CRUD#saving-a-list) and [List merge](TikListMerge) work across versions. Ids
belong to the router they were read from: a copy for another router must not keep them — match by your own key
([List merge](TikListMerge)) or create the rows without ids.

## What the transports absorb

* **CLI transports** — flags left out of `print as-value` before 7.20, missing `:serialize` before 7.13, `/ping` and
  `traceroute` without `as-value` on 6.x, lowercase ids on 7.19 — see
  [CLI transports](CLI-transports#routeros-versions).
* **Binary API** — RouterOS 6 stops a `.proplist` at the first unknown name; in your own `.proplist` put the names only
  newer versions have last.
* **WinBox native** — the router's own catalog is read for its version, so labels and keys always match that router.

## See also

* [Describing menus](Describing-menus) — ask the router what a menu takes
* [Entity reference](Entity-reference) — renamed fields and version bounds per entity
* [TikField](TikField) — absent, unparsed and present values
