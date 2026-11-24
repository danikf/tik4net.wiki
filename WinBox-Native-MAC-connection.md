# WinBox native over MAC connection

`TikConnectionType.WinboxNativeMac` is [WinBox native](WinBox-Native-connection) — structured WinBox calls, no
console — carried over the **MAC layer (UDP 20561)** instead of TCP 8291, so it needs no IP route to the router.
It is a [MAC-layer transport](MAC-layer-transports); everything on the WinBox native page applies here unchanged.

> ⚠️ **Experimental**, like [WinBox native](WinBox-Native-connection). For production work over the MAC layer use
> [WinBox CLI over MAC](WinBox-CLI-MAC-connection) — the same encrypted channel, driving the router's own console.
> Switching is one line.

```cs
using tik4net;
using tik4net.WinboxNativeMac;

var setup = new TikConnectionSetup(TikRouterAddress.FromMac("AA:BB:CC:DD:EE:FF"), "admin", "");

using (ITikWinboxNativeMacConnection connection = setup.CreateWinboxNativeMacConnection())
{
    Console.WriteLine(connection.CreateCommand("/system/identity/print").ExecuteScalar());
}
```

* With an IP address instead of a MAC, the MAC is found by [MNDP](MNDP) (up to 5 s); pass `routerMac` or both
  coordinates to skip it — see [Addressing the router](MAC-layer-transports#addressing-the-router).
* Session mappings and other settings go in the `configure` callback, before the connection opens:

```cs
using ITikWinboxNativeMacConnection connection = setup.CreateWinboxNativeMacConnection("AA:BB:CC:DD:EE:FF", c =>
{
    c.PathAlias("/ppp/secret", "/ppp/ppp-secret");      // see WinBox native → Session mappings
});
```

* Requires RouterOS 6.43+ (the encrypted login).

## Router prerequisites

```
/tool mac-server mac-winbox set allowed-interface-list=all
```

The user's group needs the `winbox` policy.

## Specific to the MAC layer

* **The router's `.jg` catalog is loaded over the MAC layer** when the connection opens, which takes longer than
  over TCP and may not finish on a lossy link. The open then tries again on a new session, starting from what it has
  already fetched, and fails with `TikConnectionLoginException` if the catalog still cannot be read. A warm
  [catalog cache](WinBox-Native-connection#catalog-cache) (shared with the TCP transport) removes the cost.
* **Concurrent commands** work as over TCP, but one lost packet holds up everything behind it.
* **A dropped idle session** is reopened for **reads** only; a write on it throws
  `TikConnectionSessionClosedException`, meaning it did not run — see
  [Behaviour to know](MAC-layer-transports#behaviour-to-know).
* `SafeModeUnroll` closes the connection, which rolls back, as on TCP.

## See also

* [WinBox native connection](WinBox-Native-connection) — mappings, coverage, errors
* [MAC-layer transports](MAC-layer-transports) — addressing, reconnects, troubleshooting
* [WinBox CLI connection](WinBox-CLI-connection#the-winbox-channel) — login retries and the session limit
