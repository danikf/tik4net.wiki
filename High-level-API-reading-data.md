All data-read methods are implemented as extension methods of **ITikConnection** and **ITikCommand** objects.


* connection.**LoadAll<TEntity>**: Loads all entity list without filtering.
* connection.**LoadSingle<TEntity>**: Loads exactly one row (optionaly with filter).
* connection.**LoadSingleOrDefault<TEntity>**: Loads one row or nothing.
* connection.**LoadById<TEntity>**: Loads entity with specified id. Returns null if not found.
* connection.**LoadList<TEntity>**: Loads entity list. Could be filtered with filterParameters.
* command.**LoadList<TEntity>**: --dtto--
* connection.**LoadWithDuration<TEntity>**: Calls command and reads all returned rows for given period.
* command.**LoadWithDuration<TEntity>**: --dtto--
* connection.**LoadAsync<TEntity>**: Calls command and starts backgroud reading thread. After that returns control to calling thread. All read rows are returned as callbacks
* command.**LoadAsync<TEntity>**: -dtto-

###LoadAll<TEntity>
Alias to LoadList<TEntity> without filter. You can filter list via LINQ on client side.
```cs
// load all QT entities
var queues = connection.LoadAll<QueueTree>()
```
###LoadSingle<TEntity>
Alias to LoadList<TEntity> optionaly with filter, ensures that result contains exactly one row. Throws exeption if command returns zero or more than one entities.
```cs
// there should be exactly one row in response for /system/resource/print
var sysRes = connection.LoadSingle<SystemResource>();
```
###LoadSingleOrDefault
Similar to LoadSingle but returns null if row is not found.
```cs
// try to find mangle by its comment
var startMangle = connection.LoadSingleOrDefault<FirewallMangle>(
    connection.CreateParameter("comment", "MY COMMENT"));
```
###LoadById
Loads entity with specified id. Returns null if not found.
```cs
//from unittest
connection.Save(filter);

// verify that all values were realy written to mikrotik router
var loadedFilter = Connection.LoadById<BridgeFilter>(filter.Id);
Assert.IsNotNull(loadedFilter);
Assert.AreEqual(filter.Chain, loadedFilter.Chain);
```
