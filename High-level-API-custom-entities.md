# Custom entities

How to write your own `[TikEntity]` class: the attributes, the property types the mapper understands, and
the conventions the built-in entities follow. Read it when the ready-made entities do not cover the menu
you need — or when they do, but you want a smaller one.

> **Check [Entity reference](Entity-reference) first** — 169 RouterOS menus already have an entity, and
> writing a second one for a menu that is covered is work nobody needs. This page is for the menus that
> are not there, and for the case where the ready-made entity is bigger than you want.

Sometimes you want to use a custom entity instead of a prepared one. The typical reasons are:
* Original entity is large - you want to use just subset of fields.
* There is not provided entity in core library (finaly you can share your entity with others :-) )

For basic ideas about entities see [what an entity is](High-level-API-with-O-R-mapper#what-an-entity-is). On this tutorial I will try to explain details about O/R mapper logic. If you want to test pure API commands to be sure about protocol, see [notice about console project](https://github.com/danikf/tik4net/wiki/Communication-debugging)

## Main logic
Mapper scans entity for its attributes and then performs operations. The only two things that are important are:
* **attributes**
* **property types**

## Attributes
### TikEntity
Attribute that is used to decorate tik entity class. Every entity class have to be decorated by this attribute to enable O/R mapper logic.
* **EntityPath**: The entity path in API notation (/ip/firewall/mangle).
* **SupportedOperations**: Which of `add` / `set` / `remove` / `move` the RouterOS menu offers. A
  `[Flags]` enum (`TikEntityOperations`), defaulting to `All` — you narrow it, you never widen it. The
  mapper checks it before it builds a command and throws naming the verb and the path, so a menu that
  does not do something says so instead of the router complaining later.
  > **Why not one "read-only" flag.** RouterOS decides this **per verb**. `/ppp/active` has `remove` and
  > no `add`/`set` — you cannot edit a live PPP session, but you can disconnect one — and
  > `/routing/ospf/neighbor` has `set` and neither of the others. A single bool made
  > `connection.Delete(pppActive)` throw for a `/remove` the router performs happily
  > ([#84](https://github.com/danikf/tik4net/issues/84)). The 3.x entity-level `IsReadOnly` is gone; the
  > compiler will tell you so and name this property. `IsReadOnly` on **`TikProperty`** is unchanged — a
  > field is writable or it is not, and that really is a bool.
  >
  > When the menu offers neither `add` nor `set`, every mapped property is read-only whatever the
  > property says: there is no command to write it with.
* **IsOrdered**: If entity list is ordered (move operation does make sense). Whether the menu *has* an
  order; whether you may change it is `TikEntityOperations.Move` above.
* **IncludeDetails**: If entity should be loaded with **=detail=** option.
* **IncludeProplist**: If entity fields should be listed explicitly via **.proplist** option.
* **IsSingleton**:  If entity exists in single instance. (for example /system/resource) Read it with
  `LoadSingle`; a `Save` sends `/path/set` **without** an `.id`, so a singleton entity needs no `Id`
  property. Set this whenever the menu holds one object — without it `Save` demands an `.id` and throws.
  A singleton menu returns **no `.id` word at all**, so if you do declare an `Id` on one, leave
  `IsMandatory` off — otherwise every load throws on the missing field.
* **MinRouterOs / MaxRouterOs**: The releases the menu is in, as measured: `"7"` for a menu RouterOS 6.49 does not
  have, `MaxRouterOs = "6"` for one RouterOS 7 removed. Documentation and test gating only — the mapper does not act
  on them. The same pair on `[TikProperty]` bounds a field; `TikRouterOsRange.Has<TEntity>(version, nameof(Property))`
  asks either. See [RouterOS versions](RouterOS-versions#which-releases-have-a-menu-or-field).

> The `.id` property of a **list** entity is always
> `[TikProperty(".id", IsReadOnly = true, IsMandatory = true)]`. Read-only because otherwise the mapper
> offers `.id` as a settable field on `/set`; mandatory because a row that arrives without one silently
> becomes an entity with an empty id, which then fails at `Save`/`Delete` far from the cause.

<!-- no-compile: the class header only - the body is the next section -->
```cs
[TikEntity("/log", SupportedOperations = TikEntityOperations.None)]
public class Log
```

### TikProperty
Attribute to mark object property as readable/writable from/to mikrotik router. Every entity property have to be decorated by this attribute to enable O/R mapper logic. 
* **FieldName**: Gets the name of the property (on mikrotik).
* **IsMandatory**: The field must be present in every loaded row; a row without it fails the load. For `.id`, and for
  plain properties only: a [`TikField<T>`](TikField) property reads a missing field as absent instead, and refuses this
  flag.
* **IsReadOnly**: If the property is R/O (should not be updated during save modified entity).
* **DefaultValue**: The router's default for the field, written **the way the router spells it** — `"no"`/`"yes"`
  for a `bool`, the `[TikEnum]` value for an enum, never a C# literal like `"False"`. On a
  [`TikField<T>`](TikField) property, the form every built-in entity uses, it is documentation only: it never fills
  a read and never decides what is sent.

  On a **plain** property it still has two jobs. A field the row does not carry reads as it (with none declared, a
  nullable property reads `null` and a non-nullable one its type's default: `0`, the enum's first member). And an
  add leaves out a value equal to it, letting the router choose; so a default that is not the router's drops a
  value you assigned. That overlap is the reason [`TikField<T>`](TikField) exists.

> **Declare every property except `.id` as `TikField<T?>`**, `T` in its nullable form: `TikField<bool?>`,
> `TikField<int?>`, `TikField<MyEnum?>`, `TikField<string?>`. A flag has three states on the router (`yes`, `no`,
> "not printed") and a number or enum field can be unset, which a plain `bool`, `int` or enum cannot express.
> Unit tests enforce this over every built-in entity.
>
> **Do not assign mapped properties in a constructor.** An assigned `TikField` is present: it is sent on every add,
> and every loaded entity, built through the same constructor, reads that value for a field the router did not
> print. Keep the router's default in `DefaultValue`.
* **AlternateNames**: Other names the router prints the same field under — for a field a RouterOS version
  renamed. `[TikProperty("address", AlternateNames = new[] { "available-from" })]` reads `/ip/service`'s access
  list on RouterOS 6 (`address`) and 7 (`available-from`). The property is read under the first name the row
  carries and saved under the name it was read under; an entity that was never read (a create, a singleton
  saved without loading) is sent under the declared name, so declare the name both versions accept where there
  is one. Map one property, not one per name: a write must use the name this router accepts, which only the name
  read can tell.
* **UnsetOnDefault**: Plain properties only (refused on a `TikField<T>` property, where assigning `null` unsets): an
  update sends `unset` when the property holds its `DefaultValue` or `null`, instead of setting the value.
* **IsPresenceFlag**: The field is a `bool` the router stores as a valueless **presence flag** — the binary API and REST report it as `fib=` (the word present, the value empty) when it is set and omit the word when it is not. Parsed as an ordinary bool that empty value is `false`, so such a field read back as `false` whatever the router said; marking the property makes an empty value mean `true`. Absence leaves the property absent — the router reported nothing, and the mapper does not invent a `false`. The CLI transports and `WinboxNative` report the same field as `true` outright, so the marker makes every transport agree rather than changing one of them; writes are unaffected (`=fib=yes` is what the router accepts). `/routing/table`'s `fib` is the field this exists for.
* **ChangesOnItsOwn**: The field is writable, but the router changes its value by itself between two reads — `/system/clock`'s `time` and `date`. A `TikSaveMode.FullUpdate` save re-reads the entity and sends whatever differs from that read; such a field always differs, so without the marker the save writes back the value it was loaded with (the clock set back by however long the entity was held). With it, the field is sent only when the caller changed it since the load, or when the entity was never loaded. `OnlyChanges` (the default) compares against the load anyway and is unaffected.
* **WinboxLabel**: The field's label in WinBox — `[TikProperty("new-packet-mark", WinboxLabel = "New Packet Mark")]`.
  The `WinboxNative` transport numbers fields rather than naming them, and matches an API name to the router's own
  `.jg` catalog by heuristic; a label names the field directly, in the catalog of the RouterOS version it is talking
  to. A label that version does not have is ignored and the heuristic decides, so a label never breaks a read on
  another version. Where a label repeats within one window (two deck panes' *Stop on Full*), qualify it with the pane
  kind or tab: `"memory: Stop on Full"`. Only transports declaring the `FieldLabels` capability receive labels; the
  library's own entities carry them where they have been generated from the catalog.
* **IsSensitive**: The field is a secret — a password, a pre-shared key, a RADIUS or IPsec secret. RouterOS 7 leaves such values out of a terminal `print` unless it is given `show-sensitive`, while the binary API and REST return them, so an entity with a sensitive property is read with `show-sensitive` on the CLI transports (`Telnet`/`Ssh`/`MacTelnet`/`WinboxCli`/`WinboxCliMac`). RouterOS 6 has no such word and prints secrets anyway; a menu that refuses it is read without it. Other transports are unaffected.
* **Negatable**: The field is a matcher RouterOS negates with a leading `!` — `src-address=!10.0.0.0/8`,
  `dst-port=!22,8291`. The `!` then reads as the value's `IsNegated` rather than as part of the value, and a negated
  `TikValue<T>` writes one. On a list it negates the whole list. Without the marker a leading `!` is text (a comment may
  start with one), and writing a negated value throws rather than drop the `!`.
* **NegatableMembers**: The field is a [`TikValueList<T>`](TikField#value-lists-tikvaluelistt) whose members RouterOS
  negates one by one — `hotspot=!from-client,http`, logging `topics=info,!debug`. Each member's `!` is that item's
  `IsNegated`. Without the marker a negated item is refused before sending: the router refuses it
  (`connection-state=established,!related`) or reads the `!` as part of a word. A field taking both kinds (`tcp-flags`)
  declares both flags; the router spells its whole-list `!` as a bare leading element, `!,syn,!ack`.
* **SetKeepsUnnamedHalf**: On a `NegatableMembers` list, RouterOS's text `set` replaces only the half it names — the
  plain members when the value names a plain one, the negated ones when it names a negated one (`tcp-flags`:
  `!,syn,!ack` + `set rst` → `rst,!ack`). An update that would leave a half behind is refused before sending, unless the
  transport declares `StructuredWrites` (WinBox native). `unset` hides such a field but keeps both halves, so the next
  one-kind `set` brings the old half back.
* **IsFreeText**: The field holds free-form text that may contain `;`, `=` or newlines — a file body, a script source. Those are exactly the separators of the CLI's unescaped `as-value` output, which cannot represent such a value at all, so marking the property makes the O/R mapper read the whole entity through `:serialize to=json` on CLI transports (`Telnet`/`Ssh`/`MacTelnet`/`WinboxCli`/`WinboxCliMac`). Other transports frame their values themselves and are unaffected. Before RouterOS 7.13 the field is read per row with `get` instead, which is exact but for CRLF reading as LF; see [Command translation on non-API transports](Command-translation-on-non-API-transports), also for why a binary file body is lossy on every transport.
> **It costs something, so mark only what needs it.** `:serialize to=json` fixes the framing but renders values differently: a duration comes back as a date counted from the Unix epoch (`ttl=1d` arrives as `1970-01-02 00:00:00`, `52w1d` as `1971-01-01 00:00:00`), and **sub-second precision is truncated** — `arp-interval=100ms` reads as `00:00:00`. The library converts the dates back for the duration fields it knows, but the lost milliseconds cannot be recovered. That is why `comment` is *not* marked automatically even though a comment containing a `;` does shred: it would put every entity on the lossy path to fix a rare case.

<!-- no-compile: the class header only - the body is the next section -->
```cs
    [TikEntity("/log", SupportedOperations = TikEntityOperations.None)]
    public class Log
    {
        [TikProperty(".id", IsReadOnly = true, IsMandatory = true)]
        public string? Id { get; private set; }

        [TikProperty("message", IsReadOnly = true)]
        public TikField<string?> Message { get; private set; }

        [TikProperty("time", IsReadOnly = true)]
        public TikField<string?> Time { get; private set; }
       
        // ...
```

## Property types
Handled properties should be of some specific supported types or enums. Property setter could be private - reflection is used to set property value.

NOTE: For details about implementation see TikEntityPropertyAccessor methods.

NOTE2: Many mikrotik fields seem to be typed (time, MAC, ...) but also accept words like **none**, and
which words differ between RouterOS versions. That is why many of these properties are untyped strings.
Durations are the exception, and are typed — see `TikDuration` below. A string would expose a difference
the caller should never see: the router writes the same duration two different ways depending on which
transport asked.

### Regular types

> The four `Tik*` value types below have their own page — **[Entity value types](Entity-value-types)** —
> with what each one is for and which RouterOS spelling it corresponds to on which transport. What
> follows is the authoring view: which type to declare for which kind of field.

* **string**
* **int**, **long**, **byte**
* **uint**, **ulong** — for counters that overflow the signed types (RouterOS byte counters do)
* **bool**: supported variants: yes/no (R/O: true/false)
* **TimeSpan** — a RouterOS duration, for a field that is always a length of time
* **TikDuration** — a RouterOS duration field, including the ones that also accept `none` / `disabled` /
  `auto`. **Prefer this for durations** — see below
* **TikDataRate** — a rate or size written plainly, with a decimal suffix (`1M` == `1000000`), with a
  `bps` unit (`1Mbps`), or as a word (`unlimited`)
* **TikRatePair** — the `upload/download` pair RouterOS uses for the `/queue/simple` rate fields
* **DateTime** — see below
* **MacAddress** — validates the `00:00:00:00:00:00` form on assignment
* **TikValueList&lt;T&gt;** — a field of several values (`dst-port=22,8291`, DNS servers, `connection-state`): declare
  `TikField<TikValueList<T>?>`, never a comma-joined `string` or a `[Flags]` enum. The item `T` is an enum,
  `string`, **TikPortRange** (ports) or **TikNumberRange** (`vlan-ids`). See
  [TikField](TikField#value-lists-tikvaluelistt) and the `Negatable` / `NegatableMembers` attributes above

Declare them inside `TikField<T>` in their **nullable** form (`TikField<int?>`, `TikField<DateTime?>`, …), as the
rules above say. A plain property may use either form.

**Numbers convert under the invariant culture, never the thread's.** RouterOS's wire form is invariant, and
the digits being identical everywhere is not enough: a few cultures (sv-SE, fi-FI) render minus as U+2212
MINUS SIGN rather than U+002D, which the router will not parse. So a negative `int`, `long` or `byte`
reaches the router the same way whatever `CultureInfo.CurrentCulture` is set to on the calling thread.

### Durations: use `TikDuration`

The router writes the same duration **two different ways depending on which transport asked**. The binary
API, REST and native WinBox use the compact form; the CLI transports (Telnet, SSH, MAC-Telnet, WinBox CLI)
read `print as-value` and get the clock form:

| Field | API / REST / WinBox-native | CLI transports |
|---|---|---|
| `channel-time` | `200ms` | `00:00:00.200` |
| `icmp-timeout` | `10s` | `00:00:10` |
| `tcp-established-timeout` | `1d` | `1d00:00:00` |
| `uptime` | `21h16m40s` | `21:16:40` |

A `string` property hands that straight to you, so the same field compares unequal to itself across
transports, and a field sitting at its default looks *changed* to `Save`. `TikDuration` reads both forms
into one value and writes the compact one, which every transport accepts:

<!-- no-compile: a property declaration shown with the lines that read and write it -->
```cs
[TikProperty("channel-time", DefaultValue = "200ms")]
public TikField<TikDuration?> ChannelTime { get; set; }

// reading — the same value on every transport
TimeSpan? t = sniffer.ChannelTime.Value?.Value;      // 200 ms

// writing — C# applies one user-defined conversion, so name the TikDuration
sniffer.ChannelTime = (TikDuration)TimeSpan.FromMilliseconds(500);
```

`TimeSpan` alone is not enough for most of these fields, because RouterOS also answers with words:
`lease-time=none`, `keepalive-timeout=disabled`, `enabled=auto`. Those are a state of the field, not a
duration of zero, and `TikDuration` keeps them:

```cs
var server = connection.LoadAll<tik4net.Objects.Ip.IpDhcpServer>().First();
var timeout = server.LeaseTime.Value;    // TikDuration?, null when absent
if (timeout?.HasValue == true)
    Console.WriteLine(timeout.Value.Value);   // a length of time
else
    Console.WriteLine(timeout?.Token);        // "none", "disabled", …
```

Not everything that looks like a duration is one: `build-time` and `last-link-up-time` are timestamps,
firewall `ttl` is a hop count, and a tunnel's `keepalive` packs an interval and a retry count into one
field. Those stay strings.

### Rates: the same problem, one notation over

`/queue/simple max-limit` reads `1000000/2000000` over the API and `1M/2M` over the CLI transports, so
the paired rate fields are typed too:

<!-- no-compile: a property declaration shown with the lines that read and write it -->
```cs
[TikProperty("max-limit")]
public TikField<TikRatePair?> MaxLimit { get; set; }

queue.MaxLimit = (TikRatePair)"1M/2M";          // C# applies one user-defined conversion, so cast to the rate
long? up = queue.MaxLimit.Value?.Upload.Value;  // 1000000, on every transport
```

The suffixes are decimal (`500k` is 500 000, not 512 000), and a value with one side only means upload
with download zero — `max-limit=1M` reads back as `1000000/0`. The single-valued form of the same field
on `/queue/tree` reads the same on both transports and stays a plain number (`TikField<long?>`).

The read-only statistics of the same menu are pairs too, and they are typed as well — but they need a
second notation on top of the suffixes. The CLI transports spell `rate` as `0bps/0bps` where the API says
`0/0`, and `/interface/ethernet monitor` says `1Gbps`, so `TikDataRate` reads the `bps` unit:

```cs
TikDataRate.Parse("0bps")  == TikDataRate.Parse("0");        // true
TikDataRate.Parse("1Gbps") == TikDataRate.Parse("1000000000");
```

**A rate field can also hold a word.** `/interface/ethernet bandwidth` defaults to `unlimited/unlimited`,
so `TikDataRate` keeps a value it cannot read as a `Token`, exactly the way `TikDuration` keeps `none`:

```cs
var eth = connection.LoadAll<tik4net.Objects.Interface.InterfaceEthernet>().First();
var bw = eth.Bandwidth.Value;               // TikRatePair?, null when absent
if (bw?.Upload.HasValue == true)
    Console.WriteLine(bw.Value.Upload.Value);   // a number of bits per second
else
    Console.WriteLine(bw?.Upload.Token);        // "unlimited"
```

That is also the safety net that makes these fields typeable at all. A spelling the type does not
recognise becomes a `Token` rather than a `FormatException` — so an unexpected form degrades the one
property instead of failing the load of the whole entity.

**Do not reach for `TikRatePair` on the strength of a name or a slash.** One `/queue/simple` row carries
eight fields written `a/b` and only some are rates: `queue` is a pair of queue-type names, `priority=8/8` a
pair of small integers, `bucket-size=0.1/0.1` a pair of decimals the type would truncate, and `burst-time`
a pair of durations. The other way round, most rate-sounding names are single values or something else
entirely — `/interface/ethernet/monitor rate` is `1Gbps`, a single link speed rather than a pair,
`icmp-rate-mask` is a bitmask, `rate-set` is an enum, and a PPP or Hotspot `rate-limit` packs up to six
pairs into one string. **Read the field on a live router, over the transports you care about, before
typing it** — the `0bps/0bps` above is exactly the kind of thing only a measurement tells you.

### The value types convert implicitly

`TikDuration`, `TikDataRate` and `TikRatePair` all convert implicitly from `string`, and `TikDataRate` from a
number. On a `TikField<T>` property that is a second user-defined conversion, which C# does not chain, so name the
type there:

```cs
TikDuration channelTime = "200ms";                      // and "00:00:00.500", and "none"
TikDataRate rate = 1000000;
var queue = new tik4net.Objects.Queue.QueueSimple();
queue.MaxLimit = (TikRatePair)"1M/2M";                  // the property is TikField<TikRatePair?>
```

They convert back to `string` as well. None of the three converts *implicitly* to a number, and
deliberately: a duration or rate field may hold a word rather than a value, and a pair holds two values —
picking one would be a guess. `TikDataRate` offers an **explicit** `long?`, which is null for a word. Read
`Value`, `Token`, `Upload` or `Download` instead.

**A plain `string` property is declared `string?`.** The library builds with nullable reference types enabled,
and a reference-typed field is genuinely optional: a partial `.proplist` load, an entity built through its
parameterless constructor, or a field the router simply didn't send all leave the property unset. On a
`TikField<T>` property the same applies to `T`: `TikField<string?>`.

### DateTime

RouterOS 7.10 and later print `yyyy-MM-dd HH:mm:ss` (a date alone as `yyyy-MM-dd`); RouterOS 6.x prints
`jul/25/2026 10:24:52`. The mapper **reads both**, and **writes the month form** (`nov/21/2026`, with ` HH:mm:ss`
when the time of day is not midnight), because that is the one spelling every version takes as a value: 6.49
refuses `2026-11-21` with `invalid date`, and 7.24 stores `nov/21/2026` as `2026-11-21`.

A query filter is different: it compares the text the router prints, so a filter you build yourself on 7.x takes
`TikDateTimeHelper.ToTikDateTime` / `ToTikDate` (a filter on `jan/01/2020` comes back with the wrong rows rather
than an error).

**The value carries no time zone, and the mapper does not invent one**: parsing yields
`DateTimeKind.Unspecified`. What the string means is per field, not per format — `/system/clock` is the
router's local time, while a certificate's `invalid-before` is UTC — so converting either one would corrupt
the other. Use `TikDateTimeHelper` directly if you need to attach a zone yourself.

### Other types — `ITikTypeConverter`

For a property type the mapper does not know, implement `ITikTypeConverter` and register it once at
start-up:

<!-- no-compile: the converter class and the line that registers it, shown as one listing -->
```cs
public sealed class IPAddressConverter : ITikTypeConverter
{
    public bool CanConvert(Type type) => type == typeof(IPAddress);
    public object ConvertFromString(string value, Type targetType) => IPAddress.Parse(value);
    public string ConvertToString(object value, Type sourceType) => ((IPAddress)value).ToString();
}

TikTypeConverters.Register(new IPAddressConverter());
```

Then `public IPAddress Endpoint { get; set; }` works on any entity like a built-in type.

A converter is asked about the **underlying** type of a nullable property and never sees `null` — the
mapper decides "the field was absent" and "the property was never assigned" before conversion. Exceptions
it throws are wrapped in a `FormatException` naming the property and field, so there is no need to name
them again. On a `TikField<T>` property that exception does not fail the load: the value reads `Unparsed`.

> **A converter cannot override a built-in type.** The built-ins listed above are tried first and a
> converter is consulted only for a type none of them claims. A converter that answered `CanConvert` for
> `string` or `bool` would otherwise silently re-route every entity in the process — including entities it
> knows nothing about — and the damage would appear as wrong data on the router rather than as an error.
> If you need different handling for a built-in type, wrap it in a type of your own.

Registering after entities have already been loaded still works (the resolution is retried on the next
conversion of a type nothing claimed), but registering at start-up is cheaper.

### Enums
Engine supports custom enum types; enum items should be decorated with the **TikEnum** attribute to allow the O/R mapper to work.
<!-- no-compile: the first two members of an enum, cut off deliberately -->
```cs
public enum ActionType
{
    [TikEnum("accept")]
    Accept,

    [TikEnum("add-dst-to-address-list")]
    AddDstToAddressList,
```

**A plain enum property needs an `Unknown` member.** RouterOS adds words to a field's vocabulary between
versions, and an older router uses words a newer one dropped. On a plain `TheEnum` / `TheEnum?` property, a word
the enum does not know fails the read of the **whole** menu — every row, every property — unless the enum has a
member marked `[TikEnumUnknown]` (and no `[TikEnum]`); the property then reads as that member and the router's
word is kept (`entity.GetUnknownWord(nameof(...))`). A `TikField<TheEnum?>` property needs no such member — see
the next section — and that is how every built-in entity maps its enums:

<!-- no-compile: continues the enum above -->
```cs
    [TikEnumUnknown] Unknown = -1,      // a high bit instead on a [Flags] enum
}
```

```cs
foreach (var rule in connection.LoadAll<FirewallFilter>())
    if (rule.Action.State == TikFieldState.Unparsed)
        Console.WriteLine($"{rule.Id}: action '{rule.Action.RawValue}' is new to this tik4net");
```

Writing stays strict either way. A save sends the field only if it changed (or on a full update, as the word the
router printed — never an invented one), and an `Unknown` member you assign yourself on a plain property, with no
word read behind it, throws a `FormatException` on save.

### `TikField<T>`: whether the router printed the field

A plain property cannot say "the router did not print this field", and cannot keep a value its type cannot hold.
A `TikField<T>` property can, which is why every built-in entity uses it. [TikField](TikField) explains the model:
the three states, reading, what a save sends, strictness and JSON. For an entity author:

```cs
[TikEntity("/ip/upnp/interfaces")]
public class UpnpInterface
{
    [TikProperty(".id", IsReadOnly = true, IsMandatory = true)]
    public string? Id { get; private set; }

    [TikProperty("interface")]
    public TikField<string?> Interface { get; set; }

    [TikProperty("type")]
    public TikField<UpnpInterfaceType?> Type { get; set; }
}
```

* `T` is the nullable form. `TikField<int>` is refused when the entity is first used.
* `.id` stays a plain `string?`, read-only and mandatory.
* `IsMandatory` and `UnsetOnDefault` are refused on a `TikField<T>` property (the metadata build throws): a row that
  lacks a field reads absent instead of failing the load, and an update unsets a field you set to `null`.
* An enum inside `TikField<T>` needs no `[TikEnumUnknown]` member: an unknown word reads `Unparsed` and is kept.
* A custom `ITikTypeConverter` that throws for a word it cannot hold makes the value `Unparsed` instead of failing
  the load.
* Plain and `TikField<T>` properties can be mixed on one entity.

## Creating a custom entity
### Conventions
* **Class names** correspond to the API path.
```
/ip/firewall/filter is tik4net.Objects.Ip.Firewall.FirewallFilter (class name is taken from last two parts of API path)
```
For nested classes both sub-namespace and three part names are allowed.

**Subnamespace** - used when there will be more than two classes in this sub-namespace:
```
ip/dns - tik4net.Objects.Ip.IpDns
ip/dns/cache - tik4net.Objects.Ip.Dns.DnsCache
```

**Three part names** - used when there will be only one class in hypothetical subnamespace:
```
ip/hotspot/user - tik4net.Objects.Ip.Hotspot.HotspotUser
ip/hotspot/user/profile - tik4net.Objects.Ip.Hotspot.HotspotUserProfile
```

* **Property names** correspond to MikroTik field names.
```
add-mac-cookie - AddMacCookie
```

* **Enum names** correspond to MikroTik value names
```
accept - Accept
```
### Where to look up the properties

MikroTik's **[CLI reference](https://manual.mikrotik.com/docs/cli-reference/)** mirrors the RouterOS menu
tree 1:1, so the URL follows straight from your `[TikEntity]` path — `/tool/ip-scan` becomes
<https://manual.mikrotik.com/docs/cli-reference/tool/ip-scan/>. It is usually the fastest source for a
new entity because it already splits the properties the way the attributes do:

* **Arguments** → writable properties, each with its type (`iface_enum`, `ipRange`, `num`, `macAddr`, …).
* **Read-only Arguments** → the ones that need `IsReadOnly = true`.
* **Flags** → single-letter status flags (`D` / *dhcp*), normally read-only bools.
* **Package:** / **Conditions:** in the header — a missing package (e.g. `advanced-tools`) is the usual
  reason a path is absent on a live router.

It does **not** list default values; for those use the per-feature pages on
[help.mikrotik.com](https://help.mikrotik.com/docs/) or read them off the router.

### Scaffolding

Writing forty properties by hand is optional. Whatever drafts the class, two sources are needed:

* **The router** says which fields exist and what their values look like. Read the menu with `=detail=` and take
  the union of field names across all rows — rows differ in which optional fields they print.
* **The documentation** says types, defaults and which fields are read-only — a `print` cannot. The
  [CLI reference](https://manual.mikrotik.com/docs/cli-reference/) splits *Arguments* from *Read-only Arguments*;
  on a live router, Tab after `/some/menu set ` lists exactly the writable fields.

In the tik4net repository, the **`entity-generator` skill** for AI coding assistants (Claude Code) does the whole
workflow against a live router through the [MCP server](MCP-server) — over any transport, so it also picks up the
WinBox labels — and scaffolds the class, its extension methods and two integration tests.

By hand, copy a neighbouring class as a template — `Interface/InterfaceVlan.cs` (enums, read-only fields,
defaults), `Ip/Firewall/FirewallFilter.cs` (ordered menu, large enum), `Log.cs` (read-only). Reflection tests in
CI check the conventions, so a wrong attribute fails the build rather than the first load.
