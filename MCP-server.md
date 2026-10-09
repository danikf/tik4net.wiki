# tik4net MCP server

`Tools/tik4net.mcp` is a small [Model Context Protocol](https://modelcontextprotocol.io) server that
exposes tik4net to an MCP client (Claude Code, Claude Desktop, …). Its main tool, **`mikrotik_call`**,
lets an AI assistant — or any MCP client — run a MikroTik command against a live router over **any**
tik4net transport and get the result back as JSON. Three smaller tools sit beside it:
**`mikrotik_cli_complete`** (enumerate a menu's writable fields through RouterOS Tab-completion),
**`mikrotik_discover`** (find routers on the local segment via MNDP, with no host or credentials) and
**`mikrotik_romon_discover`** (the RoMON ids of the routers reachable *through* one router).

Its main purpose is **protocol debugging across transports**: the exact same command and parameters run
over `Api`, `Telnet`, `WinboxNative`, … so you can diff the results — and, with `traceLevel`, the raw
words (`words`) or the full byte/frame-level wire trace (`bytes`) each transport exchanges. It dispatches
through the portable mid level ([`ITikCommand`](ADO.NET-like-API)), not the
[low level](Low-level-API): the API-shaped path and `?`/`=` words you send are translated into each
transport's own language, which is what makes one request shape work everywhere.

> This is a **developer/diagnostics tool** — its purpose is protocol debugging during tik4net development, not production router management. It ships in the repo under `Tools/tik4net.mcp` and is also published as a .NET global tool (`dotnet tool install -g tik4net.mcp`).
>
> **Looking for a production-ready MCP server for MikroTik?** See **[tik4mcp](https://github.com/danikf/tik4mcp)** — a standalone admin-grade MikroTik MCP server built on tik4net, with multi-router inventory, RBAC, and guardrails.

## What it does

Internally `mikrotik_call` builds a [`TikConnectionSetup`](How-to-use-tik4net-library), opens the chosen
transport, runs the command as an [`ITikCommand`](ADO.NET-like-API) — the level that is portable across
transports — and formats the `!re` sentences as a JSON array.

```
mikrotik_call(command, connectionString = null,
              host = null, username = null, password = null,
              transport = "Api", port = 0, routerMac = null, allowInvalidCertificate = false,
              includeRawTrace = false, traceLevel = "off", traceChannels = null,
              includeRouterLog = false, routerLogTail = 200,
              executeMode = "auto",
              romonAgentHost = null, romonAgentUsername = null, romonAgentPassword = null, romonAgentPort = 0,
              parameters = null)
```

| Parameter         | Type     | Description |
|-------------------|----------|-------------|
| `command`         | string   | API command path, e.g. `/ip/address/print`, `/system/resource/print`, `/ip/address/add` |
| `connectionString` | string | The whole connection as one [connection string](Connection-types-and-capabilities#from-a-connection-string) (`TikConnectionSetup.FromConnectionString`), in place of the connection parameters below: `transport=Ssh;host=192.168.88.1;user=admin;password=secret`. Without `transport` the tool's default is used; an unknown key is refused, and so is a connection parameter given beside it |
| `host`            | string   | Router IP or hostname (required without `connectionString`) |
| `username`        | string   | Login user (required without `connectionString`) |
| `password`        | string   | Login password (may be empty) |
| `transport`       | string   | Transport name (case-insensitive), default `Api` — see table below |
| `port`            | int      | TCP/UDP port; `0` = transport default |
| `routerMac`       | string   | Router MAC `AA:BB:CC:DD:EE:FF` — **only** the MAC-layer transports `MacTelnet` / `WinboxCliMac` / `WinboxNativeMac`; omitted → MNDP discovery (~5 s) |
| `allowInvalidCertificate` | bool | `ApiSsl` / `RestSsl`: accept a self-signed or invalid router certificate, default `false` |
| `traceLevel`      | string   | `off` (default), `words` (raw words/CLI lines), or `bytes` (words **plus** a byte/frame-level wire trace) — see [RAW trace](#raw-trace--debugging-the-protocol) below |
| `traceChannels`   | string[] | `bytes` only: keep just these emit-site channels (`wbxcli.mepty`, `wbxtcp.frame`, `wbxtcp.sock`, `telnet.sock`, `mactelnet.udp`, `api.word`); omit = all |
| `includeRawTrace` | bool     | Back-compat alias for `traceLevel='words'`, default `false` |
| `includeRouterLog`| bool     | Also append the router's own `/log` lines emitted during the command (`--- ROUTER LOG ---`) — see [Router-log correlation](#router-log-correlation-includerouterlog) below, default `false` |
| `routerLogTail`   | int      | `includeRouterLog` only: cap on kept log lines, default `200` |
| `executeMode`     | string   | `auto` (default; dispatch by verb) or `nonquery` (force `ExecuteNonQuery()` — for action verbs like `/system/script/run` that yield no rows) |
| `romonAgentHost`  | string   | [RoMON](RoMON-connection): the agent to go through — IP/hostname, or on the MAC-layer transports its MAC. When set, `host` is the **target's RoMON id** and `username`/`password` are the **target's**. `Telnet`, `Ssh`, `MacTelnet` and the four `Winbox*` transports; `includeRouterLog` is refused |
| `romonAgentUsername` / `romonAgentPassword` | string | RoMON: the login on the agent (the user is required with `romonAgentHost`) |
| `romonAgentPort`  | int      | RoMON: the agent's port; `0` = transport default (`port` and `routerMac` are refused through RoMON) |
| `parameters`      | string[] | Extra API words — filter `?name=value`, name-value `=name=value` |

### Parameters format

The `parameters` array uses MikroTik API sentence words, identical on every transport:

* **Filter** — `?name=value` (e.g. `?disabled=yes`, `?.id=*3`)
* **NameValue** — `=name=value` (e.g. `=address=10.0.0.1/24`, `=.id=*1`)

```jsonc
// filtered print
{ "command": "/ip/firewall/filter/print", "parameters": ["?action=drop"] }
// set a field
{ "command": "/ip/address/set", "parameters": ["=.id=*1", "=disabled=yes"] }
```

### Result

* a JSON array of `!re` records (for `print`),
* `OK (no data returned)` for writes that returned no rows,
* `ERROR (...)` / `TRAP [code]: message` on failure,
* …followed by a `--- RAW TRACE … ---` block when `traceLevel` is `words` or `bytes` (or the legacy
  `includeRawTrace = true`), and additionally a `--- WIRE TRACE (bytes) … ---` block when `traceLevel = 'bytes'`.

## Transports

⚠️ marks the two **experimental** native-WinBox transports — see [Connection types & capabilities](Connection-types-and-capabilities).

All transports accept the same `command` / `parameters`. The tool runs **one-shot request/response
commands** — Listen/streaming commands are not usable through it (use the library directly for those).
Every `TikConnectionType` is available, including `Ssh` — its satellite package (`tik4net.ssh`) is
bundled into the server and registered at startup:

| `transport`    | Wire                         | Default port | Router prerequisite |
|----------------|------------------------------|--------------|---------------------|
| `Api`          | binary API                   | 8728         | api service (default) |
| `ApiSsl`       | TLS API                      | 8729         | api-ssl service + cert |
| `Rest`         | HTTP REST                    | 80           | `www` service, RouterOS 7.1+ |
| `RestSsl`      | HTTPS REST                   | 443          | `www-ssl` service + cert, 7.1+ |
| `Telnet`       | plain CLI                    | 23           | `/ip/service set telnet disabled=no` |
| `Ssh`          | [CLI over an SSH PTY shell](SSH-connection) | 22 | `/ip/service set ssh disabled=no` |
| `MacTelnet`    | [CLI over MAC layer](MAC-Telnet-connection) (UDP) | 20561 | `/tool/mac-server set allowed-interface-list=all` |
| `WinboxCli`    | [encrypted terminal CLI](WinBox-CLI-connection)   | 8291  | winbox service (default) |
| `WinboxCliMac` | [encrypted CLI over MAC](WinBox-CLI-MAC-connection) (UDP) | 20561 | `/tool/mac-server/mac-winbox set allowed-interface-list=all` |
| `WinboxNative` ⚠️ | [structured M2](WinBox-Native-connection) (no terminal) | 8291 | winbox service (default) |
| `WinboxNativeMac` ⚠️ | [structured M2 over MAC](WinBox-Native-connection) (UDP) | 20561 | `/tool/mac-server/mac-winbox set allowed-interface-list=all` |

## RAW trace — debugging the protocol

`traceLevel: 'words'` (or the legacy `includeRawTrace: true`) appends the raw words exchanged **for the
command** (not the login handshake). It rides the public `OnWriteRow` / `OnReadRow` events — see
[Communication debugging](Communication-debugging) — so the same trace is available
to any tik4net program, not just the MCP. Rendering is per-transport:

| Transport | Trace form |
|---|---|
| `Api` / `ApiSsl` | one word per line (`/path`, `=name=value`, `!re`, `!done`) |
| `Rest` / `RestSsl` | the HTTP request / response |
| `Telnet` / `MacTelnet` / `WinboxCli` / `WinboxCliMac` | the synthesized CLI command text + the raw CLI response |
| `WinboxNative` | the raw **M2** message of each request/reply, rendered by `M2Message.Describe` |

Comparing a transport against the API baseline is the core workflow:

```jsonc
// A — source of truth
{ "command": "/system/resource/print", "transport": "Api" }
// B — should round-trip to the same records
{ "command": "/system/resource/print", "transport": "WinboxNative", "includeRawTrace": true }
```

### WinboxNative trace format

For `WinboxNative` the trace is the raw [M2 wire message](WinBox-Native-connection) — `>>` per request,
`<<` per reply:

```
>> M2[55B] 0xFF0001=u32[]:[20,1] 0xFF0002=u32[]:[0,8] 0xFF0005=bool:True 0xFF0006=u8:2 …
<< M2[226B] 0xFF0008=u32:0 0xFE0002=msg[]:[{0x1=u32:3959728320,0x3=u32:16777215,0xA=u32:2,…},{…}] …
```

* `0x<fullKey>` — the 24-bit M2 field key `(namespace<<16)|(keyHi<<8)|keyLo`. Namespace `0xFF…` =
  system/control, `0xFE…` = session/record-frame, low keys (`0x1`, `0xD`, …) = the handler's user
  fields (the ones mapped to API names via the `.jg` catalog).
* `<wireType>` — `bool`/`u8`/`u32`/`u64`/`str`/`raw`/`u32[]`/`str[]`/`msg`/`msg[]`.
* Key system fields, every message: `0xFF0001` = **to-handler** (`u32[]`, e.g. `[20,1]` — the table
  being addressed), `0xFF0006` = **command** (getall/get/set/add/remove/move), `0xFF0008` = **status**
  on replies (`0` = OK), `0xFE0002` = **records array** (`msg[]`, one submessage per row).
* Records under `0xFE0002` are expanded inline as `[{…},{…}]`; each `{…}` is one row's **raw numeric
  M2 keys** *before* the API-name mapping — diff this against the final JSON to find a mis-mapped or
  dropped field.
* A single `print` can emit **several** `>>`/`<<` pairs: the data handler plus extra `getall`s on
  reference tables to resolve dynamic enums (e.g. `/ip/address` also reads the interface `[20,0]` and
  vrf `[20,101]` handlers to turn numeric ids into `ether1` / `main`). N round-trips for one command is
  expected, not a bug.

## Byte/frame wire trace (`traceLevel: 'bytes'`)

`words` shows the cleaned words; `bytes` also captures the layer **underneath** — the exact bytes,
terminal-output pull cadence, VT100 negotiation, M2 frame chunking and the prompt/settle/timeout
**decisions** that a transport-level hang or desync actually lives in (this is the diagnostic that pinned
down the [WinBox CLI](WinBox-CLI-connection) `mepty` large-output stall). It is backed by the public
`tik4net.Diagnostics.TikWireTrace` sink — see [Communication debugging](Communication-debugging#byteframe-level-wire-tracing-tikwiretrace)
— wrapped around the **whole** call (login handshake included), and appended as a `--- WIRE TRACE (bytes) ---`
section. Each event is `[+<ms>] <channel> >>/<</-- <escaped-bytes>  (<note>)`, timestamps relative to call start.

Channels (filter with `traceChannels`): `wbxcli.mepty` (WinBox CLI terminal payload + `PULL`/prompt notes),
`wbxtcp.frame` (WinBox M2 frames, tag `0x06`/`0x01`), `wbxtcp.sock` (the socket reads underneath those
frames — the layer that shows a reader waiting mid-frame), `telnet.sock` (raw Telnet socket), `mactelnet.udp`
(MAC-Telnet UDP payloads), `api.word` (binary-API word bodies). Example — a WinBox CLI `print` showing the
fire-on-idle pulls and the settle decision:

```jsonc
{ "command": "/interface/print", "parameters": ["detail"], "transport": "WinboxCli",
  "traceLevel": "bytes", "traceChannels": ["wbxcli.mepty"] }
```
```
[+  1137ms] wbxcli.mepty >> :put [/interface print as-value]<CR>  (counter=15)
[+  1138ms] wbxcli.mepty >>   (PULL counter=16)
[+  1164ms] wbxcli.mepty << <CR>.id=*2;actual-mtu=1500;…;name=ether1;…
[+  1165ms] wbxcli.mepty >>   (PULL counter=17)
[+  1197ms] wbxcli.mepty --   (prompt seen @59ms (bytes=468))
[+  1364ms] wbxcli.mepty --   (settled -> return @225ms)
```

> **Process-wide sink.** The byte trace uses one ambient sink, so run **one** `traceLevel: 'bytes'` call at
> a time — concurrent byte-traced calls would interleave. `off`/`words` calls are unaffected.

## Router-log correlation (`includeRouterLog`)

The wire trace shows what *we* saw on the connection; the router's own `/log` shows what the *device* did
at the same moment. `includeRouterLog: true` appends the log lines emitted **during** the command as a
`--- ROUTER LOG ---` section (oldest-first, `time  topics  message`). Combined with `traceLevel: 'bytes'`
it gives both halves of a desync in one response — e.g. *was the mepty stall the router blocking, or us not
pulling?*, or *did a "successful" CLI action actually log an error the client swallowed?*

* **Separate API connection.** The log is read over a dedicated binary-API connection (TCP 8728), **never**
  the transport under test — reading `/log` over a wedged terminal session would just hang, and injecting
  `print`s into the stream being traced would corrupt it. If that side channel can't be opened it degrades
  to `(router log unavailable: …)` rather than failing the call.
* **Exact window, no time parsing.** It anchors on the newest log `.id` before the command and keeps
  everything after it (`.id`-diff), so the window is exact and independent of the router's log time format
  (which varies with `/system/logging` settings). Capped at `routerLogTail` (default 200) lines.
* **Caveat — many actions log nothing.** Logging must be enabled for the relevant `topics`; a successful
  `/tool/wol` is silent, but a bad MAC or an ipsec error *is* logged. An empty window prints
  `(no router-log lines during the command)`.

```jsonc
// device-side view of a CLI action that the client reports as success (P2.12 territory)
{ "command": "/tool/wol", "parameters": ["=mac=00:11:22:33:44:55", "=interface=badiface"],
  "transport": "Telnet", "traceLevel": "bytes", "includeRouterLog": true }
```

## Running it

The server is registered in the repo's `.mcp.json` and launched over stdio:

```jsonc
{
  "mcpServers": {
    "tik4net-mcp": {
      "command": "dotnet",
      "args": ["run", "--no-build", "--project", "Tools/tik4net.mcp/tik4net.mcp.csproj"],
      "type": "stdio"
    }
  }
}
```

> **`--no-build`.** The launch uses `--no-build`, so the server runs whatever is already compiled. After
> changing the tool or the library, **rebuild first** — and note the running server keeps `tik4net.dll`
> loaded, which locks the build's copy step. Stop the MCP client, rebuild, then restart it.

Build it once before first use:

```
dotnet build Tools/tik4net.mcp/tik4net.mcp.csproj
```

## `mikrotik_discover` — finding a router

Listens for the **MNDP** broadcast (UDP 5678) that every RouterOS device sends. It takes **no host and no
credentials**, which makes it the tool to use before you have either: after a VM rebuild that may have
changed the IP, MAC or identity, or when several MikroTiks share a segment.

```
mikrotik_discover(timeoutSeconds = 6, stopWhenFirstFound = false)
```

| Parameter | Description |
|---|---|
| `timeoutSeconds` | how long to listen; default `6`, clamped to 1–60. 5–8 s is plenty — devices re-broadcast every few seconds. (`MndpHelper.Discover()` with no arguments defaults to 60 s.) |
| `stopWhenFirstFound` | return as soon as one router answers. Faster, but it gives you whichever device broadcast first — leave it off when the point is to *choose* between routers. |

Returns `{ timeoutSeconds, count, routers[] }`; each router carries `identity`, `ipv4`, `ipv6`, `mac`,
`version`, `platform`, `boardName`, `uptime`, `softwareId` and `interfaceName`. The `mac` is what the
MAC-layer transports (`MacTelnet`, `WinboxCliMac`, `WinboxNativeMac`) need.

```jsonc
{
  "timeoutSeconds": 6,
  "count": 2,
  "routers": [
    { "identity": "MikroTik", "ipv4": "192.168.88.1", "ipv6": "fe80::2ec8:1bff:fe00:1",
      "mac": "AA:BB:CC:DD:EE:FF", "version": "7.24 (stable) 2026-07-03 09:08:08",
      "platform": "MikroTik", "boardName": "CHR", "uptime": "1.09:29:14",
      "softwareId": "XXXX-XXXX", "interfaceName": "ether1" }
  ]
}
```

> **An empty result does not mean an empty segment.** The usual cause is the *host* firewall dropping the
> inbound UDP 5678 broadcast — it fails silently and looks exactly like "no routers here". MNDP also does
> not cross a router, so a device on another subnet never appears.

## `mikrotik_romon_discover` — finding what is behind a router

Scans one router's [RoMON](RoMON-connection) overlay and returns the neighbours it can reach, each with
the **RoMON id** that addresses it. That id is what `mikrotik_call` takes as `host` when `romonAgentHost`
names this router, so this is the tool that turns one reachable router into a way in to the ones behind
it — including a router with **no IP address at all**, and one on a segment this machine cannot route to.
`mikrotik_discover` is the other half: MNDP, this machine's own segment, no credentials.

```
mikrotik_romon_discover(connectionString = null, host = null, username = null, password = null,
                        transport = "Api", durationSeconds = 3, port = 0,
                        allowInvalidCertificate = false, routerMac = null)
```

| Parameter | Description |
|---|---|
| `connectionString` | the whole connection as one string, in place of the parameters below — as for `mikrotik_call`. |
| `host`, `username`, `password` | the router to scan **from** — the one that would relay. On the MAC-layer transports `host` may be its MAC. |
| `transport` | any tik4net transport; default `Api`. |
| `durationSeconds` | how long to scan; default `3`, clamped to 2–30. Below 2 the CLI transports report nothing. |
| `port`, `routerMac`, `allowInvalidCertificate` | as for `mikrotik_call`: `0` = transport default; `routerMac` only for the MAC-layer transports. |

Returns `{ serverBuild, host, transport, durationSeconds, romonEnabled, currentId, count, neighbours[] }`.
`currentId` is the scanned router's own RoMON id; each neighbour carries `address` (its RoMON id),
`identity`, `version`, `board`, `hops`, `cost`, `path`, `l2mtu` and `uptime`. A neighbour reported more
than once during the scan appears once, with its last report.

```jsonc
{
  "romonEnabled": "true",
  "currentId": "AA:BB:CC:DD:EE:FF",
  "count": 1,
  "neighbours": [
    { "address": "AA:BB:CC:00:00:01", "identity": "branch-office", "version": "7.19.6", "board": "CHR",
      "hops": "1", "cost": "200", "path": "AA:BB:CC:00:00:01", "l2mtu": "1500", "uptime": "14h9m45s" }
  ]
}
```

> **RoMON is off by default, on both ends.** `romonEnabled=false` with an empty list is the usual reason
> for finding nothing, and a neighbour that has not enabled it stays invisible however long you scan
> (`/tool/romon/set enabled=yes`). This is a live scan, not a stored table. To then *connect* through the
> router, see [RoMON connection](RoMON-connection) — relaying needs `Telnet`, `Ssh`, `MacTelnet` or a `Winbox*` transport, and a
> user on the target whose group carries the `ssh` policy (`winbox` for the WinBox transports).

## See also

* [Communication debugging](Communication-debugging) — `OnReadRow`/`OnWriteRow`, the events the trace rides on
* [WinBox Native connection](WinBox-Native-connection) — the M2 protocol the WinboxNative trace shows
* [How to use tik4net library](How-to-use-tik4net-library) — `TikConnectionSetup` and the transport types
* [ADO.NET-like API](ADO.NET-like-API) — `ITikCommand`, the level the tool dispatches through
* [Low-level API](Low-level-API) — one level down, in the transport's own language
* [RoMON connection](RoMON-connection) — connecting through an agent, once you have the target's id
