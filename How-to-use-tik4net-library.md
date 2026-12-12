# Library overview

How tik4net is put together, in five ideas: a connection, a transport behind it, three API levels on top of
it, typed entities, and capabilities. Read it once you have [something running](Getting-started) and want to
know where everything is.

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Ip;

var setup = new TikConnectionSetup(HOST, USER, PASS);                   // where, who, which options
using ITikConnection connection = setup.Create(TikConnectionType.Api);   // which transport

var addresses = connection.LoadAll<IpAddress>();                         // typed entities
string identity = connection.CreateCommand("/system/identity/print").ExecuteScalar();   // a command
```

## 1. One connection

Everything goes through an `ITikConnection`, created by `TikConnectionSetup`. Build the setup once, open
connections from it, reuse a connection for many commands, dispose it when done.
→ [Connecting to a router](Connecting-to-a-router)

## 2. Any transport behind it

The same connection contract runs over 11 transports: the binary API, REST, Telnet, SSH, the WinBox channel,
and MAC-layer variants that need no IP address on the router. Changing transport is one enum value; the rest of
the code stays the same.
→ [Connection types & capabilities](Connection-types-and-capabilities)

## 3. Three API levels, on the same connection

| Level | You write | Portable across transports | Use for |
|---|---|---|---|
| [O/R mapper](High-level-API-with-O-R-mapper) (recommended) | `connection.LoadAll<IpAddress>()`, `Save(entity)` | yes | almost everything |
| [TikLink](TikLink) *(5.1, in development)* | `connection.Link.Ip.Address.LoadAll()`, `connection.Link.Tool.Ping.Execute(…)` | yes | the same, by the router's menu path; commands |
| [ADO.NET-like](ADO.NET-like-API) | `CreateCommand("/ip/address/print")`, parameters, `ExecuteList()` | yes | menus without an entity, actions |
| [Low-level](Low-level-API) | `CallCommandSync(...)` in the transport's own language | no | scripting, `/export`, anything the others cannot express |

The top level has two forms. The O/R mapper names an entity type (`LoadAll<IpAddress>()`); TikLink names the menu
(`connection.Link.Ip.Address`), so IntelliSense shows the router's menu tree, each menu offers only the verbs the
router allows there, and commands such as ping and torch have typed `Execute` verbs. Both send the same commands, and
TikLink needs C# 14.

The levels are not exclusive — work in entities and drop to a command for the one call the mapper cannot
express. Whichever you use, the library still parses the responses, handles both API logins, terminal paging
and quoting, routes replies to the right caller, and raises one [exception tree](Exception-handling) on every
transport. Side by side: [CRUD examples for all APIs](CRUD-examples-for-all-APIs).

## 4. Typed entities

An entity class per RouterOS menu, a property per field. Each property is a [`TikField<T>`](TikField): it says
whether the router printed the field, never invents a default, and does not break when a newer RouterOS prints
a value it does not know. `Save` sends only what you changed ([Change tracking](Change-tracking)).
→ [Entity reference](Entity-reference) · [Custom entities](High-level-API-custom-entities)

## 5. Capabilities — what a transport can do

Not every transport can do everything; the API can, the others lack some features (streaming, Safe Mode on
REST, …). Two ways to find out, before anything goes wrong:

* **The compiler** — a typed factory returns the transport's own interface, which has only what it supports:
  `setup.CreateRestConnection().SafeModeTake()` does not compile.
* **At run time** — `connection.Supports(TikConnectionCapability.SafeMode)`; a feature the transport lacks
  throws `TikConnectionCapabilityNotSupportedException` instead of misbehaving.

→ [Connection types & capabilities](Connection-types-and-capabilities#capabilities)

## Around the core

* [Safe Mode](Safe-Mode) — changes the router rolls back if your connection drops
* [Async and cancellation](Async-and-cancellation) · [Monitors and streaming](Monitors-and-streaming)
* [Threading and concurrency](Threading-and-concurrency) — one connection, several threads
* [List merge](TikListMerge) — make a router match a desired list
* [Describing menus](Describing-menus) and [RouterOS versions](RouterOS-versions)
* [Unit testing without a router](Unit-testing-without-a-router) · [Communication debugging](Communication-debugging)
* [MNDP](MNDP) — find routers on the segment · [MCP server](MCP-server) — drive a router from an AI assistant
