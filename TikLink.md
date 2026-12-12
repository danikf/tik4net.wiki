# TikLink

*5.1, in development.* TikLink gives a connection one typed root, `connection.Link`, whose nodes are the
[O/R mapper](High-level-API-with-O-R-mapper) bound to one entity. `connection.Link.Of<T>().Verb(…)` is
`connection.Verb<T>(…)`: the same verb, the same parameters, one call of the mapper.

```cs
using tik4net.Link;
using tik4net.Objects.Ip.Firewall;

var blocked = connection.Link.Of<FirewallAddressList>();

blocked.Save(new FirewallAddressList { List = "blocked", Address = "192.168.4.66" });

var entry = blocked.LoadList(a => a.List == "blocked" && a.Address == "192.168.4.66").First();
entry.Comment = "scanner";
blocked.Save(entry);                   // change tracking: sends .id and comment
blocked.Delete(entry);
```

`Of<T>()` reaches any `[TikEntity]`, your own [custom entities](High-level-API-custom-entities) included. The menu
tree that names the router's menus on these nodes — `connection.Link.Ip.Firewall.Filter`, on the paths of the latest
RouterOS 7 — is a later step of 5.1.

## Nodes and their verbs

A node holds nothing but its connection (`InnerConnection`), so it costs nothing to create and nothing needs to be
kept or disposed. Which node a menu gets follows what the router lets you do there:

| Node | For | Verbs |
|---|---|---|
| `TikLinkReadOnlyList<T>` | rows you can only read (`/log`, `/ip/neighbor`) | `LoadAll`, `LoadList`, `LoadById`, `LoadByName`, `LoadSingle`, `LoadSingleOrDefault` |
| `TikLinkDeletableList<T>` | rows you can read and remove (`/ip/firewall/connection`, `/ppp/active`) | the above, `Delete`, `DeleteById` |
| `TikLinkList<T>` | a configuration list (`/ip/address`) | the above, `Save`, `SaveListDifferences`, `CreateMerge` |
| `TikLinkOrderedList<T>` | a list whose order matters (`/ip/firewall/filter`) | the above, `Move`, `MoveToEnd` |
| `TikLinkReadOnlySingleton<T>` | one row you can only read (`/system/resource`) | `LoadSingle()` |
| `TikLinkSingleton<T>` | one row of settings (`/system/identity`) | `LoadSingle()`, `Save` |
| `TikLinkCommand<T>`, `TikLinkCommand` | a router command, with or without result rows | added with the commands |

* **Every verb is the mapper's**, documented on [Reading data](High-level-API-reading-data) and
  [Create, update, delete](High-level-API-CRUD). Each has an `…Async` twin taking a `CancellationToken`, except
  `CreateMerge`, which only builds the [merge](TikListMerge).
* **A filter runs on the router**: `LoadList(a => …)` is the mapper's [typed filter](High-level-API-reading-data#filters)
  and returns the matching rows at once, as an `IList<T>`. A node is not a collection, so `blocked.Where(…)` does not
  compile — it would download the whole table and filter it in memory.
* **Updating is load, change, `Save`.** There is no combined update verb; `Save` sends what changed.
* **No collection verbs.** To remove several rows, loop: a router command is not transactional, and a loop makes the
  partial failure visibly yours.

```cs
using tik4net.Link;
using tik4net.Objects.Ip.Firewall;

var list = connection.Link.Of<FirewallAddressList>();
foreach (var stale in list.LoadList(a => a.List == "blocked" && a.Comment == "scanner"))
    list.Delete(stale);
```

`Of<T>()` returns a `TikLinkList<T>` whatever the entity is. A verb its menu does not offer — `Save` on
`/ip/firewall/connection`, say — is refused when you call it, with the mapper's `InvalidOperationException`, because the
entity's `SupportedOperations` says so. Analyzer [TIK004](High-level-API-custom-entities#compile-time-check-tik004)
warns about `Of<MyDto>()` on a class without `[TikEntity]`.

## Requirements

* **C# 14** (the .NET 10 SDK or newer) for the `connection.Link` property: it is a C# 14 extension member. An older
  compiler sees it as the static call `TikLinkExtensions.get_Link(connection)`, and the mapper's own verbs work on
  every compiler from C# 5 up.
* The same API on `netstandard2.0` and `net8.0`.
* Navigation reflects nothing; the verbs carry the mapper's trimming and AOT warnings.

## See also

* [High-level API](High-level-API-with-O-R-mapper) — the mapper TikLink forwards to
* [Entity reference](Entity-reference) — every covered menu
