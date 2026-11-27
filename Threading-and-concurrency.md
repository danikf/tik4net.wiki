# Threading and concurrency

Using one connection from several threads. **Every transport is safe to call from several threads**; what
differs is whether the commands run at the same time or one after another. Nothing has to be configured.

| | Transports | Commands from several threads |
|---|---|---|
| **Concurrent** | `Api`, `ApiSsl`, `Rest`, `RestSsl`, `WinboxNative`, `WinboxNativeMac` | run at the same time; each caller gets its own reply |
| **Serialized** | `Telnet`, `Ssh`, `MacTelnet`, `WinboxCli`, `WinboxCliMac` | queue — a console carries one conversation |

```cs
// one API connection, several callers at once
await Task.WhenAll(
    connection.CreateCommand("/ip/address/print").ExecuteListAsync(),
    connection.CreateCommand("/interface/print").ExecuteListAsync(),
    connection.CreateCommand("/system/resource/print").ExecuteListAsync());
```

## The concurrent transports

* **`Api` / `ApiSsl`** — each command carries a `.tag` the router echoes back. `SendTagWithSyncCommand` is `true`
  by default; turning it off makes concurrent callers receive each other's rows — see
  [API connection](API-connection#several-threads-on-one-connection).
* **`Rest` / `RestSsl`** — independent HTTP requests, at most eight at once; a further one waits for a slot (the
  wait counts against its timeout). A long-running command keeps the router's REST session busy and holds up the
  requests behind it — keep long monitors off a connection that carries ordinary commands.
* **`WinboxNative` / `WinboxNativeMac`** — each request carries an id; a running monitor does not block CRUD on
  another thread. Open the connection from one thread, then share it.

## The serialized transports

The console transports run one command at a time and queue the rest. That is deliberate: two commands sharing a
console would each get an answer built from the other's output. To run commands at the same time, open a second
connection.

## On every transport

* **A monitor may miss your own change.** On a serialized connection a `LoadListenWithCallbackAsync` shares the
  console with your commands, and a change made on the **same** connection can fall between two polls. Make it
  on a second connection.
* **`Close()` does not wait** for a running command. The command fails with a `TikConnectionException`, and
  whether the router ran it is unknown — treat an interrupted write as "maybe". The same holds for a connection
  lost under a write: a write fails unless the router answered it.
* **[Safe Mode](Safe-Mode) is per connection**, not per command: take and release it from one thread; every
  command sent while it is held is part of it.
* **Entities**: [change tracking](Change-tracking) is per connection and safe for different entities; saving the
  *same* entity object from two threads is not.
* **`TikConnectionSetup`** has no locking: fill it in on one thread, then create connections from any.
* **Configure a connection before sharing it.** `Encoding`, the timeouts, `DebugEnabled` and WinBox native's
  `PathAlias` / `PathOverride` / `FieldOverride` are read by commands on other threads without a lock: set them on
  one thread first.
* **`OnReadRow` / `OnWriteRow` handlers run on transport threads, concurrently.** On the binary API a read row is
  raised on the connection's reader thread while each caller raises its written rows on its own, so a handler sees
  both directions interleaved, in no fixed order. Make it thread-safe and short.

## More connections are not faster

The router has a limited command rate, shared by **all** connections to it. Past a burst of a few hundred
commands its round trips slow sharply, and spreading the work over more connections only reaches that point
sooner. Pace bulk work (a short pause now and then) rather than parallelising it, and give commands a timeout
that tolerates a slow reply.

## See also

* [Connection types & capabilities](Connection-types-and-capabilities)
* [Async and cancellation](Async-and-cancellation)
* [Monitors and streaming](Monitors-and-streaming)
