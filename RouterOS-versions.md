# RouterOS versions

Which RouterOS versions tik4net is tested against, what each transport needs as a minimum, and how the library
copes with the differences between versions. Read it before pointing tik4net at a router that is not on the
current RouterOS 7.

**In short:** tik4net is developed against the current stable RouterOS 7, where every transport runs the full test
suite. It also runs on RouterOS 6.49 and on older 7.x, which the lab keeps routers for. It never asks the router
for its version to decide what to send. It reads what the router actually has and falls back where a version
answers differently.

## Tested versions

The lab runs three virtual routers (CHR). Each version below is tested against a live router, not assumed.

| RouterOS | Router | What runs there |
|---|---|---|
| **7.24.5** (stable) | the main lab router | the full integration suite (~650 tests) on **all 11 transports**, for every non-trivial change |
| **7.21.5** (long-term) | second RouterOS 7 | the version-sensitive tests on every transport: flag fields against the binary API, and the transport-by-transport audit of every mapped path against the binary API |
| **6.49.13** (long-term) | the RouterOS 6 router | the smoke subset and the same version-sensitive tests on the 9 transports RouterOS 6 has (no REST); the audit of every mapped path; [RoMON](RoMON-connection) relaying to it; copying lists to it from 7.24 |

Anything else — 6.x before 6.49, and 7.x other than these — is **not tested**. It is expected to work where it
answers like its neighbours, and the rules below are what makes that likely. It is not promised.

## What each transport needs

| Transport | Minimum |
|---|---|
| `Api` | any RouterOS the binary API exists on; both login handshakes ([login versions](API-connection#login)) |
| `ApiSsl` | api-ssl service, RouterOS 6.1+ ([API-SSL](API-connection)) |
| `Rest`, `RestSsl` | **RouterOS 7.1+** — the REST API does not exist on 6.x; a request there is refused as `TikNoSuchCommandException` naming the floor |
| `Telnet`, `Ssh` | any — the CLI is read the way the connected router prints it |
| `MacTelnet`, `WinboxCliMac`, `WinboxNativeMac` | RouterOS 6.43+ (EC-SRP5 login; the legacy MD5 login is not implemented on the MAC transports) |
| `WinboxCli` | 6.43+ uses EC-SRP5; older firmware falls back to the legacy MD5 login |
| `WinboxNative` | the router's own WinBox catalog, downloaded from it on connect — see below |

Two features have a version floor of their own:
* **[Safe Mode](Safe-Mode)** unrolls in place only on 7.18+; before that the discard also ends the session.
* **CLI secrets** are asked with `show-sensitive` on RouterOS 7. RouterOS 6 prints them anyway, and a menu that
  refuses the word is read without it.

## How version differences are handled

One rule underneath all of it: **read what the router has; never compare version numbers.** A version check would
be wrong on every release that changes its mind, and on every router whose version string was never measured.
What the router answers is always the right answer for that router.

### Renamed fields

A few fields have a different name on RouterOS 6 and 7 — `/ip/service` `address` became `available-from`,
`/tool/e-mail` `address` became `server`. Such a property carries both names (`AlternateNames` on
[`[TikProperty]`](High-level-API-custom-entities)). It reads whichever name the row has, and a save sends the value
back under the name it was read under. The list is on [Entity reference](Entity-reference).

Two consequences:
* **Load before saving to an older router** — or set `TikConnectionSetup.ValidateWrites`. An entity that was never
  loaded has no name to go back to, so it saves under the first name, and the other version refuses that name. With
  `ValidateWrites` the name is taken from what the router says it accepts (below), on every transport that can ask.
* **A filter uses one name** — see [Filters](#filters) below.

### Filters

A filter is sent under the name you write. `AlternateNames` apply to reading and saving an entity, not to a filter, so a
filter on a renamed field names one version's spelling:

```cs
// RouterOS 7 names it routing-table, RouterOS 6 routing-mark
var main = connection.LoadList<IpRoute>(connection.CreateParameter("routing-table", "main", TikCommandParameterFormat.Filter));
```

**A filter on a field the menu does not have throws `TikUnknownFieldException`**, naming the fields, and the read is not
sent. Before a menu's first filtered read on a connection, the library asks the router which fields the menu has
(see [Asking the router what a menu takes](#asking-the-router-what-a-menu-takes)) and remembers the answer. Left to the
router, the same filter would come back as no rows on the API and REST, which looks like a real answer, and as **every
row** on the CLI transports, which evaluate `where routing-mark=main` as true for each row when the field does not exist.

Where the router cannot say, the filter is sent unchecked and the transport's own answer stands:

* **RouterOS 6 over the API** has no `/console/inspect` to ask: no rows.
* **A menu without `get`** has no field list to ask for.
* **RouterOS 6 over a CLI transport** is asked by Tab completion, which takes a few seconds per menu the first time.

To filter portably, filter on a field both versions have, or pick the name the router has:

```cs
var route = connection.DescribeMenu<IpRoute>();
string table = route.ReadableFields?.Contains("routing-table") == true ? "routing-table" : "routing-mark";
var main = connection.LoadList<IpRoute>(connection.CreateParameter(table, "main", TikCommandParameterFormat.Filter));
```

A name `ReadableFields` lists is one the router has ([below](#asking-the-router-what-a-menu-takes)).

### Fields a version does not have

A field the router did not print reads **absent** ([TikField](TikField)), never as an invented default. A loaded
entity saves only what changed. So reading a RouterOS 7 entity from a RouterOS 6 router and saving it back never
writes a 7.x-only field. An entity saved *without* loading sends every field it holds. If one of them is a 7.x-only
field, RouterOS 6 refuses the command (`unknown parameter`), and nothing is guessed. Where your code relies on a
field being there, check after the load: `EnsureStrict(TikStrictness.Absent)` refuses a field the row did not carry
([TikField](TikField#checking-what-a-load-met)).

### Which releases have a menu or field

A mapped menu or field that is not in every tested release carries the releases it is in, as the lab measured them
on 7.24.5, 7.21.5 and 6.49.13: `MinRouterOs` / `MaxRouterOs` on `[TikEntity]` and `[TikProperty]`. They are bounds,
not the release that introduced or dropped the thing: `"7"` is "in 7.x, not in 6.49", `"7.22"` "not in 7.21.5, in
7.24.5", `MaxRouterOs = "6"` "in 6.49, gone in 7". The [entity reference](Entity-reference) shows a menu's bounds.

```cs
using tik4net.Objects;
using tik4net.Objects.Ip.Firewall;

var version = new Version(6, 49, 13);
bool realm = TikRouterOsRange.Has<FirewallFilter>(version, nameof(FirewallFilter.Realm));   // false: 7.x only
```

The mapper does not act on them — a load on an older router reads the field absent, and a write of one is refused by
the router as before. They are for documentation, and for gating tests: tik4net's own integration tests skip a test
of a menu or field the router under test does not have.

### Enum values a version does not know

A value the enum has no member for is kept as the router's word ([TikField](TikField): unparsed), not coerced or
lost. So a newer router's new value never breaks a read, and a save leaves an unparsed value you did not touch as it
is. A value you assign is always one of the enum's own members.

### A menu that changes shape

Rarely, a menu is a different kind of thing on another version. `/interface/ovpn-server/server` is one unnamed
server on RouterOS 6 and a list of named servers on RouterOS 7. The entity maps the 7.x list. On 6.x it reads the
one server as a row with a `null` `Id`, which cannot be saved through the entity. Use the
[ADO.NET-like API](ADO.NET-like-API) there.

### What the transports adapt to

These are detected on the connection, from the router's own answer, and remembered for that connection:

* **CLI transports** (Telnet, SSH, MAC-Telnet, WinBox CLI):
  * RouterOS 6 and 7.x before 7.20 leave flag fields (`disabled`, `running`, …) out of `print as-value`. The flags
    are then read by name, or on RouterOS 6, which has no `proplist=`, as the ids each flag is set on.
  * A `print` or monitor with no `as-value` form (RouterOS 6 `/ping`, `/tool traceroute`,
    `/routing bgp advertisements`) is read from its plain table. A value the table cuts to its column (`lab-b...`)
    reads absent rather than wrong.
  * On RouterOS 6, completion lists on a second Tab, and answers only for the space form of a menu path.
  * RouterOS 7.19 prints `.id`s in lowercase; they are normalised to the API's form.

  Details: [Command translation](Command-translation-on-non-API-transports).
* **Binary API:** RouterOS 6 stops a `.proplist` at the first name the menu does not have and drops the rest. The
  library sends no `.proplist` of its own for an entity. In your own, put the names only the newer version has last.
* **WinBox native** downloads the router's own WinBox catalog when it connects, and maps paths and fields from
  that. Older labels, keys a version does not declare, and fields that moved between windows are resolved per
  router. A path no WinBox window carries on that version is refused by name.
  [WinBox native](WinBox-Native-connection).

### Copying between versions

[`SaveListDifferences`](High-level-API-CRUD) and [list merging](TikListMerge) work across versions. This is
measured by copying an address list and firewall rules from 7.24.4 to 6.49.13: a second sync finds nothing to
update. Ids belong to the router they were read from. A copy made for another router must not keep them, or it
updates whatever row the target has under that id. Match rows by a key of your own ([TikListMerge](TikListMerge)),
or create them without ids.

## Asking the router what a menu takes

`DescribeMenu` answers from the router's own grammar, not from tik4net's entity classes: which sub-menus and commands
a menu has, which arguments each command takes, which fields it reads and which it can clear, which words an
argument takes, and the router's own description of each word and grammar of each value.

```cs
var route = connection.DescribeMenu("/ip/route");            // or connection.DescribeMenu<IpRoute>()
bool isV7Name = route.SetArguments?.Contains("routing-table") == true;
var filter = connection.DescribeMenu("/ip/firewall/filter");
var actions = filter.ValuesOf("action", "add");               // accept, drop, jump, …
bool ordered = filter.IsOrdered == true;                      // the menu has 'move': rule order is configuration
var pingArguments = connection.DescribeMenu("/tool").Arguments("ping");   // address, count, interface, …
string? text = route.Description("distance", "add");          // "Administrative distance of the route"
var grammar = route.ValueGrammar("distance", "add");           // "Distance ::= Num", "Num ::= 1..255    (integer number)"
```

Each menu is asked once and remembered until the connection is opened again — and on the terminal transports (Telnet,
SSH, MAC-Telnet, WinBox CLI) also on disk, for the next connection to the same RouterOS build: the grammar is kept
under `TikConnectionSetup.CatalogCachePath` (default `%TEMP%\tik4net`, beside WinBox native's `.jg` catalog), per
version and installed packages, and shared by every terminal transport and process. Beside the menus it keeps what
the connection learns about the build itself: which read forms it takes (DSV, flags in `as-value`, `proplist=`,
`/console inspect`) and, per command, the RouterOS 6 forms a read falls back to. A connection asks the build once (one
command) before its first read or menu description. A RouterOS 6 menu read by Tab costs seconds, a cached one nothing,
and a warm RouterOS 6 connection skips about half the commands of a cold one. Only what the router's own answer
settled is kept: `ValuesOf` (an interface name, a list) is always asked live, nothing learnt from a timeout or from
the rows a table happens to hold is stored, and before a field is refused on a cached list the router is asked again. `CatalogCachePath = null` keeps nothing on disk. Where the answer comes
from depends on the transport and the version (`Source`):

| Transport | RouterOS 7 | RouterOS 6 |
|---|---|---|
| API, REST | `/console/inspect` | refused — `TikNoSuchCommandException` (6.x has no `/console/inspect`) |
| Telnet, SSH, MAC-Telnet, WinBox CLI | `/console/inspect` | Tab completion |
| WinBox native | the `.jg` catalog | the `.jg` catalog |

* **The argument lists are what the router parses.** A name missing there is a name the router refuses.
  `Arguments(verb)` answers for any command the menu has (`null` for one it does not); `AddArguments` and
  `SetArguments` are its two common cases.
* **`Commands` and `Submenus`** are apart: on RouterOS 7 `/console/inspect` says which is which; on a RouterOS 6 CLI the
  colour of the Tab listing does (WinBox CLI, MAC-Telnet), and over Telnet and SSH, which have no colour, the first read
  asks one Tab per word. **`IsOrdered`** is whether the menu has `move`.
* **`UnsetFields`** is the names the router's `unset value-name=` takes — the fields that can be cleared, such as a
  firewall rule's matchers but not its `chain` or `action` — or `null` when the menu has no `unset`.
* **`ReadableFields`** is the names the router's `get value-name=` takes — the fields a filter can use — or `null` when
  the menu has no `get`. Checked against every menu the entities map on RouterOS 7.24.4 and 7.21.5: it lists every field
  the API prints, except second spellings such as `dynamic2` beside `dynamic`, which the API prints but cannot filter on.
* **`Description(word, verb)`** is the router's text for a sub-menu or command of the menu (`verb` `null`), or for
  an argument of `verb`; `null` where the router has none, which is many words. **`ValueGrammar(argument, verb)`** is the
  value's definition as the router writes it, one line each (`Distance ::= Num`, `Num ::= 1..255    (integer number)`),
  in RouterOS's own notation, not parsed; RouterOS 7 gives an enum none (its words are `ValuesOf`), RouterOS 6 writes it
  out (`Chain ::= input | forward | output`, a long one cut with `...`). Both come from `/console/inspect
  request=syntax` on RouterOS 7 and from the help key (F1) on a RouterOS 6 terminal, one round trip per menu, command
  or argument; they are remembered for the connection but not kept on disk. WinBox native has neither, and RouterOS 6
  over the API refuses `DescribeMenu` as above.
* **WinBox native** gives the API names tik4net maps its window's fields to, not the router's own words; a name
  missing there can be a gap in that mapping. It knows a window's fields, not the menu tree: `Commands` is empty, and
  `Submenus`, `IsOrdered` and `UnsetFields` are `null`. Prefer `DescribeMenu<TEntity>()` there: the entity's WinBox labels name
  the fields as the API does (`/system/identity` → `name`), where a path alone gives the window's own (`identity`).
* **`TikConnectionSetup.ValidateWrites`** checks every entity write against these lists before it is sent. A renamed
  field goes out under the name the router takes; a field it takes under no name throws `TikUnknownFieldException`
  naming each one, and nothing is sent. Clearing a field the router can set but not unset throws the same exception
  with `Use = Unset`. `SaveListDifferences` checks the whole list before its first write, so a list
  is never left half-applied by a field the router lacks. Off by default: the first write to each menu costs one extra
  request.
* A menu the router does not have throws `TikNoSuchCommandException`. A transport without the `MenuSchema`
  capability throws `TikConnectionCapabilityNotSupportedException`.

## See also

* [Entity reference](Entity-reference) — the renamed fields, per entity
* [TikField](TikField) — absent, unparsed and present values
* [Connection types and capabilities](Connection-types-and-capabilities) — what each transport can do
* [History](History) — when each of these arrived
