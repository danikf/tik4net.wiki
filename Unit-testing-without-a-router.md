# Unit testing without a router (`TikFakeConnection`)

`TikFakeConnection` stands in for a real `ITikConnection` so your tests run in CI with no hardware. It
intercepts at `CallCommandSync`, which means the whole call stack above it — commands, parameters and the
O/R mapper — runs through real library code, and only the wire is replaced. Use it to test the code that
*uses* tik4net; to watch a real exchange instead, see [Communication debugging](Communication-debugging).

Add the `tik4net.testing` NuGet package to your test project:

```
dotnet add package tik4net.testing
```

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Ip;
using tik4net.Testing;

var conn = new TikFakeConnection()
    .WithEntities(new IpAddress { Address = "10.0.0.1/24", Interface = "ether1" }.WithId("*1"))
    .WithScalarResponse(rows => rows.First() == "/ip/address/add", "*2")
    .WithNonQuery(rows => rows.First() == "/ip/address/set");

var list = conn.LoadAll<IpAddress>();
Assert.AreEqual(1, list.Count());
```

## One page per API level

The fake works at all three levels, and each has its own page of recipes:

* [Testing low-level API](Testing-low-level-API) — `CallCommandSync`, raw sentences
* [Testing mid-level API](Testing-mid-level-API) — `ITikCommand.ExecuteList`, `ExecuteScalar`, `ExecuteWithCallbackAsync`, …
* [Testing high-level API](Testing-high-level-API) — `LoadAll`, `Save`, `Delete`, `SaveListDifferences`, …

## Capabilities and async code

`TikFakeConnection` declares `Crud | Listen | AsyncCommands | SafeMode | Tagging | RawCommand` — the third means code
that awaits [`Execute*Async`](Async-and-cancellation) can be unit-tested against
it. The fake's commands complete synchronously, so an `await` returns immediately and the test needs no
timing tricks. Safe Mode is recorded via counters rather than performed against a real router (see
[Safe Mode](Safe-Mode)).

### It substitutes for the typed connections too

Code that takes a [typed connection](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first)
needs a fake it can be given, so `TikFakeConnection` implements **every facet and every composite interface** — assign it
to an `ITikApiConnection`, `ITikCliConnection`, `ITikMacCliConnection`, `ITikRestConnection`,
`ITikWinboxNativeConnection` or `ITikWinboxNativeMacConnection` and it fits:

```cs
// The method under test asks for the capable type, as the wiki recommends.
static void Configure(ITikCliConnection cli) => cli.CancellationMode = TikCancellationMode.AbandonAndClose;

ITikCliConnection fake = new TikFakeConnection();
Configure(fake);
```

`Capabilities` still answers "can it", and it is yours to set with `WithCapabilities`. The option facets
(`RouterMac`, `AllowInvalidCertificate`, `CancellationMode`, `SendTagWithSyncCommand`, `UseGuiNames`,
`CatalogHandlerCount`) are plain settable properties the fake records and does not act on, so a test can
arrange configuration and assert on it. Tab-completion is scripted through the `Completions` dictionary;
anything unscripted completes to nothing, because "the router offered no completion" is a real answer. WinBox
native's session mappings (`PathAlias`, `PathOverride`, `FieldOverride`) are recorded in `PathAliases`,
`PathOverrides` and `FieldOverrides`.

Call `WithCapabilities` to test the other branch — what your code does against a transport that lacks something. It
replaces the set with the union of the flags it is given, so name the current set to add one, and give what is left to
remove one:

```cs
var conn = new TikFakeConnection().WithCapabilities(TikConnectionCapability.Crud);
// cmd.ExecuteListAsync() now throws TikConnectionCapabilityNotSupportedException here,
// exactly as it would over Telnet — so the synchronous fallback gets exercised.

var streaming = new TikFakeConnection();
streaming.WithCapabilities(streaming.Capabilities, TikConnectionCapability.Streaming);          // add one
streaming.WithCapabilities(streaming.Capabilities & ~TikConnectionCapability.AsyncCommands);    // remove one
```

* The default set is not "everything", so the fail-closed paths stay testable.
* `SafeMode`, `Tagging` and `RawCommand` are declared because the fake implements their facets; it answers
  `CallCommandSync` and `CreateRawCommand` from the registered handlers like any other command. Clear a flag to test
  the branch where a transport lacks it.
* `CancelInFlight` is not declared: the fake has no request in flight to abort.
* Clear `SafeMode` to test the branch for a transport without Safe Mode (REST).
* `Streaming` is not declared, and can be added on net8.0: `ExecuteListWithDurationAsync` and
  `ExecuteListUntilDoneAsync` then stream the scripted rows and end as the binary API's do.
* `MenuSchema` cannot be declared: the fake cannot describe a menu, so `WithCapabilities` refuses it with
  `ArgumentException` and changes nothing.

## It behaves as the binary API's command

`TikFakeConnection` derives from `TikConnectionBase` and `TikFakeCommand` from `TikCommandBase`, the bases every tik4net
transport and command derive from. The factories, the open state, the timeouts and their checks, the row events, the
running guard and the parameter checks are therefore the transports' own code, not a copy. What is the fake's is how a
command is answered: its commands send the rows the binary API's own command sends, and read the scripted answer by the
same rules, so an assertion written against the fake holds against a router:

* **Rows.** An unformatted parameter is a filter on a read (`?disabled=yes`) and a value on a write or a `get`
  (`=disabled=yes`); `.tag` is sent as a tag; every parameter is recorded; a path gets its
  leading `/`; `ExecuteList(fields)` and `ExecuteScalar(target)` add `=.proplist=…`.
* **Answers.** A bare `!done` is `TikNoSuchItemException` after a read, `TikCommandEmptyResponseException` after any
  other verb and `TikAddIdNotReadException` after an `add`; several rows where one is expected throw. `ExecuteList` of a
  `get` reads a scripted `!done` with `=ret=` as one row named after its `value-name` (`ret` without one). A trap is the
  exception a transport throws for its text, and ends a bounded read in `TikCommandAbortException`.
* **The router ending the session.** `WithFatal` answers with the router's `!fatal`: a read throws
  `TikCommandFatalException`, `ExecuteNonQuery` takes it as success (`/quit` ends the session that ran it), and a
  callback command's task faults with it. A connection *lost* under a write is not this: on the binary API
  `ExecuteNonQuery` throws for it.
* **One run at a time.** A second execute while a callback command runs throws `InvalidOperationException`.
* **Open and closed.** After `Close()` or `Dispose()` a command throws `TikConnectionNotOpenException` and a running
  callback's task completes; `Open` opens it again. `OnWriteRow` and `OnReadRow` fire for each row.

The fake has no wire and nothing to wait for: a bounded read whose script never ends in `!done` returns its rows at
once, as if its duration had passed.

## Checking an entity against a router

One class in the package does need a router: `TikEntityTransportCheck` reads an entity of yours over several live
connections and names the option it is missing on each transport (a counter the CLI leaves out, a WinBox label). It
only reads. See [Custom entities](High-level-API-custom-entities#checking-an-entity-on-every-transport).

## See also

* [Communication debugging](Communication-debugging) — watching a real exchange: protocol words and raw wire bytes
* [Connection types & capabilities](Connection-types-and-capabilities) — what each real transport declares
* [Exception handling](Exception-handling) — the exceptions your tests will assert on
