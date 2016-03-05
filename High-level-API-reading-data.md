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
var queues = connection.LoadAll<QueueTree>()
```
###LoadSingle<TEntity>
Alias to LoadList<TEntity> optionaly with filter, ensures that result contains exactly one row.
```cs
var sysRes = connection.LoadSingle<SystemResource>();
```