# RoMON connection

> 🆕 **New in 5.0.** Reach a router that has no usable IP connectivity — or none from where you are — through
> a neighbouring MikroTik, over RoMON.

**RoMON** (Router Management Overlay Network) is MikroTik's own Layer-2 overlay: every RoMON-enabled router
forwards for its neighbours, so a router stays reachable over several hops as long as a chain of RoMON-enabled
MikroTiks connects it — whatever its IP configuration. No PC speaks RoMON, WinBox included; you log in to a
RoMON-enabled router you *can* reach — the **agent** — and let it relay to the one you want — the **target**.

tik4net does it the same way. The connection logs in to the agent and continues through it: the terminal
transports run `/tool romon ssh` in the agent's shell, the WinBox transports ask the agent's WinBox relay for a
link to the target, as WinBox itself does. From then on, every command — reads, CRUD, monitors, the O/R mapper —
runs on the target, unchanged.

## Connecting

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.TikSystem;

var agentSetup = new TikRomonAgentSetup("192.168.88.1", "admin", "agent-password");

var targetSetup = new TikConnectionSetup(TikRouterAddress.FromRomonId("AA:BB:CC:DD:EE:FF"), "admin", "target-password")
{
    RomonAgentSetup = agentSetup,
};

using ITikConnection connection = targetSetup.Create(TikConnectionType.Ssh);   // or Telnet, MacTelnet, Winbox*

Console.WriteLine(connection.LoadSingle<SystemIdentity>().Name);               // the target's identity
```

- **The target setup describes the target**: its RoMON id, its user and password, and every session option
  (timeouts, encoding, paging).
- **The agent setup says only where the agent is and who logs in to it**: address, user, password, and
  optionally `Port`. That is all it can hold, so nothing set there is silently ignored. Leave `Port` unset on
  the target setup — the port that is dialled is the agent's.

### Which transports

| Transport to the agent | How it continues to the target | `GetRomonConnectionInfo().Relay` |
|---|---|---|
| Telnet, SSH, MAC-Telnet | `/tool romon ssh` in the agent's shell | `TikRomonRelay.Ssh` |
| WinBox CLI, WinBox CLI MAC, WinBox native, WinBox native MAC | the agent's WinBox relay | `TikRomonRelay.Winbox` |

`TikConnectionSetup.SupportsRomon(type)` tells you at runtime, without creating a connection (for SSH, before
`tik4net.ssh` is registered too). The API and REST transports are **refused** when
the connection is created — they throw before anything connects, rather than quietly running your commands on
the agent.

### No IP at all: a MAC-layer transport to the agent

Over MAC-Telnet, WinBox CLI MAC or WinBox native MAC the agent needs no IP address, and neither does the target —
the MAC layer reaches the agent, RoMON reaches everything beyond it:

```cs
using tik4net;

var agentSetup = new TikRomonAgentSetup(TikRouterAddress.FromMac("AA:BB:CC:00:00:01"), "admin", "agent-password");

var targetSetup = new TikConnectionSetup(TikRouterAddress.FromRomonId("AA:BB:CC:DD:EE:FF"), "admin", "target-password")
{
    RomonAgentSetup = agentSetup,
};

using ITikConnection connection = targetSetup.Create(TikConnectionType.MacTelnet);
```

The agent's MAC belongs in the agent setup; `RouterMac` on the target setup is refused, like `Port`. Given a host
instead of a MAC, the transport looks the agent's MAC up by MNDP, as it does for a direct connection.

### Safe Mode, listen, monitors and Tab-completion

[Safe Mode](Safe-Mode) works through the relay and is held **on the target**: `SafeModeTake`, `SafeModeRelease`
and `SafeModeUnroll` act on the target, never on the agent, and closing the connection while Safe Mode is held
rolls the change back on the target.

> ⚠️ **WinBox native through RoMON:** the agent does not end the session on the target when the connection closes —
> it clears dead WinBox links on its own schedule, 2–3 minutes later in our measurements (WinBox itself has the same
> behaviour). Until then the target keeps Safe Mode held, and the change made under it is rolled back only then.
> Call `SafeModeRelease` before closing when you take Safe Mode through the relay. WinBox native has no
> `SafeModeUnroll` on any connection.

Listen (`LoadListenWithCallbackAsync`) and monitors (`LoadWithCallbackAsync`, or a bounded monitor such as `ping count=2`
read with `LoadList`) work as on a direct connection of the same transport, and every poll goes to the target.
Tab-completion (`ITikCliCompletion`, on the terminal and WinBox CLI transports) lists the target's menus, and
leaves the relay on the target.

## Finding the target's RoMON id

A RoMON id looks like a MAC address, but it is not necessarily any of the router's MACs: it is its
`/tool romon` `current-id`. Ask the agent which ids it can reach:

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Tool.Romon;

using (ITikConnection agent = new TikConnectionSetup(HOST, USER, PASS).Create(TikConnectionType.Api))
{
    foreach (ToolRomonDiscover neighbour in agent.RomonDiscover(TimeSpan.FromSeconds(3)))
        Console.WriteLine($"{neighbour.Address}  {neighbour.Identity}  hops={neighbour.Hops}");
}
```

Discovery works over any transport — see [Entity helpers](Entity-helpers#romon). A bare string is never read as
a RoMON id (it would be a MAC); `TikRouterAddress.FromRomonId` is the only way to say it.

## What the routers need

| Router | Needs |
|---|---|
| Agent | RoMON enabled (`/tool romon set enabled=yes`); the service you use to reach it (Telnet, SSH or WinBox, or the MAC layer through `/tool mac-server`) |
| Target | RoMON enabled and reachable from the agent; a user whose group has the **`ssh` policy** (terminal transports) or the **`winbox` policy** (WinBox transports) |

The target's IP services are **not** used — they can be disabled. The user's policy is.

A target user with an empty password works too: RouterOS then asks for no password and shows its
change-password prompt instead, which tik4net declines — the account's password is never changed.

## Which route did the connection take?

```cs
using tik4net;

TikRomonConnectionInfo? info = connection.GetRomonConnectionInfo();   // null on a direct connection
if (info != null)
    Console.WriteLine($"{info.Target.RomonId} via {info.Agent.Address} ({info.Agent.ConnectionType}), " +
                      $"agent RoMON id {info.Agent.RomonId}");
```

`info.Agent.RomonId` is what the target records as `by-romon` in `/user/active` — the way to find this
session in the target's own records. The info never carries a password.

## When it fails

A failed login **to the agent** is a `TikConnectionLoginException` whose message starts with
`RoMON agent <address> refused the login`. An agent that is not reached at all — its port refuses the
connection, or the connect times out — is the `SocketException` itself, as on a direct connection. Anything after that is a `TikRomonRelayException` with a `Reason`.
It is not a `TikConnectionLoginException`: an unreachable target is not a wrong password, so catch it separately.

| `Reason` | Meaning |
|---|---|
| `TargetUnreachable` | The agent cannot reach that RoMON id — check `RomonDiscover` on the agent. Over the terminal transports, a message that quotes the agent (`…SSH session to RoMON id … failed: <what the agent printed>`) means the agent's own SSH client refused the target instead |
| `RomonNotEnabledOnAgent` | RoMON is off on the agent |
| `TargetRefusedLogin` | Wrong user or password, **or** the user's group lacks the policy the relay needs — the router answers both the same way |
| `TargetDidNotRespond` | The target never reached its shell prompt, or the agent did not open the WinBox link, or nothing answered through the link it opened (retried on a new link three times first) |
| `NotTheTarget` | A prompt came back but it is not the target's (for example the relay fell back to the agent; terminal transports) |
| `TransportFailed` | The connection to the agent broke while relaying — see `InnerException` |

* Over the terminal transports tik4net checks that the router it reached reports the RoMON id you asked for — two
  factory-default routers show the same prompt.
* On a refused login exactly one password is sent, so the target's log gets one failure, not several.

### RouterOS 7.25.0 agent, RouterOS 6 target: the SSH relay fails

A RouterOS **7.25.0** agent cannot open `/tool romon ssh` to a RouterOS **6.49** target; **7.25.1 fixes it**, so
upgrade the agent. This is a RouterOS incompatibility, not a tik4net one: the agent's own SSH client is affected, so
`/system ssh-exec` from the same agent to the same router fails the same way over plain IP. The agent logs
`packet not aligned`, `ssh-exec` reports `recvd invalid packet`, and tik4net raises `TikRomonRelayException` with
`Reason = TargetUnreachable` and a message that quotes the agent: `the agent's SSH session to RoMON id … failed:
packet not aligned`. `RomonDiscover` on the agent still lists the target.

| Agent → target | `/tool romon ssh`, `/system ssh-exec` |
|---|---|
| 7.25.0 → 6.49.13, 7.25.0 → 6.49.21 | fails |
| 7.25.1 → 6.49.21 | works |
| 7.21.5 → 6.49.13, 7.21.5 → 6.49.21 | works |
| 7.25.0 → 7.21.5, 7.25.1 → 7.21.5 | works |

6.49.21, the 6.x release that rewrote the SSH service for the 2026 security fixes, does not change it.

The two routers agree on algorithms (`diffie-hellman-group-exchange-sha256`, `rsa-sha2-256`, AES or 3DES,
`hmac-sha1`), complete the key exchange, and the 6.49 target accepts the agent's first encrypted packet. The
agent then rejects the target's well-formed reply. Changing `/ip ssh ciphers` on the agent or `strong-crypto` on
the target does not help: a 6.49 server only offers `hmac-sha1` and `hmac-md5`, whatever the setting. The 7.25.1
changelog names the cause: "ssh - fix packet alignment when SHA-1 is used".

To reach a RouterOS 6 target from a 7.25.0 agent:

- upgrade the agent to 7.25.1 or later;
- use a **WinBox transport** — the agent's WinBox relay is not affected;
- or relay through an agent that runs RouterOS 7.21 or older;
- or connect to the target directly — tik4net's own SSH client talks to RouterOS 6 without trouble.

### When the relay ends while the connection is open

If the target logs the session out, reboots or leaves the RoMON overlay, the next command raises
`TikRomonRelayEndedException` within seconds, and the connection is closed — a command never runs on the agent
instead. Open a new connection to go on.

* `CommandMayHaveRun = true`: the relay ended while the command ran, so it may have taken effect (a `/system reboot`
  ends the relay exactly so). `false`: the command was never sent.
* An idle MAC-Telnet session to the agent is reopened and relayed to the target again before the command is resent.
* Over the WinBox transports every closed relay keeps one of the agent's 100 WinBox session slots for about 150 s —
  reuse one connection per target; see [The WinBox channel](WinBox-CLI-connection#the-winbox-channel).

## Security

- **RoMON itself is not encrypted** — its secrets authenticate messages, they do not hide them. The overlay hop
  here is SSH or an encrypted WinBox session, so it is encrypted.
- **The agent sees everything.** It logs in to the target itself (as the SSH client, or as the WinBox client) and
  re-encrypts for you, so the whole session — and the target's password — is in clear on the agent. Use an agent
  you trust as much as the target.
- **The leg to the agent is as private as the transport you choose.** Over Telnet and MAC-Telnet, the target's
  password crosses the network in cleartext. Prefer SSH to the agent where there is IP.
- **A user's IP `address` restriction does not limit RoMON logins.** The target sees the agent's RoMON id as the
  source, not an IP. Anyone who can use RoMON on a neighbouring router can reach that account — restrict RoMON
  with `/tool romon port` secrets and forbidden ports instead.

## See also

- [Connection types & capabilities](Connection-types-and-capabilities)
- [SSH connection](SSH-connection) · [Telnet connection](Telnet-connection) · [MAC-Telnet connection](MAC-Telnet-connection)
- [WinBox CLI connection](WinBox-CLI-connection) · [WinBox native connection](WinBox-Native-connection)
- [Entity helpers — RoMON](Entity-helpers#romon)
