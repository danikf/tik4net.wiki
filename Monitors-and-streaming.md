# Monitors and streaming

Commands that do not simply answer once: `ping`, `torch`, `monitor-traffic`, `/listen`. Pick the shape by how
long you want the answer to run.

| You want | Use | Transports |
|---|---|---|
| the current values, once | a [snapshot helper](#one-reading) | all |
| the rows a command produces in a bounded time | [`ExecuteListWithDuration` / `ExecuteListUntilDone`](#bounded-reads) | `Api`, `ApiSsl`; `ExecuteListUntilDone` on all |
| rows as they come, until you stop | [`ExecuteWithCallbackAsync` / `LoadWithCallbackAsync`](#running-monitors) | all |
| a notification whenever a table changes | [`LoadListenWithCallbackAsync`](#change-notifications) | all |

In 5.1, [TikLink](TikLink#run-a-command) offers the same commands by menu path: `connection.Link.Tool.Torch.Execute("ether1",
duration)` for a bounded read, and on net10.0 `StreamAsync` for an `await foreach` until you stop it. Torch has a
[callback form and typed filters](#torch-with-filters).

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
| `LoadWithDurationAsync<T>(duration)` (`net10.0`) | as `ExecuteListWithDurationAsync`, typed: an `IAsyncEnumerable<T>` | a typed monitor, row by row |
| `LoadUntilDoneAsync<T>(timeout)` (`net10.0`) | as `ExecuteListUntilDoneAsync`, typed: an `IAsyncEnumerable<T>` | a typed finite command, row by row |

```cs
var torch = connection.CreateCommand("/tool/torch",
    connection.CreateParameter("interface", "ether1"));

try
{
    IList<ITikReSentence> rows = torch.ExecuteListWithDuration(TimeSpan.FromSeconds(10));
}
catch (TikCommandAbortException ex)
{
    Console.WriteLine("stopped early: " + ex.Message);   // the router's message, or why the connection was lost
    IReadOnlyList<ITikReSentence> partial = ex.ReceivedRows;   // the rows read before it
}
```

* A router error or a lost connection before the duration runs out throws `TikCommandAbortException`. Its
  `InnerException` is the cause: the router's error as the specific trap type (`TikNoSuchItemException`,
  `TikNoSuchCommandException`, … or `TikCommandTrapException`), or a `TikCommandFatalException` for a lost connection.
  Its `ReceivedRows` are the rows read before it, so a partial result is never lost.
* `ExecuteListUntilDone` throws the router's error directly, as the specific trap type, and a lost connection as
  `TikCommandFatalException`; only its timeout is a `TikCommandAbortException`. `ExecuteListUntilDone()` waits for as
  long as the command runs; `ExecuteListUntilDone(timeout)` takes a positive timeout or `Timeout.InfiniteTimeSpan`, and
  throws `ArgumentOutOfRangeException` for zero or another negative one.
* Off the binary API `ExecuteListUntilDone` is the transport's read of the command, and its timeout ends a read still
  running with `TikCommandAbortException`. On a CLI connection the cancel follows its `CancellationMode`: under
  `Cooperative` (the default) the read is interrupted with Ctrl-C and the exception comes at the deadline with the
  connection usable, under `AbandonAndClose` it comes at the deadline and the connection is closed. `/tool/torch` reads
  frames until then; `ExecuteList` of it answers one frame.
* Over REST an abandoned `/tool/torch` leaves that user and address with no answer for about a minute, new connections
  included. It is the router's session, not the client's. Give it a `duration` where the next request cannot wait.

On **`net10.0`** the same two reads exist as `IAsyncEnumerable` — rows arrive as the router sends them.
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

Start a command, get each row in a callback, stop it with a `CancellationToken`. The returned `Task` ends when the
run does. The callback runs on the transport's thread — marshal to the UI thread yourself.

```cs
using tik4net.Objects;
using tik4net.Objects.Tool;

using var cts = new CancellationTokenSource();
Task torch = connection.LoadWithCallbackAsync<ToolTorch>(
    item => Console.WriteLine(item),
    cts.Token,
    connection.CreateParameter("interface", "ether1"),
    connection.CreateParameter("port", "any"));

Console.ReadLine();
cts.Cancel();
try { await torch; }
catch (OperationCanceledException) { }   // stopped by the token
```

* `LoadWithCallbackAsync<T>` gives typed entities; `command.ExecuteWithCallbackAsync(row => …, token)` gives raw rows.
* **How the task ends**, the same on every transport and on `TikFakeConnection`:

  | The run ended because | The task |
  |---|---|
  | the command ended by itself, or you closed the connection | completes |
  | the token was cancelled | is cancelled (`OperationCanceledException`) |
  | the router answered with an error | faults with the specific trap type (`TikNoSuchItemException`, `TikNoSuchCommandException`, … or `TikCommandTrapException`), as every other read throws it |
  | the connection was lost | faults with `TikCommandFatalException` |
  | your callback threw (or, typed, a row could not be read into `T`) | faults with that exception |
  | the router never answered the cancel | faults with `TikConnectionReceiveTimeoutException` |

  When the task ends the command no longer runs, so cleanup that must run on every ending goes after the `await`, in a
  `finally`.
* **A callback that throws** stops the command as a cancel does, so the connection stays usable; no further row is
  delivered. A callback that must survive a bad row catches inside itself.
* A monitor runs until it ends by itself, until you cancel the token, or until the connection ends, however long it
  stays quiet: `ReceiveTimeout` does not apply to it. On the binary API, TCP keepalive finds a router that went away
  without closing the socket, about two minutes after its last byte.
* **Cancel from anywhere**, the callback included. The token is your own, created before the call, so stopping after
  the first N rows needs nothing the call returns:

  ```cs
  using var cts = new CancellationTokenSource();
  int rows = 0;
  ITikCommand ping = connection.CreateCommand("/ping", connection.CreateParameter("address", "10.0.0.1"));
  try
  {
      await ping.ExecuteWithCallbackAsync(row =>
      {
          Console.WriteLine(row.GetResponseField("time"));
          if (++rows == 3)
              cts.Cancel();
      }, cts.Token);
  }
  catch (OperationCanceledException) { }
  ```
* To wait synchronously, `GetAwaiter().GetResult()` the task, or `Wait(timeout)` for a bounded wait.
* On **`net10.0`**, `ExecuteMonitorAsync` (`TikCommandStreamingExtensions`) hands the same run to an `await foreach`,
  whose body runs on your context. Leaving the loop stops the run and waits until it has stopped:

  ```cs
  await foreach (var row in connection.CreateCommand("/interface/listen").ExecuteMonitorAsync(cancellationToken))
      Console.WriteLine(row.GetResponseFieldOrDefault("name", ""));
  ```
* On **`net10.0`**, the [entity helpers](Entity-helpers) stream their commands typed, with the parameters filled in:
  `PingStreamAsync(address[, count])`, `TracerouteStreamAsync(address)`, `TorchStreamAsync(interfaceName)` (each also with
  its options: [`ToolPingOptions`, `ToolTracerouteOptions`](Entity-helpers#ping-and-traceroute-options),
  [`ToolTorchOptions`](#torch-with-filters)),
  `EthernetMonitorStreamAsync`, `InterfaceMonitorTrafficStreamAsync` and `InterfacePppoeClientMonitorStreamAsync`
  (each taking the interface name). Nothing is sent until the loop starts, and leaving it stops the command:

  ```cs
  using tik4net.Objects.Interface;

  await foreach (InterfaceMonitorTraffic sample in connection.InterfaceMonitorTrafficStreamAsync("ether1", cancellationToken))
      Console.WriteLine(sample.RxBitsPerSecond);
  ```

  Over REST, a ping without a count and a traceroute throw `TikConnectionCapabilityNotSupportedException`: REST answers
  a command only once it has ended, and these do not end.
* Needs the `Listen` capability — every shipped transport has it. A transport without it throws
  `TikConnectionCapabilityNotSupportedException` from the call itself.

### A command to a callback

*5.1, in development.* Each of these runs until you cancel the token and hands every row, typed, to a callback. They work
on every target framework; on net10.0 the `…StreamAsync` methods above give the same rows to an `await foreach`.

| Method | On `connection.Link` |
|---|---|
| `PingMonitorAsync(address, onRow, token)` | `Tool.Ping.MonitorAsync` |
| `TracerouteMonitorAsync(address, onRow, token)` | `Tool.Traceroute.MonitorAsync` |
| `TorchMonitorAsync(interfaceName, onRow, token)` | `Tool.Torch.MonitorAsync` |
| `InterfaceMonitorTrafficAsync(interfaceName, onRow, token)` | `Interface.MonitorTraffic.MonitorAsync` |
| `EthernetMonitorAsync(interfaceName, onRow, token)` | `Interface.Ethernet.Monitor.MonitorAsync` |
| `InterfacePppoeClientMonitorAsync(interfaceName, onRow, token)` | `Interface.PppoeClient.Monitor.MonitorAsync` |

```cs
using tik4net.Objects.Interface;

using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(30));
try
{
    await connection.InterfaceMonitorTrafficAsync("ether1", sample => Console.WriteLine(sample.RxBitsPerSecond), cts.Token);
}
catch (OperationCanceledException) { }   // stopped by the token
```

* The callback runs on a background thread. The task ends as cancelled when the token stops the command, and with the
  router's error when it refused it.
* Ping, traceroute and torch take their options in place of the address or the interface name.
* `PingMonitorAsync(address, count, onRow)` ends by itself after the last echo.
* Over REST, a ping without a count and a traceroute throw `TikConnectionCapabilityNotSupportedException`.

### Torch with filters

`ToolTorchOptions` names the interface and, optionally, the traffic to watch. `TorchMonitorAsync` runs until you cancel the
token and hands each row to a callback:

```cs
using tik4net.Objects;
using tik4net.Objects.Tool;

using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(30));
var web = new ToolTorchOptions("ether1") { Port = 443, IpProtocol = "tcp", SrcAddress = "192.168.88.0/24" };

try { await connection.TorchMonitorAsync(web, flow => Console.WriteLine(flow), cts.Token); }
catch (OperationCanceledException) { }   // stopped by the token
```

The same options go to `Torch(options, duration)`, `TorchAsync(options, duration)` and, on net10.0,
`TorchStreamAsync(options)`.

| Option | Value |
|---|---|
| `SrcAddress`, `DstAddress` | an IPv4 address or prefix |
| `SrcAddress6`, `DstAddress6` | an IPv6 prefix |
| `Port` | the port at either end: a number, `ToolTorchOptions.Any`, or a name: `TikValue<int>.FromWire("winbox")` |
| `IpProtocol`, `MacProtocol` | a protocol name, or `any` |
| `VlanId`, `Dscp`, `Cpu` | a number or `ToolTorchOptions.Any`. `Cpu` is refused over WinBox native |

* An option you do not set is not sent. Torch takes one value for each, never a list or a range, and one interface.
* **On RouterOS 6 the options also decide how rows are split.** With the interface alone it reports only totals, and a flow
  shows its ports only when `Port` is sent. `ToolTorchOptions.PerFlow("ether1")` asks for every flow with its addresses,
  ports and protocol; set a property on the result to narrow it. RouterOS 7 always splits by flow.
* `Port` alone can still let through flows that have no ports, such as igmp. Add `IpProtocol` to leave them out.

## Change notifications

`LoadListenWithCallbackAsync<T>` reports changes to a table — a new or changed row, and a deleted one by its `.id`:

```cs
using tik4net.Objects;
using tik4net.Objects.Interface;

using var cts = new CancellationTokenSource();
Task listen = connection.LoadListenWithCallbackAsync<Interface>(
    onChangeCallback:  iface => Console.WriteLine($"{iface.Name} running={iface.Running}"),
    onDeletedCallback: id    => Console.WriteLine($"{id} deleted"),
    cancellationToken: cts.Token);

Console.ReadLine();
cts.Cancel();
try { await listen; }
catch (OperationCanceledException) { }
```

* Rows that already exist are not reported — only later changes.
* It listens until you cancel the token, however long the table stays unchanged.
* Errors, including a failure of the first read, fault the task, as above; the call itself does not throw them.

## Per transport

| Transport | How rows arrive |
|---|---|
| `Api`, `ApiSsl` | pushed by the router as they happen |
| `WinboxNative`, `WinboxNativeMac` | monitors through the router's own WinBox windows (typed values); listen by re-reading and comparing |
| CLI transports | a continuous monitor polls a one-shot snapshot; `ping` and `traceroute` stream their rows and hold the console while they run (without `count` until you cancel, a traceroute every hop again each round) — cancelling the token interrupts it with Ctrl-C; `torch` has its own reader. Listen re-reads and compares |
| `Rest`, `RestSsl` | listen re-reads and compares. **A monitor's rows arrive all at once when the command ends** — RouterOS buffers the whole HTTP response, so give it a `count` or `duration`. A `ping` or `traceroute` without `count` never ends, so it is refused with `TikConnectionCapabilityNotSupportedException` |

* Where listen is emulated, the table is read once **before** `LoadListenWithCallbackAsync` returns, so the call takes as
  long as one read of the table (a second or more through RoMON or over MAC-Telnet).
* On a CLI connection a change you make on the **same** connection can go unreported — make it on a second one; see
  [Threading and concurrency](Threading-and-concurrency#on-every-transport).

## See also

* [Async and cancellation](Async-and-cancellation) — awaitable one-shot commands
* [Entity helpers](Entity-helpers) — ping, traceroute and the snapshot helpers
* [Connection types & capabilities](Connection-types-and-capabilities#capability-matrix) — `Listen` and `Streaming` per transport
* [High-level API — reading data](High-level-API-reading-data)
