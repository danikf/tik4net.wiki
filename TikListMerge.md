# Support for merging expected state with state on mikrotik router
* Easy to use
* Support for re-ordering collections
* Useful for large configurations - minimum DML actions (changes in router configuration) performed
* Idempotent - re-running against unchanged input performs no operations at all, so it is safe on a timer

## Main idea
* Prepare expected configuration in memory list
* Load configuration from mikrotik router
* Use TikListMerge class to handle all modifications

You describe **the result you want**, not the steps to get there. The merge compares your list with the
router's and performs only the operations needed to close the gap - inserts, updates, deletes and, on ordered
menus, moves. Nothing else in your code has to know which of those it turned out to be.

## Trivial Example
* There is list in /ip/firewall/address-list named 'MY-LIST'
* It contains large number of items
* We have list of IPs, that should be in address-list named 'MY-LIST' (with comments)
* Configuration of mikrotik should be changed with minimum DML operations
* Trivial solution is delete-all / insert-all, but with TikListMerge class we have better solution.

```cs
// Example is taken from MikrotikManager code (commercial ISP solution) and was simplified
private void UpdateMyList()
{
  // read expected state from database
  List<FirewallAddressList> inDatabaseItems = LoadItemsFromDatabase();
  var setup = new TikConnectionSetup(_host, _user, _pass) /*{ Port = tikPort }*/;
  using (var tikConnection = setup.Create(TikConnectionType.Api))
  {
    // read actual state from router configuration
    var onRouterItems = tikConnection.LoadList<FirewallAddressList>(tikConnection.CreateParameter("list", "MY-LIST")).ToList();
   
    //setup merge object
    var merge = tikConnection.CreateMerge(inDatabaseItems, onRouterItems )
      //key fields
      .WithKey(a => a.Address) //items are the same, if they have the same IP address

      //defaults (these values are used just for insert, not for update or compare)
      .JustForInsertField(a => a.Address)
      .JustForInsertField(a => a.Disabled) 
      .JustForInsertField(a => a.List)

      //fields (if comment is different, than row is updated - not deleted/inserted)
      .Field(a => a.Comment);

    merge.Save(); //perform DML - change mikrotik configuration
  }
}
```

## How it works

You never tell the merge *what to do*. You tell it **what the result should look like**, hand it what is on the
router right now, and it works out the difference. The whole usage pattern is three steps:

1. build a list of entities describing the state you want,
2. load the corresponding list from the router,
3. `CreateMerge(expected, original)`, describe how to compare them, call `Save()`.

Everything else — which rows to add, which to update, which to delete, and (for ordered menus) which to move —
is derived. Running the same code again against an unchanged input does nothing at all, so it is safe to call
it on a timer.

### The key: which two rows are "the same row"

`WithKey` turns an entity into a string. Two entities with the same key are the same row: one on the router,
one in your expectation. This is the only thing that decides insert vs. update.

<!-- no-compile: one link of the fluent chain, quoted on its own -->
```cs
.WithKey(q => q.Name)   // a queue is identified by its name
```

`WithKey` is the one call a merge cannot do without: `Save` and `Simulate` throw `InvalidOperationException`
until it has been made. Every other call is optional — a merge with no `Field` only inserts and deletes.

The key must be built **only from values you consider identity**. If you put a field into the key that your
code also updates, then changing that field stops being an update and becomes a delete plus an insert —
which on an ordered menu also loses the row's position.

### `Field` vs. `JustForInsertField`

This distinction is the other half of the design, and it is what makes the merge safe to run against a router
that humans also touch.

| | compared? | sent on insert? | sent on update? |
|---|---|---|---|
| `.Field(x => x.Foo)` | yes | yes | yes |
| `.JustForInsertField(x => x.Foo)` | no | yes | no |

* `Field` — **owned by your code.** The merge compares it, and rewrites it on the router whenever it differs.
* `JustForInsertField` — **a default for new rows.** Used when creating a row, then never touched again. If an
  operator later re-tunes it in WinBox, your next run leaves their change alone.

Anything you list in neither is completely outside the merge's scope: it is neither compared nor written, so a
manually disabled row stays disabled.

<!-- no-compile: the fluent chain continues an earlier block and names the reader own entities -->
```cs
var merge = tikConnection.CreateMerge(expectedQueues, onRouterQueues)
  .WithKey(q => q.Name)

  // identity + defaults for newly created rows only
  .JustForInsertField(q => q.Name)
  .JustForInsertField(q => q.Parent)
  .JustForInsertField(q => q.Priority)
  .JustForInsertField(q => q.Queue)

  // the values this code owns and keeps in sync
  .Field(q => q.PacketMark)
  .Field(q => q.LimitAt)
  .Field(q => q.MaxLimit)
  .Field(q => q.Comment);
```

## Looking before you leap - `Simulate` and DML limits

`Simulate` runs the whole comparison and reports what `Save` *would* do, **without sending anything to the
router**. Use it as a safety valve: a bug in the code that builds the expected list shows up as an
implausible number of operations, and you can refuse to apply it.

```cs
merge.Simulate(out int insertCnt, out int updateCnt, out int deleteCnt, out int moveCnt);

if (insertCnt + updateCnt + deleteCnt > _dmlLimit)
    throw new InvalidOperationException(
        $"Refusing to apply {insertCnt}/{updateCnt}/{deleteCnt} changes - limit is {_dmlLimit}.");

merge.Save();
```

The counts `Simulate` reports are exactly the operations `Save` performs.

For an audit trail, register the log callbacks - they fire on `Save` only, never on `Simulate`:

<!-- no-compile: one link of the fluent chain, quoted on its own -->
```cs
.WithDmlLogCallback((operation, oldEntity, newEntity) => _log.Debug($"{operation}: '{oldEntity}' -> '{newEntity}'"))
.WithMoveLogCallback((entity, oldIdx, newIdx) => _log.Debug($"MOVE {oldIdx} -> {newIdx}: {entity}"))
```

And to veto a whole class of operation - e.g. never let an automated run delete anything - use
`WithOperationFilter`. A vetoed operation is neither performed nor counted:

<!-- no-compile: one link of the fluent chain, quoted on its own -->
```cs
.WithOperationFilter((operation, oldEntity, newEntity) =>
    operation != TikListMerge<QueueTree>.MergeOperation.Delete)
```

## Ordered menus (firewall filter/mangle/NAT, ...)

Entities whose `[TikEntity]` declares `IsOrdered = true` live in a menu where position decides behaviour —
the first matching rule wins. For those, the merge does not only insert/update/delete: it also **reorders the
rows on the router so their order matches the order of your expected list**, using `/move`.

This matters because the router appends every newly added row to the end of the menu, so a freshly inserted
rule owes its position entirely to the move the merge issues afterwards. In other words: on an ordered menu the
order of your expected list is not cosmetic, it *is* the configuration.

Notes:

* `Simulate(out insertCnt, out updateCnt, out deleteCnt)` (three arguments) hides the move count; use the
  four-argument overload when the entity is ordered. A pure reordering reports `0/0/0` on the short overload
  and is easy to mistake for "nothing to do".
* Only the rows you pass in `original` are reordered, and only relative to each other. Rows on the router
  outside the merged subset keep their place, so it is safe to merge one managed section of a large chain.
* `Save()` returns the final list in the order the router now holds it.

## Merging only a section of a menu

You rarely own a whole firewall chain. The usual pattern is to fence off a managed section with two marker
rules (a disabled `accept` with a recognisable comment at each end), and merge only what lies between them.
Rows outside the section are never loaded, never compared, and never moved.

```cs
var allMangles = tikConnection.LoadAll<FirewallMangle>().ToList();

int first = allMangles.FindIndex(m => m.Comment == "MYAPP-START");
int last  = allMangles.FindIndex(m => m.Comment == "MYAPP-END");
if (first < 0 || last < 0 || first > last)
    throw new InvalidOperationException("Managed section markers not found in /ip/firewall/mangle.");

var managedOnRouter = allMangles.Skip(first).Take(last - first + 1).ToList();

// The expected list is built between the very same marker rows, so the markers
// themselves are part of the merge and keep the section anchored.
var expected = new List<FirewallMangle> { managedOnRouter.First() };
expected.AddRange(BuildExpectedRules());
expected.Add(managedOnRouter.Last());
```

## Full example - an ordered firewall section

Putting it together: a shaper that maintains a set of packet-mark rules in `/ip/firewall/mangle` from a
database. Position matters, rows come and go, and the whole thing has to be safe to run every few minutes.

<!-- no-compile: an excerpt from a real application - Customer and DmlLimitExceededException are its own types -->
```cs
private void UpdateMangles(ITikConnection tikConnection, IEnumerable<Customer> customers, int dmlLimit)
{
  // 1. what the router should look like, in the order it should be in
  List<FirewallMangle> expected = BuildExpectedMangles(customers);

  // 2. what it looks like now (just the section this code owns)
  List<FirewallMangle> onRouter = LoadManagedSection(tikConnection);

  // 3. describe how to compare, then let the merge work out the rest
  var merge = tikConnection.CreateMerge(expected, onRouter)
    // identity: what the rule DOES and to WHOM - never the values we update
    .WithKey(m =>
    {
      switch (m.Action)
      {
        case FirewallMangle.ActionType.Jump:
        case FirewallMangle.ActionType.MarkPacket:
          return $"{m.Action}:Src:{m.SrcAddress};Dst:{m.DstAddress}";
        case FirewallMangle.ActionType.Return:
          return $"{m.Action}:{m.Chain}";
        default:
          return $"{m.Action}:{m.Comment}";
      }
    })

    // 'action' cannot be changed on an existing rule - only set it when creating one
    .JustForInsertField(m => m.Action)

    // everything this code owns and keeps in sync
    .Field(m => m.Chain)
    .Field(m => m.SrcAddress)
    .Field(m => m.DstAddress)
    .Field(m => m.JumpTarget)
    .Field(m => m.NewPacketMark)
    .Field(m => m.Passthrough)
    .Field(m => m.Comment)

    .WithDmlLogCallback((op, oldE, newE) => _log.Debug($"{op}: '{oldE}' -> '{newE}'"))
    .WithMoveLogCallback((e, oldIdx, newIdx) => _log.Debug($"MOVE {oldIdx} -> {newIdx}: {e}"));

  // 4. check the size of the change before applying it
  merge.Simulate(out int insertCnt, out int updateCnt, out int deleteCnt, out int moveCnt);
  if (insertCnt == 0 && updateCnt == 0 && deleteCnt == 0 && moveCnt == 0)
  {
    _log.Debug("Nothing to do.");
    return;
  }

  _log.Info($"{insertCnt}/{updateCnt}/{deleteCnt}/{moveCnt} inserts/updates/deletes/moves.");
  if (insertCnt + updateCnt + deleteCnt > dmlLimit)
    throw new DmlLimitExceededException($"Mangle DML limit '{dmlLimit}' exceeded.");

  // 5. apply
  merge.Save();
}
```

## Rules of thumb

* **Build the expected list from your data, not from the router's.** The merge exists precisely so you do not
  have to diff anything yourself.
* **Keep the key stable.** Never derive it from a field listed in `.Field(...)`.
* **Run it twice while developing.** The second run against unchanged input must report `0/0/0/0`. If it does
  not, some value does not survive the round trip unchanged (a value the router normalises, a default it fills
  in), and your merge will rewrite the router on every single run without ever converging. `Simulate` after a
  `Save` is the cheapest way to check.
* **Own as little as possible.** Every field you pass to `.Field(...)` is a field an operator can no longer
  adjust by hand. Prefer `JustForInsertField` for anything that is merely a sensible starting value.
* **Ordered entities need the four-argument `Simulate`**, otherwise reordering work is invisible.
* Merging is built from ordinary CRUD plus `/move`, so it works over every transport (API, REST, Telnet, SSH,
  MAC-Telnet, WinBox) — see [Connection types and capabilities](Connection-types-and-capabilities).