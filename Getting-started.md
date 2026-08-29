# Getting started

A step-by-step first project: from an empty console app to reading and changing data on a real
MikroTik router. If you already know your way around .NET and just want the API overview, jump to
[How to use tik4net](How-to-use-tik4net-library) instead.

This tutorial uses the **high-level O/R mapper** (the recommended API). The same operations in the
low-level and ADO.NET-like APIs are on the [CRUD examples for all APIs](CRUD-examples-for-all-APIs) page.

Everything below runs over the default binary API, but the same code runs unchanged over any of the
[11 transports](Connection-types-and-capabilities) — REST, SSH, Telnet, MAC-Telnet and WinBox included,
so you can use whichever way in your router already has enabled rather than reconfiguring it (the
MAC-layer ones do not even need the router to have an IP address).
Once the basics here work, the rest of the library is waiting: [change tracking](Change-tracking),
[Safe Mode](Safe-Mode), [async monitors](High-level-API-advanced#asynchronous-loading),
[tests without a router](Unit-testing-without-a-router), [MNDP discovery](MNDP) and an
[MCP server](MCP-server). None of it is in your way until you ask for it.

---

## 1. Create a project and add the package

```
dotnet new console -n MyTikApp
cd MyTikApp
dotnet add package tik4net
```

That single package contains both APIs — the low-level / ADO.NET-like one and the high-level O/R
mapper used in this tutorial. You only need the other packages for specific scenarios:

| Package | When you need it |
|---|---|
| `tik4net` | everything above — typed entities + CRUD and the low-level API (**this tutorial**) |
| `tik4net.ssh` | the `Ssh` transport (separate because of the `Renci.SshNet` dependency) |
| `tik4net.testing` | unit tests without a live router (`TikFakeConnection`) |

> The O/R mapper ships inside `tik4net` itself. If your project still references `tik4net.objects` or
> `tik4net.entities`, see [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0).

> **RouterOS setup:** the default `Api` transport needs the API service enabled on the router
> (`/ip/service` → `api`, TCP port 8728). It is enabled by default on most installs. The `Api`
> transport handles both the modern (RouterOS v6.43+) and legacy login automatically.

## 2. Open a connection

Everything starts from an `ITikConnection`. `ConnectionFactory` (below) is the shortest way to open one
with defaults; once you need to set a timeout, an encoding, or anything else, switch to
[`TikConnectionSetup`](Connection-types-and-capabilities#configuring-a-connection-tikconnectionsetup),
the preferred entry point. Always dispose the connection (`using`) so the socket and login session are
released.

```cs
using tik4net;

const string Host = "192.168.88.1";
const string User = "admin";
const string Pass = "";   // your router password

using (ITikConnection connection = ConnectionFactory.OpenConnection(TikConnectionType.Api, Host, User, Pass))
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

Instead of parsing raw output, load strongly-typed entities with `LoadAll<T>()`:

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Interface;

using (ITikConnection connection = ConnectionFactory.OpenConnection(TikConnectionType.Api, Host, User, Pass))
{
    foreach (Interface iface in connection.LoadAll<Interface>())
        Console.WriteLine($"{iface.Name}\t{iface.Type}\trunning={iface.Running}");
}
```

Each entity class (`Interface`, `FirewallFilter`, `QueueTree`, …) maps to a RouterOS path and its
fields. See the **[entity reference](Entity-reference)** for all 169 covered menus and their class
names, [High-level API entities](High-level-API-entities) for how the mapping works, or
[custom entities](High-level-API-custom-entities) to map a path that isn't covered yet.

## 4. Filter the data

Use `LoadList<T>()` with query parameters to let the router do the filtering:

```cs
using tik4net.Objects.Ip.Firewall;

// Only firewall address-list entries on the "blocked" list
var blocked = connection.LoadList<FirewallAddressList>(
    connection.CreateParameter("list", "blocked"));

foreach (var item in blocked)
    Console.WriteLine(item.Address);
```

## 5. Create, update, delete (CRUD)

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Ip.Firewall;

using (ITikConnection connection = ConnectionFactory.OpenConnection(TikConnectionType.Api, Host, User, Pass))
{
    // CREATE
    var entry = new FirewallAddressList
    {
        Address = "10.20.30.40",
        List = "blocked",
        Comment = "added by tik4net",
    };
    connection.Save(entry);                       // INSERT — fills entry.Id
    Console.WriteLine("Created id " + entry.Id);

    // UPDATE — Save() on an entity that already has an Id performs an update
    entry.Comment = "updated by tik4net";
    connection.Save(entry);                        // sends only changed fields (change tracking)

    // DELETE
    connection.Delete(entry);
}
```

`Save<T>()` decides insert vs. update from whether the entity has an `Id`. An update sends
**only the fields that changed** since load, and a no-op `Save` skips the API call entirely
(see [Change tracking](Change-tracking)).

> **Making risky changes?** Wrap them in [Safe Mode](Safe-Mode) so RouterOS rolls everything back if
> your connection drops before you commit — your protection against locking yourself out.

## 6. Where to go next

* [High-level API with O/R mapper](High-level-API-with-O-R-mapper) — the full typed API.
* [CRUD examples for all APIs](CRUD-examples-for-all-APIs) — the same operations at all three API levels.
* [High-level API advanced](High-level-API-advanced) — async/streaming commands (torch), ordered lists,
  [list merging](TikListMerge).
* [Connection types & capabilities](Connection-types-and-capabilities) — pick a transport (REST, SSH,
  WinBox, MAC-Telnet…) and see what each one supports.
* [Exception handling](Exception-handling) — the error model and exception tree.
* [Unit testing without a router](Unit-testing-without-a-router) — `tik4net.testing` and `TikFakeConnection`.
* [Communication debugging](Communication-debugging) — protocol and wire tracing.
