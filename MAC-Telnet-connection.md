# MAC-Telnet connection

`TikConnectionType.MacTelnet` drives the RouterOS console over the **MAC layer (UDP 20561)** — no IP route to the
router needed, not even an IP address on it. Use it to recover or bootstrap a router on the same Ethernet segment.
It is both a [CLI transport](CLI-transports) and a [MAC-layer transport](MAC-layer-transports); those two pages
describe its behaviour and limits.

```cs
using tik4net;
using tik4net.MacTelnet;

var setup = new TikConnectionSetup(TikRouterAddress.FromMac("AA:BB:CC:DD:EE:FF"), "admin", "");

using (ITikMacCliConnection connection = setup.CreateMacTelnetConnection())
{
    Console.WriteLine(connection.CreateCommand("/system/identity/print").ExecuteScalar());
}
```

* Given an IP address instead of a MAC, the MAC is found by [MNDP](MNDP) (up to 5 s); give both to skip it —
  see [Addressing the router](MAC-layer-transports#addressing-the-router).
* The login is encrypted (EC-SRP5); **the session after it is not**. For an encrypted console over the MAC layer
  use [WinBox CLI over MAC](WinBox-CLI-MAC-connection).

## Router prerequisites

```
/tool mac-server set allowed-interface-list=all
```

Or restrict it to an interface list (`allowed-interface-list=management`). The user's group needs the **`telnet`**
policy — there is no MAC-specific one. This is a different server from the
one WinBox over MAC uses (`/tool mac-server mac-winbox`).

## Specific to MAC-Telnet

* RouterOS logs an idle MAC-Telnet console out after about 30 s; the next command reopens it — see
  [Behaviour to know](MAC-layer-transports#behaviour-to-know).
* A refused login is reported only after the handshake, as console text; it is retried the same way as a WinBox
  login refusal, and a wrong password ends in `TikConnectionLoginRefusedException` carrying the router's own
  message in `RouterMessage`.
* MAC-Telnet is deprecated in newer RouterOS in favour of SSH, but still works.

## See also

* [MAC-layer transports](MAC-layer-transports) — addressing, reconnects, large reads, troubleshooting
* [CLI transports](CLI-transports) — console behaviour, options and limits
* [RoMON connection](RoMON-connection) — MAC-Telnet to a RoMON agent and on to routers beyond it

## Acknowledgements

Built on protocol research by the MikroTik reverse-engineering community:
**[subixonfire/winbox-terminal-protocol](https://github.com/subixonfire/winbox-terminal-protocol)** (MIT) for the
EC-SRP5 login and stream keys, `winbox_terminal_client.py` for the key expansion, and **KC.MacTelnet** for the
byte order of the MAC-layer header.
