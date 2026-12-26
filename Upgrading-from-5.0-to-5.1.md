# Upgrading from 5.0 to 5.1

> 🔷 **5.1 is in development; `5.1.0-alpha` is the current prerelease.** See
> [History](History#510-alpha-2026-12) for the full list.

The short version: **change the package version and build. Most projects have nothing else to do.** What can need a
change is a `net8.0` or `net9.0` application, code that reads torch ports, a merge on one of six menus that are now
ordered, and a transport of your own.

The entity value model, namespaces, package IDs and the connection API are the same as in 5.0. Coming from 4.x? Do
[Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0) first.

> **Want an AI coding agent to do the upgrade?** The companion page,
> [Upgrading from 5.0 to 5.1 with an AI agent](Upgrading-from-5.0-to-5.1-with-an-AI-agent), has a ready-to-paste prompt
> for every step on this page, the optional move to TikLink included.

---

## 1. Update the package

Change the `tik4net` reference to the newest 5.1 version on nuget.org, and `tik4net.testing` and `tik4net.ssh` to the
same version if you use them. While 5.1 is a prerelease, NuGet offers it only when you name the version
(`5.1.0-alpha`) or include prereleases. If a condition switches your project between the package and the tik4net sources,
build both.

**Rebuild everything that uses tik4net.** Four helpers changed their return type
([below](#ping-traceroute-and-the-romon-helpers-return-ilistt)), so an assembly built against 5.0 that calls one throws
`MissingMethodException` beside the 5.1 DLL. Check the output folders and the paths your installer names for a
`tik4net.dll` left from an older build.

In an old-style (non-SDK) project, rebuild with `MSBuild.exe -restore -t:Rebuild` and read the restored version from
`obj/project.assets.json`: `dotnet list package` does not work there.

### Your target framework

The packages carry a `netstandard2.0` and a `net10.0` build; 5.0's modern build was `net8.0`.

| Your project targets | It gets | What to do |
|---|---|---|
| `net10.0` or later | the `net10.0` build | nothing |
| `net8.0`, `net9.0` | the `netstandard2.0` build | nothing, unless you use the streaming reads below; then retarget to `net10.0` |
| .NET Framework, `netstandard2.0`, Unity | the `netstandard2.0` build, as before | check [JSON](#json-on-net-framework-and-unity) if you serialize entities |

The `netstandard2.0` build has no `IAsyncEnumerable` reads: `LoadWithDurationAsync<T>`, `LoadUntilDoneAsync<T>`,
`ExecuteListWithDurationAsync`, `ExecuteListUntilDoneAsync`, `ExecuteMonitorAsync`, `AsStreaming()` and
`ITikStreamingCommand`. A `net8.0` application that calls them stops compiling (CS1061, CS0246). If you cannot retarget,
use the awaited or callback forms: `ExecuteListWithDuration`, `LoadWithDuration<T>`, `LoadWithCallbackAsync<T>`.

.NET 8 and .NET 9 have been out of support since 2026-11-10, which is a reason to retarget without the streams too.

The [MCP server](MCP-server) tool `tik4net-mcp` needs the .NET 10 runtime.

## 2. Fix the compile errors

| Error | 5.0 code | 5.1 code |
|---|---|---|
| CS1061, CS0246 on a streaming read | `connection.LoadWithDurationAsync<T>(…)` in a `net8.0` / `net9.0` project | retarget to `net10.0`, or a non-streaming form: see [above](#your-target-framework) |
| CS1739 on `Ping`, `PingAsync` | `connection.Ping(address, cnt: 4)` | `connection.Ping(address, count: 4)` |
| CS0266 | `var r = connection.Ping(a, 4); r = r.Where(…);` | `IEnumerable<ToolPing> r = connection.Ping(a, 4);` |
| CS0029, CS0019, CS1503, CS1929, CS1061, CS0453 on a torch port | `flow.DstPort == "8291"`, `int.Parse(flow.DstPort.Value)`, `flow.DstPort.GetValueOrDefault("")` | `flow.DstPort.Value?.Number == 8291`: see [below](#a-torch-flows-ports-are-tikserviceport) |
| CS0029, CS0019, CS0266 on `IpsecProfile.Ppk` | `profile.Ppk = false`, `profile.Ppk.Value == true` | `profile.Ppk = IpsecProfile.PpkType.No`, `profile.Ppk.Value != IpsecProfile.PpkType.No`; the router never took `true` |
| CS0121 on a load | `connection.LoadList<T>(null)`, `LoadSingle<T>(null)` | `connection.LoadAll<T>()`, `LoadSingle<T>()`: `null` now fits the typed filter too |
| CS0506, CS0534 on `Close` / `Dispose` | `public override void Close()` on your own transport | `protected override void CloseInternal()`: see [below](#a-transport-of-your-own-it-overrides-closeinternal) |
| CS0104 | a class of yours with the name of a new entity, in a file with both namespaces | qualify it, or an alias: `using Ipv6Route = MyApp.Ipv6Route;` |
| CS0121 on a helper | your own extension method with the name and parameters of a new one (`Reboot`, `Run`, `SaveBackup`, `ExecuteScript`, …) | delete yours, or call it as a static method |

## What compiles but changed meaning

None of these produce a compiler error. Search for each one.

### Six menus are ordered, so a merge moves their rows

These menus have `move` on the router, and their entities now say so: `BridgePort`, `WireguardPeer`,
`WirelessAccessList`, `WirelessChannels`, `HotspotIpBinding` and `Radius`.

* `connection.Move` and `MoveToEnd` work on them; 5.0 threw `InvalidOperationException`.
* **`CreateMerge(…).Save()` and `SaveListDifferences` put the rows in the order of your list**, as they already do for
  firewall rules. In 5.0 the order of the list meant nothing on these menus. For access lists, hotspot bindings and
  RADIUS servers the order decides which row applies.

If your list is in no particular order (built from a database, say), sort it into the router's order before the merge,
or put it in the order you want. `Simulate` with four `out` parameters tells you how many moves a merge would send:

```cs
var merge = connection.CreateMerge(expected, connection.LoadAll<WireguardPeer>())
    .WithKey(p => p.PublicKey.ToString())
    .Field(p => p.AllowedAddress);

merge.Simulate(out int inserts, out int updates, out int deletes, out int moves);
```

### Verbs a menu does not have are refused before anything is sent

| Entity | Refused now |
|---|---|
| `Interface`, `InterfaceEthernet`, `IpService`, `FirewalServicePort` | saving a new row, `Delete` |
| `InterfaceLte`, `IpsecKey` | saving a new row |

The router refused them in 5.0 too. The exception is now `InvalidOperationException`, thrown by the mapper before the
command is sent, where it was the router's `TikCommandTrapException`: change a `catch` that expected it. Changing a
loaded row works as before. To create an interface, save an entity of its own menu (`InterfaceVlan`, `InterfaceBridge`, …).

### A torch flow's ports are `TikServicePort`

`ToolTorch.SrcPort` and `DstPort` were a `string` that read `8291 (winbox)` on some transports and `8291` on others.
They are a [`TikServicePort`](Entity-value-types#tikserviceport) now, with the same `Number` everywhere:

```cs
foreach (var flow in connection.Torch("ether1", TimeSpan.FromSeconds(3)))
{
    if (flow.DstPort.Value?.Number == 8291)     // null on a flow without ports (icmp)
        Console.WriteLine($"{flow.SrcAddress}  {flow.DstPort.Value?.Name}");
}
```

Most uses fail to compile. **Text does not**: `$"{flow.DstPort}"` over a CLI transport is now `8291 (winbox)`, as over
the API, where 5.0 gave `8291`. Write `.Value?.Number` where the text is stored, or used as a key. For the number as
text, with `""` for a flow without ports:

```cs
string port = flow.DstPort.Value?.Number.ToString(CultureInfo.InvariantCulture) ?? "";
```

**Over the API and REST the change can repair a lookup.** The text there was `443 (https)` in 5.0 already, so a `switch`
or a dictionary by port number never matched a port the router has a name for. With `.Number` it does, and your
program's output changes.

### REST refuses a ping or traceroute monitor without a count

`LoadWithCallbackAsync<ToolPing>` (or `<ToolTraceroute>`) over REST with no `count` throws
`TikConnectionCapabilityNotSupportedException`. In 5.0 it delivered one echo or one round and ended. Pass a `count`, or
use another transport for a ping that runs until you stop it. `connection.Ping(address, count)` is not affected.

### CLI transports: a list under `.id` names every row

A raw `remove` or `set` with `.id=*9,*A` over Telnet, SSH, MAC-Telnet or WinBox CLI **does what it says now**. In 5.0
the remove did nothing and reported success. A row that does not exist is refused, as over the API. Check code that
passes several ids over a CLI transport.

### JSON on .NET Framework and Unity

On the `netstandard2.0` build a `TikField<T>` serializes with System.Text.Json as its value: `5`, not
`{"State":1,"Value":5,…}`. Code that reads the old shape, and documents stored in it, have to change. An application
that ran on 5.0's `net8.0` build sees no difference. See [TikField](TikField#json).

### Test doubles

* A filter with a `null` value reaches a `TikFakeConnection` predicate as the bare word `?comment`, as the API sends
  it; it was `?comment=`. Change a predicate that matches the old text.
* `WithEntities` answers a query with `?>`, `?<` and the stack operators (`?#|`, `?#&`, `?#!`), which it refused. So it
  answers typed filters too.
* In a `net8.0` test project the fake has no `Streaming` capability, as the library there has no streaming reads.

### A transport of your own: it overrides `CloseInternal`

`Close` and `Dispose` on `TikConnectionBase` are not virtual any more, as `Open` has not been since 5.0. Rename the
overrides: `Close` to `protected override void CloseInternal()`, `Dispose` to `protected override void
DisposeInternal()`, which closes by default. See [Writing your own transport](Writing-your-own-transport#the-shape).

### `Ping`, `Traceroute` and the RoMON helpers return `IList<T>`

`Ping`, `Traceroute`, `RomonPing` and `RomonDiscover` returned `IEnumerable<T>` over a list that was already complete.
Code that enumerates the result compiles unchanged; a binary built against 5.0 has to be rebuilt.

## Coming from 5.0.0, 5.0.1 or 5.0.2

5.1 has every fix of 5.0.1 to 5.0.3. Four of them change an answer your code may have worked around:

* **5.0.1, binary API:** a filter parameter with a `null` value asks "is the field set". It compared the field with the
  empty string. **Check the reads that feed a merge or a delete**: with a `null` variable, such a read matched no row in
  5.0.0 and matches every row that has the field now, and those are the rows that get deleted.
* **5.0.2, CLI transports:** a ping or traceroute monitor without a count runs until you cancel it. It ended after one
  echo or one round.
* **5.0.2, WinBox native:** a torch flow has the API's field names (`src-port`, `tx`, …), for code that reads
  the raw rows.
* **5.0.3, WinBox native:** a file's `.id` is the API's `**…` on RouterOS 7.21+. An id stored by an older version names no
  row.

[History](History#503-2026-12-23) has the rest.

## Optional: move your code to TikLink

**Nothing requires this.** The mapper's calls (`connection.LoadAll<T>()`, `connection.Save(entity)`) stay, and are not
deprecated. [TikLink](TikLink) is the same mapper, reached by the menu path: each call is one call of the mapper, with
the same entities, exceptions, change tracking and transports. What you gain is IntelliSense along the router's menus,
and a compiler error for a verb the menu does not have.

You can mix both styles on one connection, even on one row: load it one way and save it the other. So move a file at a
time, or only new code.

### Before you start

* **C# 14 in the project that calls it**: the .NET 10 SDK, and `net10.0` or `<LangVersion>14</LangVersion>`. With an older
  C#, `connection.Link` is error CS9202. An old-style (non-SDK) project takes the compiler from MSBuild, not from the SDK: it
  needs MSBuild 18, from Visual Studio 2026 or its Build Tools. The build server needs the same.
* **Raising the language version can change other code.** In C# 14 an array converts to a span in more places. In a
  project that targets less than `net10.0`, `array.Reverse()` as a statement or in a chain can bind to the `Span` method that
  reverses in place and returns nothing: write `Enumerable.Reverse(array)`. An expression tree with `array.Contains(x)`
  (an Entity Framework query, say) can bind to a span method the provider does not know: write
  `Enumerable.Contains(array, x)`. Raise the version and test it in a commit of its own, before any TikLink edit.
* **Not from VB.NET**, which has no extension properties.
* `using tik4net.Link;` in each file. Keep `using tik4net.Objects;` while the file still calls the mapper or names one of
  its types: `TikValueList<T>`, `TikListMerge<T>`, `CloneEntityList`, `GetValueOrDefault` on a field.

### Calls

The node is the entity's path in PascalCase: `FirewallAddressList` is `/ip/firewall/address-list`, so
`Link.Ip.Firewall.AddressList`. Find a class in
[`Docs/link-tree.md`](https://github.com/danikf/tik4net/blob/master/Docs/link-tree.md).

| Mapper | TikLink |
|---|---|
| `connection.LoadAll<FirewallFilter>()`, `LoadList<FirewallFilter>()` | `connection.Link.Ip.Firewall.Filter.LoadAll()` |
| `connection.LoadList<FirewallFilter>(…)` with a filter | `connection.Link.Ip.Firewall.Filter.LoadList(…)` |
| `connection.LoadSingle<SystemIdentity>()` | `connection.Link.System.Identity.LoadSingle()` |
| `connection.LoadById<T>(id)`, `LoadByName<T>(name)` | `node.LoadById(id)`, `node.LoadByName(name)` |
| `connection.Save(entity)`, `Delete(entity)`, `DeleteById<T>(id)` | `node.Save(entity)`, `node.Delete(entity)`, `node.DeleteById(id)` |
| `connection.Save(entity, fields)` | `node.Save(entity, fields)` |
| `connection.Move(row, before)`, `MoveToEnd(row)` | `node.Move(row, before)`, `node.MoveToEnd(row)` |
| `connection.CreateMerge(…)`, `SaveListDifferences(…)` | `node.CreateMerge(…)`, `node.SaveListDifferences(…)` |
| `connection.Ping(address, 4)`, `Traceroute(address)` | `connection.Link.Tool.Ping.Execute(address, 4)`, `Link.Tool.Traceroute.Execute(address)` |
| `connection.Torch(name, duration)` | `connection.Link.Tool.Torch.Execute(name, duration)` |
| `connection.GetInterfaceMonitorTrafficSnapshot(name)` | `connection.Link.Interface.MonitorTraffic.Execute(name)` |
| `connection.ExecuteWol(mac)`, `FlushDnsCache()` | `connection.Link.Tool.Wol.Execute(mac)`, `Link.Ip.Dns.Cache.Flush()` |
| an entity only RouterOS 6 has, or your own | `connection.Link.OfList<T>()`, `OfOrderedList<T>()`, `OfSingle<T>()` |

Each has its `…Async` twin.

```cs
using tik4net;
using tik4net.Link;
using tik4net.Objects;
using tik4net.Objects.Ip.Firewall;

// The mapper:
foreach (var item in connection.LoadList<FirewallAddressList>(connection.CreateParameter("list", "blocked")))
{
    item.Comment = "seen";
    connection.Save(item);
}

// TikLink:
var addressList = connection.Link.Ip.Firewall.AddressList;
foreach (var item in addressList.LoadList(a => a.List == "blocked"))
{
    item.Comment = "seen";
    addressList.Save(item);
}
```

### Filters

A node takes `CreateParameter` filters unchanged, so turning them into
[typed filters](High-level-API-reading-data#filters) is a second, separate step. (Typed filters work on the mapper's
own loads too, without C# 14.)

| Parameters | Typed filter |
|---|---|
| `CreateParameter("list", "blocked")` | `a => a.List == "blocked"` |
| several parameters | joined with `&&` |
| `CreateParameter("comment", null)`: the field is set | `a => a.Comment != null` |
| `CreateParameter("-comment", null)`: it is not set | `a => a.Comment == null` |

* **A variable that can be `null` turns around.** `CreateParameter("comment", text)` with a null `text` asks for the rows
  *with* a comment; `a => a.Comment == text` asks for the rows *without* one. Before a merge or a delete, check the variable
  for `null` in either form.
* `LoadAll().Where(…)` can become `LoadList(…)` when the condition only compares fields with values, and nothing else
  uses the full list. `StartsWith`, `.Value` and a comparison of two fields have to stay in LINQ; the analyzer
  **TIK005** reports them.

### What stays as it is

* Commands you write yourself: `CreateCommand`, `CreateCommandAndParameters`, `CallCommandSync`, `CreateRawCommand`. A plain
  `/ip/address/print` can become `LoadAll()`, which reads every field. To read only some, on a node as on the mapper:
  `LoadList(connection.CreateParameter(".proplist", ".id,list", TikCommandParameterFormat.NameValue))`.
* **Torch with parameters, on `5.1.0-alpha` only.** Keep `LoadWithCallbackAsync<ToolTorch>` where you also send `port`,
  `src-address` or `dst-address`; RouterOS 6 does not split the traffic by flow without them. Later versions take them as
  [`ToolTorchOptions`](Monitors-and-streaming#torch-with-filters).
* Monitors and listeners: `LoadWithCallbackAsync`, `LoadListenWithCallbackAsync`, `LoadWithDuration`. On `net10.0` a
  command's `StreamAsync` can replace the first ([Run a command](TikLink#run-a-command)).
* Verbs on one row that have no node (`Renew`, `MakeStatic`, `Enable`, …), the log writers, `DescribeMenu`, `DeleteAll<T>`,
  Safe Mode.
* Generic code: `void Sync<T>(…)` calling `connection.LoadAll<T>()` is what the mapper is for.

**To check a conversion without a router**, run the old and the new call on a
[`TikFakeConnection`](Unit-testing-without-a-router) each and compare `SentCommands`: they are equal.

A node that has no `Save` or `Delete` is telling you the router has none: that call failed before, too.

## New in 5.1, nothing to migrate

- **[Typed filters](High-level-API-reading-data#filters)** on every load: `LoadList<T>(x => x.List == "blocked")`.
- **[76 more entities](Entity-reference)**: IPv6, [User Manager](User-Manager-with-TikLink), BGP, 802.1X, MACsec, VRF
  and more. A class you wrote for one of these menus keeps working.
- **[Scripts, backup, reboot](Entity-helpers#running-script-text-and-reading-its-output)**: `ExecuteScript`,
  `StartScript`, `RunScript`, `SaveBackup`, `Reboot`, `Shutdown`.
- **Typed streams for the commands** (`net10.0`): `PingStreamAsync`, `TorchStreamAsync`, `TracerouteStreamAsync` and the
  interface monitors.
- **[Monitors to a callback](Monitors-and-streaming#a-command-to-a-callback)** (after `5.1.0-alpha`), on every target
  framework: `PingMonitorAsync`, `InterfaceMonitorTrafficAsync`, …
- **[Torch with typed filters](Monitors-and-streaming#torch-with-filters)** (after `5.1.0-alpha`): `ToolTorchOptions`.
- **[Options for ping and traceroute](Entity-helpers#ping-and-traceroute-options)** (after `5.1.0-alpha`):
  `ToolPingOptions`, `ToolTracerouteOptions`.
- **`TikConnectionStringBuilder`** and the [Connection string builder](Connection-string-builder) app.

## Still stuck?

Open an issue on [GitHub](https://github.com/danikf/tik4net/issues) with the compiler error and the line it points at.
