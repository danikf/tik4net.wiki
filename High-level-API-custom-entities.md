# Custom entities

How to write your own `[TikEntity]` class: for a menu tik4net does not cover, or a smaller version of one it does.
**Check the [entity reference](Entity-reference) first** — the common menus already have an entity.

```cs
using tik4net;
using tik4net.Objects;

[TikEntity("/ip/upnp/interfaces")]
public class UpnpInterface
{
    [TikProperty(".id", IsReadOnly = true, IsMandatory = true)]
    public string? Id { get; private set; }

    [TikProperty("interface")]
    public TikField<string?> Interface { get; set; }

    [TikProperty("type")]
    public TikField<UpnpInterfaceType?> Type { get; set; }

    [TikProperty("disabled", DefaultValue = "no")]
    public TikField<bool?> Disabled { get; set; }
}

public enum UpnpInterfaceType
{
    [TikEnum("internal")] Internal,
    [TikEnum("external")] External,
}

// used like any built-in entity
// var list = connection.LoadAll<UpnpInterface>();
```

The rules every entity follows:

* **`.id`** of a list menu is a `string?`, `[TikProperty(".id", IsReadOnly = true, IsMandatory = true)]`. A singleton
  menu has no `.id`.
* **Every other property is `TikField<T?>`**, `T` in its nullable form — `TikField<bool?>`, `TikField<int?>`,
  `TikField<MyEnum?>`. It can then say "the router did not print this" — see [TikField](TikField). Anything else is
  refused when the entity is first used, with an `ArgumentException` naming the form to write.
* **Do not assign properties in a constructor**: an assigned field is sent on every add, and read for every field the
  router did not print. Put the router's default in `DefaultValue`, which only documents it.
* A setter may be private — the mapper uses reflection.

## `[TikEntity]` options

| Option | Set it when |
|---|---|
| `EntityPath` (the only constructor argument) | always — the menu in API notation, `/ip/firewall/mangle`; every other option is a named property |
| `SupportedOperations` | the menu lacks some of `add` / `set` / `remove` / `move` — `TikEntityOperations.None` for a read-only table, `Remove` for `/ppp/active`. A verb the menu lacks is refused before sending |
| `IsSingleton` | the menu holds one object (`/system/resource`): read with `LoadSingle`, saved without `.id` |
| `IsOrdered` | position matters (`move` exists) — `SaveListDifferences` then applies the list order |
| `IncludeCliStats` | counters (bytes, packets) appear only in `print stats` — the CLI transports then read them with a second query |
| `IncludeProplist` | fields should be requested explicitly with `.proplist` |
| `LoadCommand`, `LoadDefaultParameterFormat` | the menu is read with another verb than `print`, or its parameters are not filters |
| `MinRouterOs`, `MaxRouterOs` | the menu is not in every RouterOS — documentation only, see [RouterOS versions](RouterOS-versions#which-releases-have-a-menu-or-field) |

## `[TikProperty]` options

| Option | Set it when |
|---|---|
| `FieldName` (constructor) | always — the router's field name |
| `IsReadOnly` | the router does not let you set the field |
| `DefaultValue` | to document the router's default, spelled as the router spells it (`"no"`, not `"False"`) |
| `AlternateNames` | another RouterOS version names the field differently (`address` / `available-from`) |
| `IsSensitive` | the value is a secret — read with `show-sensitive` on the CLI transports, and printed as `***` by `EntityToString()` |
| `IsFreeText` | the value may contain `;`, `=` or line breaks (a script, file contents) — read through `:serialize to=json` on the CLI. Costs sub-second precision of durations, so mark only what needs it |
| `SetBehaviour` | on a list of `TikNegatableValue<T>` members, a text `set` does not leave the list exactly as sent. `TikListSetBehaviour.KeepsUnnamedHalf`: it replaces only the plain or only the negated members (`tcp-flags`) — a write that would keep a half is refused on a text transport. `TikListSetBehaviour.KeepsUnnamedMembers`: the list names every member and a `set` changes only the members it names (a user group's `policy`) — an update then sends the left-out ones denied, and needs a loaded row. The default is `Exact` |
| `RouterSortsMembers` | on a list (`TikValueList<T>`) the router keeps as a set and prints sorted, a duplicate once (the radio chain lists: `2,0,1` reads `0,1,2`) — a list merge then compares it by its members. Not needed on a list of an enum's members, which a merge already compares that way |
| `IsPresenceFlag` | a flag the API reports as a bare word (`fib=`) when set and leaves out otherwise |
| `ChangesOnItsOwn` | the router changes the value by itself (`/system/clock` `time`) — a `FullUpdate` save then sends it only when you changed it |
| `WinboxLabel` | to name the field for [WinBox native](WinBox-Native-connection) by its WinBox label (`"New Packet Mark"`) |
| `MinRouterOs`, `MaxRouterOs` | the field is not in every RouterOS — documentation only |
| `IsMandatory` | the `.id` only: a row without one fails the load. Refused on a `TikField<T>`, which reads `Absent` instead |

## How the options reach the transports

Most options mean the same on every transport. A few are facts that only some transports act on, and the mapper hands
them over beside the command, never as a word the router sees. It works them out once per entity type:

| Option | Acted on by | What it does there |
|---|---|---|
| `IncludeCliStats` | the CLI transports | a second `print stats` read, merged by `.id` |
| `IsFreeText` | the CLI transports | the read goes through `:serialize to=json`; before RouterOS 7.13 each such field is read again row by row |
| `IsSensitive` | the CLI transports | the print gets `show-sensitive` (RouterOS 7; RouterOS 6 prints secrets anyway) |
| a `bool` that is `IsReadOnly`, or `disabled` | the CLI transports | before RouterOS 7.20 the flags are asked for by name, as `print as-value` leaves them out |
| `WinboxLabel` | WinBox native | the field is resolved by its label in the router's catalog, on reads and writes |

The binary API and REST act on none of them: they get the counters, secrets and flags in their one read.

```
[TikEntity] / [TikProperty]  ──►  the entity's hints, built once
                                     ├─ a load (LoadAll, LoadList, LoadSingle, …)  →  all of them
                                     └─ an add, set, unset or listen               →  the WinBox labels only
command (its words)  +  hints  ──►  the CLI transports, WinBox native   (act on the hints)
command (its words)            ──►  the binary API, REST, your own transport
```

A listen gets the labels only, so a polled listen over the CLI does not run the stats, secrets and flags reads on
every poll. A command you build yourself and load with `command.LoadList<T>()` gets the same hints as
`connection.LoadList<T>()`.

### Which options matter where

* **Every transport:** `EntityPath`, `LoadCommand`, `LoadDefaultParameterFormat`, `SupportedOperations`, `IsOrdered`,
  `IsSingleton`, `IncludeProplist`; `FieldName`, `AlternateNames`, `IsMandatory`, `DefaultValue`
  (documentation only), `MinRouterOs` / `MaxRouterOs` (documentation only), and `IsReadOnly` for what `Save` sends.
* **The CLI transports** (Telnet, SSH, MAC-Telnet, WinBox CLI): `IncludeCliStats`; `IsFreeText` and `IsSensitive`,
  which describe the field (free text, a secret) and are acted on only there; `IsReadOnly` on a `bool`, which makes it
  a flag read by name before RouterOS 7.20.
* **WinBox native:** `WinboxLabel`.
* **The binary API and REST:** `IsPresenceFlag` — so an entity written and tried over SSH can break over the API too.
* **Writes only:** `SetBehaviour`, `ChangesOnItsOwn`, `RouterSortsMembers`.

### If you leave it out

Nothing throws: the field just reads differently on one transport. Attach [entity diagnostics](Communication-debugging#checking-what-a-load-met)
and the report shows most of these; [the check below](#checking-an-entity-on-every-transport) finds them all.

| Missing | What you see | Where | In the diagnostics report |
|---|---|---|---|
| `IncludeCliStats` | counters (`bytes`, `packets`, `rx-byte`) absent | the CLI transports | `FieldsAbsentFromEveryRow` |
| `IsSensitive` | the secret absent | the CLI transports, RouterOS 7 | `FieldsAbsentFromEveryRow` |
| `IsFreeText` | a value with `;`, quotes or a line break cut or split | the CLI transports | partly — fragments may be `UnmappedFields`, otherwise silently wrong |
| `WinboxLabel` | the field read from the wrong WinBox field, or none | WinBox native | absent yes, a wrong field no |
| `IsReadOnly` on a status flag (`running`) | the flag absent, and `Save` sends it | the CLI before RouterOS 7.20; every transport for `Save` | `FieldsAbsentFromEveryRow` |
| `IsPresenceFlag` | a set flag reads `Unparsed("")` | the binary API, REST | `UnparsedFields` |

### Checking an entity on every transport

`TikEntityTransportCheck` in the [`tik4net.testing`](Unit-testing-without-a-router) package reads an entity over
several connections, compares each with a reference, and names the option that fixes what differs. It needs live
connections — unlike the rest of the package — and only reads, so it is safe against a production router.

```cs
using tik4net.Testing;

using var api = setup.Create(TikConnectionType.Api);          // the reference
using var ssh = setup.Create(TikConnectionType.Ssh);
using var native = setup.Create(TikConnectionType.WinboxNative);

var report = TikEntityTransportCheck.Compare<QueueSimple>(api, ssh, native);
Console.WriteLine(report);
report.ThrowIfAnyFinding();   // InvalidOperationException listing the findings, under any test framework
```

```
QueueSimple /queue/simple — reference API, 12 rows
  SSH            bytes            absent from every row  -> only on the CLI transports; measured: the stats read brings it back: IncludeCliStats = true on [TikEntity] (a counter)
  WinBox native  target           absent from every row  -> only on WinBox native: WinboxLabel = "<its WinBox label>" on the property
```

* Rows are paired by `.id`; a singleton is its one row; an entity without `.id` gets the presence findings only.
* Presence is compared for every field; values only for writable fields that do not change on their own, and as typed
  values (`10s` and `00:00:10` are equal). A secret's value is printed as `***`.
* The suggestion comes from what differs and on which transport family, never from the field's name. A finding on the
  reference only — absent or unparsed there and read by another transport — points the other way: `IsPresenceFlag`
  when the binary API printed an empty word.
* A suggestion is measured where a read can settle it. A field missing only on a CLI transport is read again over
  that connection with the stats read and with `show-sensitive`, and the option whose read brings it back is named
  — at most two more reads per connection. A field missing only on WinBox native is looked for under another name:
  a field the window sends that no property maps, with the reference's value on every paired row, is named as the
  `WinboxLabel` to give.
* The reference can be any connection: a CLI-first author compares the API against SSH.
* A read that fails on one transport is a finding; the reference's own failure throws.

## Choosing a property type

| The field holds | Declare |
|---|---|
| text | `TikField<string?>` |
| a number | `TikField<int?>`, `long?`, `byte?`; `uint?` / `ulong?` for counters that overflow |
| `yes` / `no` | `TikField<bool?>` |
| a fixed set of words | `TikField<MyEnum?>`, each member with `[TikEnum("word")]` |
| a duration (`10s`, `00:00:10`, `none`) | `TikField<TikDuration?>` |
| a rate or size (`1M`, `1Gbps`, `unlimited`) | `TikField<TikDataRate?>` |
| an `upload/download` rate pair (`/queue/simple`) | `TikField<TikRatePair?>` |
| a hex number (bridge `priority`) | `TikField<TikHexNumber?>` |
| a MAC address | `TikField<string?>`, as the built-in entities do |
| a date and time | `TikField<DateTime?>` |
| several values (`dst-port=22,8291`, DNS servers, `connection-state`) | `TikField<TikValueList<T>?>` — `T` an enum, `string`, `TikPortRange` or `TikNumberRange`; never a comma-joined string or a `[Flags]` enum |
| several values, each with its own `!` (`topics=info,!debug`, `tcp-flags=syn,!ack`) | `TikField<TikValueList<TikNegatableValue<T>>?>` |
| a matcher negated as a whole (`src-address=!10.0.0.0/8`, `dst-port=!22,8291`) | `TikNegatableField<T?>`, a list one `TikNegatableField<TikValueList<T>?>` |

What each value type reads and writes, and which RouterOS spelling it hides: [Entity value types](Entity-value-types).

* **Read the field on a live router before typing it.** A name or a slash proves nothing: on one `/queue/simple` row
  `max-limit` is a rate pair, but `priority=8/8` is two integers, `queue` two type names and `burst-time` two
  durations. A field that does not fit a type stays `string`.
* Numbers are converted under the invariant culture, whatever the calling thread's culture.
* **Dates**: both RouterOS spellings are read (`2026-07-25 10:24:52`, and RouterOS 6's `jul/25/2026 10:24:52`); the
  month form is written, because every version accepts it. No time zone is assumed (`DateTimeKind.Unspecified`). A
  filter you build yourself on 7.x takes `TikDateTimeHelper.ToTikDateTime`.

### A type of your own: `ITikTypeConverter`

<!-- no-compile: the converter class and the line that registers it, shown as one listing -->
```cs
public sealed class IPAddressConverter : ITikTypeConverter
{
    public bool CanConvert(Type type) => type == typeof(IPAddress);
    public object ConvertFromString(string value, Type targetType) => IPAddress.Parse(value);
    public string ConvertToString(object value, Type sourceType) => ((IPAddress)value).ToString();
}

TikTypeConverters.Register(new IPAddressConverter());   // once, at start-up
```

* A converter sees the underlying type of a nullable property, never `null`.
* What it throws on a `TikField<T>` property makes that value `Unparsed` instead of failing the load.
* It cannot override a built-in type — built-ins are tried first.

## Conventions

* **Class names** follow the path; where the menu already repeats itself the prefix is dropped once:
  `/ip/firewall/filter` → `tik4net.Objects.Ip.Firewall.FirewallFilter`.
* A sub-namespace once a menu has more than two classes (`/ip/dns/cache` → `tik4net.Objects.Ip.Dns.DnsCache`);
  otherwise a three-part name (`/ip/hotspot/user/profile` → `HotspotUserProfile`).
* **Property names** are the field names in PascalCase (`add-mac-cookie` → `AddMacCookie`), enum members likewise
  (`accept` → `Accept`).
* Helpers for an entity go in a class named after it: `MyMenuConnectionExtensions` for `MyMenu`.

## Where to look up the fields

* MikroTik's **[CLI reference](https://manual.mikrotik.com/docs/cli-reference/)** mirrors the menu tree:
  `/tool/ip-scan` → `…/cli-reference/tool/ip-scan/`. *Arguments* are the writable properties, *Read-only Arguments*
  need `IsReadOnly`, *Flags* are read-only bools, *Package* says why a path may be missing. Defaults are on
  [help.mikrotik.com](https://help.mikrotik.com/docs/).
* **The router** says which fields exist and how their values look: read the menu with `detail` and take the union
  of field names across rows. Tab after `/some/menu set ` lists the writable ones, and
  [`DescribeMenu`](Describing-menus) answers in code.

## Scaffolding

* In the tik4net repository, the **`entity-generator` skill** for AI coding assistants (Claude Code) scaffolds the
  class, its extension methods and two integration tests from a live router, through the [MCP server](MCP-server).
* By hand, copy a neighbouring class: `Interface/InterfaceVlan.cs` (enums, read-only fields, defaults),
  `Ip/Firewall/FirewallFilter.cs` (ordered menu, large enum), `Log.cs` (read-only).
* Reflection tests in CI check the conventions, so a wrong attribute fails the build rather than the first load.

## Your entity in TikLink

*5.1, in development.* [TikLink](TikLink) reaches any entity, yours included, at the path your `[TikEntity]` names:
`OfList<T>()` for a menu of rows, `OfOrderedList<T>()` for one whose order matters (`Move`), `OfSingle<T>()` for a menu
of one row. Each refuses an entity of another shape (`IsSingleton`, `IsOrdered`) with `InvalidOperationException` when
called. The node offers every verb of its shape; a call the entity's `SupportedOperations` rules out is refused when it
runs, as by the mapper.

To give your entity a place in the tree, with the node type that fits it, declare a C# 14 extension property on the
node of its parent menu, in your own code — `MyThing` below then appears as `connection.Link.Ip.MyThing`:

```cs
using tik4net.Link;
using tik4net.Objects;

[TikEntity("/ip/my-thing")]
public class MyThing
{
    [TikProperty(".id", IsReadOnly = true, IsMandatory = true)]
    public string? Id { get; private set; }

    [TikProperty("name")]
    public TikField<string?> Name { get; set; }
}

public static class MyLinkExtensions
{
    extension(TikLinkIpMenu ip)
    {
        /// <summary>The <c>/ip/my-thing</c> menu.</summary>
        public TikLinkList<MyThing> MyThing => new(ip.InnerConnection);
    }
}

public static class MyThingSample
{
    public static void Run(ITikConnection connection)
    {
        foreach (var thing in connection.Link.OfList<MyThing>().LoadAll())   // any entity, no tree entry needed
            Console.WriteLine(thing.Name);

        foreach (var thing in connection.Link.Ip.MyThing.LoadAll())          // with the extension property above
            Console.WriteLine(thing.Name);
    }
}
```

* **The node types** follow the menu: `TikLinkReadOnlyList<T>` for rows you can only read, `TikLinkDeletableList<T>`
  (read and remove), `TikLinkSettableList<T>` (read and update, no add or remove), `TikLinkList<T>` (a configuration
  list), `TikLinkOrderedList<T>` (`Move`),
  `TikLinkReadOnlySingleton<T>` / `TikLinkSingleton<T>` for a menu of one row, `TikLinkCommand<T>` for a command.
  Every node has a public constructor taking the connection.
* **The parent node** is the menu's own type: `TikLinkIpMenu` for `/ip`, `TikLinkIpFirewallMenu` for `/ip/firewall`,
  or the closed list or singleton type for a menu with rows (`TikLinkSingleton<IpDns>` for a child of `/ip/dns`).
  [`Docs/link-tree.md`](https://github.com/danikf/tik4net/blob/master/Docs/link-tree.md) names every node's type.
* **Naming:** the path after `Link` is the router's path on the latest RouterOS 7, each part in PascalCase
  (`/ip/firewall/address-list` → `Link.Ip.Firewall.AddressList`). A name a node already has (`InnerConnection`, a
  verb such as `LoadAll`) would hide it — pick another.
* The library's own tree covers every built-in entity for RouterOS 7; an entity only RouterOS 6 has (`/ip/accounting`,
  the RouterOS 6 BGP `peer` and `network`) is reached with `OfList<T>()` or `OfSingle<T>()`.

## Compile-time check: TIK004

The mapper's generic methods accept any class with a parameterless constructor, so `connection.LoadAll<MyDto>()` on a
class without `[TikEntity]` compiles and throws `ArgumentException` ("Entity class must be decorated by
TikEntityAttribute attribute.") when it runs. The same goes for the extensions on any receiver: `"abc".EntityToString()`,
`42.EnsureStrict()`. The analyzer in the tik4net package reports such a call as warning **TIK004**:

* every public generic in `tik4net.Objects` and `tik4net.Testing` — `LoadAll`, `Save`, `CreateMerge`, `DescribeMenu`,
  `EntityToString`, `EnsureStrict`, `TikEntityMetadataCache.GetMetadata`, `TikRouterOsRange.Has`, `WithEntities`,
  `TikEntityTransportCheck.Compare`, and
  their async and command forms — whether the type is written out or inferred;
* the [TikLink](TikLink) nodes: `connection.Link.OfList<MyDto>()` (and `OfOrderedList`, `OfSingle`), and a node constructed over a type that is not an entity
  (`new TikLinkList<MyDto>(connection)`, or a target-typed `new(connection)`);
* `[TikEntity]` on a base class counts: the attribute is inherited;
* a type parameter of your own generic code (`Load<T>() => connection.LoadAll<T>()`) is not reported, since your
  constraint decides; nor are the `TikChangeTracker` verbs, which are handed the metadata.

Pass an entity class, or add `[TikEntity]` to the type. The analyzer runs only from the NuGet package; a source
`ProjectReference` to tik4net does not load it.

## See also

* [TikField](TikField) — what a property holds and what a save sends
* [Entity value types](Entity-value-types) — the typed values
* [Entity helpers](Entity-helpers#writing-your-own) — verbs that are not CRUD
