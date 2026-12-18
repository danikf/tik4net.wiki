# MNDP — finding routers on the segment

MNDP is how MikroTik devices announce themselves on a local segment. tik4net listens for those broadcasts,
so you can find routers whose IP or MAC you do not know — and the MAC-layer transports use it to resolve a
router's MAC on their own. **No connection and no credentials are needed**: it is a passive listen on UDP
5678.

The entry point is `MndpHelper`, in the `tik4net.Mndp` namespace.

## Discover all routers on the local network

```cs
using tik4net.Mndp;

var items = MndpHelper.Discover();   // waits up to 60 s
foreach (var item in items)
{
    Console.WriteLine($"{item.IPv4}  {item.Mac}  {item.Identity}  {item.Version}");
}
```

You can control the timeout and stop as soon as the first router is found:

```cs
var items = MndpHelper.Discover(
    timeout: TimeSpan.FromSeconds(5),
    encoding: System.Text.Encoding.GetEncoding("iso-8859-1"),
    stopWhenFirstFound: true);
```

* It listens on the calling thread for the whole timeout, or until the first answer with `stopWhenFirstFound`.
* There is one result per MAC: routers that share an IP — factory-default ones all announce `192.168.88.1` — are
  each returned.
* A router announces from every interface with that interface's MAC, so a router the client hears through several
  interfaces — the ports of a bridge, heard over Wi-Fi and Ethernet — is returned once per interface. The results
  differ in `Mac` and `InterfaceName` and share the `SoftwareId`.
* Several discoveries can run at once, in one process or several — they share the port.
* An empty result usually means the host firewall dropped the broadcast; MNDP does not cross routers.

## Look up a router's MAC address by IP

`FindMacByHost` is what the [MAC-layer transports](MAC-layer-transports) use to find a router's MAC. It returns the MAC as `AA:BB:CC:DD:EE:FF` — the same spelling `RouterMac` and `TikRouterAddress.FromMac` take, so the result can be handed straight to them — or `null` if the router is not found within the timeout (default 5 s).

It always listens for the whole timeout, and when two routers announce the same IP it returns `null` rather than
pick one: a MAC-layer session to the wrong router would write to it. Name the router by its MAC in that case.

One router announcing the IP from several interfaces is not two routers: announcements with the same software ID,
identity and board name, whose uptimes put the boot within a few seconds of each other, are taken for one router,
and the MAC of the first one heard is returned. A cloned VM keeps the software ID and the identity but not its boot
time, so two clones still give `null`, as does an announcement without a software ID or an uptime.

```cs
using tik4net.Mndp;

string? mac = MndpHelper.FindMacByHost("192.168.88.1");
if (mac != null)
    Console.WriteLine(mac);
else
    Console.WriteLine("Router not found via MNDP");
```

Custom timeout:

```cs
string? mac = MndpHelper.FindMacByHost("192.168.88.1", TimeSpan.FromSeconds(10));
```

## `TikInstanceDescriptor` fields

| Property | Description |
|----------|-------------|
| `Identity` | Router identity string |
| `IPv4` | IPv4 address (`IPAddress`); `IPAddress.Any` (`0.0.0.0`) when none was announced |
| `Mac` | MAC address as `"AA:BB:CC:DD:EE:FF"` |
| `Version` | RouterOS version string |
| `Platform` | Platform/board type |
| `BoardName` | Board name |
| `SoftwareId` | RouterOS software ID |
| `IPv6` | IPv6 address string (when announced) |
| `Unpack` | Unpack/compression flag announced by the router |
| `InterfaceName` | Interface from which the MNDP reply was sent |
| `IpDescription` | The IPv4 address, else the IPv6 address, else the MAC |
| `Uptime` | Router uptime (`TimeSpan`) |

## See also

* [MAC-layer transports](MAC-layer-transports) — reaching a router that has no IP address, using the MAC this finds
* [MikroTik documentation — Neighbor discovery](https://help.mikrotik.com/docs/display/ROS/Neighbor+discovery)
* [MCP server](MCP-server) — `mikrotik_discover` runs the same scan from an AI assistant
