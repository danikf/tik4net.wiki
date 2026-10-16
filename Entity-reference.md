# Entity reference

Which RouterOS menus the O/R mapper covers, and what each one's class is called. This page assumes you
already know the menus — it answers *"is it covered, and what do I type?"*, not what the fields mean.
For what an entity **is**, see [High-level API entities](High-level-API-with-O-R-mapper#what-an-entity-is).

## Guessing the class name

You usually do not need the table. The path is the name, and the menu is the namespace:

| RouterOS | C# |
|---|---|
| `/interface/vlan` | `tik4net.Objects.Interface.InterfaceVlan` |
| `/ip/firewall/filter` | `tik4net.Objects.Ip.Firewall.FirewallFilter` |
| `/system/resource` | `tik4net.Objects.System.SystemResource` |
| `/queue/simple` | `tik4net.Objects.Queue.QueueSimple` |

Where the menu already repeats itself the prefix is dropped once — hence `FirewallFilter` rather than
`IpFirewallFilter`.

## Markers

A marker changes what you can do with the entity, so read these once and the table needs no prose:

* **¹ Singleton** — one row, not a list. Read it with `LoadSingle<T>()`; there is no add or remove.
* **² Fields are read-only** — the router builds these rows (registration tables, active sessions,
  caches). The menu has no `add` and no `set`, so `Save` is refused.
* **³ Rows can be removed** — always alongside ², and the difference that matters: `Delete` works even
  though nothing on the row can be written. Disconnecting a PPP or HotSpot session and de-authenticating
  a wireless client are all of this shape.
* **⁴ Ordered** — position decides behaviour, first match wins. `Move` applies, and
  [`SaveListDifferences`](High-level-API-CRUD#ordered-entities) applies your list's order to the
  router.
* **⁵ Live counters** — bytes/packets come from a second `print stats` query, not from `print detail`.
  See [`IncludeCliStats`](High-level-API-custom-entities#tikentity-options).
* **⁶ Has helpers** — the menu has verbs beyond CRUD; see [Entity helpers](Entity-helpers).

**RouterOS 7+**, **RouterOS ≤ 6**, **RouterOS 7.22+** — the releases the menu is in, as the lab measured it on
7.24.5, 7.21.5 and 6.49.13 (`MinRouterOs` / `MaxRouterOs` on `[TikEntity]`). A bound, not the release that introduced
it: "7+" is "in 7.x, not in 6.49". Fields carry the same pair on `[TikProperty]` (the OSPF and NTP fields RouterOS 7
added, the BGP fields it dropped); `TikRouterOsRange.Has<TEntity>(version, nameof(Property))` asks either.

An unmarked entity offers all four verbs. A handful of menus sit between the two — `/routing/ospf/neighbor`
takes a `set` on its `comment` and nothing else, so it carries no marker; the class's XML doc says what its
menu accepts. Whatever the markers say, the mapper refuses a verb the menu has not got, naming it.

## Notes shared by several entities

**The `*-server` singletons** — `/interface/l2tp-server/server`, `/interface/ovpn-server/server`,
`/interface/pptp-server/server`, `/interface/sstp-server/server` — are read **without** `=detail=`:
RouterOS rejects it on them, and `print` answers `!empty`. Nothing to do on your side; it is why those
entities look different if you read the source.

**Wireless is two drivers, and the router decides which one it has.** `/interface/wireless`
(`InterfaceWireless` and the `/interface/wireless/*` sub-menus) is the legacy driver;
`/interface/wifi` is the current one. They are not interchangeable and which exists depends on the
RouterOS version and the installed package set — check the router before picking the entity.

**CAPsMAN likewise.** `/caps-man` is the older manager; newer RouterOS versions also expose the wifi
generation of it. Same rule: look at the router.

**A few fields changed their name between RouterOS 6 and 7; the property reads either.** It is read under
whichever name the router prints and saved under the name it was read under, so the same code works on both:

| Property | RouterOS 6 | RouterOS 7 | Saving |
|---|---|---|---|
| `IpService.Address` | `address` | `available-from` | always as `address`, which RouterOS 7 still accepts |
| `ToolEmail.Server` | `address` | `server` | under the name it was read — load before saving to a RouterOS 6 router |

```cs
var ftp = connection.LoadAll<IpService>().Single(s => s.Name == "ftp");
ftp.Address = new TikValueList<string>("192.168.88.0/24");   // available-from on RouterOS 7, address on 6
connection.Save(ftp);
```

**`/ip/firewall/connection` and the `*/active` and `*/registration-table` menus are the router's own
view of live state.** Their fields are read-only ², their rows come and go without you, and an `.id` you
kept from a previous read may be gone by the next one — so address a row you have just loaded.

**Those same menus accept `Delete` ³.** Dropping a row is how you disconnect a PPP user, kick a HotSpot
session, de-authenticate a wireless client or drop a tracked connection:

```cs
var session = connection.LoadSingleOrDefault<PppActive>(
    connection.CreateParameter("name", userName, TikCommandParameterFormat.Filter));

if (session != null)
    connection.Delete(session);          // disconnects the user
```

## The catalog

<!-- GENERATED by tik4net.unittests EntityCatalogMarkdown - do not edit by hand. -->

**172 entities** are mapped. Markers are explained in the legend above.

### /caps-man

Namespace `tik4net.Objects.CapsMan`.

| RouterOS path | Class | |
|---|---|---|
| `/caps-man/access-list` | `CapsManAccessList` | ⁴ |
| `/caps-man/channel` | `CapsManChannel` |  |
| `/caps-man/configuration` | `CapsManConfiguration` |  |
| `/caps-man/datapath` | `CapsManDatapath` |  |
| `/caps-man/interface` | `CapsManInterface` |  |
| `/caps-man/manager` | `CapsManManager` | ¹ |
| `/caps-man/provisioning` | `CapsManProvisioning` | ⁴ |
| `/caps-man/registration-table` | `CapsManRegistrationTable` | ² ³ |
| `/caps-man/security` | `CapsManSecurity` |  |

### /certificate

Namespace `tik4net.Objects.Certificate`.

| RouterOS path | Class | |
|---|---|---|
| `/certificate` | `Certificate` |  |

### /file

Namespace `tik4net.Objects.System`.

| RouterOS path | Class | |
|---|---|---|
| `/file` | `File` |  |

### /interface

Namespace `tik4net.Objects`.

| RouterOS path | Class | |
|---|---|---|
| `/interface` | `Interface` | ⁵ |
| `/interface/bonding` | `InterfaceBonding` |  |
| `/interface/bridge` | `InterfaceBridge` |  |
| `/interface/bridge/filter` | `BridgeFilter` | ⁴ |
| `/interface/bridge/nat` | `BridgeNat` | ⁴ |
| `/interface/bridge/port` | `BridgePort` |  |
| `/interface/bridge/settings` | `BridgeSettings` | ¹ |
| `/interface/bridge/vlan` | `BridgeVlan` |  |
| `/interface/eoip` | `InterfaceEoip` |  |
| `/interface/ethernet` | `InterfaceEthernet` |  |
| `/interface/ethernet/monitor` | `EthernetMonitor` | ² ⁶ |
| `/interface/gre` | `InterfaceGre` |  |
| `/interface/ipip` | `InterfaceIpip` |  |
| `/interface/l2tp-client` | `L2tpClient` |  |
| `/interface/l2tp-server/server` | `L2tpServer` | ¹ |
| `/interface/list` | `InterfaceList` |  |
| `/interface/list/member` | `InterfaceListMember` |  |
| `/interface/lte` | `InterfaceLte` |  |
| `/interface/monitor-traffic` | `InterfaceMonitorTraffic` | ² ⁶ |
| `/interface/ovpn-client` | `OvpnClient` |  |
| `/interface/ovpn-server/server` | `OvpnServer` |  |
| `/interface/pppoe-client` | `InterfacePppoeClient` |  |
| `/interface/pppoe-client/monitor` | `InterfacePppoeClientMonitor` | ² ⁶ |
| `/interface/pppoe-server/server` | `InterfacePppoeserverServer` |  |
| `/interface/pptp-client` | `PptpClient` |  |
| `/interface/pptp-server/server` | `PptpServer` | ¹ |
| `/interface/sstp-client` | `SstpClient` |  |
| `/interface/sstp-server/server` | `SstpServer` | ¹ |
| `/interface/vlan` | `InterfaceVlan` |  |
| `/interface/vrrp` | `InterfaceVrrp` |  |
| `/interface/vxlan` | `InterfaceVxlan` | RouterOS 7+ |
| `/interface/wifi` | `InterfaceWifi` | RouterOS 7+ |
| `/interface/wifi/access-list` | `WifiAccessList` | ⁴ RouterOS 7+ |
| `/interface/wifi/channel` | `WifiChannel` | RouterOS 7+ |
| `/interface/wifi/configuration` | `WifiConfiguration` | RouterOS 7+ |
| `/interface/wifi/datapath` | `WifiDatapath` | RouterOS 7+ |
| `/interface/wifi/provisioning` | `WifiProvisioning` | ⁴ RouterOS 7+ |
| `/interface/wifi/registration-table` | `WifiRegistrationTable` | ² ³ RouterOS 7+ |
| `/interface/wifi/security` | `WifiSecurity` | RouterOS 7+ |
| `/interface/wireguard` | `InterfaceWireguard` | RouterOS 7+ |
| `/interface/wireguard/peers` | `WireguardPeer` | RouterOS 7+ |
| `/interface/wireless` | `InterfaceWireless` |  |
| `/interface/wireless/access-list` | `WirelessAccessList` |  |
| `/interface/wireless/channels` | `WirelessChannels` |  |
| `/interface/wireless/registration-table` | `WirelessRegistrationTable` | ² ³ |
| `/interface/wireless/security-profiles` | `WirelessSecurityProfile` |  |
| `/interface/wireless/sniffer` | `WirelessSniffer` | ¹ |

### /ip

Namespace `tik4net.Objects.Ip`.

| RouterOS path | Class | |
|---|---|---|
| `/ip/accounting` | `IpAccounting` | ¹ RouterOS ≤ 6 |
| `/ip/accounting/snapshot` | `AccountingSnapshot` | ² ⁶ RouterOS ≤ 6 |
| `/ip/accounting/uncounted` | `AccountingUncounted` | ¹ ² RouterOS ≤ 6 |
| `/ip/accounting/web-access` | `AccountingWebAccess` | ¹ RouterOS ≤ 6 |
| `/ip/address` | `IpAddress` |  |
| `/ip/arp` | `IpArp` |  |
| `/ip/cloud` | `IpCloud` | ¹ |
| `/ip/dhcp-client` | `IpDhcpClient` |  |
| `/ip/dhcp-relay` | `IpDhcpRelay` |  |
| `/ip/dhcp-server` | `IpDhcpServer` |  |
| `/ip/dhcp-server/alert` | `DhcpServerAlert` |  |
| `/ip/dhcp-server/config` | `DhcpServerConfig` | ¹ |
| `/ip/dhcp-server/lease` | `DhcpServerLease` |  |
| `/ip/dhcp-server/network` | `DhcpServerNetwork` |  |
| `/ip/dhcp-server/option` | `DhcpServerOption` |  |
| `/ip/dns` | `IpDns` | ¹ |
| `/ip/dns/cache` | `DnsCache` | ² ⁶ |
| `/ip/dns/cache/all` | `DnsCacheAll` | ² |
| `/ip/dns/static` | `DnsStatic` | ⁴ |
| `/ip/firewall/address-list` | `FirewallAddressList` |  |
| `/ip/firewall/connection` | `FirewallConnection` | ² ³ |
| `/ip/firewall/connection/tracking` | `ConnectionTracking` | ¹ |
| `/ip/firewall/filter` | `FirewallFilter` | ⁴ ⁵ |
| `/ip/firewall/layer7-protocol` | `FirewallLayer7Protocol` |  |
| `/ip/firewall/mangle` | `FirewallMangle` | ⁴ ⁵ |
| `/ip/firewall/nat` | `FirewallNat` | ⁴ ⁵ |
| `/ip/firewall/raw` | `FirewallRaw` | ⁴ ⁵ |
| `/ip/firewall/service-port` | `FirewalServicePort` |  |
| `/ip/hotspot` | `HotspotServer` |  |
| `/ip/hotspot/active` | `HotspotActive` | ² ³ |
| `/ip/hotspot/ip-binding` | `HotspotIpBinding` |  |
| `/ip/hotspot/profile` | `HotspotServerProfile` |  |
| `/ip/hotspot/user` | `HotspotUser` |  |
| `/ip/hotspot/user/profile` | `HotspotUserProfile` |  |
| `/ip/hotspot/walled-garden` | `HotspotWalledGarden` | ⁴ |
| `/ip/hotspot/walled-garden/ip` | `HotspotWalledGardenIp` | ⁴ |
| `/ip/ipsec/active-peers` | `IpsecActivePeers` | ² ³ |
| `/ip/ipsec/identity` | `IpsecIdentity` |  |
| `/ip/ipsec/installed-sa` | `IpsecInstalledSa` | ² |
| `/ip/ipsec/key/rsa` | `IpsecKey` | ⁶ RouterOS 7+ |
| `/ip/ipsec/mode-config` | `IpsecModeConfig` |  |
| `/ip/ipsec/peer` | `IpsecPeer` |  |
| `/ip/ipsec/policy` | `IpsecPolicy` | ⁴ |
| `/ip/ipsec/profile` | `IpsecProfile` |  |
| `/ip/ipsec/proposal` | `IpsecProposal` |  |
| `/ip/neighbor` | `IpNeighbor` | ² |
| `/ip/pool` | `IpPool` |  |
| `/ip/proxy` | `IpProxy` | ¹ |
| `/ip/proxy/access` | `IpProxyAccess` | ⁴ |
| `/ip/route` | `IpRoute` |  |
| `/ip/service` | `IpService` |  |
| `/ip/settings` | `IpSettings` | ¹ |
| `/ip/socks` | `IpSocks` | ¹ |
| `/ip/ssh` | `IpSsh` | ¹ |
| `/ip/traffic-flow` | `IpTrafficFlow` | ¹ |
| `/ip/traffic-flow/target` | `IpTrafficFlowTarget` |  |
| `/ip/upnp` | `IpUpnp` | ¹ |
| `/ip/upnp/interfaces` | `IpUpnpInterface` |  |

### /log

Namespace `tik4net.Objects`.

| RouterOS path | Class | |
|---|---|---|
| `/log` | `Log` | ² ⁶ |

### /ping

Namespace `tik4net.Objects.Tool`.

| RouterOS path | Class | |
|---|---|---|
| `/ping` | `ToolPing` | ² ⁶ |

### /ppp

Namespace `tik4net.Objects.Ppp`.

| RouterOS path | Class | |
|---|---|---|
| `/ppp/aaa` | `PppAaa` | ¹ |
| `/ppp/active` | `PppActive` | ² ³ |
| `/ppp/profile` | `PppProfile` |  |
| `/ppp/secret` | `PppSecret` |  |

### /queue

Namespace `tik4net.Objects.Queue`.

| RouterOS path | Class | |
|---|---|---|
| `/queue/simple` | `QueueSimple` | ⁴ ⁵ |
| `/queue/tree` | `QueueTree` | ⁵ |
| `/queue/type` | `QueueType` |  |

### /radius

Namespace `tik4net.Objects.Radius`.

| RouterOS path | Class | |
|---|---|---|
| `/radius` | `Radius` |  |
| `/radius/incoming` | `RadiusIncoming` | ¹ |

### /routing

Namespace `tik4net.Objects.Routing`.

| RouterOS path | Class | |
|---|---|---|
| `/routing/bgp/advertisements` | `BgpAdvertisements` | ² |
| `/routing/bgp/connection` | `BgpConnection` | RouterOS 7+ |
| `/routing/bgp/instance` | `BgpInstance` |  |
| `/routing/bgp/network` | `BgpNetwork` | RouterOS ≤ 6 |
| `/routing/bgp/peer` | `BgpPeer` | RouterOS ≤ 6 |
| `/routing/filter/rule` | `RoutingFilterRule` | ⁴ RouterOS 7+ |
| `/routing/ospf/area` | `OspfArea` |  |
| `/routing/ospf/instance` | `OspfInstance` |  |
| `/routing/ospf/interface-template` | `OspfInterfaceTemplate` | ⁴ RouterOS 7+ |
| `/routing/ospf/neighbor` | `OspfNeighbor` |  |
| `/routing/rule` | `RoutingRule` | ⁴ RouterOS 7+ |
| `/routing/table` | `RoutingTable` | RouterOS 7+ |

### /snmp

Namespace `tik4net.Objects.Snmp`.

| RouterOS path | Class | |
|---|---|---|
| `/snmp` | `Snmp` | ¹ |
| `/snmp/community` | `SnmpCommunity` |  |

### /system

Namespace `tik4net.Objects.System`.

| RouterOS path | Class | |
|---|---|---|
| `/system/clock` | `SystemClock` | ¹ |
| `/system/health` | `SystemHealth` | ¹ |
| `/system/identity` | `SystemIdentity` | ¹ |
| `/system/leds` | `SystemLeds` |  |
| `/system/logging` | `SystemLogging` |  |
| `/system/logging/action` | `SystemLoggingAction` |  |
| `/system/note` | `SystemNote` | ¹ |
| `/system/ntp/client` | `SystemNtpClient` | ¹ |
| `/system/ntp/server` | `SystemNtpServer` | ¹ RouterOS 7+ |
| `/system/package` | `SystemPackage` | ² ⁶ |
| `/system/resource` | `SystemResource` | ¹ ² |
| `/system/routerboard` | `SystemRouterboard` | ² |
| `/system/scheduler` | `SystemScheduler` |  |
| `/system/script` | `SystemScript` |  |
| `/system/watchdog` | `SystemWatchdog` | ¹ |

### /tool

Namespace `tik4net.Objects.Tool`.

| RouterOS path | Class | |
|---|---|---|
| `/tool/bandwidth-server` | `ToolBandwidthServer` | ¹ |
| `/tool/e-mail` | `ToolEmail` | ¹ |
| `/tool/graphing/interface` | `GraphingInterface` |  |
| `/tool/graphing/queue` | `GraphingQueue` |  |
| `/tool/graphing/resource` | `GraphingResource` |  |
| `/tool/mac-server` | `ToolMacServer` | ¹ |
| `/tool/mac-server/mac-winbox` | `ToolMacServerWinbox` | ¹ |
| `/tool/netwatch` | `ToolNetwatch` |  |
| `/tool/romon` | `ToolRomon` | ¹ |
| `/tool/romon/discover` | `ToolRomonDiscover` | ² ⁶ |
| `/tool/romon/ping` | `ToolRomonPing` | ² ⁶ |
| `/tool/romon/port` | `ToolRomonPort` |  |
| `/tool/torch` | `ToolTorch` | ² |
| `/tool/traceroute` | `ToolTraceroute` | ² ⁶ |

### /user

Namespace `tik4net.Objects.User`.

| RouterOS path | Class | |
|---|---|---|
| `/user` | `User` |  |
| `/user/group` | `UserGroup` |  |

## Your menu is not here

Nothing is lost, and you do not have to wait for us:

* **Write the entity yourself** — it is a class with attributes and behaves exactly like the built-in
  ones. [Custom entities](High-level-API-custom-entities) has the rules, and the `entity-generator`
  skill scaffolds one from a live router. Pull requests are welcome.
* **Or stay one level down** — the [ADO.NET-like API](ADO.NET-like-API) reaches every menu with no
  entity at all, and mixes freely with the mapper on the same connection.

## See also

* [High-level API entities](High-level-API-with-O-R-mapper#what-an-entity-is) — what an entity is and how it maps
* [Entity value types](Entity-value-types) — `TikDuration`, `TikDataRate`, `TikRatePair`, `TikRouterAddress`
* [Entity helpers](Entity-helpers) — the verbs that are not CRUD
* [Custom entities](High-level-API-custom-entities) — writing your own
