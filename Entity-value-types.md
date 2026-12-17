# Entity value types

The typed structs entity properties use instead of `string`, and **which RouterOS spelling each one
corresponds to**. Read this before you compare, parse or round-trip a value: the reason these types
exist is that RouterOS writes the same value differently depending on which transport asked.

All of them are `readonly struct`, and all but the two range items convert implicitly to and from `string`. On an entity they sit inside a
[`TikField<T>`](TikField), in their nullable form (`TikField<TikDuration?>`), because a record carries only the
fields the router sent: `.Value` is the `TikDuration?`, and `null` when the router did not print the field.

## The conversions keep the value, not the spelling

Both directions are implicit — `string` in through `Parse`, `string` out through `ToString()`. **What
comes back is not the text you put in:**

```cs
TikDuration time = "10:00:00";     // the CLI spelling, in
TimeSpan? ts = time.Value;         // 10:00:00
string back = time;                // "10h"  ← the API spelling, out
```

That is deliberate and it is the point of the type. `10:00:00` and `10h` are the same duration written
by two transports, so they parse to one value and compare equal — and `ToString()` always writes the
compact form, which every transport accepts on write. A value read over the CLI therefore goes back to
the router in the same shape it would have had over the API.

**The consequence to know:** never compare these as strings, and do not expect a value to round-trip
character-for-character through the type. Compare `Value` (or the whole struct — `==` compares the
value, not the text). The same holds for rates: `"1M"` comes back as `"1000000"`, and `"1Gbps"` as
`"1000000000"`.

| Type | Used for | The divergence it hides |
|---|---|---|
| [`TikDuration`](#tikduration) | time spans and the words used in place of one | `5s` (API) vs `00:00:05` (CLI) |
| [`TikDataRate`](#tikdatarate) | rates and sizes in bits per second | `1000000` (API) vs `1M` (CLI), plus `1Gbps` |
| [`TikRatePair`](#tikratepair) | the `upload/download` pairs on `/queue/simple` | `1000000/2000000` vs `1M/2M` |
| [`TikHexNumber`](#tikhexnumber) | the bridge and bridge-port STP `priority` | `0x8000` (API) vs `32768` (CLI before 7.24) |
| [`TikServicePort`](#tikserviceport) | the ports of a `/tool/torch` flow | `8291 (winbox)` (API, REST, CLI) vs `8291` (WinBox native) |
| [`TikRouterAddress`](#tikrouteraddress) | where the router is: host, MAC, or both | not a transport divergence — see below |

---

## TikDuration

A length of time, **or** one of the words RouterOS uses in place of one.

| Value | API / REST / WinBox native | CLI transports |
|---|---|---|
| ten seconds | `10s` | `00:00:10` |
| five minutes | `5m` | `00:05:00` |
| one day | `1d` | `1d00:00:00` |
| 200 ms | `200ms` | `00:00:00.200` |
| a ping's 465 µs | `465us` | `00:00:00.000465` |
| 21:16:40 | `21h16m40s` | `21:16:40` |
| no timeout | `none` | `none` |

Same router, same field, same moment — the spelling depends only on who asked. A `string` property
hands that straight to you, which is why these are typed.

```cs
var server = connection.LoadAll<IpDhcpServer>().First();
TikDuration? leaseTime = server.LeaseTime.Value;    // null when the router did not print it

if (leaseTime?.Value is TimeSpan ts)                // a real duration
    Console.WriteLine(ts.TotalSeconds);
else
    Console.WriteLine(leaseTime?.Token);            // "none", "auto", "disabled", …

string forTheRouter = server.LeaseTime.ToString();  // always the compact form
```

**A word is a state, not a failure.** `lease-time=none`, `keepalive-timeout=disabled`,
`enabled=auto` — these are real router states, and a type that could not hold them would turn one state
into another rather than into an error. See [Words, and the difference from a gap](#words-and-the-difference-from-a-gap).

**`ToString()` always writes the compact form**, which every transport accepts on write. So a value read
over the CLI and written back is not silently reformatted.

## TikDataRate

A rate or size in **bits per second**, written four ways for one value.

| Spelling | Where you see it |
|---|---|
| `1000000` | the binary API, and what `ToString()` writes |
| `1M` | the CLI transports (`print as-value`) |
| `1Mbps`, `0bps`, `1Gbps` | wherever RouterOS renders a rate for display — `print stats` over the CLI, `/interface/ethernet monitor` |
| `unlimited`, `auto` | a word instead of a number |

**The suffixes are decimal, not binary**: `500k` is 500 000, not 512 000.

The `bps` unit appears even within one record: `/queue/simple print stats` over the CLI writes
`rate=0bps/0bps` and `total-rate=0`. Both read as the same `TikDataRate`.

```cs
TikDataRate? r = connection.GetEthernetMonitorSnapshot("ether1").Rate.Value;
long? bitsPerSecond = r?.Value;           // null when the router sent a word
TikDataRateSpecial? state = r?.Special;   // Unlimited / Auto / None — see below
```

> **Not every field that looks like a rate is one.** `rate-limit` on a PPP profile packs six values into
> one string and `dst-limit` on a firewall rule packs a count, a burst and a mode — those stay `string`
> on purpose.

## TikRatePair

The `upload/download` pair RouterOS uses for `/queue/simple`'s `max-limit`, `limit-at`, `burst-limit`
and `burst-threshold`.

| | API | CLI |
|---|---|---|
| `max-limit` | `1000000/2000000` | `1M/2M` |

```cs
var q = connection.LoadSingle<QueueSimple>(connection.CreateParameter("name", "customer-1"));
TikDataRate? up   = q.MaxLimit.Value?.Upload;      // each half is itself a rate,
TikDataRate? down = q.MaxLimit.Value?.Download;    // so it can hold a word too

long? bitsPerSecond = q.MaxLimit.Value?.Upload.Value;   // ... and .Value is the number
```

Two things worth knowing before you write one:

* **Writing one NUMBER means upload, with download zero.** Setting `max-limit=1M` reads back as
  `1000000/0` — it does **not** mean "the same on both sides". That assumption silently halves a
  configuration. A bare **word** is different: `unlimited` describes the whole field, so it applies to
  both halves and writes back as `unlimited/unlimited`.
* **There is no conversion to a single number.** A pair holds two, and picking one for you would be a
  guess. Read `Upload` or `Download`.

The single-valued `max-limit` on `/queue/tree` reads the same on every transport and stays a number
(`TikField<long?>`) — it is the *pairing* that changes the spelling, not the magnitude.

## TikHexNumber

A whole number RouterOS writes in base 16: the spanning-tree `priority` of `/interface/bridge` and
`/interface/bridge/port`.

| | API, REST, WinBox native | CLI before RouterOS 7.24 | CLI from 7.24 |
|---|---|---|---|
| bridge `priority` | `0x8000` | `32768` | `0x8000` |
| port `priority` | `0x80` | `128` | `0x80` |

It reads either spelling and always writes the hex one, which every RouterOS version accepts. RouterOS 7.24
refuses a decimal port priority, so a plain `int` could not be written back.

```cs
using tik4net;
using tik4net.Objects.Interface.Bridge;

var port = connection.LoadAll<BridgePort>().First();
long? priority = port.Priority.Value?.Value;      // 128, whichever transport read it

port.Priority = new TikHexNumber(0x60);           // sends priority=0x60
connection.Save(port);
```

---

## TikServicePort

A port the router reports, with the name it gives a port it knows: the `src-port` and `dst-port` of a
[torch](Monitors-and-streaming) flow (`ToolTorch.SrcPort`, `ToolTorch.DstPort`).

| | API, REST, CLI | WinBox native |
|---|---|---|
| a port the router knows | `8291 (winbox)`, `5678 (discovery)` | `8291` |
| any other port | `6667`, `50700` | `6667`, `50700` |

`Number` is the port and `Name` the router's name for it, or `null`: the router has none, or the transport does
not carry it. The names are the router's own (`3986` is `winbox-old`, `6667` has none), so a name is read, never
looked up. Two readings of one port are equal with or without the name: `==` compares `Number`.

```cs
using System;
using tik4net;
using tik4net.Objects.Tool;

foreach (var flow in connection.Torch("ether1", TimeSpan.FromSeconds(3)))
{
    TikServicePort? port = flow.DstPort.Value;           // null on a flow without ports (icmp)
    if (port?.Number == 8291)
        Console.WriteLine($"{flow.SrcAddress.Value} uses WinBox ({port?.Name ?? "no name"})");
}
```

A connection's ports (`FirewallConnection.SrcPort`, `DstPort`, `ReplySrcPort`, `ReplyDstPort`) are plain `int`s: the
router prints them as bare numbers on every transport.

---

## Words, and the difference from a gap

`TikDuration` and `TikDataRate` hold three different things, and telling them apart matters:

| `Kind` | What it means | Read it from |
|---|---|---|
| `Value` | a real duration / rate | `Value` |
| `Special` | **a word RouterOS uses instead of a value** — a real router state | `Special` |
| `Unknown` | a word only you vouch for, given to `FromToken` — a read never makes one | `Token` |

`Kind` describes the value's own content. Whether the router printed the field at all is a separate question,
answered by the property's [`TikField`](TikField) state.

```cs
var server = connection.LoadAll<IpDhcpServer>().First();
TikDuration lease = server.LeaseTime.Value ?? default;

switch (lease.Kind)
{
    case TikValueKind.Value:                       // 3d, 00:30:00, …
        Console.WriteLine(lease.Value);
        break;
    case TikValueKind.Special when lease.Special == TikDurationSpecial.None:
        Console.WriteLine("no lease time set");    // never a string comparison
        break;
}
```

Writing one is named rather than spelled, so a typo is a compile error:

```cs
var server = connection.LoadAll<IpDhcpServer>().First();
var queue = connection.LoadAll<QueueSimple>().First();
server.LeaseTime = TikDuration.FromSpecial(TikDurationSpecial.None);       // sends "none"
queue.MaxLimit  = new TikRatePair(
    TikDataRate.FromSpecial(TikDataRateSpecial.Unlimited),
    TikDataRate.FromSpecial(TikDataRateSpecial.Unlimited));                // "unlimited/unlimited"
```

The words each type knows: durations take `none`, `disabled`, `auto`, `never`, `immediately` and
`forever`; rates take `unlimited`, `auto` and `none`.

### A word tik4net does not know

`Parse` throws on it and `TryParse` returns `false`, as `int.Parse` and `int.TryParse` do on every type on this page.
On a mapped field the word then reads [`Unparsed`](TikField): the value survives verbatim in `RawValue`, writes back
unchanged, and the entity still loads, so one property degrades instead of the whole row failing. If you see one
against a real router, that is a bug report worth filing: tik4net is missing a spelling the router actually uses.

To send a word tik4net does not know, say so with `TikDuration.FromToken("word")` or `TikDataRate.FromToken("word")`.

The strict questions have their own names: `TikDataRate.TryParseNumber` answers "is it a number", refusing `unlimited`,
and `TikDuration.TryParseTimeSpan` / `ParseTimeSpan` answer "is it a length of time", refusing `none`.

### From a `TimeSpan`

`TikDuration.Parse(TimeSpan)` and `TikDuration.TryParse(TimeSpan, out TikDuration)` take a length the router can spell
exactly: it counts whole microseconds. `FromTimeSpan` and the implicit conversion drop whatever is finer.

```cs
TikDuration oneHour = TikDuration.Parse(TimeSpan.FromHours(1));   // "1h"
bool exact = TikDuration.TryParse(TimeSpan.FromTicks(1), out _);  // false
```

## TikRouterAddress

Where the router is. Unlike the three above this is not about a transport divergence — it exists
because a router is reached by IP **or** by MAC, the two are alternatives rather than a pair, and both
are strings so an overload cannot tell them apart.

<!-- no-compile: three alternative factory calls listed side by side, not statements -->
```cs
TikRouterAddress.FromHost("192.168.88.1")                             // IP transports; MAC ones discover via MNDP
TikRouterAddress.FromMac("AA:BB:CC:DD:EE:FF")                         // MAC transports — no IP anywhere
TikRouterAddress.FromHostAndMac("192.168.88.1", "AA:BB:CC:DD:EE:FF")  // MAC transports, skipping the MNDP wait
```

Both together is a legitimate third case: on a MAC transport the host names the local interface to use
and the MAC identifies the router, which saves up to 5 s of MNDP discovery per open.

`Parse` (and the implicit conversion from `string`) tells the two apart by shape — six hex pairs
separated by `:` or `-` is a MAC and cannot be a host name or an IPv6 address, which needs eight groups
or a `::`.

## TikPortRange and TikNumberRange

One item of a port list (`dst-port=22,8291,1000-2000`) and of a number list (`vlan-ids=10,20-30`, netwatch
`http-codes=200,300-399`): a single value or an inclusive range, which RouterOS spells `22` or `1000-2000` on every
transport. They are the items of a [`TikValueList<T>`](Value-lists-and-negated-matchers#value-lists-tikvaluelistt), and an `int` converts
to either, so a list reads as it is written:

```cs
var ports = new TikValueList<TikPortRange>(22, 8291, new TikPortRange(1000, 2000));
var vlans = new TikValueList<TikNumberRange>(10, new TikNumberRange(20, 30));
TikPortRange natTarget = new TikPortRange(8000, 8010);    // FirewallNat.ToPorts: one port or one range
```

Unlike the types above they do not convert from `string` — `Parse` / `TryParse` read `22` or `1000-2000`, and
`TikValueList<T>.Parse("22,8291")` reads a whole list. A port is 0–65535; a number in a number list is not
negative, and the field's own limits (a VLAN id is 1–4094) are the router's to enforce.

---

## Enums

Fields with a fixed set of RouterOS words are mapped to C# enums, each member carrying the router's
spelling:

<!-- no-compile: one enum member, to show what the attribute looks like -->
```cs
[TikEnum("in-interface")]
InInterface,
```

A value the enum does not know **degrades that one property** rather than failing the whole entity
load — RouterOS adds words between versions, and losing a row because of one unrecognised option
would be worse than losing the option.

## MacAddress

`tik4net.Objects.MacAddress` is the MAC in `00:00:00:00:00:00` form, with implicit conversions both
ways, used by helpers such as [`ExecuteWol`](Entity-helpers#tools). It is a convenience type on the
entity side, not one of the transport-divergence types above. `new MacAddress()` is the zero MAC;
`new MacAddress(text)` (and the conversion from `string`) throws `ArgumentException` for a null, empty or malformed
text, and a null `MacAddress` converts to a null `string`.

## See also

* [Entity reference](Entity-reference) — which menus are covered
* [Entity helpers](Entity-helpers) — the verbs that are not CRUD
* [Custom entities](High-level-API-custom-entities) — using these types in your own entity
* [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0) — these types replaced `string` on 28 properties
