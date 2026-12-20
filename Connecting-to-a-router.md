# Connecting to a router

How to open a connection and set its options. Everything in tik4net starts from an `ITikConnection`, and
**`TikConnectionSetup`** is the one entry point that creates it: it holds the router coordinates and every
option, and opens the transport you name.

```cs
using tik4net;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    Console.WriteLine(connection.CreateCommand("/system/identity/print").ExecuteScalar());
}
```

* **Build the setup once and keep it** — it opens as many connections as you like.
* **Reuse an open connection** for many commands; a login costs far more than a command.
* **Dispose it** (`using`) so the socket and the router's login session are released.
* Switching transport is the `TikConnectionType` value only — see
  [Connection types & capabilities](Connection-types-and-capabilities) for which to pick.

## Naming the transport

| Call | Returns | Use when |
|---|---|---|
| `setup.Create(TikConnectionType.Telnet)` | `ITikConnection` | the transport comes from configuration or a switch |
| `setup.CreateTelnetConnection()` | `ITikCliConnection` | the transport is fixed in your code |

The typed factories return the transport's own interface, so what it can do is checked by the compiler
([typed connection interfaces](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first)).
They are extension methods in the transport's namespace — **import it, or IntelliSense will not show them**:

| Factory | Namespace | Returns |
|---|---|---|
| `CreateApiConnection` / `CreateApiSslConnection` | `tik4net.Api` | `ITikApiConnection` |
| `CreateRestConnection` / `CreateRestSslConnection` | `tik4net.Rest` | `ITikRestConnection` |
| `CreateTelnetConnection` | `tik4net.Telnet` | `ITikCliConnection` |
| `CreateSshConnection` | `tik4net.Ssh` (package `tik4net.ssh`) | `ITikCliConnection` |
| `CreateWinboxCliConnection` | `tik4net.WinboxCli` | `ITikCliConnection` |
| `CreateMacTelnetConnection` | `tik4net.MacTelnet` | `ITikMacCliConnection` |
| `CreateWinboxCliMacConnection` | `tik4net.WinboxCliMac` | `ITikMacCliConnection` |
| `CreateWinboxNativeConnection` | `tik4net.WinboxNative` | `ITikWinboxNativeConnection` |
| `CreateWinboxNativeMacConnection` | `tik4net.WinboxNativeMac` | `ITikWinboxNativeMacConnection` |

```cs
using tik4net;
using tik4net.Api;

using ITikApiConnection connection = new TikConnectionSetup(HOST, USER, PASS).CreateApiConnection();
connection.SafeModeTake();   // a member of ITikApiConnection — no cast, no runtime check
```

* Every factory has an `…Async` twin taking a `CancellationToken`, as does `Create` (`CreateAsync`).
* `setup.CreateUnopened(type)` gives you the configured connection without opening it.
* `TikConnectionType.Ssh` needs the `tik4net.ssh` package referenced; nothing else. Without it, `setup.Create(…)`
  throws `InvalidOperationException` naming the package.

## From a connection string

> 🆕 **New in 5.0.**

The router, the credentials and the transport can all come from configuration:

```cs
var setup = TikConnectionSetup.FromConnectionString(
    "transport=ApiSsl;host=192.168.88.1;user=admin;password=secret;allowInvalidCertificate=true");

using ITikConnection connection = setup.Create();   // the transport the string named
```

* ADO.NET syntax: `key=value;…`, keys case-insensitive, a value holding `;` or `=` is quoted.
* Keys are the options below, camel-cased (`connectTimeout`, `routerMac`, `cancellationMode`, …), plus
  `transport`, `host`, `user`, `password`; timeouts in seconds, as `00:00:15`, or `infinite`. Exceptions: `DebugEnabled` is
  `debug`; a RoMON agent is `romon.host` / `romon.user` / `romon.password` / `romon.port`; `SshPrivateKey` and
  `CertificateValidationCallback` have no key — set them on the returned setup.
* An unknown key, a key with its alias (`host` and `server`), `routerMac` with `romon.host`, or an unreadable value
  throws — nothing falls back to a default silently. The same spelling twice (`host=a;host=b`) is ADO.NET's rule:
  the last one wins.
* `Create(TikConnectionType)` on such a setup overrides the string's transport.
* `setup.ToString()` writes the setup back with passwords as `***` — safe to log.

### Composing one in code

> 🆕 **New in 5.1.**

`TikConnectionStringBuilder` writes and reads the string key by key, as ADO.NET's `SqlConnectionStringBuilder` does —
for a settings screen, an installer or a tool that writes configuration:

```cs
var builder = new TikConnectionStringBuilder
{
    Transport = TikConnectionType.ApiSsl,
    Host = "192.168.88.1",
    User = "admin",
    Password = "env:ROUTER_PW",
    ConnectTimeout = TimeSpan.FromSeconds(5),
};
builder.Validate();
string text = builder.ConnectionString;
// transport=ApiSsl;host=192.168.88.1;user=admin;password=env:ROUTER_PW;connectTimeout=5

var edited = new TikConnectionStringBuilder(text) { Port = 8730 };   // read one, change a key
```

* One property per key; `null` means the key is not in the string, so the setup's default applies. `CliFieldSeparator`
  and `CatalogCachePath` take `""` for none.
* It reads every key, alias and value form `FromConnectionString` reads, and writes the canonical names in a fixed
  order. A string it cannot read throws and leaves the builder as it was.
* **Passwords stay as written.** `Password` and `RomonPassword` hold the text of the key — the password, or a reference
  such as `env:ROUTER_PW` — and nothing is read. `Validate()` makes every check `FromConnectionString` makes (a user,
  a host or a MAC, the RoMON keys together, the fingerprints' form) except reading the passwords. `TryValidate(out
  problem)` answers the same without an exception — for a form that checks after every change.
* `ToString()` shows a password written as itself as `***`, and keeps a reference (`env:`, `file:`, `dpapi:`) — safe
  to log.
* `TikConnectionStringBuilder.AppliesTo(transport, key)` says whether a key means anything on a transport: `routerMac`
  only on the MAC-layer ones, the certificate keys on `ApiSsl` and `RestSsl`, the `romon.` keys where RoMON relays.

To compose one by clicking, with the router found by MNDP and the connection tested before you copy it, use the
[Connection string builder](Connection-string-builder) app.

### Keeping the password out of the configuration

> 🆕 **New in 5.0.**

`password` and `romon.password` can say where the password is instead of holding it:

| Written as | The password is | Where |
|---|---|---|
| `dpapi:BASE64` | a Windows DPAPI blob, decrypted for the account (or machine) that made it | Windows |
| `env:NAME` | the environment variable `NAME` (set but empty is the empty password) | everywhere |
| `file:PATH` | a one-line UTF-8 file of at most 1 KiB; one trailing line break is removed | everywhere |
| `plain:TEXT` | `TEXT` as it is — for a password that itself begins with a prefix | everywhere |
| anything else | the value itself, `abc:def` included | everywhere |

```cs
// appsettings.json: "Router": "transport=ApiSsl;host=192.168.88.1;user=admin;password=env:ROUTER_PW"
var setup = TikConnectionSetup.FromConnectionString("transport=ApiSsl;host=192.168.88.1;user=admin;password=env:ROUTER_PW");
```

* The prefix is case-insensitive (`DPAPI:` works). The password is read once, when the string is parsed, and
  `setup.Password` holds the result. A variable that is not set, a file that is missing, too large or more than one
  line, or a blob that does not decrypt throws `ArgumentException` naming the key — never the password or the blob.
* **Containers:** `file:/run/secrets/router_pw` reads a Docker or Kubernetes secret. A key file or a multi-line
  config is refused, so a mistyped path does not send one to the router as a password.
* **CI:** `env:` with the pipeline's secret variable.
* **Windows:** `dpapi:` with a blob only this Windows account (the service account, for a service) can decrypt. Make it
  as that account:

  ```cs
  string value = TikPassword.ProtectWithDpapi("secret");   // "dpapi:AQAAANCMnd8B…"
  ```

  or with nothing installed, in PowerShell 7:

  ```powershell
  Add-Type -AssemblyName System.Security
  'dpapi:' + [Convert]::ToBase64String([Security.Cryptography.ProtectedData]::Protect([Text.Encoding]::UTF8.GetBytes((Read-Host 'Password' -AsSecureString | ConvertFrom-SecureString -AsPlainText)), $null, 'CurrentUser'))
  ```

  `ProtectWithDpapi(password, machineScope: true)` (PowerShell: `'LocalMachine'`) lets any account on that machine
  decrypt it: it then protects only against the file leaving the machine. Off Windows, `dpapi:` throws
  `PlatformNotSupportedException`.

What it protects against is a password readable in a file that is checked in, pasted into a ticket or read by another
account. Code running as the same account can read it just as tik4net does.

**Only the connection string reads `env:` and `file:`.** A password given to `new TikConnectionSetup(…)`,
`new TikRomonAgentSetup(…)`, `ConnectionFactory.OpenConnection(…)` or `ITikConnection.Open(…)` is often typed by a user,
and a user who could name a variable or a file — and the host the password goes to — could send its contents to their
own server. There `plain:` and `dpapi:` are read, and `env:` / `file:` throw `ArgumentException`. When the value is your
own configuration, read it yourself; when it is a user's input, wrap it so that nothing in it is read as a prefix:

```cs
var fromConfig = new TikConnectionSetup("192.168.88.1", "admin", TikPassword.Resolve("env:ROUTER_PW"));
var fromUser = new TikConnectionSetup("192.168.88.1", "admin", TikPassword.Plain("what the user typed"));
```

A connection string that is input rather than configuration — a tenant's, a model's — is parsed with the prefixes it
may use: `TikConnectionSetup.FromConnectionString(s, TikPasswordSources.None)` reads only `plain:` and unprefixed
passwords; `TikPasswordSources.Dpapi`, `Environment` and `File` combine.

## Where the router is

The first argument is a `TikRouterAddress`. A plain string converts and is read by its shape:

<!-- no-compile: alternative constructor calls listed side by side, not statements -->
```cs
new TikConnectionSetup("192.168.88.1", "admin", "")                                    // host
new TikConnectionSetup("AA:BB:CC:DD:EE:FF", "admin", "")                               // MAC
new TikConnectionSetup(TikRouterAddress.FromHostAndMac("192.168.88.1", "AA:BB:CC:DD:EE:FF"), "admin", "")
new TikConnectionSetup(TikRouterAddress.FromRomonId("AA:BB:CC:DD:EE:FF"), "admin", "") // behind a RoMON agent
```

| Transports | Host | MAC |
|---|---|---|
| `Api`, `ApiSsl`, `Rest`, `RestSsl`, `Telnet`, `Ssh`, `WinboxCli`, `WinboxNative` | required | not used |
| `MacTelnet`, `WinboxCliMac`, `WinboxNativeMac` | optional (picks the local interface) | required when there is no host |

* A missing coordinate is reported at `Create`, naming what is missing.
* No IP on the router at all → [MAC-layer transports](MAC-layer-transports).
* A router reachable only through another MikroTik → [RoMON connection](RoMON-connection).

## Options

Set options as properties of the setup. A transport ignores an option it has no use for, so one setup works
for every transport — except `SshPrivateKey` and `RomonAgentSetup`, which throw on a transport that cannot
honour them rather than log in some other way.

| Option | Default | Applies to |
|---|---|---|
| `Port` | the transport's own | all |
| `ConnectTimeout` | 15 s | all — connect and login; not MNDP discovery, nor WinBox native's catalog load after login. `Timeout.InfiniteTimeSpan`: no bound of its own — the OS bounds the TCP connect and `ReceiveTimeout` the login |
| `ReceiveTimeout` | 30 s | all — waiting for a reply |
| `SendTimeout` | 30 s | TCP transports; ignored by `Ssh` and the MAC-layer ones |
| `Encoding` | UTF-8 | all — change it only for an old RouterOS 6 router that predates UTF-8 |
| `DebugEnabled` | on when a debugger is attached | all — see [Communication debugging](Communication-debugging) |
| `AllowInvalidCertificate`, `CertificateFingerprint`, `CertificateValidationCallback` | `false`, `null`, `null` | `ApiSsl`, `RestSsl` — see [API connection](API-connection#certificate-validation) |
| `SendTagWithSyncCommand` | `true` | `Api`, `ApiSsl` — see [Threading](Threading-and-concurrency) |
| `RouterMac` | from the address, else MNDP | MAC-layer transports — see [MAC-layer transports](MAC-layer-transports) |
| `CancellationMode` | `Cooperative` | CLI transports — see [Async and cancellation](Async-and-cancellation#trading-the-connection-for-a-prompt-return) |
| `CliReadPageSize`, `CliFieldSeparator` | per transport | CLI transports — see [CLI transports](CLI-transports#options) |
| `CatalogCachePath` | `%LOCALAPPDATA%\tik4net`, `~/.local/share/tik4net` | CLI and WinBox native — menu grammar / `.jg` catalog cache |
| `ValidateWrites` | `false` | see [Describing menus](Describing-menus#validating-writes) |
| `SshPrivateKey`, `SshPrivateKeyPassphrase` | `null` | `Ssh` — see [SSH connection](SSH-connection#authentication) |
| `SshHostKeyFingerprint` | `null` (any host key) | `Ssh` — see [SSH connection](SSH-connection#the-routers-host-key) |
| `AllowLegacyWinboxLogin` | `false` | `WinboxNative` — the unencrypted pre-6.43 login, see [WinBox native](WinBox-Native-connection#routers-before-643) |
| `RomonAgentSetup` | `null` (direct) | CLI and WinBox transports — see [RoMON connection](RoMON-connection) |

A timeout is positive, or `Timeout.InfiniteTimeSpan` for no bound of its own, as `HttpClient.Timeout` is; zero, another
negative span or one longer than `Int32.MaxValue` milliseconds throws `ArgumentOutOfRangeException` from the setter.

```cs
var setup = new TikConnectionSetup(HOST, USER, PASS)
{
    ConnectTimeout = TimeSpan.FromSeconds(5),
    ReceiveTimeout = TimeSpan.FromSeconds(60),
};
```

## Opening asynchronously

```cs
using ITikConnection connection = await setup.CreateAsync(TikConnectionType.Api, cancellationToken);
```

* `Api`/`ApiSsl` and `Rest`/`RestSsl` can be cancelled anywhere in the open.
* The WinBox transports (native and CLI, over TCP or the MAC layer) end the open on a cancel wherever it lands: it
  closes the connection under the login, and the pause between retries watches the token too.
* The other CLI transports can be cancelled during the login, not during the TCP connect before it.
* MNDP discovery on the MAC-layer transports takes up to 5 s of its own; set `RouterMac` to skip it.

## `ConnectionFactory`

The older entry point, kept for existing code. It builds a `TikConnectionSetup` internally, and its create and
open members are `[Obsolete]` since 5.0, as a warning rather than an error: existing code still compiles and
behaves as before. Each warning names the call that replaces the member:

| `ConnectionFactory` | `TikConnectionSetup` |
|---|---|
| `OpenConnection(type, host, user, pass)` | `new TikConnectionSetup(host, user, pass).Create(type)` |
| `OpenConnection(type, host, port, user, pass)` | the same with `{ Port = port }` |
| `OpenConnection(type, setup)` | `setup.Create(type)` |
| `CreateConnection(type, setup)` | `setup.CreateUnopened(type)` |
| `CreateConnection(type)`, then `connection.Open(host, user, pass)` | `setup.CreateUnopened(type)`, then `setup.Open(connection)` |
| `…Async` overloads | `CreateAsync` / `OpenAsync` |

```cs
var setup = new TikConnectionSetup(HOST, USER, PASS);
using ITikConnection connection = setup.Create(TikConnectionType.Api);
```

`ConnectionFactory.RegisterConnectionFactory` is not obsolete; see
[Writing your own transport](Writing-your-own-transport) for what it is for.

## Platform notes

* The packages target `netstandard2.0` and `net10.0`: .NET Framework 4.6.1+, .NET Core / .NET 5+, Xamarin, Unity.
  The `IAsyncEnumerable` streaming reads exist on `net10.0` only; a `net8.0` or `net9.0` application gets the
  `netstandard2.0` build, without them.
* **Trimming and Native AOT:** the transports and the low-level / ADO.NET-like APIs (`tik4net.dll`) are
  trim- and AOT-safe. The O/R mapper is not — it reads your entity types by reflection, and its methods are
  marked `[RequiresUnreferencedCode]`, so a trimmed publish warns (IL2026 / IL3050) at each call. Either use
  the command levels, or root your entity assembly:

```xml
<ItemGroup>
  <TrimmerRootAssembly Include="MyApp.Entities" />
</ItemGroup>
```

## See also

* [Connection types & capabilities](Connection-types-and-capabilities) — which transport, and what it can do
* [Threading and concurrency](Threading-and-concurrency) — one connection from several threads
* [Exception handling](Exception-handling) — what a failed connect or login throws
* [Getting started](Getting-started) — a first project, step by step
