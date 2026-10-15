# SSH connection

`TikConnectionType.Ssh` drives the RouterOS console over an **SSH shell on TCP port 22**. Use it when the API
port is blocked but SSH is open, or when your environment requires SSH. It is one of the
[CLI transports](CLI-transports): full CRUD, Safe Mode and native console commands, with the limits described
there.

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Interface;
using tik4net.Ssh;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (ITikCliConnection connection = setup.CreateSshConnection())
{
    Console.WriteLine($"{connection.LoadAll<Interface>().Count()} interfaces");
}
```

## Package

SSH ships as its own package because it depends on [SSH.NET](https://www.nuget.org/packages/SSH.NET):

```
dotnet add package tik4net.ssh
```

* `setup.CreateSshConnection()` / `CreateSshConnectionAsync()` (namespace `tik4net.Ssh`) work as they are.
* `setup.Create(TikConnectionType.Ssh)` and `ConnectionFactory` need the transport registered once at start-up:

```cs
using tik4net.Ssh;

Tik4NetSsh.Register();
using ITikConnection connection = new TikConnectionSetup(HOST, USER, PASS).Create(TikConnectionType.Ssh);
```

## Router prerequisites

```
/ip service set ssh disabled=no
```

The user's group needs the `ssh` policy.

## Authentication

Log in with a password, or with a **private key**: set `SshPrivateKey` to the text of the key file (OpenSSH or
PEM), and `SshPrivateKeyPassphrase` for an encrypted one. The key is tried first, then the password if one is
given.

```cs
using tik4net;
using tik4net.Ssh;

var setup = new TikConnectionSetup("192.168.88.1", "backup", "")
{
    SshPrivateKey = System.IO.File.ReadAllText("backup_ed25519"),
};
using ITikCliConnection connection = setup.CreateSshConnection();
```

* On the router the user's **public** key goes under `/user ssh-keys`: `add user=backup key="ssh-ed25519 AAAA…"` on
  RouterOS 7; on RouterOS 6 upload the file and `import public-key-file=… user=backup`. RouterOS takes `ssh-rsa`
  and `ssh-ed25519` keys.
* A user with a key cannot log in with a password unless `/ip ssh set always-allow-password-login=yes`.
* A key that cannot be read (wrong passphrase, unknown format) throws `ArgumentException` before connecting; a key
  the router does not accept is a `TikConnectionLoginException`.
* `SshPrivateKey` is refused by every other transport and through a [RoMON agent](RoMON-connection). It has no
  connection-string key.

## Timeouts

`ConnectTimeout` (15 s) bounds the connect and authentication; `ReceiveTimeout` (30 s) the shell start and every
command. `SendTimeout` is not used.

## Safe Mode

`SafeModeTake` / `SafeModeRelease` work as on the other consoles. `SafeModeUnroll` needs **RouterOS 7.18+** over
SSH: the console's own discard key (Ctrl+D) closes an SSH channel, so on older RouterOS the unroll drops the
connection instead — the changes are still rolled back. See [Safe Mode](Safe-Mode).

## See also

* [CLI transports](CLI-transports) — behaviour, options and limits shared by all console transports
* [Telnet connection](Telnet-connection) · [WinBox CLI connection](WinBox-CLI-connection)
* [Connection types & capabilities](Connection-types-and-capabilities#capability-matrix)
