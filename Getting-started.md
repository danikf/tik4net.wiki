# Getting started

A step-by-step first project: from an empty console app to reading and changing data on a real
MikroTik router. If you already know your way around .NET and just want the overview, jump to
[Library overview](How-to-use-tik4net-library) instead.

This tutorial uses **[TikLink](TikLink)**, the easiest way in: you write the menu path you know from the console or
WinBox — `/ip/firewall/address-list` is `connection.Link.Ip.Firewall.AddressList` — and IntelliSense offers the rest.
TikLink is new in **5.1 (in development)** and needs C# 14; under each step is the same call in the
[O/R mapper](High-level-API-with-O-R-mapper) form, which works on 5.0 and on any C# version. The low-level and
ADO.NET-like APIs are on the [CRUD examples for all APIs](CRUD-examples-for-all-APIs) page.

Everything below runs over the default binary API, but the same code runs unchanged over any of the
[11 transports](Connection-types-and-capabilities) — REST, SSH, Telnet, MAC-Telnet and WinBox included,
so you can use whichever way in your router already has enabled rather than reconfiguring it (the
MAC-layer ones do not even need the router to have an IP address).
Once the basics here work, the rest of the library is waiting: [change tracking](Change-tracking),
[Safe Mode](Safe-Mode), [async monitors](Monitors-and-streaming),
[tests without a router](Unit-testing-without-a-router), [MNDP discovery](MNDP) and an
[MCP server](MCP-server). None of it is in your way until you ask for it.

---

## 1. Create a project and add the package

```
dotnet new console -n MyTikApp
cd MyTikApp
dotnet add package tik4net
```

That single package contains everything this tutorial uses — TikLink, the O/R mapper under it, and the
low-level / ADO.NET-like APIs. You only need the other packages for specific scenarios:

| Package | When you need it |
|---|---|
| `tik4net` | everything above — typed entities + CRUD and the low-level API (**this tutorial**) |
| `tik4net.ssh` | the `Ssh` transport (separate because of the `Renci.SshNet` dependency) |
| `tik4net.testing` | unit tests without a live router (`TikFakeConnection`) |

> **C# 14 for TikLink:** the .NET 10 SDK creates `net10.0` projects, which have it. For an older target (`net8.0`,
> `net48`, …) add `<LangVersion>14</LangVersion>` to the project, or use the O/R mapper form shown under each step.

> The O/R mapper ships inside `tik4net` itself. If your project still references `tik4net.objects` or
> `tik4net.entities`, see [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0).

> **RouterOS setup:** the default `Api` transport needs the API service enabled on the router
> (`/ip/service` → `api`, TCP port 8728). It is enabled by default on most installs. The `Api`
> transport handles both the modern (RouterOS v6.43+) and legacy login automatically.

## 2. Open a connection

Everything starts from an `ITikConnection`, and
[`TikConnectionSetup`](Connecting-to-a-router) is
the entry point that creates one: it holds the router coordinates and every connection option, and opens
the transport you name. Build it once and keep it — the same setup opens as many connections as you like.
Always dispose the connection (`using`) so the socket and login session are released.

```cs
using tik4net;

const string Host = "192.168.88.1";
const string User = "admin";
const string Pass = "";   // your router password

var setup = new TikConnectionSetup(Host, User, Pass);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    ITikCommand cmd = connection.CreateCommand("/system/identity/print");
    Console.WriteLine("Connected to: " + cmd.ExecuteScalar());
}
```

Run it with `dotnet run`. If it prints your router's identity, the connection works.

> Want a different transport (REST, SSH, Telnet, WinBox…)? Only the `TikConnectionType` value
> changes — the rest of your code stays the same. See
> [Connection types & capabilities](Connection-types-and-capabilities).

## 3. Read typed data

Instead of parsing raw output, walk to the menu and load its rows — `/interface` is `connection.Link.Interface`:

```cs
using tik4net;
using tik4net.Link;
using tik4net.Objects.Interface;

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    foreach (Interface iface in connection.Link.Interface.LoadAll())
        Console.WriteLine($"{iface.Name}\t{iface.Type}\trunning={iface.Running}");
}
```

With the O/R mapper: `connection.LoadAll<Interface>()` (`using tik4net.Objects;`).

Each row is an entity class (`Interface`, `FirewallFilter`, `QueueTree`, …) with a property per field. See the **[entity reference](Entity-reference)** for every covered menu and their class
names, [what an entity is](High-level-API-with-O-R-mapper#what-an-entity-is) for how the mapping works, or
[custom entities](High-level-API-custom-entities) to map a path that isn't covered yet.

## 4. Filter the data

Give `LoadList` a condition; the router does the filtering and sends back only the matching rows:

```cs
using tik4net.Link;

// Only firewall address-list entries on the "blocked" list
var blocked = connection.Link.Ip.Firewall.AddressList.LoadList(a => a.List == "blocked");

foreach (var item in blocked)
    Console.WriteLine(item.Address);
```

With the O/R mapper: `connection.LoadList<FirewallAddressList>(a => a.List == "blocked")`. What a condition may say:
[Reading data — filters](High-level-API-reading-data#filters).

## 5. Create, update, delete (CRUD)

```cs
using tik4net;
using tik4net.Link;
using tik4net.Objects.Ip.Firewall;

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    // CREATE
    var fwListItem = new FirewallAddressList
    {
        Address = "10.20.30.40",
        List = "blocked",
        Comment = "added by tik4net",
    };
    connection.Link.Ip.Firewall.AddressList.Save(fwListItem);     // INSERT — fills fwListItem.Id
    Console.WriteLine("Created id " + fwListItem.Id);

    // UPDATE — Save() on an entity that already has an Id performs an update
    fwListItem.Comment = "updated by tik4net";
    connection.Link.Ip.Firewall.AddressList.Save(fwListItem);     // sends only changed fields (change tracking)

    // DELETE
    connection.Link.Ip.Firewall.AddressList.Delete(fwListItem);
}
```

With the O/R mapper: `connection.Save(fwListItem)` and `connection.Delete(fwListItem)` (`using tik4net.Objects;`).

`Save` decides insert vs. update from whether the entity has an `Id`. An update sends
**only the fields that changed** since load, and a no-op `Save` skips the API call entirely
(see [Change tracking](Change-tracking)).

> **Making risky changes?** Wrap them in [Safe Mode](Safe-Mode) so RouterOS rolls everything back if
> your connection drops before you commit — your protection against locking yourself out.

## 6. Where to go next

* [TikLink](TikLink) — the rest of what a menu can do: settings menus, rule order, ping, torch, monitors.
* [Library overview](How-to-use-tik4net-library) — the three API levels, transports and capabilities.
* [High-level API with O/R mapper](High-level-API-with-O-R-mapper) — the full typed API under TikLink.
* [Connecting to a router](Connecting-to-a-router) — options, connection strings, other transports.
* [Monitors and streaming](Monitors-and-streaming) — torch, ping, listen.
* [Exception handling](Exception-handling) — the error model.
* [Unit testing without a router](Unit-testing-without-a-router) — `TikFakeConnection`.

## Using from VB.NET

The library works from any .NET language. VB.NET has no extension properties, so it uses the O/R mapper form rather
than TikLink. The same first program in VB.NET:

```vb
Imports tik4net
Imports tik4net.Objects
Imports tik4net.Objects.Ip.Firewall

Module Program
    Sub Main()
        Dim setup As New TikConnectionSetup("192.168.88.1", "admin", "")

        Using connection As ITikConnection = setup.Create(TikConnectionType.Api)
            Console.WriteLine("Identity: " & connection.CreateCommand("/system/identity/print").ExecuteScalar())

            ' Adds an entry to the address list "blocked"; remove it with /ip firewall address-list remove [find list=blocked]
            connection.Save(New FirewallAddressList() With {
                .Address = "10.20.30.40",
                .List = "blocked",
                .Comment = "tik4net quick start"
            })

            For Each entry As FirewallAddressList In connection.LoadList(Of FirewallAddressList)(connection.CreateParameter("list", "blocked"))
                Console.WriteLine(entry.Address)
            Next
        End Using
    End Sub
End Module
```
