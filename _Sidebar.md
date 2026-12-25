### [tik4net](Home)

**Start**
* [Getting started](Getting-started) — first project
* [From the console to tik4net](From-the-console-to-tik4net) — what you type, what you call
* [Building an application](Building-an-application) — a service, reconnecting, logging
* [Library overview](How-to-use-tik4net-library)
* [CRUD at all three levels](CRUD-examples-for-all-APIs)
* [One task, every transport](One-task-on-every-transport-and-API-level)

**Connecting**
* [Connecting to a router](Connecting-to-a-router) — setup, options, connection string
  * [Connection string builder](Connection-string-builder) — an app that composes and tests one *(5.1)*
* [Transports & capabilities](Connection-types-and-capabilities) — the matrix
* [Threading & concurrency](Threading-and-concurrency)
* [API · API-SSL](API-connection)
* [REST](REST-connection)
* [CLI transports](CLI-transports)
  * [Telnet](Telnet-connection) · [SSH](SSH-connection) · [WinBox CLI](WinBox-CLI-connection)
* [MAC-layer transports](MAC-layer-transports) — no IP needed
  * [MAC-Telnet](MAC-Telnet-connection) · [WinBox CLI over MAC](WinBox-CLI-MAC-connection) · [WinBox native over MAC](WinBox-Native-MAC-connection)
* [WinBox native](WinBox-Native-connection) · [GUI-like syntax](WinBox-Native-GUI-syntax)
* [RoMON](RoMON-connection) — through a neighbouring router
* [MNDP discovery](MNDP)

**Working with data**
* [Low-level API](Low-level-API) — raw sentences
* [ADO.NET-like API](ADO.NET-like-API) — commands, parameters
* [CLI raw commands](CLI-raw-commands) · [tips & tricks](CLI-tips-and-tricks)
* [Command translation](Command-translation-on-non-API-transports)
* [Async & cancellation](Async-and-cancellation)
* [Monitors & streaming](Monitors-and-streaming) — ping, torch, listen

**O/R mapper**
* [High-level API](High-level-API-with-O-R-mapper)
  * [Reading data](High-level-API-reading-data) · [Create, update, delete](High-level-API-CRUD)
  * [Change tracking](Change-tracking) · [List merge](TikListMerge)
  * [TikField](TikField) · [Value lists & negated matchers](Value-lists-and-negated-matchers) · [Value types](Entity-value-types) · [Helpers](Entity-helpers)
  * [Entity reference](Entity-reference) — every covered menu
  * [Custom entities](High-level-API-custom-entities)

**TikLink** *(5.1)*
* [TikLink](TikLink) — the menu tree: `connection.Link.Ip.Address`
  * [Read](TikLink#read) · [Add, change, delete](TikLink#add-change-delete) · [Settings](TikLink#settings-menus-with-one-row)
  * [Commands](TikLink#run-a-command) — ping, torch, monitors
  * [Your own entity](High-level-API-custom-entities#your-entity-in-tiklink) · [The whole tree](https://github.com/danikf/tik4net/blob/master/Docs/link-tree.md)
  * [User Manager with TikLink](User-Manager-with-TikLink) — a RADIUS setup from start to end

**Safety**
* [Safe Mode](Safe-Mode) — rollback protection
* [Exception handling](Exception-handling)

**RouterOS**
* [RouterOS versions](RouterOS-versions)
* [Describing menus](Describing-menus)

**Testing & diagnostics**
* [Testing without a router](Unit-testing-without-a-router)
  * [high](Testing-high-level-API) · [mid](Testing-mid-level-API) · [low](Testing-low-level-API) level
* [Communication debugging](Communication-debugging)

**Extending & tools**
* [Writing your own transport](Writing-your-own-transport)
* [MCP server](MCP-server)

**Project**
* [Upgrading from 5.0 to 5.1](Upgrading-from-5.0-to-5.1) · [with an AI agent](Upgrading-from-5.0-to-5.1-with-an-AI-agent) *(5.1)*
* [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0) · [with an AI agent](Upgrading-from-4.x-to-5.0-with-an-AI-agent)
* [Upgrading from 3.x](Upgrading-from-3.x-to-4.0) · [with an AI agent](Upgrading-from-3.x-to-4.0-with-an-AI-agent)
* [History / changelog](History)
