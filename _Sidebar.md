### [tik4net](Home)

**Start here**
* [Getting started](Getting-started) — first project
* [Which API level?](How-to-use-tik4net-library)
* [One task, every transport & level](One-task-on-every-transport-and-API-level) — 29 runnable programs
* [CRUD examples, all levels](CRUD-examples-for-all-APIs)
* [Upgrading from 3.x](Upgrading-from-3.x-to-4.0) · [with an AI agent](Upgrading-from-3.x-to-4.0-with-an-AI-agent)
* [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0) · [with an AI agent](Upgrading-from-4.x-to-5.0-with-an-AI-agent) — prerelease

**API levels**
* [High-level — O/R mapper](High-level-API-with-O-R-mapper)
  * [Reading data](High-level-API-reading-data)
  * [CRUD](High-level-API-CRUD) · [async CRUD](High-level-API-async-CRUD)
  * [Advanced](High-level-API-advanced) — streaming, ordering
  * [Change tracking](Change-tracking)
  * [List merging](TikListMerge)
* [ADO.NET-like](ADO.NET-like-API) — commands, parameters
* [Low-level](Low-level-API) — raw sentences
  * [CLI raw commands](CLI-raw-commands) — native CLI syntax · [tips & tricks](CLI-tips-and-tricks)
* [Async & cancellation](Async-and-cancellation)
* [Monitors & streaming](Monitors-and-streaming) — ping, torch, listen
* [VB.NET example](VB-trivial-example)

**Entities**
* [Entity reference](Entity-reference) — all 171 menus
* [How the mapping works](High-level-API-entities)
* [TikField](TikField) — what a loaded property holds, and why
* [Custom entities](High-level-API-custom-entities)
* [Value types](Entity-value-types) · [helpers](Entity-helpers)
* [Scaffolding tools](High-level-API-tools)

**Transports**
* [Connecting to a router](Connecting-to-a-router) — setup, options, connection string
* [Types & capabilities](Connection-types-and-capabilities) — the matrix
* [Threading & concurrency](Threading-and-concurrency) — sharing one connection
* [API · API-SSL](API-connection)
* [REST](REST-connection)
* [CLI transports](CLI-transports) — what the five consoles share
* [Telnet](Telnet-connection) · [SSH](SSH-connection)
* [MAC-layer transports](MAC-layer-transports) — no IP needed
* [MAC-Telnet](MAC-Telnet-connection)
* [RoMON](RoMON-connection) — through a neighbouring router
* [WinBox CLI](WinBox-CLI-connection) · [over MAC](WinBox-CLI-MAC-connection)
* [WinBox native](WinBox-Native-connection) · [over MAC](WinBox-Native-MAC-connection) · [GUI-like syntax](WinBox-Native-GUI-syntax)
* [Command translation](Command-translation-on-non-API-transports)
* [MNDP discovery](MNDP)
* [Writing your own transport](Writing-your-own-transport)

**Safety & diagnostics**
* [Safe Mode](Safe-Mode) — rollback protection
* [Exception handling](Exception-handling)
* [Communication debugging](Communication-debugging)
* [Testing without a router](Unit-testing-without-a-router)
  * [high](Testing-high-level-API) · [mid](Testing-mid-level-API) · [low](Testing-low-level-API) level

**Project**
* [RouterOS versions](RouterOS-versions) — what is tested, and how versions differ
* [Describing menus](Describing-menus) — ask the router what a menu takes
* [MCP server](MCP-server)
* [History / changelog](History)
