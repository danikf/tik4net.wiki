# WinBox CLI connection

`TikConnectionType.WinboxCli` drives the RouterOS console over the **encrypted WinBox channel on TCP port
8291** — the port and protocol the WinBox application uses. Use it when 8291 is the only port open, or when you
want encryption without setting up API-SSL certificates. It is one of the [CLI transports](CLI-transports): full
CRUD, Safe Mode and native console commands, with the limits described there.

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Interface;
using tik4net.WinboxCli;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (ITikCliConnection connection = setup.CreateWinboxCliConnection())   // or setup.Create(TikConnectionType.WinboxCli)
{
    Console.WriteLine($"{connection.LoadAll<Interface>().Count()} interfaces");
}
```

## Router prerequisites

None on a stock router — the `winbox` service is on by default (`/ip service print`). The user's group needs the
`winbox` policy.

## The WinBox channel

What follows applies to all four WinBox transports — WinBox CLI and [WinBox native](WinBox-Native-connection),
over TCP and over the [MAC layer](MAC-layer-transports).

* **Encrypted end to end** (EC-SRP5 login, AES session), with no certificate to manage. That needs RouterOS 6.43+;
  on older firmware the WinBox CLI transports cannot log in, and WinBox native only with
  [`AllowLegacyWinboxLogin`](WinBox-Native-connection#routers-before-643), whose session is in clear.
* **Login refusals are retried.** After a run of failed logins from one address, RouterOS (7.25) can refuse correct
  credentials for a few seconds. The open makes up to three attempts, 100 ms apart; a wrong password ends in
  `TikConnectionLoginRefusedException` (a `TikConnectionLoginException`) about 200 ms later, and the router logs three
  `login failure` lines. A [wire trace](Communication-debugging) of the `login` channel shows the retries.
* **At most 100 WinBox sessions.** RouterOS refuses more (log: `too many winbox/dude sessions`) by closing the
  connection at once; `max-sessions` does not change that limit. The open retries after 1, 2 and 4 s, then throws
  `TikConnectionLoginException` pointing at the limit.
  * Through a [RoMON](RoMON-connection) agent, every closed WinBox relay keeps one of those slots for about 150 s,
    so more than ~100 relayed opens within that time reach the limit. Reuse one connection per target.
* `ConnectTimeout` (15 s) bounds the TCP connect, the login and the wait for the console prompt.

## See also

* [CLI transports](CLI-transports) — behaviour, options and limits shared by all console transports
* [WinBox native connection](WinBox-Native-connection) — structured calls over the same channel, no console
* [WinBox CLI over MAC](WinBox-CLI-MAC-connection) — the same, with no IP needed
* [RoMON connection](RoMON-connection)

## Acknowledgements

The WinBox implementation builds on protocol research by the MikroTik reverse-engineering community, primarily
**[subixonfire/winbox-terminal-protocol](https://github.com/subixonfire/winbox-terminal-protocol)** (MIT): the
EC-SRP5 login, the stream-key derivation, the M2 message format and the `mepty` terminal handler.
