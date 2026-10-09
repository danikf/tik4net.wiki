# WinBox Native (M2) Connection

> ⚠️ **Experimental, for one specific reason: the translation between RouterOS API syntax and the WinBox
> M2 protocol is not a straightforward one.** M2 addresses everything by number, and the API name ↔ WinBox
> key mapping is reconstructed from the router's own `.jg` catalog rather than being a published contract —
> see [The mapping problem](#the-mapping-problem-api-names--winbox-keys) for what that involves and where it
> can still fall short. It covers common tables, but an exotic table or verb may need a
> [session mapping](#session-mappings). This is a property of the protocol, not of the release: it does not
> go away when 4.0 ships.
>
> **For production work use [WinBox CLI](WinBox-CLI-connection)** — the proven transport on the
> same encrypted WinBox channel (same port, same crypto), which drives the router's own CLI and so needs
> no name mapping at all. The two are interchangeable at the `ITikConnection` level, so moving between
> them is a one-line change; see [Native vs. WinBox CLI](#native-vs-winbox-cli--which-to-use). Bug reports
> and mapping fixes for the native transport are welcome.

WinBox **Native** (`TikConnectionType.WinboxNative`) connects over the **encrypted WinBox channel on TCP
port 8291** — the same port and crypto as the WinBox application — but instead of driving a terminal it
issues **structured M2 protocol calls** (the binary key–value messages WinBox itself uses). CRUD maps
directly to the native `getall` / `get` / `set` / `add` / `remove` / `move` handlers, so there is **no CLI
screen-scraping** involved.

Authentication is identical to [WinBox CLI](WinBox-CLI-connection): **EC-SRP5 + AES-128-CBC** (legacy MD5
fallback for RouterOS < 6.43). The difference is purely *above* the channel: native M2 vs. a `mepty`
terminal.

```cs
using System.Linq;
using tik4net;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (var conn = setup.Create(TikConnectionType.WinboxNative))
{
    var ifaces = conn.LoadAll<tik4net.Objects.Interface.Interface>().ToList();
    foreach (var i in ifaces)
        conn.CreateCommandAndParameters("/interface/set", ".id", i.Id, "comment", "managed").ExecuteNonQuery();
}
```

Via `TikConnectionSetup` — the recommended way, because its `configure` callback runs **before** the
connection opens, which is exactly where the [session mappings](#session-mappings) below must be set:

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (var conn = setup.CreateWinboxNativeConnection(c =>
{
    // WinBox menu:  PPP ▸ Secrets ▸ (window) PPP Secret     API path: /ppp/secret
    c.PathAlias("/ppp/secret", "/ppp/secrets/ppp-secret");
    c.CatalogCachePath = @"C:\ProgramData\myapp\winbox-cache";
}))
{
    // ...
}

// async
using (var conn = await setup.CreateWinboxNativeConnectionAsync())
{
    // ...
}
```

`ConnectTimeout` can also be set on the `TikConnectionSetup` instance itself, which flows into the
connection:

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "") { ConnectTimeout = TimeSpan.FromSeconds(10) };
using (var conn = setup.CreateWinboxNativeConnection())
{
    // ...
}
```

`ConnectTimeout` (default **15 s**) bounds the TCP connect handshake and the EC-SRP5 authentication that
follows it — so an unreachable or black-holed host fails within that window rather than after the OS
default (~21 s on Windows). It is separate from the per-command `ReceiveTimeout` (default 30 s), which is
what the established session uses for its reads; lowering `ConnectTimeout` therefore makes a stuck connect
fail fast without shortening normal command reads.

## The type you get: `ITikWinboxNativeConnection`

`setup.CreateWinboxNativeConnection()` returns **`ITikWinboxNativeConnection`**, one of the [typed connection interfaces](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first) —
so what this transport can do is answered by the compiler rather than by a runtime check.

```cs
using tik4net;
using tik4net.WinboxNative;

using ITikWinboxNativeConnection connection =
    new TikConnectionSetup(HOST, USER, PASS).CreateWinboxNativeConnection();
```

It is composed of `ITikConnection`, `ITikConnectionCapabilities` and `ITikSafeModeConnection`. What is
**absent** says as much: there is no `ITikRawSentenceConnection` and no `ITikCliCompletion`, because M2
addresses everything by numeric handler and field keys — a request shape, not a command language a caller
could write — so the [low level](Low-level-API) does not exist here. Use the
[ADO.NET-like](ADO.NET-like-API) or [O/R mapper](High-level-API-with-O-R-mapper) level instead.

It also declares the two members that are this transport's own and that you use **after** the connection
exists:

| Member | What it is for |
|---|---|
| `bool UseGuiNames { get; set; }` | accept WinBox GUI labels as well as API names — [details](#addressing-entirely-by-gui-labels) |
| `int CatalogHandlerCount { get; }` | how many handlers the live `.jg` catalog produced; **`0` means it did not load** — [details](#checking-the-catalog-actually-loaded) |

The rest of the native surface — `PathAlias`, `FieldOverride`, `PathOverride` — has to be in place **before**
`Open`, so it is reached through the `configure` callback of `CreateWinboxNativeConnection`, which hands you the
concrete `WinboxNativeConnection`. (`CatalogCachePath` is an option of `TikConnectionSetup` as well, shared with the
terminal transports' menu-grammar cache; the callback can still set it.) That is the whole
rule: **what you set before opening comes from the callback, what you use afterwards is on the interface.**

## Why a native mode at all?

The CLI transports (Telnet / MAC-Telnet / WinBox CLI) parse `print as-value` text. Native M2 avoids the
terminal entirely: it is faster, has no prompt/echo/paging edge cases, and is closer to how the WinBox GUI
talks to the router. The trade-off is the **mapping problem** described next.

## The mapping problem: API names ↔ WinBox keys

The MikroTik **API** addresses things by **text**: a path like `/ip/firewall/filter` and field names like
`src-address` or `connection-state`. The **WinBox M2** protocol addresses the same things by **numbers**: a
handler array like `[20,3]` and integer field *keys* like `0xFE0009`. To make the O/R mapper work unchanged,
`WinboxNativeConnection` must translate **API path → handler** and **API field name → numeric key** (and
back) — and that mapping is genuinely awkward for two reasons:

1. **The numbers are version-volatile.** Handler minors and field keys shift between RouterOS releases as
   menus and fields are added. Hard-coding them would rot.
2. **WinBox stores GUI labels, not API names.** The catalog calls a window *"DNS Static Entry"* (API
   `/ip/dns/static`), *"Firewall Rule"* (API `/ip/firewall/filter`), *"Resources"* (API
   `/system/resource`). WinBox never stores the API leaf, so the two cannot be derived from each other
   mechanically in every case.

### The three names of one thing

Every table and field in this transport has **three** identities, and it helps to keep them apart:

```mermaid
flowchart TB
    subgraph see["What a human can see"]
        gui["<b>WinBox GUI</b><br/>menu: PPP ▸ Secrets<br/>window title: PPP Secret<br/>field caption: MAC Address"]
        api["<b>RouterOS API / CLI</b><br/>path: /ppp/secret<br/>field: mac-address"]
    end
    subgraph wire["What the M2 wire needs"]
        m2["<b>WinBox M2</b><br/>handler: [20,12]<br/>field key: 0xFF0001"]
    end

    api -->|"label normalizer<br/>lower-case · spaces to '-' · drop '.'"| gui
    gui -->|"router's own .jg catalog<br/>(menu tree to handler / key)"| m2

    api -.->|"PathAlias · UseGuiNames<br/>text — survives upgrades"| gui
    api -.->|"PathOverride · FieldOverride<br/>numbers — re-verify per version"| m2
```

The GUI label is the **stable bridge**: it changes rarely, it is printed on your screen, and the router's
own `.jg` already ties it to the number. That is why every mapping tik4net ships — and every hook it offers
you — is written in labels, with the numbers looked up behind them.

A **menu-label path** is just the window's breadcrumb plus its record label, lower-cased with spaces as
dashes. This is the spelling `PathAlias` (below) expects:

| What WinBox shows | Menu-label path | API path |
|---|---|---|
| IP ▸ DNS ▸ Static → window *DNS Static Entry* | `/ip/dns/dns-static-entry` | `/ip/dns/static` |
| PPP ▸ Secrets → window *PPP Secret* | `/ppp/secrets/ppp-secret` | `/ppp/secret` |
| System ▸ Resources → window *Resources* | `/system/resources/resources` | `/system/resource` |
| IP ▸ Firewall ▸ Connections → window *Connection* | `/ip/firewall/connection` | `/ip/firewall/connection` — identical, the clean case |
| Wireless ▸ CAPsMAN → window *CAPs Channel* | `/wireless/capsman/caps-channel` | `/caps-man/channel` |
| PPP → window *L2TP Client* | `/ppp/l2tp-client` | `/interface/l2tp-client` |

The irregularity is not a pattern you can compute. The shipped map is an explicit table for exactly that
reason: a leaf-matching normalizer, tried against the real 7.23.2 catalog, confidently resolved
`/routing/rule` to the *routing filter* rule window — both windows' labels end in "rule" — which would have
answered with the wrong table instead of an error.

### How tik4net solves it

The design splits the mapping by **stability**, so the volatile half is always read live and only the stable
(text) half is shipped:

| What | Stability | Source |
|---|---|---|
| Handler number, field **key / type / read-only** | volatile (changes per version) | **read live** from the version-matched `.jg` catalog the router serves, fetched once over the same WinBox channel and cached |
| API field **name ↔ label** | stable text | a **normalizer** (lower-case, spaces→`-`) over the live labels, + a small built-in alias dictionary for irregular labels |
| API **path ↔ handler** | stable text → volatile number | the menu tree in the live `.jg` (handler is always live); a small built-in **alias** bridges irregular paths to their menu label |
| Protocol constants (`getall` cmd, `.id`, `comment`, `disabled` keys) | fixed | hard-coded |

So: **handler/field numbers are never hard-coded** — they come from the router's own `.jg` for *its* version.
Only the English text bridge is shipped (a hard-coded dictionary), and it is the thing that carries across
versions. Typed values (IP addresses, MACs, enums, interface references) are encoded/decoded from the `.jg`
field type — e.g. an IP packs to a `u32`, an interface reference resolves to/from the target object's name.

### When the mapping can't be resolved

If a field name or path can't be resolved (an unusual label, or a table the built-in dictionary doesn't
cover), the connection **throws a guiding exception** rather than guessing:

* unknown **path** → `TikPathNotMappedException` ("no M2 handler mapping for path … — add a `PathAlias` for
  the WinBox menu labels, a `PathOverride` for a raw handler, or use a WinboxCli connection"). Where WinBox
  genuinely has **no window** for a path the same exception says so instead ("… has no WinBox window … this
  is not a mapping gap"), because there is nothing an alias could be pointed at —
  `/routing/bgp/advertisements` is the one such path today. It is a
  subclass of `TikNoSuchCommandException` — so code that already handles "the router does not know this
  command" keeps working — but a **distinct type on purpose**: it means *we* could not address the path and
  the request was never sent, not that the router refused it. Anything that reports a missing path to a user
  should catch this one first and say so differently; the same path is expected to work over the API and the
  CLI transports. It carries the offending path as `ApiPath`.
* unknown **field** → `WinboxFieldResolutionException` ("cannot resolve API field … — add a `FieldOverride`
  or use a WinboxCli connection")
* a **value the router sent that cannot be decoded** as the type the catalog says the field has →
  `WinboxFieldResolutionException` naming the value and its CLR type. This covers addresses, netmasks and
  address ranges, where the only alternative would be to hand you `0.0.0.0` or prefix `/0` — both perfectly
  legal answers, and therefore indistinguishable from something the router actually said. Values of the
  *other* typed kinds (enum labels, flag sets, references, `.id`) fall back to the **raw wire text** instead,
  which is visibly not a decoded value; each such fall-back is reported on the `wbx.codec`
  [trace channel](Communication-debugging#byteframe-level-wire-tracing-tikwiretrace). Both mean the same thing: our
  version-matched `.jg` and your router disagree about the field — please report it.

You resolve these per session with the mappings below.

## Session mappings

All of these take priority over the built-in dictionary and must be set **before `Open`**. They differ in
one important way — whether you pin **text** or a **number**:

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (var conn = setup.CreateWinboxNativeConnection(c =>
{
    // 1) PREFERRED — teach it a path by the labels WinBox shows you.
    //    WinBox menu:  PPP ▸ Secrets ▸ (window) PPP Secret
    c.PathAlias("/ppp/secret", "/ppp/secrets/ppp-secret");

    // 2) Accept GUI spelling for paths and field names ("MAC Address" → mac-address,
    //    "Dst. Address" → dst-address, "/IP/Firewall/Filter"). Off by default.
    c.UseGuiNames = true;

    // 3) Escape hatch — pin a field to its numeric M2 key.
    c.FieldOverride("/ip/hotspot/user", "mac-address", 0x1);

    // 4) Escape hatch — pin a whole path to a raw handler [major, minor].
    c.PathOverride("/tool/sniffer", new[] { 27, 101 });
}))
{
    // ...
}
```

**`PathAlias` survives router upgrades; `PathOverride` / `FieldOverride` do not.** An alias pins only the
label path — the handler behind it is still read live from that router's `.jg`, so a RouterOS release that
renumbers the handler changes nothing for you. The numeric overrides pin a value that can move between
versions, so re-verify them after an upgrade. Reach for them only when the label route can't work: the
window has no entry in the menu tree, or its label is ambiguous.

Resolution order for a path, highest first:

1. `PathOverride` — taken at face value (also bypasses interface subtype filtering)
2. direct `.jg` hit — the menu label already equals the API leaf
3. `PathAlias` — your text alias, resolved against the live `.jg` map
4. the built-in shipped alias dictionary
5. `UseGuiNames` retry — the name is pushed through the label normalizer and steps 1–4 run again

Fields resolve the same way (`FieldOverride` → shipped API alias → universal keys → live `.jg` → GUI-name
retry). A name that resolves verbatim is never re-normalized, and decoded output always comes back in
canonical API names regardless of how you addressed the request.

### Addressing entirely by GUI labels

With `UseGuiNames = true` you can drive the connection **without knowing a single RouterOS API identifier** —
type the path the way the WinBox menu spells it and the field the way its caption reads:

```cs
using System;
using System.Linq;
using tik4net;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");
using var conn = setup.CreateWinboxNativeConnection(c => c.UseGuiNames = true);   // set BEFORE Open

// Path spelled as the menu tree shows it: "/IP/Firewall/Filter" → /ip/firewall/filter
var rules = conn.CreateCommand("/IP/Firewall/Filter/print").ExecuteList();

foreach (var row in rules)
    Console.WriteLine(row.GetResponseFieldOrDefault("src-address", "(any)"));   // ← canonical API names on output

// Field names spelled as the window captions read.
var id = rules.First().GetResponseField(".id");
conn.CreateCommandAndParameters("/IP/Firewall/Filter/set",
        ".id", id,
        "Src._Address", "10.0.0.0/24",      // "Src._Address", "Src. Address" and "src-address" all fold the same
        "Dst. Address", "192.168.88.0/24")
    .ExecuteNonQuery();
```

#### Turning it on and off per command

`UseGuiNames` is **not** a connect-time setting — the path and field resolvers are built per operation and
read the flag at that moment, so you can scope it to a single call and keep the rest of the session strict:

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "");
using var conn = setup.CreateWinboxNativeConnection();          // strict by default

conn.CreateCommand("/ip/firewall/filter/print").ExecuteList();   // strict API names

conn.UseGuiNames = true;                          // ← labels accepted from here on
conn.CreateCommandAndParameters("/IP/Firewall/Filter/set", ".id", id, "Src. Address", "10.0.0.0/24")
    .ExecuteNonQuery();
conn.UseGuiNames = false;                         // ← back to strict
```

What decides is the flag's value at **execute** time, not when the command object was created — so this
also works:

```cs
var cmd = conn.CreateCommand("/IP/Firewall/Filter/print");
conn.UseGuiNames = true;
var rows = cmd.ExecuteList();                     // resolved with GUI names
```

> Because this is mutable connection state, don't toggle it while the same connection is in use from
> another thread — in that case set it once before first use.

Three things to keep in mind:

* **It is input-only.** Decoded rows always come back with canonical API field names (`src-address`), never
  the GUI caption — so the O/R mapper and any existing parsing code keep working unchanged.
* **Verbatim wins.** A name that resolves as-is is never re-normalized, so turning the flag on cannot change
  the meaning of code that already used API names.
* **It is a convenience, not a second addressing scheme.** The normalizer only folds separators (space / `_`
  → `-`, abbreviation `.` dropped, case). A label that does not reduce to the API name that way — e.g.
  *"Tx"* → `tx-byte` — needs the built-in alias, a `FieldOverride`, or a `PathAlias` for a whole path.

> **Note — this is not `CreateRawCommand`.** Raw pass-through is a *CLI* feature: it hands your text to the
> router's command line, so it exists on the API and CLI transports (including
> [WinBox CLI](WinBox-CLI-connection)) and its payload is RouterOS CLI syntax, never WinBox labels.
> WinBox **Native** speaks binary M2 key–value messages, which have no textual raw form at all — it reports
> `Crud | Listen | SafeMode` and no `RawCommand`, so `CreateRawCommand` on it throws
> `TikConnectionCapabilityNotSupportedException` (fail-closed). Label addressing, as above, is the native
> equivalent: it skips the *API-name* step, not the mapping. If you need a command the native mapping doesn't
> cover at all, switch to [WinBox CLI](WinBox-CLI-connection) and send CLI text.

> **Tip — finding the numbers.** Needed only for the numeric escape hatches. The `.jg` catalogs WinBox caches under
> `%APPDATA%\MikroTik\WinBox\<version>\*.jg` (and the copy tik4net caches under `CatalogCachePath`) are plain
> JavaScript object literals: a window's `path:[a,b]` is the handler, and a field's `id:'s10006'` encodes the
> key (`0x10006`) and type (`s`=string). Match the window/field by its label to read off the numbers.

### Catalog cache location

The fetched `.jg` set is cached so it isn't downloaded on every connect:

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "")
{
    CatalogCachePath = @"C:\ProgramData\myapp\winbox-cache",  // default: %TEMP%\tik4net; null = nothing on disk
};
using var conn = setup.CreateWinboxNativeConnection();
```

**Which plugins exist is asked of the router on every connect**, not assumed — it depends on the RouterOS
version *and* on the packages installed, so two routers on the same version can serve different sets. That
question is cheap (a ~2 KB list); it is the plugin bodies, roughly 1 MB in total, that get cached.

Files land in `<CatalogCachePath>\plugins\<unique>.jg`, where `<unique>` is the version-stamped name the
router reports for that plugin (e.g. `roteros-33a7039ff432.jg`). Caching by that name means routers serving
the same file share one cached copy, and a RouterOS upgrade simply resolves new names — there is nothing to
invalidate. Deleting the directory is always safe; it will be refetched.

A cold connect costs about ten seconds and a warm one a few hundred milliseconds. Within a process,
connections to routers advertising the same plugin set also share the parsed catalog, so the parse is not
repeated either.

**Only the base `roteros.jg` is required** — it carries the core windows (interface, ip, routing, system)
and every router serves it, so it is fetched first. The feature plugins (`ppp.jg`, `hotspot.jg`, `dhcp.jg`,
…) are optional and only present for packages the router actually has — calling into a path whose plugin is
absent yields `TikNoSuchCommandException` ("no such command"), exactly like the router would answer. If a
plugin cannot be fetched, the catalog keeps what it has and retries the rest on the next connect rather than
failing the connection.

The resolved plugin set is also remembered per router, in `<CatalogCachePath>\lists\<host>.list`. Asking the
router which plugins it serves is the one step that cannot be skipped, and it occasionally fails on a busy
router; when it does, the remembered set is reused instead — the bodies are already cached, so this costs no
further traffic. A genuine RouterOS upgrade still re-resolves, because the names the router reports carry a
version stamp; only a *failed* question falls back.

### Checking the catalog actually loaded

`CatalogHandlerCount` reports how many M2 handlers the catalog supplied:

<!-- no-compile: the if body is a comment - what to do there is the paragraph below -->
```cs
using var conn = setup.CreateWinboxNativeConnection();
if (conn.CatalogHandlerCount == 0)
    // running on the built-in seed table only
```

This matters because a connection whose catalog did not load still opens and still answers most commands —
but on the seed table alone, singleton windows, live counter fields and streaming monitors are all unknown,
and the result is **wrong values rather than errors**: firewall `bytes`/`packets` read back as `0` because the
request never asked for them. A healthy RouterOS 7.23.2 reports several hundred handlers, so treat `0` — or a
count well below what an earlier connection to the same router reported — as a degraded connection worth
reopening.

## Coverage — what native maps today

The native transport resolves the common configuration surface directly from the router's live `.jg`
catalog. The list below is the **current state** of the mapping, so you know what to expect before reaching
for an override.

**Resolved out of the box**

* **Paths** across the common menus (`/interface`, `/ip`, `/ipv6`, `/routing`, `/system`, `/tool`, `/ppp`,
  bridge, CAPsMAN/WiFi, …). Handlers come live from the `.jg`; irregular GUI labels are bridged by the
  built-in alias dictionary. Coverage is checked against the binary API rather than assumed: the diagnostic
  `TransportPathMapAuditTest` reads every O/R-mapper entity path over both transports and compares row
  counts, field names **and values**, and on RouterOS 7.24 and 6.49 alike the native transport agrees with the API
  on **every path it reaches** — no mismatch, no value difference, nothing unmapped.

  Agreeing on every value is not the same as reporting every field, and the run says so separately: **20 of
  1409 API field names** on 7.24 and **23 of 1250** on 6.49 (under 2% each) still have no counterpart on native. A
  field missing there reads as absent, never as wrong. Where the two differ only in SPELLING — the API's
  `address` for the window's 'IP Address', its `loop-protect-send-interval` for the Loop Protect tab's
  'Send Interval' — the row comes back under the **API's** name, so the same code reads it on any
  transport.
  The single path it cannot reach is `/routing/bgp/advertisements`: WinBox offers only the BGP session
  window's *Dump Adv.* action, which writes a **file** rather than listing anything, so there is no window
  to read — the transport raises an error saying exactly that rather than inviting an alias. RouterOS 6 adds
  one more, `/ip/accounting/uncounted`: its IP Accounting window shows the settings and the snapshot, not the
  uncounted counters.
* **Interface subtypes** — `/interface/eoip`, `/interface/vlan`, `/interface/l2tp-client`,
  `/interface/wireless`, `/interface/wifi`, … None of these is a handler of its own: they are the generic
  interface table read with the numeric `type` filter the `.jg` declares per window, including the ones
  declared through an inherit *chain* (the PPP tunnels inherit a base that itself inherits the interface
  window). `/interface/ethernet` is filtered too, so it returns the ethernet interfaces rather than every
  interface on the router.
* **Singletons**, including **board-gated** ones — the per-board window is selected automatically, so a
  singleton like `/system/resource` or `/system/health` is read through the correct window for the device
  (on x86/CHR `/system/health` is the singleton sensor window). Singletons are **writable** too: a `Save`
  on an `IsSingleton` entity (`/system/identity`, `/ip/dns`, `/system/note`, …) goes out as the M2
  `set-singleton` command, which carries no `.id`.
* **Scalar field types** — strings, numbers, booleans (`yes`/`no`), IPv4/IPv6 addresses, MAC addresses,
  enums, and **interface references** (resolved to/from the target object's name).
* **List / number-range fields** — multi-value number ranges such as bridge-VLAN `vlan-ids` and firewall
  port/DSCP/PCP ranges (`dst-port` / `src-port` / `dscp` / `pcp`) are encoded as the M2 `u32` array WinBox
  uses (`"10,20-30"` ↔ `[10,10,20,30]`), with `!`-negation where the field allows it. A field that carries
  its own presence flag sends it too, so the router does not accept the request and ignore the list.
* **Element lists** — a list whose members are *values* rather than ranges: interface references
  (bridge-VLAN `tagged` / `untagged`), a static enum, or plain numbers. Each element is encoded by the same
  rules a single value would be, so names resolve to the referenced records:

  ```cs
  conn.Save(new BridgeVlan { Bridge = "bridge1", VlanIds = new TikValueList<TikNumberRange>(3999),
      Tagged = new TikValueList<string>("ether1", "ether2") });
  ```

  An element that names nothing real raises a `WinboxFieldValueException` — a dropped element would send a
  shorter list the router accepts without complaint, i.e. a typo that looks like success.
* **Per-member negation** — `/system/logging` `topics` accepts the API's own form, `"info,!debug"`
  (WinBox stores the plain and the negated members on two separate keys).
* **Per-entry negation** — a list whose *entries* each carry their own `!`, which is how `/tool/sniffer`
  spells its filters. A different mechanism from the one above — the flag rides inside the entry — and the
  same API text either way:

  ```cs
  conn.CreateCommandAndParameters("/tool/sniffer/set",
      "filter-ip-address", "!192.168.251.0/24,10.0.0.1/32",
      "filter-port", "80,!443").ExecuteNonQuery();
  ```
* **Lists of compound elements** — a list whose element is itself a small structure: an address, one
  dropdown, a choice of families, or several parts joined by a separator. `/queue/simple` `target` is the
  last kind of all three — an IPv4 network, an IPv6 network or an interface — so a queue can be created
  with its target over native like any other row:

  ```cs
  conn.Save(new QueueSimple { Name = "q1", Target = new TikValueList<string>("192.168.251.0/24", "lo"),
      MaxLimit = (TikRatePair)"1M/2M" });
  ```
* **Lists of address ranges and networks** — `/ip/pool` `ranges` and the multi-value network / MAC-network
  controls. A range, a single address and a prefix are all accepted, and read back the way the API spells
  them:

  ```cs
  conn.CreateCommandAndParameters("/ip/pool/add",
      "name", "pool1", "ranges", "192.168.251.10-192.168.251.20,192.168.253.0/24").ExecuteNonQuery();
  ```
* **Value lists** — a list of addresses, strings, MAC addresses or IPv6 addresses is written as the one
  array the M2 model keeps it in, with each element encoded by its own type:

  ```cs
  conn.CreateCommandAndParameters("/ip/dns/forwarders/set",
      "dns-servers", "9.9.9.9,2001:db8::1",           // a list of addresses
      "doh-servers", "https://dns.example/dns-query", // a list of strings
      TikSpecialProperties.Id, id).ExecuteNonQuery();
  ```

  Writing such a field **empty clears it**, the same as over the API. An element that cannot be converted
  raises a `WinboxFieldValueException` rather than shortening the list.
* **Bitmask fields** — a firewall rule's `src-address-type`, its `tcp-flags` (where each member may carry
  its own `!`), and the permission sets whose members are a router table (`/user/group` `policy`, a
  script's or scheduler entry's `policy`). A write settles the members it names and leaves the rest of the
  row alone, which is what the binary API does for the same command:

  ```cs
  conn.CreateCommandAndParameters("/user/group/set",
      "policy", "read,write,!ftp", TikSpecialProperties.Id, id).ExecuteNonQuery();
  ```
* **`opt` / `not`-wrapped fields** — for fields the GUI wraps in a presence/negation flag (e.g. firewall
  `protocol`), the flag is emitted alongside the value, so the router doesn't silently ignore the setting.
* **IPv6 address/prefix lists** — the IPv6 flavour of the multi-value network control, on
  `/tool/traffic-generator/packet-template`. Each entry is an address and a prefix length, and RouterOS
  spells the length out even at `/128` (WinBox's own display hides it there):

  ```cs
  conn.CreateCommandAndParameters("/tool/traffic-generator/packet-template/set",
      "ipv6-src", "2001:db8:1::/64", TikSpecialProperties.Id, id).ExecuteNonQuery();
  // a bare address means /128 going in, and reads back as "2001:db8:2::5/128"
  ```
* **Upload/download pairs** — RouterOS prints one field where the WinBox model keeps two scalars, so
  `/queue/simple` has `upload-max-limit` beside `download-max-limit` and no `max-limit` at all. Native
  joins the halves and reports the **API's** field, in both directions, so a queue reads and writes the
  same way on every transport — configuration (`max-limit`, `limit-at`, `burst-limit`,
  `burst-threshold`, `priority`, `bucket-size`) and the read-only statistics alike (`bytes`, `packets`,
  `dropped`, `rate`, `packet-rate`, `queued-bytes`, `queued-packets`):

  ```cs
  var q = connection.LoadList<QueueSimple>().Single(x => x.Name == "q1");
  var down = q.MaxLimit.Value?.Download;   // 2000000, however the transport spelled it
  var rate = q.Rate.Value;                 // 0/0 — the statistics arrive here too
  ```

  Two of the menu's pairs are deliberately left as their halves rather than joined into a
  plausible-looking wrong answer: `burst-time`, whose halves are untyped numbers where the API says
  `10s/20s`, and `queue`, whose halves are queue-type ids where the API prints the type's name. A filter
  on a paired field is refused rather than silently matching one half.
* **64-bit counter lists** — the per-queue and per-port statistics a switch chip reports
  (`multibignumber`). These read as their comma-joined values like any other list; on hardware without a
  switch chip the router simply does not send them.
* **Row-state fields** — `dynamic`, `invalid` and `default` (spelled `inactive` and `builtin` on the paths
  where RouterOS spells them that way) describe the ROW rather than its configuration, and the router sends
  them on most tables. WinBox has no window field for any of them, so the native transport reads them from
  the row's own state rather than from a mapped field — they arrive here exactly as on the API and CLI
  transports:

  ```cs
  // which ARP entries the router learned, rather than the ones you configured
  var learned = connection.LoadList<IpArp>().Where(a => a.Dynamic == true);
  ```

  They are **read-only** on every transport — the router computes them, and a write is refused rather than
  silently dropped.
* **Standalone action commands** — paths that are an *operation* rather than a table, backed by a WinBox
  "do it" window with no record list (e.g. `/tool/wol`, `/system/reboot`, `/system/shutdown`). Several
  actions can share one handler — reboot and shutdown are both on the system handler — and the path's last
  segment picks which one runs. They take their arguments as ordinary parameters and return no data:

  ```cs
  conn.ExecuteWol(new MacAddress("00:11:22:33:44:55"));          // any interface
  conn.ExecuteWol(new MacAddress("00:11:22:33:44:55"), "ether1"); // via a specific one
  ```

  A reference argument that names nothing real (a mistyped interface) raises a
  `TikCommandTrapException`, the same exception the API transport gets from the router — native resolves
  such names client-side, so it checks them rather than sending a request with the field quietly missing.

**Needs an override or another transport** (genuine current limits, not bugs)

* **Four list controls with no encoder** — a radio's read-only signal-strength and tx-power tables, and a
  wireless tx-power grid. All are on radio hardware and all are read-only in WinBox too. These are **not
  encodable** over native; the resolver **throws a guiding `WinboxFieldResolutionException`** rather than
  silently dropping the value. Set such fields over the [API](SSL-connection) / a
  [CLI transport](WinBox-CLI-connection). Every other list — addresses, strings, numbers, MAC addresses,
  ranges, networks, IPv6 networks, 64-bit counter lists, unions, tuples and negated entries — is written
  normally (above).
* **Creating sub-type interfaces** — `/interface add type=bridge|vlan|…` is rejected by the router over
  native ("unsupported device type"). Create the interface over API/CLI; native `get` / `set` / `remove` on
  the already-existing interface works normally.
* **Hardware-only / API-only fields** — read-only sensor windows are empty on virtual or sensorless
  hardware (e.g. `/system/health` on a CHR/VM has no sensors to report), and a few fields are exposed only
  by the API/CLI and never by the WinBox window (e.g. health `state` / `state-after-reboot`). Read those
  over the [API](SSL-connection).
* **Verbs the WinBox protocol has no counterpart for** — native invokes only the actions the router's own
  `.jg` catalog declares, so a command absent from every WinBox window cannot be sent at all. **Writing to
  the log** (`connection.LogError(…)` / `LogWarning` / `LogInfo` / `LogDebug`, i.e. `/log/error` and
  friends) is the worked example: no window in the catalog declares a log-writing action, because WinBox
  itself offers no way to write a log line. These throw `NotSupportedException` naming the path, the verb
  and what the handler *does* declare. Use the [API](SSL-connection), [REST](REST-connection) or any
  [CLI transport](WinBox-CLI-connection) — all of them write the line.
* **A field RouterOS has and no WinBox window does** — `/routing/ospf/instance` `use-dn` is the worked
  example. It has no M2 key to be written on, so native refuses it by name. Set it over the
  [API](SSL-connection) or a [CLI transport](WinBox-CLI-connection).
* **Three values read back in a form the API spells differently**, and on two of them the API is the side
  that knows less: `/routing/table` `fib` (a valueless presence flag over the API, which the mapper can only
  read as `false`; native reads the router's own bool), `/system/ntp/client` `system-offset` (whole
  milliseconds on the wire against the API's fractions, and it drifts), and `/interface/ethernet`
  `auto-negotiation` (the LINK's live state against the SETTING — two fields, one label). The rendering
  gaps the first audit found across 26 tables — durations as raw seconds, undelimited MACs, `0` and
  `4294967295` where the API prints a word, dates as unix stamps — are decoded now. `Docs/protocol-coverage.md`
  carries the measured set.
* **Exotic tables / verbs** the built-in text bridge doesn't cover — add a
  [session mapping](#session-mappings) (`PathAlias` first, the numeric overrides as a fallback), or fall
  back to [WinBox CLI](WinBox-CLI-connection), which accepts any command the router's CLI does.
* **Protocol-model features** — no Streaming / Tagging / RawCommand; the M2 model has no
  equivalent. The two raw paths in particular need a *command language* the caller can write, and M2 has
  none — it addresses windows and fields numerically, so there is no line to send verbatim. (A native raw
  form for M2 is conceivable but its syntax is not obvious; it is not implemented.) Use `Api` / `ApiSsl`, or
  [WinBox CLI](WinBox-CLI-connection) for a terminal on the same encrypted channel. See the
  [capability matrix](Connection-types-and-capabilities#capability-matrix).

## Error handling

Native errors are surfaced with the router's own message and translated to the **same exception types as the
API/CLI transports**, so existing error-handling code keeps working:

| Router result | tik4net exception |
|---|---|
| `already have such address` / already-exists | `TikAlreadyHaveSuchItemException` |
| object doesn't exist / unresolvable `.id` | `TikNoSuchItemException` |
| missing plugin / path the router refuses | `TikNoSuchCommandException` |
| path this transport cannot address (no handler mapping) | `TikPathNotMappedException` (a `TikNoSuchCommandException`) |
| other M2 errors | `TikCommandTrapException` (message includes the router's error string) — the same generic fallback as the API/CLI/REST transports |

One case is ours rather than the router's, and it is deliberately loud. A **duration written to a `.jg`
`interval` field** is converted to the count of `1/scale`-second units the wire carries, and all three of
RouterOS's spellings are accepted: `5m`, `1w2d3h`, `500ms`; the clock form `00:05:00` or `1d 00:05:00`
(what `/system/scheduler` prints for `interval` and `/ip/hotspot/user` for `limit-uptime`); and a bare
number, meaning seconds. Anything else raises `WinboxFieldResolutionException` naming the field and the
accepted forms. It is not passed through as text: text on a numeric key is a message the router **accepts,
answers with success, and ignores** — a write that reports it worked and changed nothing.

## Transient login refusals are retried automatically

RouterOS refuses roughly **0.5–1 % of WinBox logins that use correct credentials**, answering the
EC-SRP5 handshake with `invalid user name or password (6)`. It is the router's own doing — replaying the
identical client key immediately afterwards is accepted — so `Open()` retries 3 times, 100 ms apart. A
genuinely wrong password still fails, just ~200 ms later and with three `login failure` lines in the
router's log. Full measurement and the diagnostic trace channel:
[WinBox CLI connection](WinBox-CLI-connection#transient-login-refusals-are-retried-automatically).

## Capability

CRUD, **Listen**, **Safe Mode**, and the **Task-based command surface** with a working
mid-command cancel: native reports `Crud | Listen | SafeMode | AsyncCommands | CancelInFlight`. So the
callback-based async APIs work in addition to the synchronous CRUD ones, `SafeModeTake()` /
`SafeModeRelease()` are available via the native M2 `toggleSafeMode` commands (**no in-place
`SafeModeUnroll()`** — to roll back, drop the connection without releasing; see [Safe Mode](Safe-Mode)), and
`ExecuteListAsync`/`ExecuteNonQueryAsync`/… can be awaited:

```cs
bool hasCrud     = conn.Supports(TikConnectionCapability.Crud);           // true
bool hasListen   = conn.Supports(TikConnectionCapability.Listen);         // true
bool hasSafeMode = conn.Supports(TikConnectionCapability.SafeMode);       // true
bool hasAsync    = conn.Supports(TikConnectionCapability.AsyncCommands);  // true
bool canCancel   = conn.Supports(TikConnectionCapability.CancelInFlight); // true
```

### `Execute*Async` and cancellation

The awaited path runs over the same reader loop that dispatches M2 replies by request id, so an awaiting
command holds a registration rather than a thread. What a cancelled token buys you depends on what you
cancelled:

* **A streaming window** — `/tool/torch`, `/ping`, `/tool/traceroute`, scans, bandwidth-test — is stopped by
  sending the window's own `cancelcmd`, the very message WinBox sends when you close that window. The router
  stops. Every streaming window in the router's `.jg` catalog declares one (68 of them on RouterOS 7.23.2,
  exactly one per `startcmd`), so this is a real stop, not a hopeful abandon.
* **An ordinary round trip** (`getall`/`set`/`add`) has no cancel verb in M2. Cancelling frees you and drops
  the request's registration while the router finishes the work — the same guarantee
  [REST](REST-connection#task-based-commands-executeasync) gives. It cannot corrupt anything that follows,
  because the late reply is identified by its request id and discarded rather than handed to the next command.

Translating a referenced record between its friendly name and its numeric id — `interface=ether1` on a
write, or decoding a reference field back to a name — needs a `getall` of the referenced table. That lookup
is made **before** the encode or decode runs and is awaited like any other round trip, so it never blocks
the awaiting thread; several references to the same table cost one `getall` between them, not one each. The
result is cached per table for the connection's lifetime, and none of it happens when you address records
by `.id`.

`ExecuteWithCallback` / `LoadWithCallback` / `LoadListenWithCallback` are supported and cover three shapes:

| Call shape | Example | How native does it |
|---|---|---|
| **Streaming monitor** | `/tool/torch`, `/tool/profile`, `/ping`, `/tool/traceroute` | starts a `.jg` monitor window and reads it over the normal M2 channel (WinBox has no server push — webfig polls too); each record is pushed to your row callback as it arrives. Two shapes are handled automatically: a **stream** (`/ping`, `/tool/profile`) where the router hands back one record at a time and blocks until the next one exists, ending when it flags the operation complete; and a **snapshot** (`/tool/torch`, scans) whose read finishes at once and is repeated every `autorefresh` ms. `/tool/torch` is confirmed working here (live, `WinboxNative`/`WinboxNativeMac`) — M2 decodes typed fields (`bitrate`, `number`, `ipaddr`) directly, so no text parsing is involved at all. The CLI transports support it too, but via a different, dedicated mechanism (`freeze-frame-interval`+`proplist`, since torch's usual `as-value` snapshot prints nothing) — see [Command translation](Command-translation-on-non-API-transports#async--listen--monitor-on-cli). |
| **Async list** | `cmd.LoadWithCallback<Interface>(...)` on a `/print` | runs the read on a background thread, emits each row, then completes |
| **Change listen** | `conn.LoadListenWithCallback<Interface>(onChange, onDeleted, …)` | polls the table and diffs snapshots by `.id`; a changed row fires `onChange`, a vanished `.id` fires `onDeleted` (config fields only — runtime counters are ignored so it doesn't fire on every tick) |

Cancel a running async command with `Cancel()` / `CancelAndJoin()`, or by closing the connection (a close
mid-stream stops cleanly without surfacing an error). `TikConnectionCapability.Streaming`
(`ExecuteListWithDuration`) is **not** reported — use the API transport for that.

### Synchronous monitors

A monitor window is **not a table**: its records only exist while a monitor cycle is running, so a plain
`getall` on one returns nothing at all. A synchronous read (`ToolPing.Execute`, `ExecuteList` on a monitor
path) therefore runs one cycle on the calling thread and returns what it produced — until the router flags
the operation complete (`ping count=N`), or until the first pass ends (a continuous window, whose pass is
one snapshot). Same result as the binary API returns for the same command.

`once` is **not** sent: RouterOS needs it because a monitor on the API or a terminal otherwise runs
forever, but a WinBox window has no such input — the client decides how much to read.

A command that **ends by itself** (`/ping`, `/tool/traceroute`) is read until the router says it is
finished, not until the first batch arrives: a traceroute to an unreachable address reports one hop in
the first second and adds another every second after, so stopping at the first pass would return a
plausible-looking answer that is missing most of the route. The wait is bounded by `ReceiveTimeout`,
which is also what an unbounded `/ping` (no `count`) now hits instead of blocking forever.

`/interface/monitor-traffic` has no monitor window anywhere in the catalog — WinBox shows throughput as
live columns of the interface list — so it is served from the interface record, synchronously and
asynchronously alike, and reports the same `rx-bits-per-second` reading as the binary API at the same
moment.

### Thread safety

The native transport multiplexes the M2 channel: every request carries a request id that the router
echoes back, so a single reader dispatches each reply to the caller that is waiting for it. In practice
that means **a running monitor does not block CRUD calls on other threads** — the poll loop and your
`LoadAll`/`Save` share the connection instead of queueing behind one another.

<!-- no-compile: elided with … -->
```cs
// Monitor keeps polling in the background…
var handle = conn.CreateCommand("/tool/torch", …).ExecuteWithCallback(onRow);
// …while this runs immediately on the same connection, rather than waiting for a poll gap.
var interfaces = conn.LoadAll<Interface>();
```

What this does **not** change: a single logical operation is not made faster. Reads that need reference
resolution still issue their follow-up requests in sequence, because each one depends on the previous
reply. The gain is concurrency between independent operations, not within one.

`Open` is the one exception. Authentication, the RouterOS version probe and the `.jg` catalog load run
lockstep on the raw channel *before* the reader loop starts, so open a connection from one thread and
share it afterwards. Full contract: [Threading and concurrency](Threading-and-concurrency).

> The MAC variant ([WinBox Native MAC](WinBox-Native-MAC-connection)) multiplexes too. Its MAC layer
> interleaves ACK/keepalive traffic with reads, so it queues unacknowledged packets for retransmission
> rather than tracking a single one — a single slot is only enough while one request is in flight at a
> time.

> Note: a few monitor windows label fields differently from the API (e.g. `/ping` takes `address` where
> WinBox calls it *Ping To*). tik4net ships these aliases, but an exotic monitor may still need a
> `FieldOverride(...)`; the thrown exception names the field and key to add.

### Address fields

WinBox stores an address *range* (a start and an end address) where the API shows one text value, so the
transport has to render that pair back the way RouterOS itself does: a single host is bare
(`192.0.2.74`, never `/32`), an aligned block is CIDR (`192.0.2.0/24`), and anything else is a span
(`192.0.2.10-192.0.2.20`). All three forms are accepted on write, on optional fields included, and the
values are asserted against the binary API by the test suite. If you carry a workaround for firewall
addresses reading back with a nonsense prefix, or for a written one being dropped by the router, remove
it.

### A filtered read still reads the whole table

WinBox has no server-side query. A filtered read — `LoadList<T>(filter…)`, `LoadByName`, or a
`?name=value` parameter on `print` — fetches **every row** of the table and applies the filter on the client.
That is how WinBox and WebFig work too; the router's table read carries no filter at all. The answer is the
same as on any other transport, but its cost is the size of the table, not the size of the answer.

That matters for large tables. Finding one rule among a few thousand firewall rules, or one connection in
the connection-tracking table, transfers all of them first. If you filter a large table often, a transport
whose router filters for it — the API, REST or a CLI transport — does the same read in a fraction of the
time.

## Native vs. WinBox CLI — which to use?

Both use the same encrypted WinBox channel (TCP 8291, EC-SRP5 + AES). They differ above the channel:

| | **WinBox Native** (`WinboxNative`) | **WinBox CLI** (`WinboxCli`) |
|---|---|---|
| How CRUD works | structured M2 calls (no terminal) | drives the RouterOS CLI via the `mepty` terminal |
| Field mapping | API ↔ M2 keys via the live `.jg` + dictionary | none — uses CLI text directly |
| Coverage | broad ([what native maps today](#coverage--what-native-maps-today)); exotic tables/verbs may need an override | every command the CLI accepts |
| Speed | no prompt/echo/paging overhead | terminal round-trips |
| Filtered reads | whole table read, filtered on the client ([why](#a-filtered-read-still-reads-the-whole-table)) | filtered by the router |
| Maturity | **experimental** — the API ↔ M2 name mapping is reconstructed, not published | **stable and proven** — no name mapping to get wrong |
| Best when | you want clean structured CRUD on common tables and can verify the fields you use | production work, full CLI parity, or a command the native mapping doesn't cover |

**[WinBox CLI](WinBox-CLI-connection) is the one to use in production**, and the fallback whenever native
mapping is incomplete for your workload: it accepts any command the router's CLI does, at the cost of
text parsing. The two are interchangeable at the `ITikConnection` level, so switching is a one-line
change to the `TikConnectionType` / factory call.

## Acknowledgements

The WinBox M2 protocol mapping was reconstructed from the official **webfig** `/jsproxy` client
(`master*.js`, which speaks the same M2 protocol in JSON) and the community reverse-engineering work
referenced on [WinBox-CLI-connection](WinBox-CLI-connection).

## See also

* [WinBox-CLI-connection](WinBox-CLI-connection) — terminal-driven WinBox CRUD (the fallback)
* [WinBox-Native-MAC-connection](WinBox-Native-MAC-connection) — the same structured M2 CRUD over the MAC layer (no IP route needed)
* [WinBox-CLI-MAC-connection](WinBox-CLI-MAC-connection) — WinBox CLI over the MAC layer
* [RoMON connection](RoMON-connection) — WinBox native to a RoMON agent, and on to routers beyond it
* [SSL-connection](SSL-connection) — encrypted binary API connection
* [MCP server](MCP-server) — run M2 commands and see the raw M2 trace (`includeRawTrace`) from an MCP client
