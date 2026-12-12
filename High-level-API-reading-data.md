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

A parameter on a load is a filter, and **the router does the filtering** — only matching rows come back:

```cs
var blocked = connection.LoadList<FirewallAddressList>(
    connection.CreateParameter("list", "blocked"),
    connection.CreateParameter("disabled", "false"));          // both must match
```

* Several parameters must all match (AND).
* The value is compared as the router prints it; a filter on a field the menu does not have throws.
* A `null` value asks whether the field is set: `CreateParameter("comment", null)` is the API's `?comment`, and
  `CreateParameter("-comment", null)` asks for the rows without one. An empty string compares with the empty value.
* For **OR** and other conditions the API query language offers, build the command and load from it:

```cs
var cmd = connection.CreateCommandAndParameters(@"/interface/print
    ?type=ether
    ?type=wlan
    ?#|");
var ethOrWlan = cmd.LoadList<tik4net.Objects.Interface.Interface>();
```

* The router cannot match a prefix, suffix or regular expression. Load and filter in LINQ — and mind the size of
  large tables.
* A query in the API syntax works on every transport; tik4net translates it — see
  [Command translation](Command-translation-on-non-API-transports).

## Running and live reads

Commands that keep producing rows — torch, `monitor-traffic`, `/listen` — are loaded with `LoadWithCallbackAsync`,
`LoadListenWithCallbackAsync` and `LoadWithDuration`. They are on [Monitors and streaming](Monitors-and-streaming).

## See also

* [Create, update, delete](High-level-API-CRUD) — writing entities back
* [Entity reference](Entity-reference) — which entity class a menu has
* [TikField](TikField) — reading a property's value
