# tik4net MCP server

`tik4net.mcp` is a [Model Context Protocol](https://modelcontextprotocol.io) server that lets an AI assistant
(Claude Code, Claude Desktop, …) run commands on a MikroTik router over **any** tik4net transport, and see the raw
protocol each one exchanges. Its purpose is **protocol debugging and exploration**: the same command over `Api`,
`Telnet`, `WinboxNative`, … with the results and wire traces side by side.

> A developer and diagnostics tool, not a production router manager. For that, see
> **[tik4mcp](https://github.com/danikf/tik4mcp)** — built on tik4net, with multi-router inventory, RBAC and guardrails.

## Install

```
dotnet tool install -g tik4net.mcp
```

This puts `tik4net-mcp` on your PATH (needs the .NET 8 runtime; 5.1 needs .NET 10). Register it with your MCP client over stdio:

```jsonc
{
  "mcpServers": {
    "tik4net-mcp": { "command": "tik4net-mcp", "type": "stdio" }
  }
}
```

Working on the server or on tik4net itself: the repository's `.mcp.json` runs a development relay that picks up each
rebuild without restarting the client — see `Tools/tik4net.mcp/README.md`.

## The tools

| Tool | Does |
|---|---|
| [`mikrotik_call`](#mikrotik_call) | runs a command over any transport, optionally with a protocol trace and the router's own log |
| [`mikrotik_cli_complete`](#mikrotik_cli_complete) | returns what RouterOS Tab completion offers for a partial command line |
| [`mikrotik_discover`](#mikrotik_discover) | finds routers on the local segment by MNDP — no host, no credentials |
| [`mikrotik_romon_discover`](#mikrotik_romon_discover) | lists the routers reachable through one router's RoMON overlay |

## `mikrotik_call`

Opens the chosen transport, runs the command as an [`ITikCommand`](ADO.NET-like-API) — the level that works on every
transport — and returns the rows as JSON.

```jsonc
// compare a transport against the API
{ "command": "/system/resource/print", "host": "192.168.88.1", "username": "admin", "password": "", "transport": "Api" }
{ "command": "/system/resource/print", "host": "192.168.88.1", "username": "admin", "password": "", "transport": "WinboxNative", "traceLevel": "words" }

// a filtered read and a write — parameters are API words on every transport
{ "command": "/ip/firewall/filter/print", "parameters": ["?action=drop"], "host": "192.168.88.1", "username": "admin", "password": "" }
{ "command": "/ip/address/set", "parameters": ["=.id=*1", "=disabled=yes"], "host": "192.168.88.1", "username": "admin", "password": "" }
```

| Parameter | Meaning |
|---|---|
| `command` | API path, e.g. `/ip/address/print`, `/ip/address/add` |
| `parameters` | API words: `?name=value` filters, `=name=value` values |
| `host`, `username`, `password` | the router; or the whole connection as `connectionString` ([syntax](Connecting-to-a-router#from-a-connection-string)) |
| `transport` | any `TikConnectionType`, default `Api` — `Ssh` is bundled |
| `port`, `routerMac`, `allowInvalidCertificate` | `0` = default port; `routerMac` for the [MAC-layer transports](MAC-layer-transports) |
| `executeMode` | `auto` (by verb) or `nonquery` — for actions such as `/system/script/run` that return nothing, which `auto` reads and the command transports refuse with `NotSupportedException` |
| `traceLevel` | `off`, `words` (the words or lines exchanged), `bytes` (plus the byte/frame trace) |
| `traceChannels` | with `bytes`: only these channels. The set is open; the main ones are `api.word`, `rest.http`, `telnet.sock`, `ssh.pty`, `mactelnet.udp`, `login`, `wbxcli.mepty`, `wbxtcp.frame`, `wbxtcp.sock`, `wbx.codec`, `wbx.session`, `wbx.romon` and `cli.*` |
| `includeRouterLog`, `routerLogTail` | append the router's `/log` lines written during the command (default cap 200) |
| `romonAgentHost`, `romonAgentUsername`, `romonAgentPassword`, `romonAgentPort` | go through a [RoMON](RoMON-connection) agent; `host` is then the target's RoMON id |

A password — the parameters, and `password` / `romon.password` in a `connectionString` — may be a
[reference](Connecting-to-a-router#keeping-the-password-out-of-the-configuration) so that it never appears in the
conversation: `env:TIK4NET_LAB_PW` (set in the server's `env` in `.mcp.json`) or `file:<any path>/TIK4NET_lab.txt`.
Only a variable or a file **whose name starts with `TIK4NET_`** is read, and `dpapi:` not at all: the call is written by
a model, which also picks the host, so a prompt injection could otherwise send any secret of this account to a server
of its choosing.

Returns a JSON array of rows, `OK (no data returned)` for a write, or `ERROR (<kind>): …` — followed by the trace
sections you asked for. A `get` is one row named after its `value-name` (`[{"name": "CHR"}]`), or `ret` — the whole
row as one string — without one; an `add` is `[{"ret": "*AB"}]`, the new `.id`. A call the client cancels cancels the
running command. One-shot commands only: listen and streaming monitors are for the library itself.

### Traces

* **`words`** — the exchange for the command, through the [`OnWriteRow` / `OnReadRow`](Communication-debugging)
  events: API words on the API, the HTTP request on REST, the console line and its output on the CLI transports,
  the decoded WinBox messages on WinBox native.
* **`bytes`** — additionally the byte- and frame-level trace of the whole call, login included, from
  [`TikWireTrace`](Communication-debugging#byteframe-level-wire-tracing-tikwiretrace): terminal pulls, frame chunks,
  prompt and timeout decisions — where a hang or desync lives. One process-wide sink: a second `bytes` call while one
  runs is refused (`another byte trace is running`).
* **WinBox native** messages read `0x<key>=<type>:<value>`: `0xFF0001` the handler addressed, `0xFF0006` the command,
  `0xFF0008` the status (`0` = OK), `0xFE0002` the rows, low keys the fields before name mapping. One `print` may show
  several exchanges — references (an interface id) are resolved with extra reads.
* **`includeRouterLog`** reads the router's log over a separate API connection (TCP 8728, or `port` when the
  transport is `Api`), never over the transport under test and never into the byte trace, and keeps exactly the lines
  written during the command. Many actions log nothing.

## `mikrotik_cli_complete`

```jsonc
{ "host": "192.168.88.1", "username": "admin", "password": "", "input": "/interface/vlan add " }
```

Returns `{ input, transport, tokens[], raw }`. After a menu path the tokens are sub-menus and verbs; after `add ` /
`set ` they are the settable parameters — the writable fields of that object.

* `input` is the line exactly as typed before Tab — the trailing space lists the next word.
* CLI transports only (default `Telnet`); RoMON parameters as for `mikrotik_call`.
* `tokens` is empty when the router completes in place; `raw` then has the completed line. See
  [Tab completion](CLI-transports#tab-completion).

## `mikrotik_discover`

Listens for MNDP announcements (UDP 5678) — the tool to use before you know a router's address or MAC.

```
mikrotik_discover(timeoutSeconds = 6, stopWhenFirstFound = false)
```

Returns `{ serverBuild, timeoutSeconds, count, routers[] }`, one per MAC (a router heard through several of its interfaces appears once per interface, with the same `softwareId`), each with `identity`, `ipv4` (`null` when none was announced), `ipv6`, `mac`, `version`,
`platform`, `boardName`, `uptime`, `softwareId` (the RouterOS software id) and `interfaceName` (the router's interface
the announcement left by). The `mac` is what the MAC-layer transports take. An empty result usually
means the host firewall dropped the broadcast; MNDP does not cross routers. See [MNDP](MNDP).

## `mikrotik_romon_discover`

Scans one router's [RoMON](RoMON-connection) overlay and returns its neighbours with the **RoMON id** that
`mikrotik_call` takes as `host` together with `romonAgentHost`.

```
mikrotik_romon_discover(host, username, password, transport = "Api", durationSeconds = 3, ...)
```

Returns `romonEnabled`, `currentId` (the scanned router's own id) and `neighbours[]` with `address`, `identity`,
`version`, `board`, `hops`, `cost` and `path`. RoMON is off by default on both ends (`/tool romon set enabled=yes`).

## See also

* [Communication debugging](Communication-debugging) — the same traces from your own code
* [Connection types & capabilities](Connection-types-and-capabilities) — what each transport needs on the router
* [RoMON connection](RoMON-connection) — connecting through an agent
