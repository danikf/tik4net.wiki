# MAC-Telnet Connection

> 🆕 **New in 4.0** — this transport did not exist in 3.x. It shares the whole `ITikConnection` surface and the O/R mapper with the binary API, so switching to it is one `TikConnectionType` value. See [Connection types & capabilities](Connection-types-and-capabilities) for what it can and cannot do.

MAC-Telnet (`TikConnectionType.MacTelnet`) connects to a MikroTik router over **UDP port 20561** using
the MikroTik MAC-layer protocol — without requiring an IP route to the router. This is useful for:

* **Recovery** — accessing a router that has no reachable IP address
* **Bootstrap** — configuring a freshly reset device before assigning it an address
* **Local-only access** — devices isolated to a management VLAN without routing

Authentication uses **EC-SRP5** (Elliptic-Curve Secure Remote Password), the same mechanism as WinBox.
After auth the session carries a plain VT100 terminal (unencrypted). tik4net drives it with the same
CLI layer used by the Telnet transport, so all CRUD operations work identically.

## Router prerequisites

Enable the MAC Telnet server on the router:

```
/tool/mac-server set allowed-interface-list=all
```

Or restrict to a specific interface list:

```
/tool/mac-server set allowed-interface-list=management
```

The router's MAC address is discovered automatically via **MNDP** (see [MNDP](MNDP)) — no manual
configuration needed as long as the router responds to MNDP broadcasts on your subnet.

## Connecting to a router that has no IP address

This is what the MAC transports are for, and it needs no host address at all — only the router's MAC.
Address the setup with `TikRouterAddress.FromMac(...)`:

```cs
var setup = new TikConnectionSetup(TikRouterAddress.FromMac("AA:BB:CC:DD:EE:FF"), "admin", "");
using (var conn = setup.CreateMacTelnetConnection())
{
    // full CRUD on a router with no address assigned yet
}
```

A bare string is read for what it looks like, so this says the same thing:

```cs
var setup = new TikConnectionSetup("AA:BB:CC:DD:EE:FF", "admin", "");
```

Two things follow from there being no IP anywhere:

* **The MAC must be given.** MNDP discovery answers "what is the MAC of the router at *this address*",
  which is a question a MAC-only session cannot ask.
* **The local interface is found by trying.** With no address to name one, the connection sends its
  session-start on each eligible network interface in turn and keeps the first one the router answers
  on. Allow for that in `ConnectTimeout` on a machine with many adapters (VPN, Hyper-V, WSL).

Asking an **IP transport** for a MAC-only setup throws at `Create` with a message naming what is
missing — the address is checked against the transport, not against the setup:

```cs
var setup = new TikConnectionSetup(TikRouterAddress.FromMac("AA:BB:CC:DD:EE:FF"), "admin", "");
setup.CreateApiConnection();   // (using tik4net.Api;) InvalidOperationException: ... needs the router's host name or IP address
```

## Host and MAC together

Giving both is the fastest form: the host names the local interface to use and the MAC identifies the
router, so nothing has to be discovered.

```cs
var setup = new TikConnectionSetup(
    TikRouterAddress.FromHostAndMac("192.168.88.1", "AA:BB:CC:DD:EE:FF"), "admin", "");
using (var conn = setup.CreateMacTelnetConnection()) { /* ... */ }
```

## The type you get: `ITikMacCliConnection`

`setup.CreateMacTelnetConnection()` returns **`ITikMacCliConnection`**, one of the [typed connection interfaces](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first) — so what
this transport can do is answered by the compiler rather than by a runtime check.

```cs
using tik4net;
using tik4net.MacTelnet;

using ITikMacCliConnection connection = new TikConnectionSetup(HOST, USER, PASS).CreateMacTelnetConnection();
```

It is composed of `ITikCliConnection` plus `ITikMacLayerConnection`. Everything the CLI family has, plus `RouterMac` — which is the whole point: these reach a router with no IP route, or no IP address at all.

## Basic usage

```cs
using tik4net;
using tik4net.MacTelnet;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

// MNDP discovers the router MAC automatically (takes up to 5 s)
using (var conn = setup.Create(TikConnectionType.MacTelnet))
{
    var ifaces = conn.LoadAll<tik4net.Objects.Interface.Interface>().ToList();
    Console.WriteLine($"Found {ifaces.Count} interfaces");
}
```

## Bypass MNDP with a known MAC address

MNDP discovery waits up to 5 seconds for the router to respond. If you already know the router's MAC
address, skip the wait by passing it per connection (or by putting it in the address, above):

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "");
using (var conn = setup.CreateMacTelnetConnection(routerMac: "AA:BB:CC:DD:EE:FF"))
{
    // ...
}
```

## Using `TikConnectionSetup`

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

// MNDP-based (default)
using (var conn = setup.CreateMacTelnetConnection())
{
    // ...
}

// async
using (var conn = await setup.CreateMacTelnetConnectionAsync(routerMac: "AA:BB:CC:DD:EE:FF"))
{
    // ...
}
```

## Login timeout

The login waits for the RouterOS shell prompt up to `ConnectTimeout` (default **15 s**), separately from
the per-command `ReceiveTimeout` (default 30 s). Lower it when you wrap `Open` in your own connect-retry
loop so a stuck login fails fast enough to retry:

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "") { ConnectTimeout = TimeSpan.FromSeconds(10) };
using (var conn = setup.CreateMacTelnetConnection(routerMac: "AA:BB:CC:DD:EE:FF")) { /* ... */ }
```

## Transient login refusals are retried automatically

RouterOS refuses roughly **0.5–1 % of logins that use correct credentials**. MAC-Telnet carries the same
EC-SRP5 handshake as the WinBox transports and is refused the same way — it just says so **later, and
differently**: the handshake completes and reports success (`CTRL_END_AUTH`), and only up to a second
after that does the router write

```
Login failed, incorrect username or password
```

to the terminal and tear the session down. It logs a matching `login failure … via mac-telnet`. Measured
on 7.23.2; replaying the identical login immediately afterwards is accepted, so it is the router's own
doing and not a malformed request.

The refusal is a single datagram that the router never resends, so when it is lost the session simply ends with
nothing on screen. That case is retried the same way.

`Open()` therefore retries **3 times, 100 ms apart**, opening a fresh session each time. What this means
for you:

* Correct credentials — you see nothing; a refusal costs ~100 ms.
* **Wrong** credentials — the failure surfaces as `TikConnectionLoginRefusedException` (a
  `TikConnectionLoginException`, so existing catch blocks are unaffected), carrying the router's own
  wording in `RouterMessage`.
* The router can also open the session and then answer **nothing** to the handshake. Same retry, and if it
  never clears you get `TikConnectionLoginNoAnswerException` — a different exception because there is no
  router text to quote; it carries what the session had done instead. Raised only once the router has
  acknowledged the session, so an unreachable one still fails once and fast.

Full measurement and the diagnostic trace channel:
[WinBox CLI connection](WinBox-CLI-connection#transient-login-refusals-are-retried-automatically).

## Thread safety and connection reuse

**Reuse the connection** — opening one per command is pure overhead here (the EC-SRP5/login handshake and terminal negotiation dominate), and an open connection costs the router a session either way.

**Calling it from several threads is safe; the commands simply do not overlap.** This transport drives a single request/reply terminal, so commands issued from several threads queue behind one another. That is by design, not a limitation waiting to be lifted — a gate that failed to hold here would not raise an error, it would interleave two commands' bytes and hand each caller a plausible answer built from the other's. When you need genuinely concurrent commands on one connection, use `Api`/`ApiSsl`, `Rest`, or a native WinBox transport — or simply open a second connection.

**One case to plan around:** a monitor (`LoadListenWithCallback` / `ExecuteWithCallback`) running on this connection can miss a change you make over the *same* connection. Its poll worker holds the terminal on its own cadence, so the change may fall between two polls — measured on Telnet and WinBox CLI, a listen missed it 3 times in 4. Drive such a change from a second connection. Full contract: [Threading and concurrency](Threading-and-concurrency).

## Capability

CRUD, **Listen** and **Safe Mode** — MAC-Telnet reports `Crud | Listen | SafeMode | RawCommand`, like all CLI
transports, so the callback-based async APIs work in addition to synchronous CRUD, and
[Safe Mode](Safe-Mode) / [raw CLI commands](CLI-raw-commands)
are available. A terminal has no server push, so the async commands are
run on a background worker — a continuous monitor by
**polling** a one-shot snapshot, a finite one by streaming the bare command as the router prints it:

| Call shape | Example | How it works |
|---|---|---|
| **Streaming monitor** | `/interface/monitor-traffic`, `/tool/profile` | re-issues `:put [… <once> as-value]` (snapshot modifier per command) every ~500 ms and pushes each polled record to your row callback |
| **Finite command** | `/ping`, `/tool/traceroute` | runs once (its own `count`/`duration` bounds it) in its **bare interactive** form, emitting each row **as the router prints it** — a `count=20` ping delivers a row a second, not 20 rows at the end. The `:put [… as-value]` wrapper cannot stream: `:put` is handed a completed array, so the router prints nothing until the command has finished |
| **Change listen** | `conn.LoadListenWithCallback<Interface>(onChange, onDeleted, …)` | polls the table and diffs by `.id` — a changed row fires `onChange`, a vanished `.id` fires `onDeleted` |
| **Async list** | `cmd.LoadWithCallback<Interface>(…)` on a `/print` | runs the read on a background thread, emits each row, completes |

```cs
bool hasCrud     = conn.Supports(TikConnectionCapability.Crud);     // true
bool hasListen   = conn.Supports(TikConnectionCapability.Listen);   // true
bool hasSafeMode = conn.Supports(TikConnectionCapability.SafeMode); // true
bool hasAsync    = conn.Supports(TikConnectionCapability.AsyncCommands);  // true
bool hasCancel   = conn.Supports(TikConnectionCapability.CancelInFlight); // false — permanently
```

**`AsyncCommands`** is reported: `ExecuteListAsync` / `ExecuteScalarAsync` / `ExecuteNonQueryAsync` are a
real async path, not a blocking call pushed onto a thread-pool thread. The shape here is specific to this
transport — a background pump owns the UDP socket from login onwards (it has to: RouterOS drops a MAC-Telnet
console whose output goes unacknowledged), and a command awaits the pump rather than the socket. So a
command that waits thirty seconds for the router occupies no thread for those thirty seconds. Opening the
connection is the exception and stays on a worker: the EC-SRP5 handshake runs before the pump exists and is
synchronous down through the crypto. **`CancelInFlight` is not, and never will be** — a RouterOS terminal answers with an
unframed byte stream, so a read abandoned mid-command would leave output that the *next* command reads as its
own. Your `CancellationToken` is honoured before dispatch (nothing is sent) and, after dispatch, once the
response has been drained; to trade the connection for a prompt return instead, set
`TikConnectionSetup.CancellationMode = TikCancellationMode.AbandonAndClose`. See
[ADO.NET-like API](ADO.NET-like-API#what-the-cancellationtoken-actually-does).

`TikConnectionCapability.Streaming` (`ExecuteListWithDuration`) is **not** reported — use the API transport
for that (a blocking read within one command exchange isn't possible over a terminal). That is only
about `ExecuteListWithDuration`: a **one-shot** monitor read — `ToolPing.Execute`,
`ToolTraceroute.Execute`, `GetInterfaceMonitorTrafficSnapshot` — is an ordinary bounded `LoadList`
and works here, so don't gate on `Streaming` for those. The async monitor
pattern (`Listen`) does cover **`/tool/torch`**, though, via a dedicated `freeze-frame-interval`+`proplist`
builder (its usual `once`/`as-value` snapshot form prints nothing) — see
[Command translation](Command-translation-on-non-API-transports#async--listen--monitor-on-cli). Polling
over the MAC layer is slower than over TCP — prefer the [SSL API](SSL-connection) for high-rate monitoring
when an IP route is available.

## Idle sessions and automatic reconnect

RouterOS logs an **idle MAC-Telnet console out after roughly 30 seconds**. It does this deliberately — the
router's own log records it as an ordinary `user … logged out … via mac-telnet` — but it neither closes the
UDP socket nor sends an error, so from the client side the session simply stops answering.

tik4net handles this for you: when a command's bytes are never acknowledged, the connection **re-opens the
session and re-issues the command once**. The first command after a long idle therefore costs a few extra
seconds (the retransmit window plus a fresh EC-SRP5 login) and then everything is back to normal speed. You
do not need to poll the connection or reconnect yourself.

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (var conn = setup.Create(TikConnectionType.MacTelnet))
{
    var a = conn.LoadAll<Interface>();
    Thread.Sleep(TimeSpan.FromMinutes(5));   // RouterOS logged the console out long ago
    var b = conn.LoadAll<Interface>();       // reconnects transparently and succeeds
}
```

Two things to know about it:

* **Retrying is safe here, and not by assumption.** MAC-Telnet acknowledges the terminal byte stream, so a
  command the router never acknowledged cannot have reached the console — it cannot have half-executed. The
  retry only fires on that condition, never on a command that was taken but answered slowly.
* **Safe Mode suppresses it.** Inside [Safe Mode](Safe-Mode), losing the session is precisely the event you
  asked to be protected by (the router rolls your changes back), and a new session would not hold Safe Mode
  anyway. There you get a `TikConnectionSessionClosedException` instead — see
  [Exception handling](Exception-handling).

Trying to keep an idle session alive with traffic does not work and can make things worse: an unsolicited
ACK, a client-initiated `PING` (RouterOS never answers one) and an empty DATA packet all leave the session
to be logged out anyway, while answering the router's own periodic ACK probe, or typing a periodic
`CR`/`NUL`, measurably *shortens* the session's life. Reconnecting is the supported answer.

## Large reads are split into slices, and why they have to be

The MAC layer is a UDP carrier with a per-packet acknowledgement: it moves roughly **7–15 KB/s** against
Telnet's ~70 KB/s over the same router. That alone would only make a big read slow. What makes it *wrong* is
what happens when the client falls behind — the client holds its acknowledgement at the last contiguous byte
so RouterOS resends, and RouterOS answers that backlog replay by **discarding a run of its own terminal
output and carrying on with an unbroken byte counter**. The response then ends normally, at a real shell
prompt, with rows missing from the middle and nothing in the stream to say so. One measured read of a
1672-row table came back with 413 rows and no error at all.

So MAC-Telnet and WinBox-CLI-MAC **read in windows by default**. Instead of one
`:put [/ip firewall mangle print as-value]`, the connection asks for 100 rows at a time. The router never
accumulates a backlog, so there is nothing for it to drop:

| | 1672-row `/ip firewall mangle` | 681-row `/queue/tree` |
|---|---|---|
| one command (before) | 413 rows reported as success, or a 30 s timeout | never completed |
| in slices (now) | every row, repeatably | every row, repeatably |

Nothing in your code changes — `LoadAll<FirewallMangle>()` is the same call, and **a table that fits in one
page still costs a single request**: the first window answers it, so ordinary small reads are not taxed
(measured at 191–226 ms for a two-row read, the same as an unpaged one). Only a table bigger than a page
pays, one request per window.

### Tuning or turning it off

```csharp
var setup = new TikConnectionSetup("192.168.88.1", "admin", "")
{
    CliReadPageSize = 50,   // rows per slice; 0 reads each table in a single command
};
using var connection = setup.Create(TikConnectionType.MacTelnet);
```

Leave `CliReadPageSize` unset to keep each transport's own default — 100 on the MAC layer, off on
`Telnet`, `Ssh` and `WinboxCli`. Setting it on an IP transport is legitimate too, and costs about 30 % on a
large read (7.5 s against 5.8 s for that same table over Telnet).

A paged read **is not a snapshot**: the windows are separate commands, so a row inserted or removed
part-way through shifts the ones after it and can be seen twice or missed. A single-command read cannot do
that. For a table being edited concurrently, prefer an IP transport and `CliReadPageSize = 0`.

A table that removes its own rows — the connection-tracking table, `/ip/firewall/connection`, is the one
you will meet — can lose a row between the moment a window picks it and the moment the window prints it.
RouterOS then abandons that window, and the connection simply takes it again; you do not see it. Only if
the same window fails four times in a row is the read refused with
[`TikConnectionResponseIncompleteException`](Exception-handling), whose message suggests reading that table
with `CliReadPageSize = 0`.

**A filtered read is windowed too** — `LoadAll<T>(...)` with a filter, `LoadSingle`, `LoadByName` — and the
filter goes into the window itself, so the windows cover only the rows that match. A `LoadByName` is one
request whatever the size of the table it searches, and a filter matching more rows than fit a page is read
in slices like any other table, rather than arriving in one reply however large it is.

Row order is unaffected — the router lists ids in the same order it prints rows, so a windowed read returns
the same sequence as a single-command one. Ordered menus such as `/ip/firewall/mangle` keep their rule order.

### A short read is refused rather than returned

Every read ends with the router's own count of what it sent — a window with the number of rows it holds,
any other read (a singleton, a menu with no `find` verb, or every read with `CliReadPageSize = 0`) with its
record count — and the rows read back must match it. A read that disagrees raises
[`TikConnectionResponseIncompleteException`](Exception-handling) instead of being returned, so a read is
either the whole answer or an exception. This check is exact, and it runs on every CLI transport, not only
the MAC layer.

Paging still matters on the MAC layer: the count *detects* a short answer, and paging is what keeps the
router from producing one. With `CliReadPageSize = 0` a large read is refused and retried rather than
returned short — correct, but slower than reading it in slices. Commands other than reads have no count to
check; for those the connection watches the packet loss instead and raises the same exception when it
cannot vouch for the answer.

## Troubleshooting: MAC-layer transports time out while every IP transport works

If `MacTelnet` fails with `Cannot log in. Timed out waiting for expected MAC-layer packet` (or
`WinboxCliMac` with `MAC-WinBox: bad challenge (none)`) while API / REST / Telnet / SSH / WinBox-over-IP
are all healthy, the fault is almost always **your host's broadcast send path**, not the router and not
the library.

The message ends with the route the session used — `local interface '<name>' (<description>)` and whether
the data went to the router's address or to the subnet broadcast. On a machine with several adapters,
check that the named interface is the one actually cabled to the router.

### Why this symptom pattern is so misleading

MNDP discovery and MAC-Telnet use the broadcast path in *opposite directions*:

| | Direction | Your transmit path involved? |
|---|---|---|
| MNDP discovery | the router **broadcasts to you**; you only receive | **no** |
| MAC-Telnet / WinBox-MAC `SESSIONSTART` | **you send** a directed broadcast to `<subnet>.255:20561` | **yes** |

So the router keeps showing up in MNDP and *looks* perfectly reachable even when your broadcast
transmit path is completely dead. **Do not take "the router appears in MNDP" as evidence that
MAC-Telnet should work.** Working unicast IP transports prove nothing either — Windows selects the
outgoing interface separately for unicast and for broadcast.

### The usual cause: a stale address on a disconnected adapter

A **disconnected** adapter that still holds a DHCP lease in the router's subnet will hijack broadcast
routing if its interface metric is better than the live adapter's. The asymmetry is what makes it hard
to spot:

* the stale address is marked `Deprecated`, and Windows **does** skip it when choosing a *unicast*
  source address — so every IP transport keeps working;
* but the `<subnet>.255/32` on-link route on that dead adapter is **still installed** and still wins
  broadcast route selection on metric — so every `SESSIONSTART` leaves via the dead NIC and vanishes.

Typical origin: the machine was moved from Wi-Fi to a wired (or Hyper-V bridged) connection while the
Wi-Fi DHCP lease was still live, and the lease was never released.

### Diagnostic order (Windows)

```powershell
# 1. THE test — broadcast and unicast must resolve to the SAME, live interface.
Find-NetRoute -RemoteIPAddress <subnet>.255
Find-NetRoute -RemoteIPAddress <router-ip>

# 2. Any Deprecated address on a disconnected adapter in the router's subnet?
Get-NetIPAddress -AddressFamily IPv4 |
    Select-Object InterfaceAlias, IPAddress, PrefixLength, AddressState

# 3. A dead interface with a better (lower) metric than the live one?
Get-NetIPInterface -AddressFamily IPv4 |
    Select-Object ifIndex, InterfaceAlias, ConnectionState, InterfaceMetric |
    Sort-Object InterfaceMetric

# 4. Anything squatting on the MAC-Telnet / MNDP ports?
Get-NetUDPEndpoint | Where-Object { $_.LocalPort -in 5678,20561 } |
    Select-Object LocalAddress, LocalPort,
                  @{n='Proc';e={(Get-Process -Id $_.OwningProcess -EA SilentlyContinue).ProcessName}}
```

If step 1 reports different interfaces, that is your bug. Fix it by releasing the stale lease
(`Remove-NetIPAddress`, or `ipconfig /release` on that adapter), or durably by demoting the unused
adapter below the live one (`Set-NetIPInterface -InterfaceIndex <n> -InterfaceMetric 100`), then re-run
step 1 — it must name the live adapter.

### Router side — ruling it out

Check **both** settings; `mac-winbox` is separate from `mac-server`, and each must be `all` or include
the interface you connect through:

```
/tool/mac-server/print
/tool/mac-server/mac-winbox/print
```

### Library-side view

A byte-level trace shows immediately which side is at fault — outbound-only traffic means the packets
never left your host properly:

```
mikrotik_call transport=MacTelnet traceLevel=bytes traceChannels=['mactelnet.udp'] includeRouterLog=true
```

In the host-misconfiguration case this shows several `>>` events and **zero** `<<` events, and the
router's own log records no MAC-Telnet login attempt at all. See
[Communication debugging](Communication-debugging).

### Protocol details worth knowing

* **The reply's source IP is `0.0.0.0`.** MAC-Telnet is designed for routers with no IP configured, so
  the answer is an L2 frame addressed to the source MAC from your packet header, with a null IP source.
  Never filter received datagrams by remote endpoint.
* **Your own broadcast comes back to you.** Discard datagrams whose source MAC equals your own or you
  will "receive" your own `SESSIONSTART` and conclude it succeeded. tik4net already does this.
* **The packet counter is a cumulative byte offset, not a packet number, and the ACK is cumulative
  with it.** The router acknowledges the offset *past* the packet it received (`counter + payload
  length`), so an ACK means "I have consumed everything up to here". Two consequences follow, and both
  bite anyone implementing this layer:
  * Acknowledging a packet's own start offset makes the router believe it was lost and retransmit it
    forever.
  * A lost packet is a **hole** the router cannot acknowledge past. Everything sent after it is stuck
    behind it even though it arrived, so the packet that has to be resent is always the **oldest**
    unacknowledged one — not the most recent. tik4net keeps a queue of unacknowledged packets and
    retransmits from its head (byte-identical, so a packet that did arrive is simply seen as a
    duplicate), up to 8 attempts about 400 ms apart.
* **The layer is a single ordered byte stream, shared by whatever rides on it.** That is why WinBox
  over the MAC layer can run several commands at once yet still stall behind one lost datagram, and why
  a MAC transport is slower than its TCP sibling: every frame is acknowledged individually.

### An MNDP listener can block discovery

Any other tool holding UDP 5678 (a neighbor viewer left running, for example) stops a second MNDP
listener from seeing anything — including tik4net's own discovery when you do not supply `routerMac`.
Supplying a known MAC address (see [above](#bypass-mndp-with-a-known-mac-address)) sidesteps discovery
entirely.

## Notes

* The router's MAC address is resolved via MNDP (UDP 5678). If your host has multiple NICs,
  tik4net prefers the one on the same subnet as the router — this avoids picking Hyper-V or
  VPN virtual adapters.
* SESSIONSTART is sent as a subnet broadcast; DATA and ACK packets use unicast to the router's IP.
* The session is unencrypted after EC-SRP5 auth — suitable for local management networks only.
* MAC-Telnet is deprecated in newer RouterOS versions in favour of SSH, but remains functional.

## Acknowledgements

The MAC-Telnet implementation builds on protocol research by the MikroTik reverse-engineering community:

* **[subixonfire/winbox-terminal-protocol](https://github.com/subixonfire/winbox-terminal-protocol)** (MIT) —
  primary reference for Curve25519 EC-SRP5 authentication math and AES-128/HMAC stream key derivation.
* **winbox_terminal_client.py** (same community) — `gen_stream_keys` and custom HKDF expand algorithm.
* **KC.MacTelnet** — C# reference implementation that confirmed the big-endian encoding of the
  22-byte MAC-layer header fields (session_key, client_type); a subtle protocol detail that
  caused silent session rejection when encoded as little-endian.

## See also

* [MNDP](MNDP) — router discovery without a connection
* [RoMON connection](RoMON-connection) — MAC-Telnet to a RoMON agent, and on to routers beyond it
* [SSL-connection](SSL-connection) — encrypted API connection
