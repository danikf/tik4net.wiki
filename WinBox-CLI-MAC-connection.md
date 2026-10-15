# WinBox CLI over MAC connection

`TikConnectionType.WinboxCliMac` drives the RouterOS console over the **encrypted WinBox channel on the MAC
layer (UDP 20561)** — no IP route needed, and unlike MAC-Telnet the whole session is encrypted. Use it to manage a
router on the same Ethernet segment that has no usable IP address. It is both a [CLI transport](CLI-transports)
and a [MAC-layer transport](MAC-layer-transports); those two pages describe its behaviour and limits.

```cs
using tik4net;
using tik4net.WinboxCliMac;

var setup = new TikConnectionSetup(TikRouterAddress.FromMac("AA:BB:CC:DD:EE:FF"), "admin", "");

using (ITikMacCliConnection connection = setup.CreateWinboxCliMacConnection())
{
    Console.WriteLine(connection.CreateCommand("/system/identity/print").ExecuteScalar());
}
```

* With an IP address instead of a MAC, the MAC is found by [MNDP](MNDP) (up to 5 s); `routerMac:` or both
  coordinates skip it — see [Addressing the router](MAC-layer-transports#addressing-the-router).
* Per command it is about as fast as the TCP [WinBox CLI](WinBox-CLI-connection); opening costs about a second
  once the MAC is known.
* Requires RouterOS 6.43+ (the encrypted login).

## Router prerequisites

```
/tool mac-server mac-winbox set allowed-interface-list=all
```

This server is separate from the MAC-Telnet one (`/tool mac-server`). The user's group needs the `winbox` policy.

## See also

* [MAC-layer transports](MAC-layer-transports) — addressing, reconnects, large reads, troubleshooting
* [CLI transports](CLI-transports) — console behaviour, options and limits
* [WinBox CLI connection](WinBox-CLI-connection#the-winbox-channel) — login retries and the session limit
* [WinBox native over MAC](WinBox-Native-MAC-connection) — structured calls over the same channel
