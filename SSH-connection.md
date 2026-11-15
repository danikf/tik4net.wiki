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

With the package referenced, `TikConnectionType.Ssh` works like any other value — through `setup.Create(…)`, a
connection string's `transport=Ssh` and `ConnectionFactory` — as well as through `setup.CreateSshConnection()` /
`CreateSshConnectionAsync()` (namespace `tik4net.Ssh`), which return the typed `ITikCliConnection`:

```cs
using ITikConnection connection = new TikConnectionSetup(HOST, USER, PASS).Create(TikConnectionType.Ssh);
```

tik4net finds the package by name the first time `Ssh` is asked for. Without it, `Create` throws
`InvalidOperationException` naming the package. `Tik4NetSsh.Register()` does the same registration by hand, for an
application that loads assemblies where a name cannot find them (a custom `AssemblyLoadContext`).

## Router prerequisites

```
/ip service set ssh disabled=no
```

The user's group needs the `ssh` policy.

## Authentication

> 🆕 **New in 5.0:** private-key login.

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

## The router's host key

> 🆕 **New in 5.0:** `SshHostKeyFingerprint`.

**Without `SshHostKeyFingerprint`, SSH does not verify the router's host key**: the session is encrypted, but any
host key is accepted, so a man in the middle on the path to the router receives the password. Pin the key:

```cs
using tik4net;
using tik4net.Ssh;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "")
{
    SshHostKeyFingerprint = "SHA256:47DEQpj8HBSa+/TImW+5JCeuQeRkm5NMpJWZG3hSuFU",
};
using ITikCliConnection connection = setup.CreateSshConnection();
```

* The value is what RouterOS 7 shows as `host-key-fingerprint` in `/ip ssh print`, and what `ssh-keygen -lf` prints
  for the key: `SHA256:` and the base64 of the digest. The prefix may be left out. Read it once over a path you
  trust (the router's own console, or the binary API over API-SSL).
* RouterOS 6 does not show it. `ssh-keyscan -t rsa 192.168.88.1 | ssh-keygen -lf -` prints it, from a machine whose
  path to the router you trust.
* A host key with another fingerprint throws `TikConnectionHostKeyMismatchException` (with `ExpectedFingerprint` and
  `ActualFingerprint`) during the key exchange, **before the password or the key is sent**. A value not in this form
  throws `ArgumentException` when it is set.
* `/ip ssh regenerate-host-key`, and a reinstall, change the key.
* Through a [RoMON agent](RoMON-connection) the SSH session is the agent's, so this pins the agent's host key.
* Connection-string key: `sshHostKeyFingerprint=`. The other transports have no SSH host key and ignore it.

## Timeouts

`ConnectTimeout` (15 s) bounds the connect and authentication; `ReceiveTimeout` (30 s) the shell start and every
command. `SendTimeout` is not used.

## Safe Mode

As on the other consoles: take and release work on any RouterOS; `SafeModeUnroll` keeps the connection on
**RouterOS 7.18+**, and on older routers closes it — the changes are still rolled back. See [Safe Mode](Safe-Mode).

## See also

* [CLI transports](CLI-transports) — behaviour, options and limits shared by all console transports
* [Telnet connection](Telnet-connection) · [WinBox CLI connection](WinBox-CLI-connection)
* [Connection types & capabilities](Connection-types-and-capabilities#capability-matrix)
