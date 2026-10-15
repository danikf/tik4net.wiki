# Telnet connection

`TikConnectionType.Telnet` drives the RouterOS console over **plain-text TCP port 23**. Use it when Telnet is
the only service open — on a locked-down or legacy setup. It is one of the [CLI transports](CLI-transports):
full CRUD, Safe Mode and native console commands, with the limits described there.

> ⚠️ **Telnet is unencrypted** — the password and all traffic travel in clear text. Prefer
> [SSH](SSH-connection), [WinBox CLI](WinBox-CLI-connection) or [API-SSL](API-connection) on any network you do
> not fully trust.

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Interface;
using tik4net.Telnet;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (ITikCliConnection connection = setup.CreateTelnetConnection())   // or setup.Create(TikConnectionType.Telnet)
{
    Console.WriteLine($"{connection.LoadAll<Interface>().Count()} interfaces");
}
```

## Router prerequisites

Telnet is disabled by default on recent RouterOS:

```
/ip service set telnet disabled=no
```

The user's group needs the `telnet` policy.

## See also

* [CLI transports](CLI-transports) — behaviour, options and limits shared by all console transports
* [SSH connection](SSH-connection) — the encrypted alternative
* [Connection types & capabilities](Connection-types-and-capabilities#capability-matrix)
