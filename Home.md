# tik4net

**tik4net** is a .NET library for MikroTik RouterOS. One connection contract covers **11 transports** — the binary
API, REST, Telnet, SSH, the WinBox channel, and MAC-layer variants that need no IP address on the router — so you use
whatever the router already has enabled, and switching is one enum value. On top of it you choose your level: raw
sentences, an ADO.NET-like command API, or a typed O/R mapper over **240+ RouterOS menus**, all on the same
connection. In 5.1 the mapper also gets the router's menu tree as typed properties: [TikLink](TikLink),
`connection.Link.Ip.Firewall.Filter`. Tested on RouterOS 7.25.3, 7.21.5 and 6.49.21 ([RouterOS versions](RouterOS-versions)).

## Install

```
dotnet add package tik4net            # the library: every transport but SSH, all three API levels
dotnet add package tik4net.ssh        # the SSH transport
dotnet add package tik4net.testing    # TikFakeConnection — unit tests without a router
```

## Quick start

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Ip.Firewall;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (ITikConnection connection = setup.Create(TikConnectionType.Api))   // or Rest, Ssh, MacTelnet, WinboxCli, …
{
    Console.WriteLine(connection.CreateCommand("/system/identity/print").ExecuteScalar());

    // Adds an entry to the address list "blocked"; remove it with /ip firewall address-list remove [find list=blocked]
    connection.Save(new FirewallAddressList { Address = "10.20.30.40", List = "blocked", Comment = "tik4net quick start" });

    foreach (var entry in connection.LoadList<FirewallAddressList>(connection.CreateParameter("list", "blocked")))
        Console.WriteLine(entry.Address);
}
```

Step by step, from an empty project: [Getting started](Getting-started).

## I want to…

| … | Read |
|---|---|
| understand how the library fits together | [Library overview](How-to-use-tik4net-library) |
| connect with options, a connection string, another transport | [Connecting to a router](Connecting-to-a-router) · [Connection string builder](Connection-string-builder) · [Transports & capabilities](Connection-types-and-capabilities) |
| reach a router with no IP address, or behind another router | [MAC-layer transports](MAC-layer-transports) · [RoMON](RoMON-connection) · [MNDP](MNDP) |
| read and write typed entities | [O/R mapper](High-level-API-with-O-R-mapper) · [TikLink](TikLink) · [Entity reference](Entity-reference) |
| send a command no entity covers, or the console's own syntax | [ADO.NET-like API](ADO.NET-like-API) · [Low-level API](Low-level-API) · [CLI raw commands](CLI-raw-commands) |
| keep a list on the router in sync with mine | [List merge](TikListMerge) |
| run ping, torch or a change listener | [Monitors and streaming](Monitors-and-streaming) · [TikLink commands](TikLink#run-a-command) |
| make risky changes without locking myself out | [Safe Mode](Safe-Mode) |
| write async code with cancellation | [Async and cancellation](Async-and-cancellation) |
| handle errors | [Exception handling](Exception-handling) |
| test my code without a router | [Unit testing without a router](Unit-testing-without-a-router) |
| see what goes over the wire | [Communication debugging](Communication-debugging) · [MCP server](MCP-server) |
| upgrade from an older version | [Upgrading from 5.0 to 5.1](Upgrading-from-5.0-to-5.1) · [from 4.x to 5.0](Upgrading-from-4.x-to-5.0) · [from 3.x to 4.0](Upgrading-from-3.x-to-4.0) |

All pages are in the sidebar; the same three API levels side by side are on
[CRUD examples for all APIs](CRUD-examples-for-all-APIs).

## What's new

**5.1** — in development; `5.1.0-alpha` is the current prerelease ([what changed](History#510-alpha-2026-12), [Upgrading from 5.0](Upgrading-from-5.0-to-5.1)):
* [Typed filters](High-level-API-reading-data#filters) — `LoadList<T>(x => x.List == "blocked" && x.Disabled == false)`, filtered on the router
* [TikLink](TikLink) — `connection.Link.Ip.Firewall.Filter.LoadAll()`, `connection.Link.Tool.Ping.Execute(…)`: the router's menus and commands as typed properties
* [New entities](Entity-reference) — IPv6 (addresses, routes, firewall, DHCPv6, ND), [User Manager](User-Manager-with-TikLink), BGP templates, sessions and VPN, 802.1X, MACsec, VRF, SMB, TFTP, Kid Control, the IPv6 tunnels, disks, SMS and MQTT brokers — about 70 menus more
* [Commands with no entity](Entity-helpers#running-script-text-and-reading-its-output) — `connection.ExecuteScript(":put …")` returns a script's output; `RunScript(name)`, `SaveBackup(name)`, `Reboot()`, `Shutdown()`
* [Connection string builder](Connection-string-builder) — a desktop app (Windows, Linux, macOS) that composes a connection string by clicking, finds the router by MNDP and tests the connection
* [Upgrade with an AI agent](Upgrading-from-5.0-to-5.1-with-an-AI-agent) — a ready-to-paste prompt, with an optional part that moves your code to TikLink

**5.0** — the current release ([Upgrading from 4.x](Upgrading-from-4.x-to-5.0)):
* [RoMON](RoMON-connection) — reach a router through a neighbouring one, over any CLI or WinBox transport
* One codebase from RouterOS 6.49 to 7.25 — [RouterOS versions](RouterOS-versions)
* [TikField](TikField) — a property knows whether the router printed the field, and never invents a default
* [Describing menus](Describing-menus) — `DescribeMenu` asks the router which commands, arguments and values a menu takes
* [Connection string](Connecting-to-a-router#from-a-connection-string) — router, credentials and transport from configuration
* [Passwords out of config files](Connecting-to-a-router#keeping-the-password-out-of-the-configuration) — `password=dpapi:…`, `env:…` or `file:…` instead of the password
* [Negated matchers](Value-lists-and-negated-matchers#negated-matchers) and [value lists](Value-lists-and-negated-matchers#value-lists-tikvaluelistt) — `src-address=!10.0.0.0/8`, `dst-port=22,8291` as typed values
* [Compile-time checks](TikField#pitfalls) — analyzers TIK001–TIK003 catch `TikField` comparisons that can never match, and [TIK004](High-level-API-custom-entities#compile-time-check-tik004) a mapper call with a class that is not an entity
* [SSH private-key login](SSH-connection#authentication)
* [List sync with the fewest moves](TikListMerge) — ordered menus reordered with minimal moves
* [Filtered CLI reads run on the router](CLI-transports#same-code-as-over-the-api)
* [Upgrade with an AI agent](Upgrading-from-4.x-to-5.0-with-an-AI-agent) — a ready-to-paste migration prompt

**4.0** — the previous release, still serviced as 4.0.x ([Upgrading from 3.x](Upgrading-from-3.x-to-4.0)):
* [Eleven transports, one contract](Connection-types-and-capabilities), including the MAC-layer ones found by [MNDP](MNDP)
* [Safe Mode](Safe-Mode) with automatic rollback · [Change tracking](Change-tracking) — `Save` sends only what changed
* [Typed per-transport interfaces and fail-closed capabilities](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first)
* [Async and cancellation](Async-and-cancellation) · [Monitors and streaming](Monitors-and-streaming), `IAsyncEnumerable` reads on `net10.0`
* [MCP server](MCP-server) · [Upgrade with an AI agent](Upgrading-from-3.x-to-4.0-with-an-AI-agent)

Every change, version by version: [History](History).
