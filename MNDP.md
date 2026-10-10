# The MikroTik Neighbor Discovery Protocol

MNDP is how MikroTik devices announce themselves on a local segment. tik4net listens for those broadcasts,
so you can find routers whose IP or MAC you do not know — and the MAC-layer transports use it to resolve a
router's MAC on their own. **No connection and no credentials are needed**: it is a passive listen on UDP
5678.

Further reading:

* https://help.mikrotik.com/docs/display/ROS/Neighbor+discovery
* http://wirelessconnect.eu/articles/mndp
* https://hadler.me/cc/mikrotik-neighbor-discovery-mndp/
* https://github.com/xmegz/MndpTray/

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

`Discover` asks once a second and listens on the calling thread for the whole timeout, or until the first router
answers when `stopWhenFirstFound` is set. It needs no thread-pool thread, so it works the same in an app whose pool is
busy. Several discoveries can run at once, in one process or several: the port is shared, and every one of them hears
the routers' answers. A packet on port 5678 that is not a router announcement is skipped.

## Look up a router's MAC address by IP

`FindMacByHost` is a convenience helper used internally by `MacTelnetConnection` to resolve the router MAC needed for Layer-2 transport. It returns the MAC as `AA:BB:CC:DD:EE:FF` — the same spelling `RouterMac` and `TikRouterAddress.FromMac` take, so the result can be handed straight to them — or `null` if the router is not found within the timeout (default 5 s).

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
| `IPv4` | IPv4 address (`IPAddress`) |
| `Mac` | MAC address as `"AA:BB:CC:DD:EE:FF"` |
| `Version` | RouterOS version string |
| `Platform` | Platform/board type |
| `BoardName` | Board name |
| `SoftwareId` | RouterOS software ID |
| `IPv6` | IPv6 address string (when announced) |
| `Unpack` | Unpack/compression flag announced by the router |
| `InterfaceName` | Interface from which the MNDP reply was sent |
| `Uptime` | Router uptime (`TimeSpan`) |
## See also

* [MAC-Telnet connection](MAC-Telnet-connection) — reaching a router that has no IP address, using the MAC this finds
* [MCP server](MCP-server) — `mikrotik_discover` runs the same scan from an AI assistant
