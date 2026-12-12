# Reading data with the O/R mapper

Every way the [O/R mapper](High-level-API-with-O-R-mapper) loads typed entities: all rows, a filtered list,
exactly one row, or a row by id or name. Start with `LoadAll` / `LoadList`.

```cs
using tik4net.Objects;
using tik4net.Objects.Queue;

var queues = connection.LoadAll<QueueTree>();
```

## The load methods

| Method | Returns | When nothing matches | When several match |
|---|---|---|---|
| `LoadAll<T>()` | every row | empty list | — |
| `LoadList<T>(filters…)` | the matching rows | empty list | — |
| `LoadSingle<T>(filters…)` | one row | throws | throws |
| `LoadSingleOrDefault<T>(filters…)` | one row or `null` | `null` | throws |
| `LoadById<T>(id)` | the row with that `.id` | `TikNoSuchItemException` | — |
| `LoadByName<T>(name)` | the row with that `name` | `TikNoSuchItemException` | — |

* `LoadList`, `LoadSingle` and `LoadSingleOrDefault` exist on `ITikCommand` too, for a command you built yourself.
* Each has an `…Async` form — see [Async and cancellation](Async-and-cancellation).
* A loaded entity remembers what it was loaded with, so a later `Save` sends only what you changed — see
  [Change tracking](Change-tracking).

```cs
using tik4net.Objects.TikSystem;
using tik4net.Objects.Ip.Firewall;

var resource = connection.LoadSingle<SystemResource>();            // a singleton menu: one row
var rule = connection.LoadSingleOrDefault<FirewallMangle>(
    connection.CreateParameter("comment", "MY COMMENT"));           // null when no rule has that comment
var address = connection.LoadById<FirewallAddressList>("*1A");
```

## Filters

A filter on a load is a condition on the row's properties, and **the router does the filtering** — only matching rows
come back:

```cs
var blocked = connection.LoadList<FirewallAddressList>(x => x.List == "blocked" && x.Disabled == false);
var uncommented = connection.LoadList<FirewallAddressList>(x => x.Comment == null);
var one = connection.LoadSingleOrDefault<FirewallAddressList>(x => x.Address == "10.0.0.1" || x.Address == "10.0.0.2");
```

* A property is compared with a value: `==`, `!=`, `<`, `>`, `<=`, `>=`. The value is spelled as a save writes it — an
  enum's router word, a bool's `yes`/`no`.
* `== null` asks for the rows without a value; `!= null` and `x.Comment.IsPresent` for the rows with one.
* Conditions are joined by `&&`, `||` and `!`. The router's answer is the one the same lambda gives over the loaded
  rows: `x.Comment != "a"` includes the rows without a comment, `x.Mtu <= 1500` does not.
* A part that does not read the row — a variable, `name == null` — is evaluated first:
  `x => name == null || x.Name == name` sends no filter when `name` is `null`.
* The router cannot match a prefix, suffix or pattern, compare two properties, or look inside a list. A filter that
  asks it to (`x.Name.Value.StartsWith("a")`, `.Value`, a method call) throws `ArgumentException` before anything is
  sent: load, then filter in LINQ — and mind the size of large tables.
  The analyzer **TIK005** reports such a part at compile time.
* Every load has an async twin taking the filter and a token: `LoadListAsync<T>(x => …, cancellationToken)`.

A filter can also be given as parameters, by the field's router name — the form for a condition the lambda cannot
state:

```cs
var blocked = connection.LoadList<FirewallAddressList>(
    connection.CreateParameter("list", "blocked"),
    connection.CreateParameter("disabled", "false"));          // both must match
```

* Several parameters must all match (AND). The value is compared as the router prints it; a filter on a field the menu
  does not have throws.
* A `null` value asks whether the field is set: `CreateParameter("comment", null)` is the API's `?comment`, and
  `CreateParameter("-comment", null)` asks for the rows without one. An empty string compares with the empty value.
* The API query language works as a command too, on every transport — tik4net translates it, see
  [Command translation](Command-translation-on-non-API-transports):

```cs
var cmd = connection.CreateCommandAndParameters(@"/interface/print
    ?type=ether
    ?type=wlan
    ?#|");
var ethOrWlan = cmd.LoadList<tik4net.Objects.Interface.Interface>();
```

## Running and live reads

Commands that keep producing rows — torch, `monitor-traffic`, `/listen` — are loaded with `LoadWithCallbackAsync`,
`LoadListenWithCallbackAsync` and `LoadWithDuration`. They are on [Monitors and streaming](Monitors-and-streaming).

## See also

* [Create, update, delete](High-level-API-CRUD) — writing entities back
* [Entity reference](Entity-reference) — which entity class a menu has
* [TikField](TikField) — reading a property's value
