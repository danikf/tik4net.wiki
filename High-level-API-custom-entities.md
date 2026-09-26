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

For basic ideas about entities see [this wiki page](High-level-API-entities). On this tutorial I will try to explain details about O/R mapper logic. If you want to test pure API commands to be sure about protocol, see [notice about console project](https://github.com/danikf/tik4net/wiki/Communication-debugging)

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
* **IsMandatory**: Gets a value indicating whether this property is mandatory - should be always present in loaded resultset.
* **IsReadOnly**: If the property is R/O (should not be updated during save modified entity).
* **DefaultValue**: The property's default, written **the way the router spells it** — `"no"`/`"yes"` for a
  `bool`, the `[TikEnum]` value for an enum, never a C# literal like `"False"`. The mapper compares the
  serialized property against it to decide whether the field is worth sending on `/add`: equal means "leave
  it out and let the router choose", so a value the serializer can never produce means the field is sent on
  every create and every set. On a **nullable** property this is the *router's* default — an unassigned
  property is `null` and is never sent, so the default only decides whether an explicitly assigned value is
  worth repeating.

  **It is also what a field the row does not carry reads as.** A router prints no word for a field its version
  does not have, and the CLI leaves some fields out of a print. Such a field reads as the declared
  `DefaultValue`; with none declared, a nullable property (`string?`, `int?`, `MyEnum?`) reads `null`, and a
  non-nullable one its type's default (`0`, the enum's first member). So a property that must be able to say
  "the router did not print this" is nullable **and** declares no default. (A `string?` has read `null` for an
  absent field since 5.0 — before, it read `""`. An entity compiled without nullable annotations still reads
  `""`.)

> **Declare a writable flag as `bool?`, a read-only one as `bool`.** A flag has three states on the router
> (`yes`, `no`, "you did not say") and only `bool?` can hold all three; a plain `bool` makes an unassigned
> property indistinguishable from an explicit `false`, and there is no `DefaultValue` that repairs it.
> A unit test enforces this over every entity.
>
> **The same goes for a number or an enum that carries the router's default.** An unassigned `int` is `0`
> and an unassigned enum is its *zero member*, neither of which is "you did not say" — so the field is sent
> on every create, with `0` (which the router usually rejects: `value out of range`) or with whatever the
> enum happens to list first. Make the property `int?` / `MyEnum?` and leave the router's default declared.
> Do **not** instead set `DefaultValue` to the CLR default: that silently drops an explicitly assigned value,
> and `0` is meaningful on plenty of fields (`max-sessions=0` is *unlimited*). A property whose constructor
> already assigns the router's default is fine as it is. Unit tests enforce both rules.
* **AlternateNames**: Other names the router prints the same field under — for a field a RouterOS version
  renamed. `[TikProperty("address", AlternateNames = new[] { "available-from" })]` reads `/ip/service`'s access
  list on RouterOS 6 (`address`) and 7 (`available-from`). The property is read under the first name the row
  carries and saved under the name it was read under; an entity that was never read (a create, a singleton
  saved without loading) is sent under the declared name, so declare the name both versions accept where there
  is one. Map one property, not one per name: a property with a declared default reads that default for a
  name the router does not print, so a second property cannot tell you which one is real — and a write must
  use the name this router accepts, which only the name read can tell.
* **UnsetOnDefault**: If unset command should be called when saving modified object and marked property contains DefaultValue or null (set to default value will be used when false).
* **IsPresenceFlag**: The field is a `bool` the router stores as a valueless **presence flag** — the binary API and REST report it as `fib=` (the word present, the value empty) when it is set and omit the word when it is not. Parsed as an ordinary bool that empty value is `false`, so such a field read back as `false` whatever the router said; marking the property makes an empty value mean `true`. Absence still leaves a `bool?` as `null` — the router reported nothing, and the mapper does not invent a `false`. The CLI transports and `WinboxNative` report the same field as `true` outright, so the marker makes every transport agree rather than changing one of them; writes are unaffected (`=fib=yes` is what the router accepts). `/routing/table`'s `fib` is the field this exists for.
* **ChangesOnItsOwn**: The field is writable, but the router changes its value by itself between two reads — `/system/clock`'s `time` and `date`. A `TikSaveMode.FullUpdate` save re-reads the entity and sends whatever differs from that read; such a field always differs, so without the marker the save writes back the value it was loaded with (the clock set back by however long the entity was held). With it, the field is sent only when the caller changed it since the load, or when the entity was never loaded. `OnlyChanges` (the default) compares against the load anyway and is unaffected.
* **WinboxLabel**: The field's label in WinBox — `[TikProperty("new-packet-mark", WinboxLabel = "New Packet Mark")]`.
  The `WinboxNative` transport numbers fields rather than naming them, and matches an API name to the router's own
  `.jg` catalog by heuristic; a label names the field directly, in the catalog of the RouterOS version it is talking
  to. A label that version does not have is ignored and the heuristic decides, so a label never breaks a read on
  another version. Where a label repeats within one window (two deck panes' *Stop on Full*), qualify it with the pane
  kind or tab: `"memory: Stop on Full"`. Only transports declaring the `FieldLabels` capability receive labels; the
  library's own entities carry them where they have been generated from the catalog.
* **IsSensitive**: The field is a secret — a password, a pre-shared key, a RADIUS or IPsec secret. RouterOS 7 leaves such values out of a terminal `print` unless it is given `show-sensitive`, while the binary API and REST return them, so an entity with a sensitive property is read with `show-sensitive` on the CLI transports (`Telnet`/`Ssh`/`MacTelnet`/`WinboxCli`/`WinboxCliMac`). RouterOS 6 has no such word and prints secrets anyway; a menu that refuses it is read without it. Other transports are unaffected.
* **IsFreeText**: The field holds free-form text that may contain `;`, `=` or newlines — a file body, a script source. Those are exactly the separators of the CLI's unescaped `as-value` output, which cannot represent such a value at all, so marking the property makes the O/R mapper read the whole entity through `:serialize to=json` on CLI transports (`Telnet`/`Ssh`/`MacTelnet`/`WinboxCli`/`WinboxCliMac`). Other transports frame their values themselves and are unaffected. Needs RouterOS 7.13+; see [Command translation on non-API transports](Command-translation-on-non-API-transports) for the fallback and for why a binary file body is lossy on every transport.
> **It costs something, so mark only what needs it.** `:serialize to=json` fixes the framing but renders values differently: a duration comes back as a date counted from the Unix epoch (`ttl=1d` arrives as `1970-01-02 00:00:00`, `52w1d` as `1971-01-01 00:00:00`), and **sub-second precision is truncated** — `arp-interval=100ms` reads as `00:00:00`. The library converts the dates back for the duration fields it knows, but the lost milliseconds cannot be recovered. That is why `comment` is *not* marked automatically even though a comment containing a `;` does shred: it would put every entity on the lossy path to fix a rare case.

<!-- no-compile: the class header only - the body is the next section -->
```cs
    [TikEntity("/log", SupportedOperations = TikEntityOperations.None)]
    public class Log
    {
        [TikProperty(".id", IsReadOnly = true, IsMandatory = true)]
        public string? Id { get; private set; }

        [TikProperty("message", IsReadOnly = true, IsMandatory = true)]
        public string? Message { get; private set; }

        [TikProperty("time", IsReadOnly = true, IsMandatory = true)]
        public string? Time { get; private set; }
       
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

Every one of these can also be used as its **nullable** form (`int?`, `DateTime?`, …), which is what you
want for any writable property that carries a router default — see the rules above.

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
public TikValue<TikDuration?> ChannelTime { get; set; }

// reading — the same value on every transport
TimeSpan? t = sniffer.ChannelTime.Value?.Value;      // 200 ms

// writing — C# applies one user-defined conversion, so name the TikDuration
sniffer.ChannelTime = (TikDuration)TimeSpan.FromMilliseconds(500);
```

`TimeSpan` alone is not enough for most of these fields, because RouterOS also answers with words:
`lease-time=none`, `keepalive-timeout=disabled`, `enabled=auto`. Those are a state of the field, not a
duration of zero, and `TikDuration` keeps them:

```cs
var timeout = entry.Timeout;             // TikDuration?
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
public TikValue<TikRatePair?> MaxLimit { get; set; }

queue.MaxLimit = (TikRatePair)"1M/2M";          // C# applies one user-defined conversion, so cast to the rate
long? up = queue.MaxLimit.Value?.Upload.Value;  // 1000000, on every transport
```

The suffixes are decimal (`500k` is 500 000, not 512 000), and a value with one side only means upload
with download zero — `max-limit=1M` reads back as `1000000/0`. The single-valued form of the same field
on `/queue/tree` reads the same on both transports and stays a plain number (`TikValue<long?>`).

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
var bw = eth.Bandwidth;                     // TikRatePair?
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

`TikDuration`, `TikDataRate` and `TikRatePair` all convert implicitly from `string`, so code written
against the older string-typed properties keeps compiling:

```cs
sniffer.ChannelTime = "200ms";      // and "00:00:00.500", and "none"
queue.MaxLimit      = "1M/2M";
rate                = 1000000;      // TikDataRate also converts from a number
```

They convert back to `string` as well. None of the three converts *implicitly* to a number, and
deliberately: a duration or rate field may hold a word rather than a value, and a pair holds two values —
picking one would be a guess. `TikDataRate` offers an **explicit** `long?`, which is null for a word. Read
`Value`, `Token`, `Upload` or `Download` instead.

**`string` properties are declared `string?`.** The library builds with nullable reference types enabled,
and a reference-typed field is genuinely optional: a partial `.proplist` load, an entity built through
its parameterless constructor, or a field the router simply didn't send all leave the property unset.
Value-typed properties (`bool?`, `int`, enums) already say this through their own type and need no `?`
beyond what the rules above call for.

### DateTime

RouterOS 7.10 and later print and accept `yyyy-MM-dd HH:mm:ss` (a date alone as `yyyy-MM-dd`); older
versions printed `jul/25/2026 10:24:52`. The mapper **reads both** and **writes only the modern one**,
because a current router does not accept the legacy shape and does not say so — a query filtered on a
legacy-formatted date comes back with the wrong rows rather than an error.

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
them again.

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
word is kept (`entity.GetUnknownWord(nameof(...))`). A `TikValue<TheEnum?>` property needs no such member — see
the next section — and that is how every built-in entity maps its enums:

<!-- no-compile: continues the enum above -->
```cs
    [TikEnumUnknown] Unknown = -1,      // a high bit instead on a [Flags] enum
}
```

```cs
foreach (var rule in connection.LoadAll<FirewallFilter>())
    if (rule.Action.State == TikValueState.Unparsed)
        Console.WriteLine($"{rule.Id}: action '{rule.Action.RawValue}' is new to this tik4net");
```

Writing stays strict either way. A save sends the field only if it changed (or on a full update, as the word the
router printed — never an invented one), and an `Unknown` member you assign yourself on a plain property, with no
word read behind it, throws a `FormatException` on save.

### `TikValue<T>`: whether the router printed the field

A plain property cannot say "the router did not print this field", and cannot keep a value its type cannot hold.
Declare the property as `TikValue<T>` — with `T` in its nullable form — and it can:

```cs
[TikEntity("/ip/upnp/interfaces")]
public class UpnpInterface
{
    [TikProperty(".id", IsReadOnly = true, IsMandatory = true)]
    public string? Id { get; private set; }

    [TikProperty("interface")]
    public TikValue<string?> Interface { get; set; }

    [TikProperty("type")]
    public TikValue<UpnpInterfaceType?> Type { get; set; }
}
```

| `State` | Means |
|---|---|
| `Absent` | the row did not carry the field (another RouterOS version, another row type), or the entity was never loaded |
| `Present` | printed and read, or assigned by you; `Value` holds it and may be `null` |
| `Unparsed` | printed, but `T` cannot hold it — a word the enum does not know, a number in another format; `RawValue` keeps the router's word |

Assign directly — `row.Type = UpnpInterfaceType.External`, `row.Interface = null` (an update then unsets it). Reading:

- `row.Type == UpnpInterfaceType.External` compares a present value; `row.Comment == null` means **has no value**
  (absent, or present with `null`) — an unparsed value is never `null`.
- `.Value` is the value, `null` when absent, and **throws `TikUnparsedValueException`** when unparsed rather than
  invent one. The tolerant forms never throw: `.TryGetValue(out v)`, `.ValueOrDefault(fallback)`, and
  `.GetValueOrDefault()`, which reads like `Nullable<T>` — `false`/`0` for a value type, `null` for a reference type.
  `.RawValue` is the unparsed word (`null` otherwise).
- `<`, `>` compare like a nullable (false without a value); a list sorts absent, then unparsed, then present.
- `ToString()` prints the router's spelling (`auto`, `true`), so it is safe for display and logs.
- A presence flag (`IsPresenceFlag`, e.g. `/routing/table` `fib`) is `true` when the router prints it and **absent**
  when it does not — the router omits a flag that is off. Test it with `== true`; `== false` never matches.
- `TikValue<T>.FromWire("ec2n155")` writes a word the enum has no member for — a word of another RouterOS version.
- A `[Flags]` enum keeps the words it has no member for **outside** `.Value`: `rule.ConnectionState == Established`
  compares the known flags, `.UnknownFlagWords` holds the rest, and a save writes them back. Change the set with
  `.With(flags)` / `.Without(flags)`, which keep them; assigning a new value means exactly that set.

**Finding out what a load met.** A load never fails on a value from another RouterOS version, so check the values you
act on:

```cs
var cloud = connection.LoadSingle<IpCloud>().EnsureStrict();          // throws, naming every Unparsed field
var rows = connection.LoadAll<IpUpnpInterface>().EnsureAllStrict(TikStrictness.Unparsed | TikStrictness.Absent, "forced-ip");
foreach (var item in cloud.GetValueReport())                          // every TikValue<T> field: state, raw word
    Console.WriteLine(item);
```

`TikStrictness.Absent` refuses a field the row did not carry (name the ones that may be missing);
`TikStrictness.UnknownFlagWords` a `[Flags]` value with words its enum does not know.

**JSON** (System.Text.Json, .NET 8 build): a `TikValue<T>` serializes as its value (an enum as the router's word,
`TikDuration` and friends as the router spells them), absent as `null`, unparsed as `{"$raw":"word"}`, and reads
back the same. `null` reads back absent — a deserialized entity never unsets a field.

There is no implicit conversion back to `T`. A test or any `object`-typed comparison must compare `.Value`:
`Assert.AreEqual(UpnpInterfaceType.External, row.Type)` compiles and is never equal.

What a save sends: an add sends what you assigned (an explicit value equal to the router's default too); an update
sends what changed since the load, unsets a loaded value you set to `null`, and leaves an `Unparsed` value you did
not touch as it is. `DefaultValue` on a `TikValue<T>` property documents the router's default; it is never read into
the property. The mapper takes plain and `TikValue<T>` properties side by side.

`IsMandatory` and `UnsetOnDefault` are refused on a `TikValue<T>` property (the metadata build throws): a row that
lacks a field reads `Absent` instead of failing the load, and an unset is an assigned `null` — an `Absent` value is
never unset.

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

### Tools
You can create the entity class manually; for help getting a first draft out of a live router, see [scaffolding a custom entity](High-level-API-tools).
