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
* [Testing mid-level API](Testing-mid-level-API) — `ITikCommand.ExecuteList`, `ExecuteScalar`, `ExecuteWithCallback`, …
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

`Capabilities` still answers "can it", and it is yours to set. The option facets
(`RouterMac`, `AllowInvalidCertificate`, `CancellationMode`, `SendTagWithSyncCommand`, `UseGuiNames`,
`CatalogHandlerCount`) are plain settable properties the fake records and does not act on, so a test can
arrange configuration and assert on it. Tab-completion is scripted through the `Completions` dictionary;
anything unscripted completes to nothing, because "the router offered no completion" is a real answer. WinBox
native's session mappings (`PathAlias`, `PathOverride`, `FieldOverride`) are recorded in `PathAliases`,
`PathOverrides` and `FieldOverrides`.

Assign `Capabilities` to test the other branch — what your code does against a transport that lacks something:

```cs
var conn = new TikFakeConnection { Capabilities = TikConnectionCapability.Crud };
// cmd.ExecuteListAsync() now throws TikConnectionCapabilityNotSupportedException here,
// exactly as it would over Telnet — so the synchronous fallback gets exercised.
```

* The default set is not "everything", so the fail-closed paths stay testable.
* `SafeMode`, `Tagging` and `RawCommand` are declared because the fake implements their facets; it answers
  `CallCommandSync` and `CreateRawCommand` from the registered handlers like any other command. Clear a flag to test
  the branch where a transport lacks it.
* `CancelInFlight` is not declared: the fake has no request in flight to abort.
* Clear `SafeMode` to test the branch for a transport without Safe Mode (REST).

## See also

* [Communication debugging](Communication-debugging) — watching a real exchange: protocol words and raw wire bytes
* [Connection types & capabilities](Connection-types-and-capabilities) — what each real transport declares
* [Exception handling](Exception-handling) — the exceptions your tests will assert on
