# How to use tik4net

The API-level overview: how you open a connection, which of the three API levels to write against, and
what one connection can be asked to do. Read this once you have something running and want to know what
the library actually offers.

> New to tik4net? Start with the [Getting started](Getting-started) tutorial — a step-by-step first
> project from `dotnet add package` to your first CRUD.

## Opening a connection

Everything starts from a router connection object (**ITikConnection**), and
**[`TikConnectionSetup`](Connection-types-and-capabilities#configuring-a-connection-tikconnectionsetup)**
is the entry point that creates one: it carries every option (timeouts, encoding, certificate policy, a
MAC-layer router address) and opens the transport you name.
```cs
using tik4net;
// ...
var setup = new TikConnectionSetup(HOST, USER, PASS) { ConnectTimeout = TimeSpan.FromSeconds(5) };
ITikConnection connection = setup.Create(TikConnectionType.Api);
```

**When you know the transport at compile time, ask for its own type instead.** Each transport family has
a [typed interface](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first) — `ITikApiConnection`,
`ITikCliConnection`, `ITikRestConnection` and so on — returned by that transport's factory, so what it
can do is answered by the compiler rather than by a runtime capability check:

```cs
using tik4net;
using tik4net.Api;
// ...
using ITikApiConnection connection = setup.CreateApiConnection();
connection.SafeModeTake();          // a member here; on a Rest connection it would not compile
```

`setup.Create(type)` stays the right call when the transport comes from configuration — there is no
static type to hand back — and then [`Supports`](Connection-types-and-capabilities#checking-capabilities-at-runtime)
or a pattern match is how you ask.

**`ConnectionFactory`** is the shorter spelling when no option needs stating. It builds a
`TikConnectionSetup` internally and hands the work to it, so a connection from either route is configured
by the same code — the short overloads simply have no parameter an option could arrive through:
```cs
connection = ConnectionFactory.OpenConnection(TikConnectionType.Api, HOST, USER, PASS);
```

When one does, give it a setup rather than reaching for the concrete connection type afterwards:
```cs
var setup = new TikConnectionSetup(HOST, USER, PASS) { ConnectTimeout = TimeSpan.FromSeconds(5) };
connection = ConnectionFactory.OpenConnection(TikConnectionType.Api, setup);
```
That overload takes the full option surface, and there is a `CreateConnection(type, setup)` alongside it
for a connection configured but not yet opened. New code can call `setup.Create(type)` and skip the
detour; the point of the overload is that existing `ConnectionFactory` code does not have to be
restructured to state an option.

Naming a different `TikConnectionType` is the only change needed to run the same code over REST, SSH,
Telnet, MAC-Telnet or WinBox — see [connection types & capabilities](Connection-types-and-capabilities)
for what each of the 11 transports can do.

## The three API levels

When using the tik4net library, you should consider which API you would like to use:
* **[Low-level API](Low-level-API)**
* **[ADO.NET like API](ADO.NET-like-API)**
* **[High-level API with O/R mapper](High-level-API-with-O-R-mapper) (_recommended_)**

They are not exclusive: **all three run on the same open connection**, so you can work in typed entities
and drop to a command — or to a raw sentence — for the one call the mapper cannot express, then carry on.
Picking a level is not a decision you have to get right up front.

Whichever you pick, the library still does the dirty work below it: response parsing, terminal and paging
behaviour, quoting, both API login handshakes, tagging replies back to the caller that asked, and one
[exception tree](Exception-handling) whatever the transport. Where a transport genuinely cannot do
something, it declines through its
[capabilities](Connection-types-and-capabilities#capabilities) instead of misbehaving quietly.

**See [APIs comparison examples](CRUD-examples-for-all-APIs) wiki page.**

## Low-level API
* **[Low-level API](Low-level-API)**: first option is to use the low-level API like other MikroTik libraries do. It allows you to send commands to the router in the transport's own language and read the raw response sentences.
```cs
using tik4net.Api;
// CallCommandSync lives on ITikRawSentenceConnection, so ask for a connection type that has it
using var connection = setup.CreateApiConnection();   // ITikApiConnection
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
using tik4net.Objects.Interface;
// expects opened connection - see example above
var interfaces = connection.LoadAll<Interface>();
```
## Safe Mode (rollback protection)
* Wrap risky configuration changes in [Safe Mode](Safe-Mode): `SafeModeTake()` records every change,
  `SafeModeRelease()` keeps them, `SafeModeUnroll()` discards them on demand. If the
  connection drops before you release, RouterOS rolls everything back automatically — your lockout safety net.
  Supported on the API, CLI and native WinBox transports (CLI works on any RouterOS via Ctrl+X).
  The verbs live on **`ITikSafeModeConnection`**, which stateless REST does not implement — so a transport
  that cannot roll back is a compile error rather than a surprise at runtime.
```cs
using var connection = setup.CreateApiConnection();   // ITikApiConnection : ITikSafeModeConnection
connection.SafeModeTake();
// ... risky changes ...
connection.SafeModeRelease();   // skip on error → RouterOS rolls back on disconnect (or call SafeModeUnroll())
```

## Thread safety and connection reuse

**Reuse the connection** — the binary API keeps one authenticated session and a command is just a
sentence on it, so opening a connection per command only pays the login cost again.

It can also be used **from several threads at once**. The router correlates a reply to its caller by the
`.tag` word, and tik4net sends it on synchronous commands when `SendTagWithSyncCommand` — on
`ITikTaggedConnection`, the interface it lives on; there is no plain-`ITikConnection` extension method
for it — is set. It defaults to `true` since 4.0, so multi-threaded use needs no setup:

```cs
((ITikTaggedConnection)connection).SendTagWithSyncCommand = false;   // opt into the untagged wire format
```

**Without the tag, concurrent synchronous commands cross-deliver rows between callers** — you get a
`Missing word with name '…'` or a row that belongs to someone else's command, not an error saying what
happened — so only turn it off on a connection you know will stay single-threaded. Asynchronous commands
(`ExecuteWithCallback` / `LoadWithCallback`) are always tagged and are unaffected.

See [Threading and concurrency](Threading-and-concurrency) for how the other transports behave, what a
monitor does and does not see, and why extra connections do not get more work through the router.

## How to encode non-ASCII characters
* The wire encoding is the **`ITikConnection.Encoding`** property, and it defaults to UTF-8 — which is
  what RouterOS 7 uses. Set it only for a RouterOS 6.x router that predates UTF-8:
```cs
using tik4net;
// ...
var setup = new TikConnectionSetup(HOST, USER, PASS) { Encoding = Encoding.GetEncoding("windows-1250") };
connection = setup.Create(TikConnectionType.Api);
```

## Trimming and Native AOT

The package ships two assemblies and they answer this differently, on purpose.

**`tik4net.dll` — the transports, `ITikCommand` and the low-level API — is trim- and AOT-safe.** It is
marked `IsTrimmable`, and the trim, AOT and single-file analyzers run on every build of it, so the claim
is checked rather than asserted.

**`tik4net.objects.dll` — the O/R mapper — is not, and cannot be.** It reads your entity types through
reflection: which properties exist, what `[TikEntity]` and `[TikProperty]` say about them, what an enum
member maps to on the wire. A trimmer cannot see any of that, so it may remove the very properties the
mapper is about to look for, and the failure arrives at run time as a field that silently stopped being
mapped. Its surface says so with `[RequiresUnreferencedCode]` / `[RequiresDynamicCode]`: publishing with
`PublishTrimmed` or `PublishAot` produces IL2026 / IL3050 at each call site rather than letting you find
out in production.

If you need a trimmed or AOT-published app, you have two options:

* **Use the low-level or ADO.NET-like API.** Both live entirely in `tik4net.dll` — `CreateCommand`,
  `ExecuteList`, `ExecuteScalar`, `CallCommandSync` — and read fields by name, which nothing needs
  reflection over your types for.
* **Keep the entity types.** Root them so the trimmer preserves their properties, e.g. in your `.csproj`:

```xml
<ItemGroup>
  <TrimmerRootAssembly Include="MyApp.Entities" />
</ItemGroup>
```

  and suppress the warnings only once you have verified the entities survive — a suppression is a claim
  about your app, not about the library.
