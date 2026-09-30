# ADO.NET-like API

The middle of tik4net's three API levels, shaped like the database API .NET developers already know: you
create an **`ITikCommand`**, add **parameters**, and execute it for a scalar, a row or a list. Reach for it
when the [O/R mapper](High-level-API-with-O-R-mapper) has no entity for what you need but you still want
the same code to run over every transport — this level is portable, the
[low-level one](Low-level-API) is not.

Commands are created from an open **`ITikConnection`**:

```cs
using tik4net;

var setup = new TikConnectionSetup(HOST, USER, PASS);
using ITikConnection connection = setup.Create(TikConnectionType.Api);

ITikCommand command = connection.CreateCommand("/system/identity/print");
string identity = command.ExecuteScalar();
Console.WriteLine("Router identity: {0}", identity);
```

## How to create command
* connection.**CreateCommand**
* connection.**CreateCommandAndParameters**
```cs
ITikCommand command = connection.CreateCommand("/system/identity/print");
```

## Command methods
* **ExecuteNonQuery** - executes command on router and ensures that the operation was successful.
* **ExecuteScalar** - executes command on router and ensures that operation returns one value (=ret parameter), which is returned as result. A command that returns *nothing* (any write — `set`, `unset`, `remove`, `enable`, …) belongs on **ExecuteNonQuery**; asking it for a scalar throws [`TikCommandEmptyResponseException`](Exception-handling#empty-response-vs-no-such-item).
* **ExecuteSingleRow** - executes command on router and ensures that operation returns exactly one row (1x !re and 1x !done) as result.
* **ExecuteList** - executes command on router and returns all result sentences (all !re sentences) as result.
* **ExecuteListWithDuration** - Executes command on router and returns all result sentences (all !re sentences) which are returned during given duration. After this period, command is automatically stopped via Cancel command. See [Bounded streaming reads](#bounded-streaming-reads-executelistwithduration--executelistuntildone).
* **ExecuteListUntilDone** - Executes command on router and returns all !re sentences collected until the router sends `!done`, with an optional safety timeout. For commands that end by themselves (`/tool/ping count=N`, `/tool/traceroute count=N`); no `Cancel` is sent unless the timeout is reached.
* **ExecuteListWithDurationAsync** / **ExecuteListUntilDoneAsync** (`net8.0` only) - the same two reads as `IAsyncEnumerable<ITikReSentence>`, delivering rows as the router sends them instead of collecting them into a list first. See [Async streaming](#async-streaming-net80-only).
* **ExecuteWithCallback** - executes command on router asynchronously. Response is returned via callback when it is read from mikrotik (for tag, which has been dynamically assigned). Running command should be later canceled via Cancel method.

## How to use parameters
Parameters are similar to DB ones. Instance of **ITikCommandParameter** should be created via connection.**CreateParameter** method.
```cs
var cmd = connection.CreateCommand("/log/" + logLevelCommandSufix,
    connection.CreateParameter("message", message));
cmd.ExecuteNonQuery();
```

### What a parameter IS: filter or name-value

RouterOS distinguishes a **filter** (`?name=value` — "only rows where…") from a **name-value**
(`=name=value` — "set this", or a modifier such as `detail`). `TikCommandParameterFormat` says which, and
it is resolved most-specific-first:

1. the parameter's own format, when it names one;
2. the command's `DefaultParameterFormat`, when one was set;
3. otherwise the use case — **`Filter` on a read**, `NameValue` on a write.

So all three of these mean the same thing, and the third is the one to reach for when only some parameters
need the non-default format:

```cs
// 1 - on the parameter
conn.CreateCommand("/interface/ethernet/print",
    conn.CreateParameter("detail", "", TikCommandParameterFormat.NameValue));

// 2 - on the command
conn.CreateCommandAndParameters("/interface/ethernet/print",
    TikCommandParameterFormat.NameValue, "detail", "");

// 3 - mixed: a filter and a modifier in one read
var cmd = conn.CreateCommand("/interface/ethernet/print",
    conn.CreateParameter("name", "ether1"),                                  // filter, by rule 3
    conn.CreateParameter("detail", "", TikCommandParameterFormat.NameValue));
```

Getting it wrong is quiet rather than loud: a modifier sent as a filter becomes `where detail=""`, which
matches no row, so the call succeeds and returns an empty table.

## Support for asynchronous commands
Sometimes you need to perform a command for a longer time and read response messages. A typical example is using torch. For this reason the command.ExecuteWithCallback method is provided. It handles all **.tag** magic (see mikrotik wiki) in the background.

Async command support methods:
* command.**ExecuteWithCallback**
* command.**Cancel**
* command.**CancelAndJoin** — the `CancelAndJoin(TimeSpan timeout)` overload bounds the **whole** cancel:
  the `/cancel` round trip to the router and the join on the reading thread share that one budget. It returns
  `false` when the command was cancelled but the reading thread had not finished in time, and throws
  `TikConnectionReceiveTimeoutException` when the router never answered the cancel at all — those are
  different facts and only the second one means the connection is in trouble.

```cs
ITikCommand torchCmd = connection.CreateCommand("/tool/torch", 
    connection.CreateParameter("interface", "ether1"), 
    connection.CreateParameter("port", "any"),
    connection.CreateParameter("src-address", "0.0.0.0/0"),
    connection.CreateParameter("dst-address", "0.0.0.0/0")
);
torchCmd.ExecuteWithCallback(response => Console.WriteLine("Row: " + response.GetResponseField("tx")));

Console.WriteLine("Press ENTER");
Console.ReadLine();
torchCmd.CancelAndJoin();
```

### Bounded streaming reads (`ExecuteListWithDuration` / `ExecuteListUntilDone`)

Both run the command as a monitor and collect its rows for you, blocking the calling thread until the command
ends — they differ in what "ends" means. Both need the `Streaming` capability, i.e. the **binary API**
(`ExecuteListUntilDone` falls back to a plain `ExecuteList()` on the other transports).

| | Ends when | On timeout/duration | Use for |
|---|---|---|---|
| `ExecuteListWithDuration(sec)` | the duration is spent, **or** the command ends first | sends `/cancel`, returns the rows collected | commands that never stop by themselves (`/tool/torch`) |
| `ExecuteListUntilDone(sec?)` | `!done` arrives; the timeout is only a safety net | sends `/cancel`, throws `TikCommandAbortException` | commands that stop by themselves (`/tool/ping count=N`) |

The wait ends **the moment the command does** — a `/tool/traceroute count=1` under a 30 s duration returns in
the time the traceroute took, not in 30 s.

```cs
bool wasAborted;
string abortReason;
var rows = cmd.ExecuteListWithDuration(TimeSpan.FromSeconds(30), out wasAborted, out abortReason);
if (wasAborted)
    Console.WriteLine("stopped early: " + abortReason);
```

`wasAborted` is `false` when the duration was simply spent, and also when the command finished on its own
`!done`. It is `true` only when something cut the command short, and then `abortReason` carries **what the
other side said** — the router's own `!trap` message, or the reason the connection was lost (e.g.
`connection lost: IOException: …`) rather than a generic "connection has been closed". The overload without
the `out` parameters throws `TikCommandAbortException` with the same text instead.

#### Async streaming (`net8.0` only)

`ExecuteListWithDurationAsync` / `ExecuteListUntilDoneAsync` are the async counterparts: same `Streaming`
capability, same end conditions, but rows reach the caller **as the router sends them** instead of being
collected into a list that is handed over once the read ends. They live on `ITikStreamingCommand`, reached
from a plain `ITikCommand` via the `TikCommandStreamingExtensions` extension methods:

```csharp
using tik4net;   // TikCommandStreamingExtensions

var torch = connection.CreateCommand("/tool/torch",
    connection.CreateParameter("interface", "ether1"),
    connection.CreateParameter("duration", "10"));

await foreach (var row in torch.ExecuteListWithDurationAsync(TimeSpan.FromSeconds(10), cancellationToken))
{
    Console.WriteLine(row.GetResponseField("tx"));
}
```

A router `!trap`/`!fatal` is thrown out of the enumeration as `TikCommandAbortException` after whatever rows
already arrived. This surface is only present on the `net8.0` build of the `tik4net` package — reaching
`IAsyncEnumerable<T>` from `netstandard2.0` would mean every consumer, including ones on .NET Framework/Unity
who will never call it, taking a dependency on `Microsoft.Bcl.AsyncInterfaces`.

## Task-based commands (`Execute*Async`)

> **Not the same thing as the section above.** `ExecuteWithCallback` (no `Task`) is the *callback monitor* — it keeps a
> command running and hands you rows as they arrive, and you end it with `Cancel`. The methods here are the
> ordinary commands, awaited: one round trip, one result, `await` instead of blocking the calling thread. The
> names are unfortunately close; the capability flags are `Listen` for the first and `AsyncCommands` for these.

> Working with entities rather than sentences? The O/R mapper has the same surface —
> `LoadAllAsync` / `SaveAsync` / `DeleteAsync`, built on the methods described here. See
> [async CRUD](High-level-API-async-CRUD).

Every `Execute*` method has an `Execute*Async` sibling taking a `CancellationToken`. They are extension methods
on `ITikCommand`, so nothing needs to be cast:

```cs
using tik4net;   // brings the Execute*Async extension methods into scope

var cmd = connection.CreateCommand("/ip/address/print");
IList<ITikReSentence> rows = await cmd.ExecuteListAsync(cancellationToken);

string identity = await connection.CreateCommand("/system/identity/print").ExecuteScalarAsync();

var add = connection.CreateCommand("/ip/address/add", TikCommandParameterFormat.NameValue);
add.AddParameter("address", "10.0.0.1/24");
add.AddParameter("interface", "ether1");
string newId = await add.ExecuteScalarAsync();
```

Available: `ExecuteNonQueryAsync`, `ExecuteScalarAsync` (with and without a target field),
`ExecuteScalarOrDefaultAsync`, `ExecuteSingleRowAsync`, `ExecuteSingleRowOrDefaultAsync`, `ExecuteListAsync`.
They throw exactly what their synchronous counterparts throw — plus `OperationCanceledException` when the token
fires (never wrapped in a `Tik*` exception, so generic async code can catch it).

### Which transports have it

`AsyncCommands` is declared per transport, and every shipped transport now declares it —
**[`Api`/`ApiSsl`](How-to-use-tik4net-library)**, **[`Rest`/`RestSsl`](REST-connection)**, the whole **CLI
family** ([`Telnet`](Telnet-connection), [`Ssh`](SSH-connection), [`MacTelnet`](MAC-Telnet-connection),
[`WinboxCli`](WinBox-CLI-connection), [`WinboxCliMac`](WinBox-CLI-MAC-connection)) and
[`WinboxNative`](WinBox-Native-connection)/[`WinboxNativeMac`](WinBox-Native-MAC-connection).

What it promises is that **a command waiting for the router occupies no thread while it waits**. The API,
REST, Telnet and SSH deliver that by awaiting the socket; the terminal transports over WinBox and the MAC
layer cannot — a receive deadline that fires part-way through a frame leaves their stream desynchronized —
so they await a readiness signal instead. Opening a connection is excluded: MAC-Telnet, WinBox CLI and
WinBox native still run their handshake on a worker, because it is synchronous down through the crypto.

The flag is still worth checking, because a transport that could not await its I/O would throw
`TikConnectionCapabilityNotSupportedException` rather than block a thread-pool thread and call the result
asynchronous — and a custom `ITikConnection` may well be in that position.

The binary API is the transport where a mid-command cancel is at its strongest: it sends `/cancel tag=N`, the
router answers the cancelled command with `!trap interrupted` + `!done`, and the connection carries straight on
— so unlike REST, cancelling stops the **router**, not just your wait. Async commands are always tagged there,
whatever `SendTagWithSyncCommand` says, because `/cancel` addresses a tag. WinBox native gets the same
router-side stop for a **streaming window** (torch/ping/scan/traceroute) by sending the window's own
`cancelcmd`, and REST's weaker guarantee for a plain round trip — see
[Connection types and capabilities](Connection-types-and-capabilities#capability-matrix).

```cs
if (connection.Supports(TikConnectionCapability.AsyncCommands))
    rows = await cmd.ExecuteListAsync(ct);
else
    rows = cmd.ExecuteList().ToList();
```

### What the `CancellationToken` actually does

| When you cancel | What happens |
|---|---|
| Before the command is dispatched | Nothing is sent at all, `OperationCanceledException`, connection untouched. Every transport. |
| After dispatch, transport has `CancelInFlight` | The request is really aborted, you stop waiting, **and the connection stays usable**. |
| After dispatch, transport lacks `CancelInFlight` | The cancel is deferred to the next safe point: the task completes once the response has been drained. |

That last row is deliberate and is the one worth knowing about — "I passed a token and nothing happened" is
otherwise a reasonable bug report. On the CLI family the command bytes are already on the wire and the reply is
an unframed byte stream: abandoning the read would leave output that the *next* command parses as its own, a
silently wrong result. The library never abandons a read it cannot resynchronize.

Note also that `CancelInFlight` is a promise about **your** side of the connection, not about the router.
On REST in particular, aborting the HTTP request does not stop RouterOS executing the command.

#### Trading the connection for a prompt return (CLI only)

Waiting for a stuck terminal command is sometimes worse than losing the session. That is an explicit opt-in,
set once on the connection rather than per call — it says how much you value the session, not what one command
should do:

```cs
using tik4net.Telnet;   // the per-transport factories live in their transport's namespace

var setup = new TikConnectionSetup(host, user, pass)
{
    CancellationMode = TikCancellationMode.AbandonAndClose,   // default: Cooperative
};
using var conn = setup.CreateTelnetConnection();
```

| Mode | A token cancelled after dispatch |
|---|---|
| `Cooperative` *(default)* | The response is read to its end, then `OperationCanceledException`. The connection stays consistent and reusable. |
| `AbandonAndClose` | The read is cut **and the connection is closed** — the next command throws `TikConnectionNotOpenException`. Open a new connection. |

`AbandonAndClose` is never a silent skip: it closes rather than pretending the channel is still in step.
Transports that report `CancelInFlight` (API, REST, WinBox native) ignore the setting — they cancel for real
and stay usable, which is exactly what the capability means.

### Unit-testing code that awaits

[`TikFakeConnection`](Unit-testing-without-a-router) supports this surface — its commands complete
synchronously, so an `await` in the code under test returns immediately. It declares
`Crud | Listen | AsyncCommands | SafeMode` by default; assign `Capabilities` to simulate a transport that
lacks something and check that your fallback path is exercised.

## See also

* [Low-level API](Low-level-API) — one level down: the transport's own language, raw sentences back
* [High-level API with O/R mapper](High-level-API-with-O-R-mapper) — one level up: typed entities
* [CRUD examples for all APIs](CRUD-examples-for-all-APIs) — the same four operations at all three levels
* [Exception handling](Exception-handling) — what these methods throw, and when
