# TikField

Every property of a built-in entity, except `.id`, is a `TikField<T>` — or, for a matcher RouterOS negates with a
`!`, a [`TikNegatableField<T>`](#negated-matchers): a value that also says whether the router printed the field at all. Read this page to understand what a loaded entity holds, what a save sends, and why the
property types look the way they do.

> 🆕 **New in 5.0.** In 4.x entity properties were plain `string?`, `bool?`, `long` and enums. Moving code over is
> covered in [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0).

```cs
using System;
using System.Linq;
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Ip.Firewall;

using ITikConnection connection = new TikConnectionSetup("192.168.88.1", "admin", "").Create(TikConnectionType.Api);

foreach (var rule in connection.LoadAll<FirewallMangle>())
{
    string? comment = rule.Comment.Value;                  // null when the router printed no comment
    bool disabled = rule.Disabled.GetValueOrDefault();     // false when absent, as on Nullable<T>
    if (rule.Action == FirewallMangle.ActionType.Jump)     // compares a value the router printed
        Console.WriteLine($"{rule.Chain} -> {rule.JumpTarget} ({comment ?? "no comment"}, disabled: {disabled})");
    if (rule.Action.State == TikFieldState.Unparsed)       // a word this tik4net version does not know
        Console.WriteLine($"unknown action '{rule.Action.RawValue}'");
}
```

## Why a wrapper

A RouterOS row carries only the fields the router chose to print — that differs by RouterOS version, by the row
itself (a mangle `jump` rule has no `passthrough`) and by transport. A plain `bool`, number or `string` cannot say
"not printed", so it would read `false`, `0` or `null` — values that look real. With `TikField<T>`:

* **a read never invents a value** — a field the row lacks is `Absent`, and you choose the fallback where you use it;
* **a read never fails** on a word from another RouterOS version — it is kept as `Unparsed`, and saved back unchanged;
* **a save sends what you assigned or changed**, and nothing else.

## The three states

| `State` | Meaning | `.Value` |
|---|---|---|
| `Absent` | the row did not carry the field, or the entity was never loaded (the default of the struct) | `null` |
| `Present` | printed and read, or assigned by you | the value (may be `null` if you assigned `null`) |
| `Unparsed` | printed, but `T` cannot hold the word: an enum member this version does not know, a number in another format | throws `TikUnparsedValueException`; `RawValue` holds the router's word |

`T` is always the nullable form: `TikField<string?>`, `TikField<bool?>`, `TikField<long?>`,
`TikField<FirewallMangle.ActionType?>`, `TikField<TikDuration?>`. That is what lets `= null` compile on every
property.

## Reading

| You want | Write |
|---|---|
| the value, `null` when absent | `rule.Comment.Value` (throws on an unparsed value rather than invent one) |
| the value, or the type's default | `rule.Disabled.GetValueOrDefault()`: `false` / `0` for a value type, `null` for a reference type, as on `Nullable<T>`. Never throws |
| the value, or your own fallback | `email.Port.Value ?? 25`, or `ValueOrDefault(25)` |
| to branch on having a value | `rule.Comment.TryGetValue(out var text)` |
| to compare | `rule.Action == FirewallMangle.ActionType.Jump`: true only for a present, equal value |
| "has no value" | `rule.Comment == null`: absent, or an assigned `null`. An unparsed value is never `null` |
| the router's spelling | `rule.Action.ToString()`: `jump`, not `Jump`; `""` when absent |
| why there is no value | `rule.Action.State`, and `rule.Action.RawValue` for an unparsed word |

`<`, `>`, `<=`, `>=` compare like a nullable: false without a value. A sort puts absent first, then unparsed, then
present values in order.

**Flags the router prints only when set.** A flag that is off is often simply left out: a static route has no
`connect`, and a presence flag such as `/routing/table` `fib` exists only when it is on. Such a flag reads absent,
not `false`, so test it with `== true` or `GetValueOrDefault()`; `== false` never matches it.

**A set of words is a list**, not a `[Flags]` enum: `connection-state` is a `TikField<TikValueList<FirewallConnectionState>?>`
(see [Value lists](#value-lists-tikvaluelistt)). A word the enum has no member for is an item of its own, and a
`[Flags]` enum as a `TikField`'s value is refused when the entity is first used.

## Writing

Assignment is implicit:

```cs
var rule = connection.LoadAll<FirewallMangle>().First();
rule.Comment = "managed by my tool";
rule.Disabled = true;
rule.Comment = null;                                   // unsets the field on save
```

A literal for a duration or rate property needs its type named, because C# applies one user-defined conversion,
not two: `dhcpServer.LeaseTime = (TikDuration)"1d"`, `queue.MaxLimit = (TikRatePair)"1M/2M"`.

What a save sends:

* **An add** sends every property you assigned, including a value equal to the router's default. Nothing else is
  sent: not a "mandatory" field, not a type default. A field the router needs on add is one you assign.
* **An update** of a loaded entity sends what changed since the load, as the router spells it. A loaded value you
  set to `null` is unset. An `Unparsed` value you did not touch is left as it is, so a word the library cannot read
  survives a save.
* **An absent field is never sent**, whatever the router holds. Setting a loaded value back to absent
  (`= default`, `= TikField<T>.Absent`) leaves the router's value as it is; to remove it, assign `null`.
* **An assigned `null` is an unset**: on a loaded entity, on one this connection never loaded (an `.id` you set, a
  deserialized or cloned entity), and on a field a partial `.proplist` load did not read. Only a field the load read
  as not printed is left alone, since the router holds nothing to remove. A `comment` is cleared with `comment=""`.
* **After a partial `.proplist` load**, a field outside the list that you assign is sent like any other change.
* **A singleton saved without loading it first** sends only what you assigned.

`DefaultValue` on an entity property documents the router's default. It is never read into a property and never
decides what is sent.

## The router's own word: `FromWire`

A word the property's type cannot hold — an action a newer RouterOS added — is written with `FromWire`. It is sent
as written and reads back as `Unparsed`, the way a load of the same word does:

```cs
var rule = new FirewallMangle { Action = TikField<FirewallMangle.ActionType?>.FromWire("some-new-action") };
Console.WriteLine(rule.Action.State);                                // Unparsed; .Value would throw
Console.WriteLine(rule.Action.RawValue);                             // some-new-action
```

## One list item: `TikValue<T>`

Each item of a [value list](#value-lists-tikvaluelistt) is a `TikValue<T>`: the value, or the router's word when `T`
cannot hold it. A word keeps what the router printed, a `!` included, and is written back as it came.

| Member | Meaning |
|---|---|
| `Value` | the value; throws `TikUnparsedValueException` when this is the router's word |
| `IsWord`, `RawValue` | the router's word that `T` cannot hold, and the word itself |
| `FromWire(word)` | the router's own word, sent as written |

A `TikValue<T>` takes no `!`. On a field whose **members** the router negates one by one — `tcp-flags=syn,!ack`,
`hotspot`, logging `topics` — the item type is `TikNegatableValue<T>`: a member and its own `IsNegated`, written
`TikNegatableValue<T>.Not(member)`. A plain member converts to it implicitly, and a `string` member takes the router's
spelling (`"!debug"` is `Not("debug")`). Reading one goes through the item: `flag.Value.IsNegated`, `flag.Value.Value`.

## Value lists: `TikValueList<T>`

A field that holds several values — ports, connection states, address types, DNS servers — is a
`TikField<TikValueList<T>?>`. The list is immutable: `With` and `Without` return a new one, so assign the result
back. Each item is a `TikValue<T>`, so an item can be a word `T` lacks without the rest of the list losing its type. A port
list holds `TikPortRange` items and a number list (`vlan-ids`, netwatch `http-codes`) `TikNumberRange` items, each a
single value (`22`, an `int` converts) or a range (`new TikPortRange(1000, 2000)`, read and written `1000-2000`).

```cs
TikField<TikValueList<TikPortRange>?> dstPort = new TikValueList<TikPortRange>(22, 8291, new TikPortRange(1000, 2000));
dstPort = dstPort.Value!.With(443);                          // assign the new list back
Console.WriteLine(dstPort);                                  // 22,8291,1000-2000,443

TikNegatableField<TikValueList<TikPortRange>?> notThese = TikValueList<TikPortRange>.Not(22, 8291);
Console.WriteLine(notThese);                                 // !22,8291 — the whole list negated

var topics = new TikValueList<TikNegatableValue<string>>("info", "!debug");
Console.WriteLine(topics);                                   // info,!debug — one member negated

var flags = TikValueList<TikNegatableValue<FirewallTcpFlag>>.Parse("syn,!ack");  // the router's spelling
Console.WriteLine(flags.Contains(TikNegatableValue<FirewallTcpFlag>.Not(FirewallTcpFlag.Ack)));   // True
```

`Parse` reads a list the way the router writes it — items separated by `,`; a `!` in front of an item negates it on a
list of `TikNegatableValue<T>` and is part of the item on any other — and refuses an item that is not a `T`; a word
from another RouterOS version goes in as `TikValue<T>.FromWire`.
A string does not convert to a list implicitly: C# applies one user-defined conversion per assignment, and the
property's is the one from the list. A `!` on the whole list is not part of the list, so `Parse` refuses `!,syn`;
write it as `TikValueList<T>.Not(list)`, or parse the whole field with `TikNegatableField<TikValueList<T>?>.Parse("!,syn")`.

The constructor takes **items**, never text: an item containing `,` — `new TikValueList<string>("a,b")` — is refused
with an `ArgumentException`, by the constructors and by `With` alike, because the router would read it as two items.
Text that may hold several values goes through `Parse`; the compiler warns about a constant item containing `,` as
**TIK003**, with a fix that passes one argument per item.

* **Two lists are equal when they hold the same items the same number of times, in any order.** The router prints
  some lists in an order of its own (`ack,!syn,fin` reads back `fin,ack,!syn`), and that must not look like a change.
  A save sends the items in the list's order, and a port list keeps it on the router.
* **Which `!` a field takes is the property's type:** a `TikNegatableField<TikValueList<T>?>` for the whole list,
  `TikNegatableValue<T>` items for each member. A negated member on any other list does not compile; a negated empty
  list is refused before anything is sent. The type also decides the whole-list spelling: `!22,8291` on a plain list,
  `!,syn,!ack` on a list of negatable members, where `!syn` would be one negated member.
* **`tcp-flags` over the API, REST and the CLI:** a text `set` replaces only the half it names, plain or negated
  members. An update whose new value lacks a half the row holds is refused before sending, with the reason; name at
  least one member of each kind, or write over WinBox native (`StructuredWrites`), which writes both halves exactly.

## Negated matchers

A firewall-style matcher can be negated: `src-address=!10.0.0.0/8` matches every address outside that network, and
`connection-state=!established,related` every state but those two. Such a property is a `TikNegatableField<T>`. The
`!` is not part of the value: it reads as `IsNegated`, the value itself parses as usual, and
`TikNegatableField<T>.Not(value)` writes one. A `string?` matcher also takes the router's own spelling — RouterOS has
no literal leading `!` on these fields, so a string that starts with one is the negation:

```cs
var rule = connection.LoadAll<FirewallFilter>().First(r => r.SrcAddress.IsNegated);
Console.WriteLine(rule.SrcAddress.Value);                     // 10.0.0.0/8
Console.WriteLine(rule.SrcAddress);                           // !10.0.0.0/8

rule.SrcAddress = "!192.168.0.0/16";                          // the same as Not("192.168.0.0/16")
Console.WriteLine(rule.SrcAddress.IsNegated);                 // True — saved as src-address=!192.168.0.0/16
Console.WriteLine(rule.SrcAddress == TikNegatableField<string?>.Not("192.168.0.0/16"));   // True

rule.DstPort = TikValueList<TikPortRange>.Not(22, 8291);
rule.DstPort = rule.DstPort.WithoutNegation();                // the matcher without its '!'
rule.Comment = "!important";                                  // a TikField<string?>: the '!' is text
```

* **A negated value is never equal to the plain one.** `rule.SrcAddress == "10.0.0.0/8"` is false for
  `!10.0.0.0/8`, and `<`, `>` are false for a negated number. Compare with `"!10.0.0.0/8"` or
  `TikNegatableField<string?>.Not("10.0.0.0/8")`, or test `IsNegated` and `.Value`.
* **A number, an enum or a list has no `"!"` spelling.** Write `TikNegatableField<int?>.Not(22)` or
  `TikValueList<TikPortRange>.Not(22, 8291)`, or parse the router's text: `TikNegatableField<int?>.Parse("!22")`.
* **The `!` negates the whole value**, a list included: `dst-port=!22,8291` is "neither 22 nor 8291". A field whose
  members are negated one by one, such as `tcp-flags=syn,!ack`, holds [`TikNegatableValue<T>`](#one-list-item-tikvaluet)
  items, each with its own `!`.
* **Only the matchers RouterOS negates are `TikNegatableField<T>`**: in the shipped entities the firewall filter, NAT,
  mangle and raw rules, bridge filter and NAT rules, hotspot walled-garden entries and web-proxy access rules.
  Everywhere else a property is a `TikField<T>`, a leading `!` is text (a comment may start with one), and a negation
  assigned to it does not compile.

## Checking what a load met

A load does not fail on a value it could not read. Where your code must not act on such a value, a firewall action
or a queue kind, say so after loading:

```cs
var rules = connection.LoadAll<FirewallMangle>().EnsureAllStrict();      // throws, naming every Unparsed field
var identity = connection.LoadSingle<tik4net.Objects.System.SystemIdentity>().EnsureStrict();
foreach (var item in identity.GetValueReport())                            // every field: state and raw word
    Console.WriteLine(item);
```

`TikStrictness.Absent` also refuses a field the row did not carry, except the ones you name as allowed to be
missing; `TikStrictness.UnknownListItems` refuses a list holding an item its type cannot hold.

### Every read, without asking

To see drift wherever it happens, not only where you check, attach a sink to the connection. It gets a
`TikEntityReadReport` for every entity read that found something, and nothing for a clean one:

```cs
connection.SetEntityDiagnostics(report => Console.WriteLine(report));
// IpRoute (/ip/route/print, 12 rows): absent from every row: routing-table; unmapped: routing-vrf
```

* `UnparsedFields`: values the property's type could not hold, with the router's word and how many rows had one.
* `FieldsAbsentFromEveryRow`: mapped fields no row carried. A field this version does not have, or has renamed, or
  prints only for some rows and none of these. Fields your own `.proplist` did not ask for are left out.
* `UnmappedFields`: fields the router sent that no property maps. A renamed field appears here under its new name,
  next to the old one in `FieldsAbsentFromEveryRow`. Empty on WinBox native, whose windows carry fields the API never
  prints.

A row delivered by a callback or a listen is reported on its own (`IsComplete` is `false`), so it has no
"absent from every row". The sink runs on the loading thread before the load returns; an exception it throws is
ignored. One sink per connection; `ClearEntityDiagnostics()` removes it.

## Merging and comparing lists

[TikListMerge](TikListMerge) compares `TikField<T>` fields by the form the router would be sent. "No value",
absent or an assigned `null`, is one state there, as it is for `== null`.

Two field rules cover the cases where absence means something:

* `.Field(x => x.F, (expected, current) => expected.IfAbsent(current))` keeps the router's value where your expected
  row lacks the field, instead of unsetting it.
* `.Field(x => x.F, (expected, current) => expected.IfPrintedIn(current))` leaves a row alone where the router does
  not print the field for that kind of row: `passthrough` on a mangle `jump`, for example. Without it, an expected
  value the router never prints makes the rows differ on every run.

## Pitfalls

* **No implicit conversion back to `T`.** `Foo(rule.Comment)` where `Foo` takes a `string` does not compile; write
  `rule.Comment.Value`.
* **Comparisons through `object` never match.** `object.Equals(rule.Action, FirewallMangle.ActionType.Jump)`,
  `CollectionAssert.AreEqual`, or a plain value in a `HashSet<object>` compare a wrapper (a `TikField` or a `TikValue`) with a value. Compare
  `.Value`. MSTest's generic `Assert.AreEqual(FirewallMangle.ActionType.Jump, rule.Action)` is fine, since `T` is
  inferred as the `TikField`. The compiler warns about the direct forms — `object.Equals`, `Assert.AreEqual(object,
  object)`, a plain value's `Equals(object)` — as **TIK001**, an analyzer in the tik4net package, with a fix to
  `.Value`. A collection or a FluentAssertions chain it cannot see.
* **`Assert.IsNull(entity.Prop)` checks nothing.** It takes `object`, the struct is boxed and never null: `IsNull`
  always fails and `IsNotNull` always passes. Write `Assert.IsNull(entity.Prop.Value)` or
  `Assert.IsTrue(entity.Prop == null)`. The compiler warns about `IsNull`, `IsNotNull` and xUnit's `Null`/`NotNull` as
  **TIK002**, with a fix to `.Value`; NUnit's `Assert.That(x, Is.Null)` it cannot see.
* **A list item never contains `,`.** `new TikValueList<string>("1.1.1.1,8.8.8.8")` throws `ArgumentException`: pass
  one argument per item, or `TikValueList<string>.Parse(text)`. The compiler warns about a constant such item as
  **TIK003**, with a fix to one argument per item that keeps each part's `!` — on a list of
  `TikNegatableValue<string>` it is still the member's negation (`"info,!debug"` becomes `"info", "!debug"`). A string
  known only at run time is the constructor's to refuse.
* **`Value` throws on an unparsed value, `GetValueOrDefault()` does not.** Pick the one that fits: the throwing form
  for a value you act on, the tolerant one for display.
* **A mapper call with a class that is not an entity.** `connection.LoadAll<MyDto>()` or `"abc".EntityToString()` on a
  type without `[TikEntity]` compiles and throws `ArgumentException`. The compiler warns about it as **TIK004** — see
  [Custom entities](High-level-API-custom-entities#compile-time-check-tik004).

## JSON

On .NET 8 and later a `TikField<T>` or `TikNegatableField<T>` serializes with System.Text.Json as its value: an enum as the router's word,
`TikDuration` and the other value types as the router spells them. Absent serializes as `null`, unparsed as
`{"$raw":"word"}`, a negated value as `{"$not":value}` (which a `TikField<T>` refuses), and all three read back the same way; a `null` reads back absent, so a deserialized entity never
unsets a field. Newtonsoft.Json and the netstandard2.0 build have no converter: serialize `.Value`.

## Your own entities

On a custom entity every property except `.id` is a `TikField<T?>`, as on the built-in ones, and anything else is refused
when the entity is first used. A matcher RouterOS negates with a `!` is declared `TikNegatableField<T>` instead of
`TikField<T>`. See [Custom entities](High-level-API-custom-entities).

## See also

* [Entity value types](Entity-value-types): `TikDuration`, `TikDataRate`, `TikRatePair`, the types inside the wrapper.
* [How the mapping works](High-level-API-with-O-R-mapper#what-an-entity-is) and [Change tracking](Change-tracking).
* [TikListMerge](TikListMerge).
* [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0).
