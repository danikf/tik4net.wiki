> New to tik4net? Start with the [Getting started](Getting-started) tutorial — a step-by-step first
> project from `dotnet add package` to your first CRUD. This page is the API-level overview.

The main entry point is the mikrotik router connection object (**ITikConnection**). The simplest way to
get one is the **ConnectionFactory**:
```cs
using tik4net;
// ...
connection = ConnectionFactory.OpenConnection(TikConnectionType.Api, HOST, USER, PASS);
```

For anything beyond the defaults — timeouts, encoding, certificate validation, a MAC-layer router
address — use **[`TikConnectionSetup`](Connection-types-and-capabilities#configuring-a-connection-tikconnectionsetup)**
instead, which is the preferred entry point for new code:
```cs
using tik4net;
// ...
var setup = new TikConnectionSetup(HOST, USER, PASS) { ConnectTimeout = TimeSpan.FromSeconds(5) };
connection = setup.Create(TikConnectionType.Api);
```

When using tik4Net library, you should consider which API you would like to use:
* **[Low-level API](Low-level-API)**
* **[ADO.NET like API](ADO.NET-like-API)**
* **[High-level API with O/R mapper](High-level-API-with-O-R-mapper) (_recommended_)**

**See [APIs comparison examples](CRUD-examples-for-all-APIs) wiki page.**

## Low-level API
* **[Low-level API](Low-level-API)**: first option is to use low-level API like other mikrotik libraries do. It allows you to send API commands to mikrotik router and read response to these command.
```cs
// expects opened connection - see example above
string[] command = new string[] { "/interface/print" };
IEnumerable<ITikSentence> result = connection.CallCommandSync(command);
// returns list of response sentences
```

## ADO.NET like API
* **[ADO.NET like API](ADO.NET-like-API)**: second option is to use ADO.NET like API. This API tries to be very similar to database API used in .NET world. It allows you to create ITikCommand commands, use parameters and other features like ADO.NET does.
```cs
// expects opened connection - see example above
ITikCommand cmd = connection.CreateCommand("/system/identity/print");
string identity = cmd.ExecuteScalar();
Console.WriteLine("Identity: " + identity);
```
## High-level API with O/R mapper
* **[High-level API](High-level-API-with-O-R-mapper)**: third option is to use High-level API with strongly typed entities. This API uses internal O/R mapper to map mikrotik response sentences to prepared (or [your own](High-level-API-custom-entities)) objects.
```cs
using tik4net;
using tik4net.Objects;
// expects opened connection - see example above
var interfaces = connection.LoadAll<Interface>();
```
## Safe Mode (rollback protection)
* Wrap risky configuration changes in [Safe Mode](Safe-Mode): `connection.SafeModeTake()` records every change,
  `connection.SafeModeRelease()` keeps them, `connection.SafeModeUnroll()` discards them on demand. If the
  connection drops before you release, RouterOS rolls everything back automatically — your lockout safety net.
  Supported on the API, CLI and native WinBox transports (CLI works on any RouterOS via Ctrl+X).
```cs
connection.SafeModeTake();
// ... risky changes ...
connection.SafeModeRelease();   // skip on error → RouterOS rolls back on disconnect (or call SafeModeUnroll())
```

## Connection reuse and concurrency

**Reuse the connection** — the binary API keeps one authenticated session and a command is just a
sentence on it, so opening a connection per command only pays the login cost again.

It can also be used **from several threads at once**. The router correlates a reply to its caller by the
`.tag` word, and tik4net sends it on synchronous commands when `SendTagWithSyncCommand` — on
`ITikTaggedConnection`, the interface it lives on; there is no plain-`ITikConnection` extension method
for it — is set. It defaults to `true` since 4.0, so multi-threaded use needs no setup:

```cs
((ITikTaggedConnection)connection).SendTagWithSyncCommand = false;   // opt back into the pre-4.0, untagged wire format
```

**Without the tag, concurrent synchronous commands cross-deliver rows between callers** — you get a
`Missing word with name '…'` or a row that belongs to someone else's command, not an error saying what
happened — so only turn it off on a connection you know will stay single-threaded. Asynchronous commands
(`ExecuteAsync` / `LoadAsync`) are always tagged and are unaffected.

See [Using one connection from several threads](Connection-types-and-capabilities#using-one-connection-from-several-threads)
for how the other transports behave.

## How to encode non-ASCII characters
* It is easy to set connection encoding - just use **ITikConnection.Encoding** property.
```cs
using tik4net;
// ...
connection = ConnectionFactory.OpenConnection(TikConnectionType.Api, HOST, USER, PASS);
connection.Encoding = Encoding.GetEncoding("windows-1250");
```