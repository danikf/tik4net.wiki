# Entity helpers

The verbs that are not CRUD. Some RouterOS menus do more than hold rows — you ping from one, flush
another, take a snapshot of a third — and those actions are extension methods on `ITikConnection`,
grouped here by what you would be doing in WinBox rather than by which class they live on.

They are spelled like CRUD. A verb on one row takes the row, as `connection.Save(entity)` does —
`connection.Renew(client)`, `connection.Enable(package)`. A verb on a whole menu names the menu —
`connection.FlushDnsCache()`, `connection.Ping(address, count)`.

They all need `using tik4net.Objects;` plus the entity's own namespace. Entities that have helpers are
marked ⁶ in the [entity reference](Entity-reference).

## Tools

| WinBox | tik4net |
|---|---|
| Tools → Ping | `connection.Ping("10.0.0.1", 4)` → `IList<ToolPing>` |
| Tools → Traceroute | `connection.Traceroute("10.0.0.1")` → `IList<ToolTraceroute>` |
| Tools → Torch | `connection.Torch("ether1", TimeSpan.FromSeconds(5))` → `IList<ToolTorch>` |
| Tools → Wake on LAN | `connection.ExecuteWol("00:11:22:33:44:55", "ether1")` |

```cs
using tik4net.Objects;
using tik4net.Objects.Tool;

foreach (ToolPing reply in connection.Ping("10.0.0.1", 4))
    Console.WriteLine($"{reply.Host}  {reply.Time}  loss={reply.PacketLoss}");
```

### Ping and traceroute options

`ToolPingOptions` and `ToolTracerouteOptions` name the address and, optionally, how to reach it. Give them to the same
methods in place of the address:

```cs
using tik4net.Objects;
using tik4net.Objects.Tool;

// Does a full-size packet get through without being split?
var fullSize = new ToolPingOptions("10.0.0.1") { Size = 1500, DoNotFragment = true, Interval = TimeSpan.FromMilliseconds(200) };
foreach (ToolPing reply in connection.Ping(fullSize, 5))
    Console.WriteLine(reply);

// Look 10 hops far, half a second for each.
var trace = new ToolTracerouteOptions("10.0.0.1") { MaxHops = 10, Timeout = TimeSpan.FromMilliseconds(500) };
foreach (ToolTraceroute hop in connection.Traceroute(trace))
    Console.WriteLine($"{hop.Address}  {hop.Last}");
```

| Option | Ping | Traceroute | Value |
|---|---|---|---|
| `Interface` | ✅ | ✅ | the interface to send from |
| `SrcAddress` | ✅ | ✅ | the address to send from, one of the router's own |
| `Vrf` | ✅ | ✅ | the VRF to look the address up in. RouterOS 7 |
| `RoutingTable` | ✅ | ✅ | the routing table to look it up in. RouterOS 6 |
| `Size`, `Dscp` | ✅ | ✅ | the packet's size in bytes, headers included, and its DSCP |
| `DoNotFragment` | ✅ | ✅ | the packet must not be split. On traceroute RouterOS 7 only, and refused over WinBox native |
| `Interval` | ✅ | | the time between echoes, 10 ms to 5 s |
| `Ttl` | ✅ | | the time to live |
| `ArpPing` | ✅ | | ask with ARP; needs `Interface` |
| `MaxHops`, `Timeout` | | ✅ | how far to look, and how long to wait for each hop |
| `Protocol`, `Port` | | ✅ | ICMP or UDP, and the UDP port |
| `UseDns` | | ✅ | show hops by name |

* An option you do not set is not sent, and one the router does not have is refused with `TikCommandTrapException`.
* `Traceroute(options, count)` runs several rounds and returns every hop once a round; `hop.Sent` is the round.
* A silent hop costs the whole `Timeout`, a second by default. For an address that may not answer, set `MaxHops` and
  `Timeout`: over REST and the CLI transports a long trace can outlast the connection's receive timeout.

### Torch

`Torch` watches the interface for the given time, then stops torch on the router and returns every row it reported:
each flow once a second, plus each second's total row, the one without `SrcAddress`. It runs as a monitor, so it
needs the `Listen` capability. Over REST and the CLI transports, torch arrives as a frame every few
seconds, so a window of a few seconds can return no rows there. To watch only some of the traffic, give it
[`ToolTorchOptions`](Monitors-and-streaming#torch-with-filters) in place of the interface name.

`ExecuteWol` takes the MAC either as a `string` or as a
[`MacAddress`](Entity-value-types#macaddress); the interface is optional. A null, empty or malformed MAC throws
`ArgumentNullException` / `ArgumentException` before anything is sent.

### RoMON

| WinBox | tik4net |
|---|---|
| Tools → RoMON → Discovery | `connection.RomonDiscover(TimeSpan.FromSeconds(3))` → `IList<ToolRomonDiscover>` |
| Tools → RoMON → Ping | `connection.RomonPing("AA:BB:CC:DD:EE:FF", 4)` → `IList<ToolRomonPing>` |

Both run on the router you are connected to and need RoMON enabled there (`ToolRomon.Enabled`);
otherwise the router answers `RoMON not running`. A RoMON id is MAC-shaped but is not necessarily any
interface's MAC — take it from a neighbour's `Address`, or from the target's own `ToolRomon.CurrentId`.

```cs
using tik4net.Objects;
using tik4net.Objects.Tool.Romon;

foreach (ToolRomonDiscover neighbour in connection.RomonDiscover(TimeSpan.FromSeconds(3)))
{
    Console.WriteLine($"{neighbour.Address}  {neighbour.Identity}  hops={neighbour.Hops}");
    foreach (ToolRomonPing reply in connection.RomonPing(neighbour.Address.Value!, 2))
        Console.WriteLine($"    {reply.Time.Value?.ToString() ?? reply.Status.Value}");
}
```

`RomonDiscover` scans for the given number of seconds (at least 2) and returns each neighbour once. The
router itself reports the neighbour set on every one-second refresh; the helper keeps the latest report.

## Log

Reading the log is an entity (`Log`, `/log`). **Writing** to it is a helper — one method per severity,
each mapping to the router's own `/log info|warning|error|debug`:

```cs
connection.LogInfo("provisioning started");
connection.LogWarning("unexpected value, using the default");
connection.LogError("could not reach the peer");
connection.LogDebug("rule 4 matched");
```

Useful for leaving a trace of your own changes where the router's admin will actually look for it.

## Monitors — one reading instead of a stream

`monitor` in the CLI runs until you stop it. When all you want is the current values, these take a
single snapshot and return:

```cs
using tik4net.Objects.Interface;
using tik4net.Objects.Interface.Ethernet;

InterfaceMonitorTraffic t = connection.GetInterfaceMonitorTrafficSnapshot("ether1");
Console.WriteLine($"{t.RxBitsPerSecond} / {t.TxBitsPerSecond}");

EthernetMonitor e = connection.GetEthernetMonitorSnapshot("ether1");
Console.WriteLine($"{e.Status}  {e.Rate.Value?.Value} bit/s  full-duplex={e.FullDuplex}");

var p = connection.GetInterfacePppoeClientMonitorSnapshot("pppoe-out1");
```

For a **continuous** stream — torch, or a monitor you keep open — see [Monitors and streaming](Monitors-and-streaming#running-monitors).
On every target framework each of these commands also runs to a callback until you cancel it: `PingMonitorAsync`,
`InterfaceMonitorTrafficAsync` and [the others](Monitors-and-streaming#a-command-to-a-callback).
On net10.0 each has a typed stream for an `await foreach`: `PingStreamAsync`, `TracerouteStreamAsync`,
`TorchStreamAsync`, `EthernetMonitorStreamAsync`, `InterfaceMonitorTrafficStreamAsync` and
`InterfacePppoeClientMonitorStreamAsync`.

## Awaiting a helper

A helper that waits for the router's answer has an awaitable twin taking a `CancellationToken`: `PingAsync`,
`TracerouteAsync`, `RomonDiscoverAsync`, `RomonPingAsync`, `GetInterfaceMonitorTrafficSnapshotAsync`,
`GetEthernetMonitorSnapshotAsync` and `GetInterfacePppoeClientMonitorSnapshotAsync`; and, from 5.1, `RebootAsync`,
`ShutdownAsync`, `RunAsync`, `RunScriptAsync`, `ExecuteScriptAsync`, `StartScriptAsync`, `SaveBackupAsync` and
`FlushDnsCacheAsync`. Each sends the same command as its synchronous form and needs the `AsyncCommands` capability. The
other fire-and-forget verbs (the log writers, the DHCP row verbs) have no twin.

```cs
using tik4net.Objects;
using tik4net.Objects.Interface;
using tik4net.Objects.Tool;

IList<ToolPing> replies = await connection.PingAsync("10.0.0.1", 4, cancellationToken);
InterfaceMonitorTraffic now = await connection.GetInterfaceMonitorTrafficSnapshotAsync("ether1", cancellationToken);
```

## DHCP

Verbs on one row of a DHCP menu. Load the row, then hand it to the verb, which addresses it by its `.id`:

```cs
using tik4net.Objects.Ip;
using tik4net.Objects.Ip.DhcpServer;

IpDhcpClient client = connection.LoadList<IpDhcpClient>().First();
connection.Renew(client);     // /ip/dhcp-client/renew
connection.Release(client);   // /ip/dhcp-client/release

DhcpServerLease lease = connection.LoadList<DhcpServerLease>().First();
connection.MakeStatic(lease);  // /ip/dhcp-server/lease/make-static
connection.CheckStatus(lease); // /ip/dhcp-server/lease/check-status

connection.ResetAlert(connection.LoadList<DhcpServerAlert>().First());  // /ip/dhcp-server/alert/reset-alert
connection.ResetCounters(connection.LoadList<IpDhcpRelay>().First());   // /ip/dhcp-relay/reset-counters
```

## Caches and snapshots

```cs
connection.FlushDnsCache();          // /ip/dns/cache/flush
connection.TakeAccountingSnapshot(); // /ip/accounting/snapshot/take
```

`TakeAccountingSnapshot` is the one that matters for correctness: `/ip/accounting/snapshot` is only
refreshed when you ask for it, so reading the snapshot entity without taking one first gives you the
previous reading.

## Scripts

*5.1, in development.* Run a script from `/system/script`, by the row or by its name:

```cs
using tik4net.Objects.TikSystem;

SystemScript backup = connection.LoadByName<SystemScript>("backup");
connection.Run(backup);              // /system/script/run, by its .id
connection.RunScript("backup");      // finds the row by name, then runs it the same way
```

The call returns once the router has started the script; it does not wait for the script to end, and what the script
prints is not returned (over a terminal nothing comes back at all). To see what it did, have the script log a line and
read `/log`. A name no script has throws `TikNoSuchItemException`. Both have an awaitable twin, `RunAsync` and
`RunScriptAsync`.

### Running script text and reading its output

*5.1, in development.* `/execute` runs script text that is not stored on the router. `ExecuteScript` waits for it and
returns what it printed; `StartScript` starts it as a background job and returns the job's `.id`:

```cs
using tik4net.Objects;

string identity = connection.ExecuteScript(":put [/system identity get name]");   // "MikroTik"
string job = connection.StartScript(":delay 10s; :log info done");                 // "*15"
```

The output is every `:put` line joined by CR LF, with no line break after the last, exactly as the router returns it on
every transport. A script that ends with `:error` is not an exception: its message is the last line of the output
(`boom (:error; line 1)`), as at the console. `ExecuteScript` needs RouterOS 7 (RouterOS 6 refuses `as-string`);
`StartScript` works on both. WinBox native has no window that runs script text, so both throw
`TikPathNotMappedException` there; a script stored in `/system/script` still runs with `Run`. The awaitable twins are
`ExecuteScriptAsync` and `StartScriptAsync`.

## Packages

```cs
using tik4net.Objects.TikSystem;

SystemPackage wireless = connection.LoadList<SystemPackage>()
    .Single(p => p.Name == "wireless");

connection.Disable(wireless);
connection.Enable(wireless);
// both take effect on the next reboot — RouterOS does not enable a package live
```

## Configuration backup

*5.1, in development.* Save the configuration to a `.backup` file on the router:

```cs
using tik4net.Objects.TikSystem;

connection.SaveBackup("before-upgrade");                 // /system/backup/save → before-upgrade.backup
connection.SaveBackup("before-upgrade", "a-password");  // encrypted with the password
```

The call returns once the file is written; it is a row of `/file` (the `File` entity) from then on. Without a password
the file is not encrypted, and without a name the router names it after its identity and the date. A file of the same
name is replaced. The awaitable twin is `SaveBackupAsync`.

## Reboot and shutdown

*5.1, in development.* Two commands with no entity: they read nothing and return nothing.

```cs
using tik4net.Objects.TikSystem;

connection.Reboot();     // /system/reboot
// or
connection.Shutdown();   // /system/shutdown — the router stays off until it is powered on
```

Each returns once the router has taken the command, and then closes the connection: `connection.IsOpened` is
`false` afterwards, on every transport. Open a new connection once the router is back. Over the API the router answers
`!done`; at the console (Telnet, SSH, MAC-Telnet, WinBox CLI) it first asks `Reboot, yes? [y/N]`, and the library answers
`y`. A raw command (`CreateRawCommand("/system reboot")`) is sent as written, and its question is not answered for you.

A connection lost before the router took the command throws. That is ambiguous, because the router may be going down
anyway: connect again and read `uptime` from `SystemResource` to find out. A session holding Safe Mode loses its
unapplied changes, as a dropped Safe Mode session does; release Safe Mode first to keep them.

`RebootAsync` and `ShutdownAsync` observe their token only until the command is sent: a sent reboot cannot be taken
back.

## IPsec keys

RSA key management on `/ip/ipsec/key`, which is file-based rather than row-based:

```cs
using tik4net.Objects.Ip.Ipsec;

connection.GenerateIpsecKey("peer-a");                       // IpsecKeySize.Bits2048
connection.GenerateIpsecKey("peer-c", IpsecKeySize.Bits4096); // or Bits8192: the sizes the router takes
connection.ExportIpsecPublicKey("peer-a", "peer-a-pub.pem"); // writes to the router's file system
connection.ImportIpsecKey("peer-b", "peer-b-pub.pem");       // optional passphrase for a private key
```

Export and import work against files **on the router**, so pair them with `/file` (the `File` entity)
to get the result off the box.

## Writing your own

A helper is a plain extension method that builds a command — nothing privileged. Spell it the way the
library's own are: the row as the argument for a verb on one row, the menu in the name for a verb on the
whole menu, and no verbs on the entity class itself:

```cs
[TikEntity("/my/menu")]
public class MyMenu
{
    [TikProperty(".id", IsReadOnly = true, IsMandatory = true)]
    public string? Id { get; private set; }
}

public static class MyMenuConnectionExtensions
{
    // a verb on one row: connection.Restart(row)
    public static void Restart(this ITikConnection connection, MyMenu row)
    {
        connection.CreateCommandAndParameters("/my/menu/restart", TikSpecialProperties.Id, row.Id!)
            .ExecuteNonQuery();
    }

    // a verb on the menu: connection.DoTheThingOnMyMenu(name)
    public static void DoTheThingOnMyMenu(this ITikConnection connection, string name)
    {
        ITikCommand cmd = connection.CreateCommand("/my/menu/do-the-thing",
            connection.CreateParameter("name", name, TikCommandParameterFormat.NameValue));
        cmd.ExecuteNonQuery();
    }
}
```

Name the class after the entity it serves — `MyMenuConnectionExtensions` for `MyMenu`. That is the
convention the [entity reference](Entity-reference)'s ⁶ marker is derived from, and a unit test holds
it, so a helper class named after the wrong entity fails the build rather than going unlisted.

## See also

* [Entity reference](Entity-reference) — which menus are covered, and which have helpers
* [Entity value types](Entity-value-types) — `MacAddress`, `TikDuration` and the rest
* [Monitors and streaming](Monitors-and-streaming) — continuous monitors, torch, listen
* [Custom entities](High-level-API-custom-entities) — writing the entity a helper belongs to
