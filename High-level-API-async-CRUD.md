# Async CRUD with the O/R mapper

The awaitable half of the [high-level API](High-level-API-with-O-R-mapper): `LoadAllAsync`, `SaveAsync`,
`DeleteAsync` and friends, for code that must not block a thread while the router thinks. Use it wherever
you would use the synchronous originals — the rules are identical.

Every method here is the counterpart of a synchronous one
described in [reading data](High-level-API-reading-data) and [CRUD](High-level-API-CRUD), and behaves
identically apart from being awaited.

* connection.**LoadAllAsync&lt;TEntity&gt;**
* connection.**LoadListAsync&lt;TEntity&gt;**
* connection.**LoadSingleAsync&lt;TEntity&gt;** / **LoadSingleOrDefaultAsync&lt;TEntity&gt;**
* connection.**LoadByIdAsync&lt;TEntity&gt;** / **LoadByNameAsync&lt;TEntity&gt;**
* connection.**SaveAsync&lt;TEntity&gt;**
* connection.**DeleteAsync&lt;TEntity&gt;**
* connection.**SaveListDifferencesAsync&lt;TEntity&gt;** / **DeleteAllAsync&lt;TEntity&gt;** — see [lists and moves](#lists-and-moves)
* connection.**MoveAsync&lt;TEntity&gt;** / **MoveToEndAsync&lt;TEntity&gt;**
* command.**LoadListAsync&lt;TEntity&gt;** / **LoadSingleAsync&lt;TEntity&gt;** / **LoadSingleOrDefaultAsync&lt;TEntity&gt;**

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Ip;

var addresses = await connection.LoadAllAsync<IpAddress>(cancellationToken);

var address = await connection.LoadByIdAsync<IpAddress>("*1", cancellationToken);
address.Comment = "WAN";
await connection.SaveAsync(address, cancellationToken: cancellationToken);

await connection.DeleteAsync(address, cancellationToken);
```

`SaveAsync` takes the same optional `usedFieldsFilter` and `saveMode` as `Save`, so the cancellation
token is normally passed by name.

## They are the same rules, not similar ones

Everything that is not "wait for the router" is shared code, not a parallel implementation: how many rows
a load may return and which exception says otherwise, the [change-tracking](Change-tracking) snapshot
that lets a later save send only what changed, what counts as a create, which fields are unset rather
than set, and that the unsets are sent before the set. So:

* `SaveAsync` on an entity loaded with a `Load*Async` method and then left alone sends **nothing** —
  the same skip `Save` performs.
* `SaveAsync` writes the new `.id` back into the entity after a create, exactly as `Save` does.
* `LoadByIdAsync` throws `TikNoSuchItemException` where `LoadById` does.

## Filters

`LoadListAsync` / `LoadSingleAsync` / `LoadSingleOrDefaultAsync` take the cancellation token before the
filter parameters, because a `params` array has to come last:

```cs
var wanAddresses = await connection.LoadListAsync<IpAddress>(
    cancellationToken,
    connection.CreateParameter("interface", "ether1"));

// no token, filter by name
var byInterface = await connection.LoadListAsync<IpAddress>(
    filterParameters: connection.CreateParameter("interface", "ether1"));
```

## Which transports

All of them — every shipped transport declares
[`AsyncCommands`](Connection-types-and-capabilities#capabilities). A transport that does not (a custom
`ITikConnection`, say) throws `TikConnectionCapabilityNotSupportedException` rather than block a thread
and call the result asynchronous. What a `CancellationToken` can actually stop once the command is on the
wire differs by transport — see
[what the CancellationToken actually does](ADO.NET-like-API#what-the-cancellationtoken-actually-does).

## Not here

* **`LoadWithDuration`** needs the `Streaming` capability (binary API only) and has no async form.
* **`LoadWithCallback` / `LoadListenWithCallback`** are not part of this family: they are the callback
  monitors described in [reading data](High-level-API-reading-data#loadwithcallback), gated on `Listen`, and
  they hand you a running `ITikCommand` rather than a `Task`. The 3.x names `LoadAsync` /
  `LoadListenAsync` are `[Obsolete(error: true)]` in 4.0 and no longer compile: they sat next to this
  family in IntelliSense while not being awaitable, so a warning would have let the mistake through.

## Lists and moves

`SaveListDifferencesAsync`, `DeleteAllAsync`, `MoveAsync`, `MoveToEndAsync`, and the merge's
[`TikListMerge.SaveAsync`](TikListMerge#async-and-failure-part-way) send the same commands as their
synchronous originals, in the same order:

```cs
var rules = await connection.LoadListAsync<FirewallMangle>(cancellationToken,
    connection.CreateParameter("chain", "prerouting"));
var backup = rules.CloneEntityList();
rules.Insert(0, new FirewallMangle { Chain = "prerouting", Action = FirewallMangle.ActionType.Accept, Comment = "first" });

await connection.SaveListDifferencesAsync(rules, backup, cancellationToken);
```

A list save is several commands with no transaction behind them. The token is checked **between** commands,
so a cancellation or a refused command part-way leaves the commands already sent applied. Reload and run it
again: the differences are computed from what the router holds, so the second run finishes the job.

## See also

* [High level API CRUD](High-level-API-CRUD) — the synchronous originals
* [High level API reading data](High-level-API-reading-data)
* [Change tracking](Change-tracking) — what makes a save send only the changed fields
* [ADO.NET-like API](ADO.NET-like-API#task-based-commands-executeasync) — `Execute*Async`, the command
  surface this is built on
