# Monitors and streaming

Commands that do not simply answer once: `ping`, `torch`, `monitor-traffic`, `/listen`. Pick the shape by how
long you want the answer to run.

| You want | Use | Transports |
|---|---|---|
| the current values, once | a [snapshot helper](#one-reading) | all |
| the rows a command produces in a bounded time | [`ExecuteListWithDuration` / `ExecuteListUntilDone`](#bounded-reads) | `Api`, `ApiSsl`; `ExecuteListUntilDone` on all |
| rows as they come, until you stop | [`ExecuteWithCallback` / `LoadWithCallback`](#running-monitors) | all |
| a notification whenever a table changes | [`LoadListenWithCallback`](#change-notifications) | all |

## One reading

The helpers return one snapshot and finish — no cancelling, no threads:

```cs
using tik4net.Objects;
using tik4net.Objects.Interface;
using tik4net.Objects.Tool;

InterfaceMonitorTraffic traffic = connection.GetInterfaceMonitorTrafficSnapshot("ether1");
Console.WriteLine($"{traffic.RxBitsPerSecond} / {traffic.TxBitsPerSecond}");

foreach (ToolPing reply in connection.Ping("10.0.0.1", 4))
    Console.WriteLine($"{reply.Host}  {reply.Time}");
```

More of them — `Traceroute`, `GetEthernetMonitorSnapshot`, `RomonPing`, … — are on
[Entity helpers](Entity-helpers). Each has an awaitable twin with a `CancellationToken` — `PingAsync`,
`GetInterfaceMonitorTrafficSnapshotAsync`, … (see [Async and cancellation](Async-and-cancellation)).

## Bounded reads

Run a command, collect its rows for a while, and get them back as a list. `ExecuteListWithDuration` is binary API only
(`Streaming` capability); `ExecuteListUntilDone` runs on every transport.

| Method | Ends when | Use for |
|---|---|---|
| `ExecuteListWithDuration(duration)` | the duration is spent, or the command ends first; then sends `/cancel` | commands that never end by themselves (`torch`) |
| `ExecuteListUntilDone(timeout)` | the router says `!done`; the timeout is a safety net | commands that end by themselves (`ping count=5`) |
| `LoadWithDuration<T>(duration)` | as `ExecuteListWithDuration`, typed | |
| `LoadWithDurationAsync<T>(duration)` (`net8.0`) | as `ExecuteListWithDurationAsync`, typed: an `IAsyncEnumerable<T>` | a typed monitor, row by row |
| `LoadUntilDoneAsync<T>(timeout)` (`net8.0`) | as `ExecuteListUntilDoneAsync`, typed: an `IAsyncEnumerable<T>` | a typed finite command, row by row |

```cs
var torch = connection.CreateCommand("/tool/torch",
    connection.CreateParameter("interface", "ether1"));

var rows = torch.ExecuteListWithDuration(TimeSpan.FromSeconds(10), out bool wasAborted, out string? reason);
if (wasAborted)
    Console.WriteLine("stopped early: " + reason);   // the router's message, or why the connection was lost
```

* The overload without `out` parameters throws `TikCommandAbortException` instead. Its `InnerException` is the cause:
  the router's error as the specific trap type (`TikNoSuchItemException`, `TikNoSuchCommandException`, … or
  `TikCommandTrapException`), or a `TikCommandFatalException` for a lost connection.
* `ExecuteListUntilDone` throws the router's error directly, as the specific trap type, and a lost connection as
  `TikCommandFatalException`; only its timeout is a `TikCommandAbortException`.
* Off the binary API `ExecuteListUntilDone` is the transport's read of the command, and its timeout ends a read still
  running with `TikCommandAbortException`. On a CLI connection the cancel follows its `CancellationMode`: under
  `Cooperative` (the default) the read is interrupted with Ctrl-C and the exception comes at the deadline with the
  connection usable, under `AbandonAndClose` it comes at the deadline and the connection is closed. `/tool/torch` reads
  frames until then; `ExecuteList` of it answers one frame.
* Over REST an abandoned `/tool/torch` leaves that user and address with no answer for about a minute, new connections
  included. It is the router's session, not the client's. Give it a `duration` where the next request cannot wait.

On **`net8.0`** the same two reads exist as `IAsyncEnumerable` — rows arrive as the router sends them.
`ExecuteListUntilDoneAsync` runs on every transport with `AsyncCommands`: off the binary API it is the awaited list,
its rows yielded once the read has ended (not streamed); `ExecuteListWithDurationAsync` needs `Streaming`.

```cs
using tik4net;   // TikCommandStreamingExtensions

await foreach (var row in torch.ExecuteListWithDurationAsync(TimeSpan.FromSeconds(10), cancellationToken))
    Console.WriteLine(row.GetResponseField("tx"));
```

* A router error or a lost connection ends the enumeration with `TikCommandAbortException`, after the rows already
  delivered, so a truncated read is never a complete one. Its `InnerException` is the cause, as above.

The typed forms map each row into an entity as it arrives, and track it as any loaded entity, so a later `Save` sends
only what changed. They are on the connection (token before the parameters, as in `LoadListAsync`) and on a command:

```cs
using tik4net.Objects;
using tik4net.Objects.Interface;

await foreach (InterfaceMonitorTraffic t in connection.LoadWithDurationAsync<InterfaceMonitorTraffic>(
    TimeSpan.FromSeconds(10), cancellationToken, connection.CreateParameter("interface", "ether1")))
    Console.WriteLine($"{t.RxBitsPerSecond} / {t.TxBitsPerSecond}");
```

* `LoadWithDurationAsync` needs `Streaming` and `LoadUntilDoneAsync` needs `AsyncCommands`, as the untyped reads do.
  A transport without the capability throws `TikConnectionCapabilityNotSupportedException` from the call itself,
  before anything is sent.

## Running monitors

Start a command, get each row in a callback, stop it when you are done. The callbacks run on a background
thread — marshal to the UI thread yourself.

```cs
using tik4net.Objects;
using tik4net.Objects.Tool;

ITikCommand torch = connection.LoadWithCallback<ToolTorch>(
    item  => Console.WriteLine(item),
    error => Console.WriteLine("ERROR: " + error),
    connection.CreateParameter("interface", "ether1"),
    connection.CreateParameter("port", "any"));

Console.ReadLine();
torch.CancelAndJoin();
```

* `LoadWithCallback<T>` gives typed entities; `command.ExecuteWithCallback(row => …)` gives raw rows.
* The error callback receives the router's error as the specific trap type (`TikNoSuchItemException`,
  `TikNoSuchCommandException`, … or `TikCommandTrapException`), as every other read throws it.
* **A callback that throws** ends the monitor, the same way on every transport and on `TikFakeConnection`. An
  exception from the row callback stops the command as `Cancel()` does, so the connection stays usable; no further row
  is delivered, and the error callback receives your exception (from `ExecuteWithCallback`, a trap whose message begins
  `The row callback threw` and names it). `onDone` is not called. An exception from the error callback or from `onDone`
  is caught, since the monitor has ended; the wire trace's `callback` channel records it. A callback that must survive a
  bad row catches inside itself.
* To be told when a load has ended, pass an `onDone` callback. It runs once when the load ends without an error:
  after the last row, or when `Cancel()` or your own `Close()` of the connection stopped it. After an error — the
  router's, or a lost connection — only the error callback runs, so cleanup that must run on every ending goes in
  both, or after `CancelAndJoin()`. The same on every transport and on `TikFakeConnection`:

  ```cs
  connection.LoadWithCallback<ToolTorch>(item => Console.WriteLine(item), error => Console.WriteLine(error),
      () => Console.WriteLine("done"), connection.CreateParameter("interface", "ether1"));
  ```
* A monitor runs until it ends by itself, until you cancel it, or until the connection ends, however long it stays
  quiet: `ReceiveTimeout` does not apply to it. A lost connection reaches the error callback; on the binary API, TCP
  keepalive finds a router that went away without closing the socket, about two minutes after its last byte.
* `Cancel()` asks the command to stop; `CancelAndJoin()` also waits until the reading thread has ended. Called from
  one of the command's own callbacks (the callbacks run on that thread), `CancelAndJoin()` cancels and returns at once,
  and the thread ends when the callback returns — so stopping after the first N rows is:

  ```cs
  int rows = 0;
  ITikCommand ping = connection.CreateCommand("/ping", connection.CreateParameter("address", "10.0.0.1"));
  ping.ExecuteWithCallback(row =>
  {
      Console.WriteLine(row.GetResponseField("time"));
      if (++rows == 3)
          ping.CancelAndJoin();
  });
  ```
* `CancelAndJoin(TimeSpan)` bounds the wait: it returns `false` when the thread did not end in time, and throws
  `TikConnectionReceiveTimeoutException` when the router never answered the cancel.
* Needs the `Listen` capability — every shipped transport has it.

## Change notifications

`LoadListenWithCallback<T>` reports changes to a table — a new or changed row, and a deleted one by its `.id`:

```cs
using tik4net.Objects;
using tik4net.Objects.Interface;

ITikCommand listen = connection.LoadListenWithCallback<Interface>(
    onChangeCallback:    iface => Console.WriteLine($"{iface.Name} running={iface.Running}"),
    onDeletedCallback:   id    => Console.WriteLine($"{id} deleted"),
    onExceptionCallback: ex    => Console.WriteLine(ex.Message));

Console.ReadLine();
listen.CancelAndJoin();
```

* Rows that already exist are not reported — only later changes.
* It listens until you cancel it, however long the table stays unchanged.
* Errors, including a failure of the first read, arrive in `onExceptionCallback`; the call itself does not throw.

## Per transport

| Transport | How rows arrive |
|---|---|
| `Api`, `ApiSsl` | pushed by the router as they happen |
| `WinboxNative`, `WinboxNativeMac` | monitors through the router's own WinBox windows (typed values); listen by re-reading and comparing |
| CLI transports | a continuous monitor polls a one-shot snapshot; a finite one (`ping`, `traceroute`) streams its rows and holds the console while it runs — `Cancel()` interrupts it with Ctrl-C; `torch` has its own reader. Listen re-reads and compares |
| `Rest`, `RestSsl` | listen re-reads and compares. **A monitor's rows arrive all at once when the command ends** — RouterOS buffers the whole HTTP response, so give it a `count` or `duration` |

* Where listen is emulated, the table is read once **before** `LoadListenWithCallback` returns, so the call takes as
  long as one read of the table (a second or more through RoMON or over MAC-Telnet).
* On a CLI connection a change you make on the **same** connection can go unreported — make it on a second one; see
  [Threading and concurrency](Threading-and-concurrency#on-every-transport).

## See also

* [Async and cancellation](Async-and-cancellation) — awaitable one-shot commands
* [Entity helpers](Entity-helpers) — ping, traceroute and the snapshot helpers
* [Connection types & capabilities](Connection-types-and-capabilities#capability-matrix) — `Listen` and `Streaming` per transport
* [High-level API — reading data](High-level-API-reading-data)
