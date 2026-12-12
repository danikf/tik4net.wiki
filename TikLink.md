# TikLink

*5.1, in development.* TikLink gives a connection one typed root, `connection.Link`, under which the router's menus
are properties: `connection.Link.Ip.Firewall.Filter` is `/ip/firewall/filter`. Each menu is the
[O/R mapper](High-level-API-with-O-R-mapper) bound to its entity, so `connection.Link.Ip.Firewall.AddressList.Verb(…)`
is `connection.Verb<FirewallAddressList>(…)`: the same verb, the same parameters, one call of the mapper.

```cs
using tik4net.Link;
using tik4net.Objects.Ip.Firewall;

var blocked = connection.Link.Ip.Firewall.AddressList;

blocked.Save(new FirewallAddressList { List = "blocked", Address = "192.168.4.66" });

var entry = blocked.LoadList(a => a.List == "blocked" && a.Address == "192.168.4.66").First();
entry.Comment = "scanner";
blocked.Save(entry);                   // change tracking: sends .id and comment
blocked.Delete(entry);

var identity = connection.Link.System.Identity.LoadSingle();      // a settings menu: one row
var ports = connection.Link.Interface.Bridge.Port.LoadAll();     // /interface is a list and a parent menu
```

## The menu tree

* **The path after `Link` is the router's path on the latest RouterOS 7**, each segment in PascalCase:
  `/ip/firewall/address-list` is `Link.Ip.Firewall.AddressList`, `/interface/l2tp-server/server` is
  `Link.Interface.L2tpServer.Server`. A menu that has rows and submenus, such as `/interface`, `/ip/dhcp-server` or
  `/ip/dns`, is both: `Link.Ip.DhcpServer.LoadAll()` reads the servers, `Link.Ip.DhcpServer.Lease` is a child.
* **Every [covered menu](Entity-reference) is in the tree**, except the ones only RouterOS 6 has (`/ip/accounting`,
  the RouterOS 6 BGP `peer` and `network`). Reach those, and your own [custom entities](High-level-API-custom-entities),
  with `connection.Link.Of<T>()`.
* **`Link.Tool.Ping` sends `/ping`**: RouterOS 7 has both, RouterOS 6 only `/ping`. It is the one node whose path
  differs from the command it sends.
* **The whole tree**, with the node type each property returns, is in
  [`Docs/link-tree.md`](https://github.com/danikf/tik4net/blob/master/Docs/link-tree.md).
* **You can extend the tree** from your own code with a C# 14 extension property on the node it hangs on:

```cs
using tik4net.Link;
using tik4net.Objects;

[TikEntity("/ip/my-thing")]
public class MyThing
{
    [TikProperty(".id", IsReadOnly = true, IsMandatory = true)]
    public string? Id { get; private set; }
}

public static class MyLinkExtensions
{
    extension(TikLinkIpMenu ip)
    {
        public TikLinkList<MyThing> MyThing => new(ip.InnerConnection);
    }
}
```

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
| `TikLinkCommand<T>` | a router command with result rows (`Link.Tool.Ping`, `Link.Tool.Torch`) | `Execute`, `ExecuteAsync`, `StreamAsync` — see [Commands](#commands) |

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

var list = connection.Link.Ip.Firewall.AddressList;
foreach (var stale in list.LoadList(a => a.List == "blocked" && a.Comment == "scanner"))
    list.Delete(stale);
```

A node in the tree offers only the verbs its menu has: `Link.Ip.Firewall.Connection` has no `Save`. `Of<T>()` returns a
`TikLinkList<T>` whatever the entity is, so a verb its menu does not offer is refused when you call it, with the
mapper's `InvalidOperationException`, because the entity's `SupportedOperations` says so. So is the one case the types
cannot express: a menu with `set` and no `add` (`/interface`, `/ip/service`) is a `TikLinkList<T>`, and `Save` of a new
row there is refused. Analyzer [TIK004](High-level-API-custom-entities#compile-time-check-tik004)
warns about `Of<MyDto>()` on a class without `[TikEntity]`.

## Commands

A command node runs a router command and gives you its rows. `Execute` forwards to the command's
[helper](Entity-helpers): `Link.Tool.Ping.Execute(…)` is `connection.Ping(…)`. Each has an `…Async` twin taking a
`CancellationToken`. On net8.0, `StreamAsync` hands you each row as the router sends it, for an `await foreach`:

| Node | `Execute` / `ExecuteAsync` | `StreamAsync` (net8.0) |
|---|---|---|
| `Link.Tool.Ping` | `(address, count)` → one row per echo | `(address, count)`: each echo as it arrives |
| `Link.Tool.Traceroute` | `(address)` → the hops | — |
| `Link.Tool.Torch` | `(interfaceName, duration)` → every row of the window | `(interfaceName)`: until you stop it |
| `Link.Tool.Romon.Discover` | `(duration)` → each neighbour once | — |
| `Link.Tool.Romon.Ping` | `(romonId, count)` → one row per echo | — |
| `Link.Interface.Ethernet.Monitor` | `(interfaceName)` → one snapshot | `(interfaceName)`: until you stop it |
| `Link.Interface.MonitorTraffic` | `(interfaceName)` → one snapshot | `(interfaceName)`: until you stop it |
| `Link.Interface.PppoeClient.Monitor` | `(interfaceName)` → one snapshot | `(interfaceName)`: until you stop it |

```cs
using tik4net.Link;
using tik4net.Objects.Tool;

var replies = connection.Link.Tool.Ping.Execute("192.168.4.1", 4);          // IList<ToolPing>
var flows = connection.Link.Tool.Torch.Execute("ether1", TimeSpan.FromSeconds(5));

using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(30));
try
{
    await foreach (var sample in connection.Link.Interface.MonitorTraffic.StreamAsync("ether1", cts.Token))
        Console.WriteLine(sample.RxBitsPerSecond);
}
catch (OperationCanceledException)
{
}
```

`StreamAsync` and torch need the `Listen` capability. Nothing is sent until the loop starts. Leaving the loop, or
cancelling the token, stops the command on the router. A ping streams only up to a count: REST and the CLI
transports end a ping that has no count after its first echo.

## Requirements

* **C# 14** (the .NET 10 SDK or newer) for `connection.Link` and the menu properties: they are C# 14 extension
  members. An older compiler sees them as static calls (`TikLinkExtensions.get_Link(connection)`), and the mapper's own
  verbs work on every compiler from C# 5 up.
* The same API on `netstandard2.0` and `net8.0`.
* Navigation reflects nothing; the verbs carry the mapper's trimming and AOT warnings.

## See also

* [High-level API](High-level-API-with-O-R-mapper) — the mapper TikLink forwards to
* [Entity reference](Entity-reference) — every covered menu
