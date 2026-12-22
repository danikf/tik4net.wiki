# TikField

Every property of a built-in entity, except `.id`, is a `TikField<T>` — or, for a matcher RouterOS negates with a
`!`, a [`TikNegatableField<T>`](Value-lists-and-negated-matchers#negated-matchers): a value that also says whether the router printed the field at all. Read this page to understand what a loaded entity holds, what a save sends, and why the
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
| the value, or your own fallback | `email.Port.GetValueOrDefault(25)`: the fallback when absent, unparsed or an assigned `null`, as `Nullable<T>.GetValueOrDefault(T)`; the result is not nullable (`string s = rule.Comment.GetValueOrDefault("")`) |
| to branch on having a value | `rule.Comment.TryGetValue(out var text)` |
| to compare | `rule.Action == FirewallMangle.ActionType.Jump`: true only for a present, equal value |
| "has no value" | `rule.Comment == null`: absent, or an assigned `null`. An unparsed value is never `null` |
| two fields' values | `a.Comment.Value == b.Comment.Value`. `a.Comment == b.Comment` compares the whole field — state, value and word — so an absent field and an assigned `null` differ there, though both are `== null`: a save sends the second and not the first |
| the router's spelling | `rule.Action.ToString()`: `jump`, not `Jump`; `""` when absent |
| why there is no value | `rule.Action.State`, and `rule.Action.RawValue` for an unparsed word |

`<`, `>`, `<=`, `>=` compare like a nullable: false without a value. A sort puts absent first, then unparsed, then
present values in order.

**Flags the router prints only when set.** A flag that is off is often simply left out: a static route has no
`connect`, and a presence flag such as `/routing/table` `fib` exists only when it is on. Such a flag reads absent,
not `false`, so test it with `== true` or `GetValueOrDefault()`; `== false` never matches it.

**A set of words is a list**, not a `[Flags]` enum: `connection-state` is a `TikField<TikValueList<FirewallConnectionState>?>`
(see [Value lists](Value-lists-and-negated-matchers#value-lists-tikvaluelistt)). A word the enum has no member for is an item of its own, and a
`[Flags]` enum as a `TikField`'s value is refused when the entity is first used.

## Writing

Assignment is implicit:

```cs
var rule = connection.LoadAll<FirewallMangle>().First();
rule.Comment = "managed by my tool";
rule.Disabled = true;
rule.Comment = null;                                   // unsets the field on save
```

**What you would type in the console** goes in through `Tik.Wire`, on every property: the text is parsed for the
property it is assigned to, and a value its type cannot hold throws at the assignment.

```cs
using tik4net.Objects.Ip;
using tik4net.Objects.Queue;

var server = new IpDhcpServer { LeaseTime = Tik.Wire("1d") };        // TikField<TikDuration?>
var queue  = new QueueSimple  { MaxLimit  = Tik.Wire("1M/2M") };     // TikField<TikRatePair?>
var filter = new FirewallFilter
{
    DstPort  = Tik.Wire("!22,8291"),                                  // a negated list
    TcpFlags = Tik.Wire("syn,!ack"),                                  // negated members
    Action   = Tik.Wire("drop"),                                      // an enum, by the router's word
};
```

The type still decides what a `!` means — the whole value on a negated matcher, one member on a list like
`tcp-flags`, text on a `string?` field such as `comment`, and a `FormatException` anywhere else. A plain `string`
literal also works where the property holds a `string`; anything else needs `Tik.Wire` or its type named
(`(TikDuration)"1d"`), because C# applies one user-defined conversion per assignment, not two.
`TikField<T>.Parse(text)` / `TryParse(text, out field)` are the same parsing as a method: `Parse` throws a
`FormatException`, `TryParse` answers `false`, and either gives a `Present` field. A word the type has no member for is
[`FromWire`](#the-routers-own-word-fromwire), which sends it as written instead.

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

## Lists, negated matchers, and checking a load

* A field holding several values (`dst-port=22,8291`) is a `TikValueList<T>`, and a matcher RouterOS negates with a
  `!` (`src-address=!10.0.0.0/8`) is a `TikNegatableField<T>`: see [Value lists and negated matchers](Value-lists-and-negated-matchers).
* To make a load refuse values it could not read, or to see every read's drift, see
  [Communication debugging → Checking what a load met](Communication-debugging#checking-what-a-load-met).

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

A `TikField<T>` or `TikNegatableField<T>` serializes with System.Text.Json as its value, on every target framework: an enum as the router's word,
`TikDuration` and the other value types as the router spells them. Absent serializes as `null`, unparsed as
`{"$raw":"word"}`, a negated value as `{"$not":value}` (which a `TikField<T>` refuses), and all three read back the same way; a `null` reads back absent, so a deserialized entity never
unsets a field. Nothing has to be registered. Newtonsoft.Json is not supported: it writes the field's own properties and reads
them back as absent, so use System.Text.Json or serialize `.Value`.

## Your own entities

On a custom entity every property except `.id` is a `TikField<T?>`, as on the built-in ones, and anything else is refused
when the entity is first used. A matcher RouterOS negates with a `!` is declared `TikNegatableField<T>` instead of
`TikField<T>`. See [Custom entities](High-level-API-custom-entities).

## See also

* [Entity value types](Entity-value-types): `TikDuration`, `TikDataRate`, `TikRatePair`, the types inside the wrapper.
* [How the mapping works](High-level-API-with-O-R-mapper#what-an-entity-is) and [Change tracking](Change-tracking).
* [TikListMerge](TikListMerge).
* [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0).
