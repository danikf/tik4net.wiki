# TikLink

*5.1, in development.* The easiest way to work with a router: you write the menu path you know from the console or
WinBox, and IntelliSense offers what comes next. `/ip/firewall/address-list` is
`connection.Link.Ip.Firewall.AddressList`, and on it are the things you can do there — load rows, save one, delete one.

```cs
using tik4net;
using tik4net.Link;
using tik4net.Objects.Ip.Firewall;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    var fwListItem = new FirewallAddressList { List = "blocked", Address = "192.168.4.66" };
    connection.Link.Ip.Firewall.AddressList.Save(fwListItem);

    foreach (var item in connection.Link.Ip.Firewall.AddressList.LoadList(a => a.List == "blocked"))
        Console.WriteLine(item.Address);
}
```

It runs over every one of the [11 transports](Connection-types-and-capabilities), and it needs C# 14 — see
[Requirements](#requirements). Under the hood it is the [O/R mapper](High-level-API-with-O-R-mapper): each call here is
one call there (`connection.Link.Ip.Firewall.AddressList.Save(item)` is `connection.Save(item)`), so everything on the
mapper's pages applies.

## Find the menu

* **The path after `Link` is the router's path**, each part in PascalCase: `/ip/address` is `Link.Ip.Address`,
  `/ip/firewall/address-list` is `Link.Ip.Firewall.AddressList`, `/interface/bridge/port` is
  `Link.Interface.Bridge.Port`. Type `connection.Link.` and let IntelliSense take you down the tree.
* **A menu can have rows and submenus at once**, as on the console: `Link.Ip.DhcpServer.LoadAll()` reads the DHCP
  servers, and `Link.Ip.DhcpServer.Lease` is the leases.
* **A row is an entity class** — `FirewallAddressList`, `IpAddress`, `Interface` — with a property per field. Each
  class lives in a namespace named after its menu (`tik4net.Objects.Ip.Firewall`); add that `using` to create one.
  The [Entity reference](Entity-reference) lists them all, and
  [`Docs/link-tree.md`](https://github.com/danikf/tik4net/blob/master/Docs/link-tree.md) lists the whole tree.
* **The tree follows the latest RouterOS 7.** A menu only RouterOS 6 has, or a menu you mapped yourself, is
  reached with `connection.Link.OfList<T>()`, `OfOrderedList<T>()` or `OfSingle<T>()` — see
  [Custom entities](High-level-API-custom-entities#your-entity-in-tiklink).

## Read

```cs
using tik4net;
using tik4net.Link;
using tik4net.Objects.Ip.Firewall;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    var all = connection.Link.Ip.Firewall.AddressList.LoadAll();
    var blocked = connection.Link.Ip.Firewall.AddressList.LoadList(a => a.List == "blocked" && a.Disabled == false);
    var one = connection.Link.Ip.Firewall.AddressList.LoadSingle(a => a.Address == "192.168.4.66");
    var maybe = connection.Link.Ip.Firewall.AddressList.LoadSingleOrDefault(a => a.Address == "192.168.4.99");   // null when none
    var byId = connection.Link.Ip.Firewall.AddressList.LoadById(one.Id!);
}
```

* **The filter runs on the router**: only the matching rows come back. Compare fields with values (`==`, `!=`, `<`,
  `>`, `== null`) and join with `&&`, `||`, `!`; what the router cannot evaluate, such as `StartsWith`, is refused
  before anything is sent. The rules: [Reading data — filters](High-level-API-reading-data#filters).
* **The result is a list you already have**: `blocked.Count`, a `foreach`, LINQ over it — none of it goes back to the
  router.
* `LoadSingle` throws when no row or more than one row matches; `LoadSingleOrDefault` returns `null` for none.

## Add, change, delete

```cs
using tik4net;
using tik4net.Link;
using tik4net.Objects.Ip.Firewall;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    // Add: a new object, then Save. The router's .id is written back onto it.
    var fwListItem = new FirewallAddressList { List = "blocked", Address = "192.168.4.66", Comment = "scanner" };
    connection.Link.Ip.Firewall.AddressList.Save(fwListItem);

    // Change: load, set, Save. Only the fields you changed are sent.
    var loaded = connection.Link.Ip.Firewall.AddressList.LoadById(fwListItem.Id!);
    loaded.Comment = "scanner, seen twice";
    connection.Link.Ip.Firewall.AddressList.Save(loaded);

    // Delete: the row you have, or just its .id.
    connection.Link.Ip.Firewall.AddressList.Delete(loaded);
}
```

* `Save` adds a row without an `.id` and updates a row with one. An update sends only what changed since the load
  ([Change tracking](Change-tracking)); assigning `null` clears a field on the router.
* To delete several rows, loop. Each delete is one command, so a failure part-way leaves the earlier ones done:

```cs
using tik4net;
using tik4net.Link;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    foreach (var stale in connection.Link.Ip.Firewall.AddressList.LoadList(a => a.List == "blocked" && a.Comment == "scanner"))
        connection.Link.Ip.Firewall.AddressList.Delete(stale);
}
```

### Rules in order

Where order matters — firewall rules, queues, bridge ports — the menu can also move a row:

```cs
using tik4net;
using tik4net.Link;
using tik4net.Objects.Ip.Firewall;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    var rules = connection.Link.Ip.Firewall.Filter.LoadList(f => f.Chain == "input");
    connection.Link.Ip.Firewall.Filter.Move(rules[2], rules[0]);   // the third rule in front of the first
    connection.Link.Ip.Firewall.Filter.MoveToEnd(rules[0]);
}
```

## Settings: menus with one row

`/system/identity`, `/ip/dns`, `/system/clock` and the like are one row of settings. Load it, change it, save it:

```cs
using tik4net;
using tik4net.Link;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    var identity = connection.Link.System.Identity.LoadSingle();
    identity.Name = "router-1";
    connection.Link.System.Identity.Save(identity);

    var resource = connection.Link.System.Resource.LoadSingle();     // read-only: there is no Save
    Console.WriteLine($"{resource.Version}  uptime {resource.Uptime}");
}
```

## Run a command

Ping, traceroute, torch and the monitors are commands: `Execute` runs one and returns what it reported.

```cs
using tik4net;
using tik4net.Link;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    var replies = connection.Link.Tool.Ping.Execute("192.168.4.1", 4);                  // one row per echo
    var hops = connection.Link.Tool.Traceroute.Execute("192.168.4.1");
    var flows = connection.Link.Tool.Torch.Execute("ether1", TimeSpan.FromSeconds(5));   // every flow, each second
    var traffic = connection.Link.Interface.MonitorTraffic.Execute("ether1");            // one reading
    Console.WriteLine($"{traffic.RxBitsPerSecond} / {traffic.TxBitsPerSecond}");
}
```

| Command | `Execute(…)` returns | `StreamAsync(…)` (net10.0) |
|---|---|---|
| `Link.Tool.Ping` | `(address, count)` or `(options, count)`: one row per echo | `(address)` or `(options)`: until you stop it; with a `count`: each echo as it arrives |
| `Link.Tool.Traceroute` | `(address)`: the hops; `(options, count)`: the hops of each round | `(address)` or `(options)`: every hop again each round, until you stop it |
| `Link.Tool.Torch` | `(interfaceName, duration)` or `(options, duration)`: every row of the window | `(interfaceName)` or `(options)`: until you stop it |
| `Link.Tool.Romon.Discover` | `(duration)`: each neighbour once | — |
| `Link.Tool.Romon.Ping` | `(romonId, count)`: one row per echo | — |
| `Link.Interface.Ethernet.Monitor` | `(interfaceName)`: one reading | `(interfaceName)`: until you stop it |
| `Link.Interface.MonitorTraffic` | `(interfaceName)`: one reading | `(interfaceName)`: until you stop it |
| `Link.Interface.PppoeClient.Monitor` | `(interfaceName)`: one reading | `(interfaceName)`: until you stop it |

On net10.0, `StreamAsync` gives you each row as the router sends it, for as long as you let it run:

```cs
using tik4net;
using tik4net.Link;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    using (var stop = new CancellationTokenSource(TimeSpan.FromSeconds(30)))
    {
        try
        {
            await foreach (var sample in connection.Link.Interface.MonitorTraffic.StreamAsync("ether1", stop.Token))
                Console.WriteLine(sample.RxBitsPerSecond);
        }
        catch (OperationCanceledException)
        {
        }
    }
}
```

* Nothing is sent until the loop starts; leaving the loop or cancelling the token stops the command on the router.
* Ping and traceroute take their other inputs as
  [`ToolPingOptions` and `ToolTracerouteOptions`](Entity-helpers#ping-and-traceroute-options):
  `Ping.Execute(new ToolPingOptions("192.168.4.1") { Size = 1400, DoNotFragment = true }, 4)`.
* Torch takes its filters as [`ToolTorchOptions`](Monitors-and-streaming#torch-with-filters):
  `Torch.Execute(new ToolTorchOptions("ether1") { Port = 443 }, duration)`.
* Every command that has `StreamAsync` also has [`MonitorAsync`](Monitors-and-streaming#a-command-to-a-callback), on every
  target framework: `Interface.MonitorTraffic.MonitorAsync("ether1", onRow, token)` runs until you cancel the token and hands
  each row to a callback.
* Torch, `MonitorAsync` and `StreamAsync` need the `Listen` [capability](Connection-types-and-capabilities#capabilities). Over REST and the CLI transports torch reports a
  frame every few seconds, so give `Execute` a window of several seconds there.
* Over REST a ping streams only with a count, and a traceroute not at all: REST answers a command once it has ended, so `Ping.StreamAsync(address)`
  and `Traceroute.StreamAsync(address)` throw `TikConnectionCapabilityNotSupportedException` there, and so do their
  `MonitorAsync` forms.
* `Link.Tool.Ping` sends `/ping`, which RouterOS 6 has too; it is the same command as `/tool/ping` on RouterOS 7.
* Each command calls the [entity helper](Entity-helpers) of its entity: `Ping.Execute` is `connection.Ping`,
  `Ping.StreamAsync` is `connection.PingStreamAsync`, `Interface.MonitorTraffic.StreamAsync` is
  `connection.InterfaceMonitorTrafficStreamAsync`.

### Commands that return nothing

`Link.System.Reboot`, `Link.System.Shutdown` and `Link.Tool.Wol` run a command that has no rows to return:

```cs
using tik4net;
using tik4net.Link;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    connection.Link.Tool.Wol.Execute("AA:BB:CC:DD:EE:FF", "ether1");   // the interface is optional
    connection.Link.System.Reboot.Execute();                            // closes the connection
}
```

`Reboot` and `Shutdown` are `connection.Reboot()` and `connection.Shutdown()` ([Entity helpers](Entity-helpers#reboot-and-shutdown)):
they return once the router has taken the command, and close the connection.

A command that takes parameters or answers with a value has a node type of its own, with the helper's parameters:

```cs
string name = connection.Link.Execute.Run(":put [/system identity get name]");   // the script's output
string job = connection.Link.Execute.Start(":delay 10s");                         // a background job's .id
connection.Link.System.Backup.Save.Execute("before-upgrade", "a-password");      // before-upgrade.backup
connection.Link.Ip.Dns.Cache.Flush();                                             // a verb of the cache menu
```

They are `ExecuteScript`, `StartScript`, `SaveBackup` and `FlushDnsCache` ([Entity helpers](Entity-helpers#running-script-text-and-reading-its-output)).

A command of your own that takes no parameters hangs on any node the same way, as an extension property returning a
`TikLinkCommand` built with the command's path and the two calls it runs:

```cs
using tik4net;
using tik4net.Link;
using tik4net.Objects.Ip;

public static class MyCommands
{
    extension(TikLinkSingleton<IpCloud> cloud)
    {
        /// <summary>The <c>/ip/cloud/force-update</c> command.</summary>
        public TikLinkCommand ForceUpdate => new(cloud.InnerConnection, "/ip/cloud/force-update",
            static c => c.CreateCommand("/ip/cloud/force-update").ExecuteNonQuery(),
            static (c, ct) => c.CreateCommand("/ip/cloud/force-update").ExecuteNonQueryAsync(ct));
    }
}

// connection.Link.Ip.Cloud.ForceUpdate.Execute();
```

## Async

Every call has an `…Async` twin that takes a `CancellationToken`: `LoadAllAsync`, `LoadListAsync`, `SaveAsync`,
`DeleteAsync`, `MoveAsync`, `ExecuteAsync`, … — see [Async and cancellation](Async-and-cancellation).

```cs
using tik4net;
using tik4net.Link;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    var blocked = await connection.Link.Ip.Firewall.AddressList.LoadListAsync(a => a.List == "blocked");
    var replies = await connection.Link.Tool.Ping.ExecuteAsync("192.168.4.1", 4);
}
```

## What a menu offers

A menu offers only what the router lets you do there, so the compiler catches a mistake: `Link.Log` and
`Link.System.Resource` have no `Save`, `Link.Ip.Firewall.Connection` (connection tracking) can be read and deleted
from but not saved to, and only menus whose order matters have `Move`.

| What the menu is | For example | You can |
|---|---|---|
| rows you can only read | `Link.Log`, `Link.Ip.Neighbor` | `LoadAll`, `LoadList`, `LoadById`, `LoadByName`, `LoadSingle`, `LoadSingleOrDefault` |
| rows you can read and remove | `Link.Ip.Firewall.Connection`, `Link.Ppp.Active` | the above, `Delete`, `DeleteById` |
| rows you can change but not add or remove | `Link.Interface`, `Link.Ip.Service` | the reads, `Save` |
| a configuration list | `Link.Ip.Address`, `Link.Ip.Firewall.AddressList` | the reads, `Delete`, `DeleteById`, `Save`, `SaveListDifferences`, `CreateMerge` |
| a list whose order matters | `Link.Ip.Firewall.Filter`, `Link.Queue.Simple` | the above, `Move`, `MoveToEnd` |
| one row you can only read | `Link.System.Resource` | `LoadSingle()` |
| one row of settings | `Link.System.Identity`, `Link.Ip.Dns` | `LoadSingle()`, `Save` |
| a command | `Link.Tool.Ping`, `Link.Tool.Torch` | `Execute`, `ExecuteAsync`, `StreamAsync` |
| a command that returns nothing | `Link.System.Reboot`, `Link.Tool.Wol` | `Execute`, `ExecuteAsync` |

Some menus have a verb of their own on top of these, the menu's [entity helper](Entity-helpers): `Link.System.Script`
also has `Run(script)` and `Run(name)` (`connection.Run`, `connection.RunScript`).

On `Link.Interface` or `Link.Ip.Service`, `Save` of a row you loaded works, and `Save` of a new one is refused before
anything is sent. Two menus can remove rows but not add them — `Link.Interface.Lte` and `Link.Ip.Ipsec.Key.Rsa`: they
are configuration lists, and `Save` of a new row is refused the same way. `SaveListDifferences` and `CreateMerge` make a whole
list match yours ([List merge](TikListMerge)).

## Requirements

* **C# 14**: the .NET 10 SDK, and either a `net10.0` project or `<LangVersion>14</LangVersion>` in an older one
  (`net8.0`, `net48`, …). With an older C# the mapper's own calls still work —
  `connection.LoadAll<FirewallAddressList>()` — and the tree is reachable only as static calls
  (`TikLinkExtensions.get_Link(connection)`).
* `using tik4net.Link;` makes `connection.Link` appear.
* The same API on `netstandard2.0` and `net10.0`; `StreamAsync` is net10.0 only.
* Not from VB.NET, which has no extension properties: use the [O/R mapper](High-level-API-with-O-R-mapper) there.

## See also

* [Move your code to TikLink](Upgrading-from-5.0-to-5.1#optional-move-your-code-to-tiklink) — from the mapper's calls, one by one
* [Getting started](Getting-started) — a first project
* [Entity reference](Entity-reference) — every menu and its class
* [O/R mapper](High-level-API-with-O-R-mapper) — what each call does underneath
* [Custom entities](High-level-API-custom-entities#your-entity-in-tiklink) — your own menu in TikLink
