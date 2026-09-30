# Reading data with the O/R mapper

Every way the [high-level API](High-level-API-with-O-R-mapper) hands you typed entities: one row, a
filtered list, a bounded read, or a live callback stream. Start with `LoadAll` / `LoadList` and come back
here when you need one of the others.

All data-read methods are extension methods on **ITikConnection** and **ITikCommand**, and each returns
data entities. Which menus have one is in the **[entity reference](Entity-reference)**; for how the
mapping works see [High-level API entities](High-level-API-entities).


* connection.**LoadAll<TEntity>**: Loads all entity list without filtering.
* connection.**LoadSingle<TEntity>**: Loads exactly one row (optionally with filter). Throws when zero or more than one row matches.
* connection.**LoadSingleOrDefault<TEntity>**: Loads one row or returns null when nothing matches.
* connection.**LoadById<TEntity>**: Loads entity with specified id. Throws `TikNoSuchItemException` if not found.
* connection.**LoadByName<TEntity>**: Loads entity with specified `name` field value. Throws `TikNoSuchItemException` if not found.
* connection.**LoadList<TEntity>**: Loads entity list. Could be filtered with filterParameters.
* command.**LoadList<TEntity>**: --dtto--
* connection.**LoadWithDuration<TEntity>**: Calls command and reads all returned rows for given period.
* command.**LoadWithDuration<TEntity>**: --dtto--
* connection.**LoadWithCallback<TEntity>**: Calls command and starts a background reading thread. After that returns control to the calling thread. All read rows are returned as callbacks
* command.**LoadWithCallback<TEntity>**: -dtto-
* connection.**LoadListenWithCallback<TEntity>**: Starts real-time monitoring of an entity list via the RouterOS `/listen` command. Streams change notifications until cancelled.
* command.**LoadListenWithCallback<TEntity>**: -dtto-

> The `Load*` methods above have awaitable counterparts — `LoadAllAsync`, `LoadListAsync`,
> `LoadByIdAsync` and friends; see [async CRUD](High-level-API-async-CRUD). `LoadWithCallback` and
> `LoadListenWithCallback` are a different thing: they are the callback monitors described below, and they
> return a running command rather than a `Task`. The 3.x names `LoadAsync` / `LoadListenAsync` no longer
> compile in 4.0 — they are `[Obsolete(error: true)]` and point at these. They read as if `await` worked on
> them, and it does not, which is why a warning was not enough.

### LoadAll<TEntity>
Alias to LoadList<TEntity> without filter. You can filter list via LINQ on client side.
```cs
// load all QT entities
var queues = connection.LoadAll<QueueTree>();
```
### LoadSingle<TEntity>
Alias to LoadList<TEntity> optionally with filter, ensures that the result contains exactly one row. Throws an exception if the command returns zero or more than one entity.
```cs
// there should be exactly one row in response for /system/resource/print
var sysRes = connection.LoadSingle<SystemResource>();
```
### LoadSingleOrDefault
Similar to LoadSingle but returns null if row is not found.
```cs
// try to find mangle by its comment
var startMangle = connection.LoadSingleOrDefault<FirewallMangle>(
    connection.CreateParameter("comment", "MY COMMENT"));
```
### LoadById
Loads entity with specified id. Throws `TikNoSuchItemException` if not found (use `LoadSingleOrDefault` with an `.id` filter when you prefer a null result).
```cs
//from unittest
connection.Save(filter);

// verify that all values were really written to mikrotik router
var loadedFilter = connection.LoadById<BridgeFilter>(filter.Id);
Assert.IsNotNull(loadedFilter);
Assert.AreEqual(filter.Chain, loadedFilter.Chain);
```
### LoadList
Loads entity list. Could be filtered with filterParameters.
```cs
// load all log entries
var logs = connection.LoadList<Log>();
foreach (Log log in logs)
{
    Console.WriteLine("{0}[{1}]: {2}", log.Time, log.Topics, log.Message);
}
```
### LoadWithDuration
Calls command and reads all returned rows for the given `TimeSpan` duration.
After this period calls cancel on the MikroTik router and returns all loaded rows.
Throws exception if any 'trap' row occurs.
### LoadWithCallback
Calls command and starts a background reading thread. After that returns control to the calling thread.
All read rows are returned as callbacks (onLoadItemCallback, onExceptionCallback) from the loading thread.

REMARKS: if you want to propagate loaded values to GUI, you should use some kind of synchronization or Invoke, because
callbacks are called from a non-UI thread.

The running load can be terminated by **Cancel** **CancelAndJoin** call on command object. 
Command is returned as result of the method.
```cs
var cmd = connection.LoadWithCallback<ToolTorch>(
    item => Console.WriteLine(item.ToString()), 
    error => Console.WriteLine("ERROR: " + error.ToString()),
    connection.CreateParameter("interface", interfaceName),
    connection.CreateParameter("port", "any"),
    connection.CreateParameter("src-address", "0.0.0.0/0"),
    connection.CreateParameter("dst-address", "0.0.0.0/0"));

    Console.ReadLine();

   cmd.Cancel();
```
### LoadListenWithCallback
Starts real-time monitoring of an entity list via the RouterOS `/listen` command.
Unlike `LoadWithCallback` (which uses `/print`), `/listen` sends `!re` sentences only when an item changes — it never sends `!done`.
Useful for watching interface state, IP address changes, routing table updates, etc.

Deleted items (RouterOS sends `=.dead=true`) are routed to the optional **onDeletedCallback** with the item's `.id`.
Items that already exist are not reported, only later changes.

The transports without server push (REST, the CLI family, WinBox Native) emulate `/listen` by re-reading the
table and comparing reads. They read the table once **before the call returns**, so a change you make after
`LoadListenWithCallback` returns is reported there too. That read makes the call itself as slow as one read
of the table: a second or more through a [RoMON](RoMON-connection) relay or over MAC-Telnet. If it fails, the
error arrives through **onExceptionCallback**, like any later failure; the call does not throw.
Stop monitoring by calling **Cancel** or **CancelAndJoin** on the returned command.

REMARKS: callbacks are called from a non-UI thread — use synchronization if updating UI.
```cs
var listenCmd = connection.LoadListenWithCallback<Interface>(
    onChangeCallback:    iface => Console.WriteLine($"{iface.Name} changed, running={iface.Running}"),
    onDeletedCallback:   id    => Console.WriteLine($"Interface {id} deleted"),
    onExceptionCallback: ex    => Console.WriteLine("Error: " + ex.Message));

Console.ReadLine(); // listening runs in background thread

listenCmd.CancelAndJoin();
```