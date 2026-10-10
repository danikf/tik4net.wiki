# SSH Connection

> 🆕 **New in 4.0** — this transport did not exist in 3.x. It shares the whole `ITikConnection` surface and the O/R mapper with the binary API, so switching to it is one `TikConnectionType` value. See [Connection types & capabilities](Connection-types-and-capabilities) for what it can and cannot do.

SSH (`TikConnectionType.Ssh`) connects to a MikroTik router over **TCP port 22** and drives the RouterOS
CLI through an interactive **SSH PTY shell**. It gives you full CRUD over an encrypted, standards-based
transport — handy when the binary API port is blocked but SSH is open, or when your environment mandates SSH.

It uses the same CLI layer as the [Telnet](Telnet-connection) and [MAC-Telnet](MAC-Telnet-connection)
transports (`print as-value` parsing, paging prevention, VT100 handling), so all CRUD operations behave
identically.

## Separate NuGet package

The SSH transport ships as its own package, **`tik4net.ssh`**, because it depends on
[SSH.NET](https://www.nuget.org/packages/SSH.NET) (`Renci.SshNet`). The core `tik4net` package stays free
of that dependency — you only pull it in if you use SSH.

```
dotnet add package tik4net.ssh
```

## Router prerequisites

Enable the SSH service on the router (enabled by default on most installs):

```
/ip/service set ssh disabled=no
```

## The type you get: `ITikCliConnection`

`setup.CreateSshConnection()` returns **`ITikCliConnection`**, one of the [typed connection interfaces](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first) — so what
this transport can do is answered by the compiler rather than by a runtime check.

```cs
using tik4net;
using tik4net.Ssh;

using ITikCliConnection connection = new TikConnectionSetup(HOST, USER, PASS).CreateSshConnection();
```

It is composed of `ITikConnection`, `ITikConnectionCapabilities`, `ITikRawSentenceConnection`, `ITikSafeModeConnection`, `ITikCancellationModeConnection` and `ITikCliCompletion`. The same type as Telnet and the WinBox CLI — they are one CLI family, differing only in carrier.

Commands can be written in the API dialect, which tik4net translates into a command line, or in native RouterOS CLI syntax, sent unchanged — see [CLI raw commands](CLI-raw-commands).

## Basic usage

```cs
using tik4net;
using tik4net.Ssh;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");
using (var conn = setup.CreateSshConnection())
{
    var ifaces = conn.LoadAll<tik4net.Objects.Interface.Interface>().ToList();
    Console.WriteLine($"Found {ifaces.Count} interfaces");
}
```

## Using `TikConnectionSetup`

The `tik4net.ssh` package adds `CreateSshConnection` / `CreateSshConnectionAsync` extension methods in the
`tik4net.Ssh` namespace — the same shape every transport uses (`CreateApiConnection` in `tik4net.Api`,
`CreateTelnetConnection` in `tik4net.Telnet`, …), so the `using` is what makes them visible:

```cs
using tik4net;
using tik4net.Ssh;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (var conn = setup.CreateSshConnection())
{
    // ...
}

// async
using (var conn = await setup.CreateSshConnectionAsync())
{
    // ...
}
```

## Using the generic `ConnectionFactory`

Because the SSH implementation lives in a satellite package, `ConnectionFactory` (in core) does not know
about it until you register it once at startup:

```cs
using tik4net;
using tik4net.Ssh;

Tik4NetSsh.Register();   // call once, e.g. at app startup

using (var conn = ConnectionFactory.OpenConnection(
    TikConnectionType.Ssh, "192.168.88.1", "admin", ""))
{
    // ...
}
```

This is only needed for the `TikConnectionType.Ssh` factory path — `setup.CreateSshConnection()` works
without it.

## Options and timeouts

`setup.CreateSshConnection()` applies every `TikConnectionSetup` option — timeouts, `Encoding`,
`CancellationMode` — through the same `ApplyTo` machinery every built-in transport uses; SSH is not a
second-class citizen for configuration purposes even though it lives in a satellite package.
`ConnectTimeout` (default **15 s**) bounds the SSH connect and authentication; the shell settle that
follows it and every later command are bounded by `ReceiveTimeout` (default 30 s):

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "") { ConnectTimeout = TimeSpan.FromSeconds(10) };
using (var conn = setup.CreateSshConnection()) { /* ... */ }
```

## Thread safety and connection reuse

**Reuse the connection** — opening one per command is pure overhead here (the EC-SRP5/login handshake and terminal negotiation dominate), and an open connection costs the router a session either way.

**Calling it from several threads is safe; the commands simply do not overlap.** This transport drives a single request/reply terminal, so commands issued from several threads queue behind one another. That is by design, not a limitation waiting to be lifted — a gate that failed to hold here would not raise an error, it would interleave two commands' bytes and hand each caller a plausible answer built from the other's. When you need genuinely concurrent commands on one connection, use `Api`/`ApiSsl`, `Rest`, or a native WinBox transport — or simply open a second connection.

**One case to plan around:** a monitor (`LoadListenWithCallback` / `ExecuteWithCallback`) running on this connection can miss a change you make over the *same* connection. Its poll worker holds the terminal on its own cadence, so the change may fall between two polls — measured on Telnet and WinBox CLI, a listen missed it 3 times in 4. Drive such a change from a second connection. Full contract: [Threading and concurrency](Threading-and-concurrency).

## Capability

CRUD, **Listen** and **Safe Mode** — SSH reports `Crud | Listen | SafeMode`, like the other CLI
transports. A terminal has no server push, so the callback-based async APIs (`LoadWithCallback`,
`LoadListenWithCallback`, `ExecuteWithCallback`) run on a background worker — a continuous monitor by **polling** a
one-shot snapshot, a finite one (`ping`, `traceroute`) by streaming the bare interactive command's rows as
the router prints them
(see the [MAC-Telnet](MAC-Telnet-connection#capability) page for the per-call-shape breakdown — the
behaviour is identical).

```cs
bool hasCrud     = conn.Supports(TikConnectionCapability.Crud);     // true
bool hasListen   = conn.Supports(TikConnectionCapability.Listen);   // true
bool hasSafeMode = conn.Supports(TikConnectionCapability.SafeMode); // true
bool hasAsync    = conn.Supports(TikConnectionCapability.AsyncCommands);  // true
bool hasCancel   = conn.Supports(TikConnectionCapability.CancelInFlight); // false — permanently
```

**`AsyncCommands`** is reported: the terminal client awaits its socket, so `ExecuteListAsync` /
`ExecuteScalarAsync` / `ExecuteNonQueryAsync` are a real async path, not a blocking call pushed onto a
thread-pool thread. **`CancelInFlight` is not, and never will be** — a RouterOS terminal answers with an
unframed byte stream, so a read abandoned mid-command would leave output that the *next* command reads as its
own. Your `CancellationToken` is honoured before dispatch (nothing is sent) and, after dispatch, once the
response has been drained; to trade the connection for a prompt return instead, set
`TikConnectionSetup.CancellationMode = TikCancellationMode.AbandonAndClose`. See
[ADO.NET-like API](ADO.NET-like-API#what-the-cancellationtoken-actually-does).

**Tab-completion.** Like the other CLI transports, SSH implements `ITikCliCompletion`
(`CompleteCli` / `CompleteCliRaw`): it types `<partial line><Tab>` into the PTY and returns what RouterOS
offers — child menus and verbs after a menu path, the settable parameter names after `add `/`set `. That is
the scriptable way to enumerate an object's writable fields, and it is what the
[MCP server](MCP-server)'s `mikrotik_cli_complete` drives.

When the candidates share a prefix, or there is only one, RouterOS completes the word in place instead of
listing: `CompleteCli` then returns no tokens, and `CompleteCliRaw` returns the line as completed. Type the
completed line to see what follows it:

```cs
using tik4net;
using tik4net.Ssh;

var setup = new TikConnectionSetup(HOST, USER, PASS);
using ITikCliConnection ssh = setup.CreateSshConnection();

IReadOnlyList<string> tokens = ssh.CompleteCli("/interface/bridge add frame-types=");   // empty
string completed = ssh.CompleteCliRaw("/interface/bridge add frame-types=");       // "... frame-types=admit-"
IReadOnlyList<string> values = ssh.CompleteCli(completed);   // admit-all, admit-only-untagged-and-priority-tagged, ...
```

The same holds on every CLI transport. On RouterOS 6, write the menu path with spaces
(`/interface bridge add frame-types=`): after the slash form that router completes nothing.

`TikConnectionCapability.Streaming` (`ExecuteListWithDuration`) is **not** reported — use the API
transport for that (a blocking read within one command exchange isn't possible over a terminal).
That is only about `ExecuteListWithDuration`: a **one-shot** monitor read — `ToolPing.Execute`,
`ToolTraceroute.Execute`, `GetInterfaceMonitorTrafficSnapshot` — is an ordinary bounded `LoadList`
and works here, so don't gate on `Streaming` for those. The async monitor pattern
(`LoadWithCallback`/`ExecuteWithCallback`, `Listen`) does cover **`/tool/torch`**, though: its
usual `once`/`as-value` snapshot form prints nothing, so it's driven by a dedicated
`freeze-frame-interval`+`proplist` builder instead — see
[Command translation](Command-translation-on-non-API-transports#async--listen--monitor-on-cli).

## Safe Mode

`SafeModeTake()` / `SafeModeRelease()` work in place over SSH (RouterOS `Ctrl+X`). For
[`SafeModeUnroll()`](Safe-Mode) there is an SSH-specific detail: the terminal discard key `Ctrl+D` is the
SSH end-of-file convention, so RouterOS's SSH server closes the channel on it. To roll back **in place**
(without dropping the connection), tik4net uses the scriptable **`/safe-mode/unroll`** command, available
on **RouterOS 7.18+**. On older RouterOS the unroll falls back to a disconnect-rollback (the change is
still discarded, but the connection is closed).

## Authentication

A connection logs in with the password, or with a **private key**: set `SshPrivateKey` to the text of the key
file (OpenSSH or PEM) and, for an encrypted key, `SshPrivateKeyPassphrase`. The key is tried first, and the
password second when one is given.

```cs
using tik4net;
using tik4net.Ssh;

var setup = new TikConnectionSetup("192.168.88.1", "backup", "")
{
    SshPrivateKey = System.IO.File.ReadAllText("backup_ed25519"),
};
using (var conn = setup.CreateSshConnection())
{
    // ...
}
```

On the router the user's **public** key goes under `/user/ssh-keys`: `add user=backup key="ssh-ed25519 AAAA…"` on
RouterOS 7, `import public-key-file=… user=backup` (after uploading the file) on RouterOS 6. RouterOS takes
`ssh-rsa` and `ssh-ed25519` keys. A user that has a key cannot log in with a password unless
`/ip/ssh set always-allow-password-login=yes`.

A key that cannot be read — a wrong passphrase, an unknown format — fails `Open` with an `ArgumentException`
naming `SshPrivateKey`, before anything connects; a key the router does not know for the user is a
`TikConnectionLoginException`. The key is SSH's alone: a setup with `SshPrivateKey` is refused by every other
transport, and through a [RoMON agent](RoMON-connection), where the SSH login is the agent's. It has no
connection-string key — a private key is not configuration text.

The connection appends the RouterOS terminal flag `+c` (disable colour) to the login name for cleaner output,
falling back to the plain name if the router rejects it.

## Notes

* SSH drives an **interactive PTY shell**, not `exec` / `RunCommand` — RouterOS does not emit
  `print as-value` output over a non-PTY exec channel.
* The shell is opened in raw terminal mode so RouterOS's own line editor sees every keystroke.
* For high-rate monitoring over an IP route, the binary [SSL API](SSL-connection) is faster than polling
  a terminal.

## See also

* [MAC-Telnet-connection](MAC-Telnet-connection) — Layer-2 CLI (no IP route needed)
* [WinBox-CLI-connection](WinBox-CLI-connection) — encrypted CLI over the WinBox channel
* [Safe-Mode](Safe-Mode) — take / release / unroll semantics across transports
* [SSL-connection](SSL-connection) — encrypted binary API connection
