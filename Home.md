# tik4net

**tik4net** is a .NET library for talking to MikroTik RouterOS devices. It scales from raw API access up
to a fully typed O/R mapper, all behind one `ITikConnection` interface. Tested and debugged against
**RouterOS 7.24.5** — every transport is verified against a live router on that version — and also tested on
RouterOS 7.21.5 and 6.49.13 ([RouterOS versions](RouterOS-versions)).

**Three lines get you connected** ([quick start](#quick-start--read-the-router-identity)), and the same
three lines reach the router over any of **[11 transports](Connection-types-and-capabilities)** — the
binary API, REST, Telnet, SSH, the WinBox channel, and the MAC-layer variants that need no IP address on
the router at all. **You pick the way in that the router already has enabled**, instead of reconfiguring
it first; switching is one enum value and the rest of your code is untouched. (tik4net is the only .NET
library that speaks **MAC-Telnet** and the **WinBox** protocols.)

**You also pick the level you work at**, and the three
[levels](#choosing-the-three-api-levels) share one connection, so you can drop a level for a single call
without leaving the model: raw sentences in [the transport's own language](Low-level-API), an
[ADO.NET-shaped](ADO.NET-like-API) command/parameter API, or a
[typed O/R mapper](High-level-API-with-O-R-mapper) over **[169 RouterOS menus](Entity-reference)**. Even at the
lowest level the library still does the dirty work — response parsing, terminal and paging behaviour,
quoting, both API login handshakes, tagging replies back to their caller, uniform error semantics — and
what a transport can do is answered by
**[its own typed interface](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first)** — a `Rest`
connection has no `SafeModeTake` to call, so the mistake is a compile error rather than a runtime one,
with [capability flags](Connection-types-and-capabilities#capabilities) for what depends on the router
itself. Around that:
[change tracking](Change-tracking), [Safe Mode](Safe-Mode),
[streaming and async monitors](High-level-API-advanced#asynchronous-loading),
[unit tests without a router](Unit-testing-without-a-router), [MNDP discovery](MNDP) and an
[MCP server](MCP-server). You pay for none of it to print the router's identity.

> **Upgrading from 3.x?** 4.0 flips two connection defaults (`AllowInvalidCertificate`,
> `SendTagWithSyncCommand`), makes entity properties nullable and merges the `tik4net.objects`
> package into `tik4net` — see [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0).

---

## Install

```
dotnet add package tik4net            # low-level API + high-level O/R mapper — start here
dotnet add package tik4net.testing    # unit-testing support (TikFakeConnection)
dotnet add package tik4net.ssh        # SSH transport — separate package because of Renci.SshNet
```

> **Coming from 3.x?** The O/R mapper ships inside `tik4net` — remove any separate `tik4net.objects`
> reference. See [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0).

> **Want the guided version?** [**Getting started**](Getting-started) is the same ground as this page
> but step by step — empty console app to reading and writing router data, with what each piece is for.
> The rest of this page is the tour.

## Quick start — read the router identity

The simplest possible program: open a connection and print one value.

```cs
using tik4net;

// TikConnectionSetup is the entry point: it carries every option and opens the transport you name.
// TikConnectionType.Api works for the old and the new (v6.43+) login alike.
var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
  ITikCommand cmd = connection.CreateCommand("/system/identity/print");
  Console.WriteLine(cmd.ExecuteScalar());
}
```

Swap `TikConnectionType.Api` for `Rest`, `Ssh`, `Telnet`, `MacTelnet` or one of the WinBox types and
nothing else in your code changes.

## Choosing the three API levels

That was the middle one. All three run on the same open connection, so this is not a decision you have
to get right up front — you can drop a level for a single call and carry on.

* **[High-level O/R mapper](High-level-API-with-O-R-mapper)** (_recommended_) — typed entities
  (`QueueTree`, `FirewallFilter`, …) with full CRUD. **Start here**; the samples below use it.
* **[ADO.NET-like API](ADO.NET-like-API)** — `ITikCommand` with parameters, scalars and lists, shaped
  like the database API you already know. The quick start above is this level.
* **[Low-level API](Low-level-API)** — write the command in the transport's own language and read the
  raw response sentences, the way simpler MikroTik libraries work.

A CLI connection takes commands in either dialect: the API one, translated for you, or the router's own
**[native CLI syntax](CLI-raw-commands)**, sent unchanged — scripting, `/export` and anything you would type at
the terminal. WinBox native can likewise be addressed by
**[the names the WinBox screen shows](WinBox-Native-GUI-syntax)** (experimental).

[How to use tik4net](How-to-use-tik4net-library) walks through the choice in more detail;
[CRUD examples for all APIs](CRUD-examples-for-all-APIs) writes the same four operations at all three.

## Read a list of typed entities (high-level API)

The recommended way to read/write data is the strongly-typed O/R mapper.

```cs
using tik4net;
using tik4net.Objects;

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
  foreach (var log in connection.LoadAll<Log>())
    Console.WriteLine("{0}[{1}]: {2}", log.Time, log.Topics, log.Message);
}
```

## Create / update / delete (CRUD)

```cs
// Create an address-list item via the high-level API
using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
  var newAddressList = new FirewallAddressList()
  {
    Address = ipAddress,
    List = listName,
  };
  connection.Save(newAddressList);
  Console.WriteLine("Created item with id {0}", newAddressList.Id);
}
```

The same thing with the **low-level** and **ADO.NET-like** APIs, plus update/delete for all three levels,
is on the [CRUD examples for all APIs](CRUD-examples-for-all-APIs) page.

> ### 📋 [One task on every transport and API level](One-task-on-every-transport-and-API-level)
>
> **The same task written at all three API levels, and run over every one of the 11 transports** — find a
> row, keep its `.id`, write back. **29 complete, copy-and-run programs**, one per tab: each states what it
> needs enabled on the router, what goes in, what comes out and what to watch out for on that transport.
> (29 rather than 33: the low level does not exist on REST or native WinBox, and those four tabs say why.)
>
> Start here if you want a program you can paste and run rather than a snippet to assemble.

## Asynchronous / streaming commands (e.g. torch)

```cs
using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
  ITikCommand torch = connection.LoadWithCallback<ToolTorch>(
    torchItem => Console.WriteLine(torchItem.ToString()),
    error => Console.WriteLine(error.ToString()),
    connection.CreateParameter("interface", interfaceName),
    connection.CreateParameter("port", "any"),
    connection.CreateParameter("src-address", "0.0.0.0/0"),
    connection.CreateParameter("dst-address", "0.0.0.0/0"));

  Console.ReadLine();
  torch.Cancel();
}
```

---

## Where to go next

* **Brand new?** [Getting started](Getting-started) — a step-by-step first project (NuGet → connect → CRUD).
* **New here?** [How to use tik4net](How-to-use-tik4net-library) — picks the right API level for you.
* **Coming from 3.x?** [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0) — package changes, two flipped defaults, nullable entity properties. Or hand it to an AI agent: [ready-to-paste upgrade prompt](Upgrading-from-3.x-to-4.0-with-an-AI-agent).
* [CRUD examples for all APIs](CRUD-examples-for-all-APIs) — the same operations across all three API levels.
* **[One task on every transport and API level](One-task-on-every-transport-and-API-level)** — 29 complete, copy-and-run programs: one task × three API levels × 11 transports, each with its router prerequisites and what actually differs.
* [High-level API with O/R mapper](High-level-API-with-O-R-mapper) (_recommended_) — strongly-typed entities.
* [ADO.NET-like API](ADO.NET-like-API) — commands, parameters, scalars/lists.
* [Low-level API](Low-level-API) — raw sentences, like other MikroTik libraries.
* [VisualBasic example](VB-trivial-example) · [Exception handling](Exception-handling) · [API login versions](login-versions) · [History / changelog](History)
* [Unit testing without a router](Unit-testing-without-a-router) — `TikFakeConnection`, tests with no hardware.
* [Communication debugging](Communication-debugging) — protocol words and raw wire bytes.

## What's new

**5.0** — prerelease, `5.0.0-alpha` on NuGet ([Upgrading from 4.x](Upgrading-from-4.x-to-5.0)):
* **[RoMON](RoMON-connection)** — reach a router you have no IP route to, through a neighbouring router, over Telnet,
  SSH, MAC-Telnet or any WinBox transport; RoMON discover and ping included
* **One codebase from RouterOS 6.49 to 7.24** — the same entities read and write correctly on each version, tested on
  7.24.5, 7.21.5 and 6.49.13 ([RouterOS versions](RouterOS-versions))
* **[TikField](TikField)** — a property knows whether the router printed the field; it never invents a default, and a
  value from a newer RouterOS does not break the read
* **[Ask the router what a menu takes](RouterOS-versions#asking-the-router-what-a-menu-takes)** — `DescribeMenu` lists a
  menu's sub-menus and commands, the arguments each command takes, the fields it reads and can clear, the words an
  argument accepts and the router's description of each, from the router's own grammar
* **[Connection string](Connection-types-and-capabilities#from-a-connection-string)** — `TikConnectionSetup.FromConnectionString`: the router, the
  credentials and the transport come from config, not code
* **[Negated matchers](TikField#negated-matchers)** — `src-address=!10.0.0.0/8` reads as a negated `10.0.0.0/8`,
  not as a string starting with `!`
* **[Value lists](TikField#value-lists-tikvaluelistt)** — a field of several values (`dst-port=22,8291`,
  `connection-state`, `tcp-flags=syn,!ack`, DNS servers) is a typed, immutable list, each item with its own `!` where
  the router takes one
* **[Compile-time checks for `TikField` and lists](TikField#pitfalls)** — warning TIK001 flags
  `object.Equals("x", rule.Comment)` and its kin, which are never equal, TIK002 `Assert.IsNull(rule.Comment)`,
  which is never null, both with a fix to `.Value`, and TIK003 a list item containing `,`
  (`new TikValueList<string>("a,b")`), with a fix to one argument per item
* **[SSH private-key login](SSH-connection#authentication)** — `SshPrivateKey` logs in with a key instead of a password
* **[List sync with the fewest moves](TikListMerge)** — merge and `SaveListDifferences` reorder firewall rules with
  minimal moves, sync and async
* **[Filtered CLI reads run on the router](Command-translation-on-non-API-transports#read-runprint)** — the filter goes
  into the command instead of the whole table coming back
* **[Upgrade with an AI agent](Upgrading-from-4.x-to-5.0-with-an-AI-agent)** — a ready-to-paste prompt that does the
  4.x → 5.0 migration

**4.0** — the current release ([Upgrading from 3.x](Upgrading-from-3.x-to-4.0)):
* **[Eleven ways into the router, one contract](Connection-types-and-capabilities)** — API and API-SSL, REST, Telnet,
  SSH, MAC-Telnet and WinBox (terminal or native); switching transport is one enum value
* **Manage a router that has no IP address** — MAC-Telnet and WinBox over the MAC layer, found by [MNDP](MNDP)
  discovery; the only .NET library that speaks MAC-Telnet and the WinBox protocols
* **[Safe Mode](Safe-Mode)** — take, release, unroll, and automatic rollback when the connection drops
* **[MCP server](MCP-server)** — an AI assistant drives a router over any transport, with a raw protocol trace
* **[Change tracking](Change-tracking)** — `Save` sends only the fields you changed; a save with no changes sends nothing
* **[Fail-closed capabilities and typed per-transport interfaces](Connection-types-and-capabilities)** — a transport's
  limits are compile errors or clear refusals, never quiet wrong behaviour
* **[Streaming and async](High-level-API-advanced#asynchronous-loading)** — `IAsyncEnumerable` reads and parallel
  commands such as torch, with in-flight cancellation
* **`TikConnectionSetup`, one entry point** — for `netstandard2.0` and `net8.0`, with nullable annotations
* **[Upgrade with an AI agent](Upgrading-from-3.x-to-4.0-with-an-AI-agent)** — a ready-to-paste prompt that does the
  3.x → 4.0 migration

Every change, version by version: [History](History).

## Features

* Easy to [use](How-to-use-tik4net-library) — a few lines of code
* [R/W access](High-level-API-CRUD) and [reading data](High-level-API-reading-data)
* Support for [parallel async commands](High-level-API-advanced#asynchronous-loading) (like torch)
* **`ITikConnection`** as the single unified entry point to the router — plus a **[typed interface per transport](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first)** (`ITikApiConnection`, `ITikCliConnection`, `ITikRestConnection`, …), so a transport's limits are compile errors rather than surprises
* [Low-level API](Low-level-API) like other simple MikroTik API libraries
* [ADO.NET-like](ADO.NET-like-API) strongly-typed API (connection, commands, parameters)
* [High-level O/R-mapper-like API](High-level-API-with-O-R-mapper)
  1. Strongly-typed [objects for MikroTik entities](High-level-API-entities) (QueueTree, FirewallMangle, …) — **[169 menus covered](Entity-reference)**, with [typed value types](Entity-value-types) and [non-CRUD helpers](Entity-helpers)
  2. Support for [ordering lists](High-level-API-CRUD#move) of entities on the router
  3. Support for [merging collections](TikListMerge) with the state on the router (prepare the expected state, only the necessary operations are performed)
* [Unit-testing support](Unit-testing-without-a-router) via `tik4net.testing` — `TikFakeConnection` tests all API levels without a live router
* [Change tracking](Change-tracking) — `Save` diffs against the load-time snapshot and sends only changed fields; no-op saves skip the API call entirely
* [Safe Mode](Safe-Mode) — `SafeModeTake()` / `SafeModeRelease()` / `SafeModeUnroll()` with automatic rollback-on-disconnect (lockout protection)
* [MCP server](MCP-server) — run any command over any transport from an AI assistant (Claude Code/Desktop), with per-transport RAW protocol trace
* **[tik4mcp](https://github.com/danikf/tik4mcp)** — standalone admin-grade MikroTik MCP server built on tik4net; multi-router inventory, RBAC, guardrails, and a production-oriented toolset for AI-assisted network management
* Clean design, clear, well-documented code

## Connection transports

All transports sit behind the same `ITikConnection` interface — see
[connection types & capabilities](Connection-types-and-capabilities) for the full capability matrix, and
[how `ExecuteXxx` is translated per transport](Command-translation-on-non-API-transports).

| Transport | |
|---|---|
| [`Api`](How-to-use-tik4net-library) / [`ApiSsl`](SSL-connection) | binary MikroTik API protocol, TCP 8728 / 8729 — the reference transport, with the full feature set |
| [`Rest`](REST-connection) / `RestSsl` | HTTP REST API (RouterOS 7.1+), TCP 80 / 443 — stateless, so no Safe Mode |
| [`Telnet`](Telnet-connection) | plain-text CLI, TCP 23 |
| [`Ssh`](SSH-connection) | encrypted CLI over an SSH shell, TCP 22 — separate `tik4net.ssh` package |
| [`MacTelnet`](MAC-Telnet-connection) | Layer-2 CLI, UDP 20561 — no IP route needed (EC-SRP5 auth) |
| [`WinboxCli`](WinBox-CLI-connection) | encrypted CLI over the WinBox channel, TCP 8291 — EC-SRP5 + AES, no certificates |
| [`WinboxCliMac`](WinBox-CLI-MAC-connection) | the same encrypted WinBox CLI over the MAC layer, UDP 20561 |
| [`WinboxNative`](WinBox-Native-connection) ⚠️ | structured CRUD via native WinBox M2 calls, TCP 8291 — no terminal |
| [`WinboxNativeMac`](WinBox-Native-MAC-connection) ⚠️ | the same native M2 CRUD over the MAC layer, UDP 20561 |

⚠️ The two **native WinBox** transports are **experimental**: they address every field by number and the
name mapping is reconstructed from the router's own catalog rather than from a published contract. For
production work over the WinBox channel prefer [`WinboxCli`](WinBox-CLI-connection) / [`WinboxCliMac`](WinBox-CLI-MAC-connection),
which drive the router's own CLI and need no mapping at all.

---

For the MikroTik protocol itself, see the
[MikroTik API manual](https://help.mikrotik.com/docs/display/ROS/API).
