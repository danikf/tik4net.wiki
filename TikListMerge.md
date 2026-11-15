# List merge

`TikListMerge` makes a list on the router match a list you describe — from a database, a config file, code — with
the fewest changes: it works out the inserts, updates, deletes and, on ordered menus, moves. Running it again on
unchanged input does nothing, so it is safe on a timer.

* **Describe the result, not the steps:** build the expected list, load the current one, `CreateMerge(…).Save()`.
* **Minimal changes** — rows that already match are not touched; useful for large lists.
* **Ordered menus are reordered** to match your list (firewall chains, `/queue/simple`, …).

## Example

Keep `/ip/firewall/address-list` `MY-LIST` equal to a list of addresses held in a database:

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Ip.Firewall;

List<FirewallAddressList> expected = LoadItemsFromDatabase();      // what MY-LIST should contain

using (ITikConnection connection = new TikConnectionSetup(HOST, USER, PASS).Create(TikConnectionType.Api))
{
    var onRouter = connection.LoadList<FirewallAddressList>(connection.CreateParameter("list", "MY-LIST"));

    connection.CreateMerge(expected, onRouter)
        .WithKey(a => a.Address.ToString())      // the same address = the same row
        .JustForInsertField(a => a.Address)      // sent only when a row is created
        .JustForInsertField(a => a.List)
        .Field(a => a.Comment)                   // compared and kept in sync
        .Save();                                 // only the necessary adds, sets and removes
}
```

## How it works

1. build a list of entities describing the state you want,
2. load the corresponding list from the router,
3. `CreateMerge(expected, original)`, say how rows are matched and which fields to compare, call `Save()`.

### The key: which two rows are "the same row"

`WithKey` turns an entity into a string. Two entities with the same key are the same row: one on the router,
one in your expectation. This is the only thing that decides insert vs. update.

<!-- no-compile: one link of the fluent chain, quoted on its own -->
```cs
.WithKey(q => q.Name.ToString())   // a queue is identified by its name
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

A field that is not a mapped property of the entity is refused with `ArgumentException` when you declare it.

### How a list field compares

| Field | Compares | Why |
|---|---|---|
| A list of an enum's members (`ConnectionState`, `TcpFlags`) | the members, in any order | RouterOS keeps these as a bitmask and prints its own order: `tcp-flags=!fin,syn` reads back `syn,!fin` |
| Any other list (`DnsServer`, `DstPort`) | in order | the order can be configuration: the first DNS server a DHCP client gets is its primary |
| A `string` field that holds several values | as text | the merge cannot see that it is a list, so spell it in the router's order or the row updates on every run |

`==` on a `TikValueList` ignores order for every list. The merge is stricter on the second row, so two lists that
are `==` can still be an update.

<!-- no-compile: the fluent chain continues an earlier block and names the reader own entities -->
```cs
var merge = tikConnection.CreateMerge(expectedQueues, onRouterQueues)
  .WithKey(q => q.Name.ToString())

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

### A field's own merge rule - `Field(x => x.Foo, (expected, current) => ...)`

Fields compare by the form the router would be sent, and "no value" — absent, or an assigned `null` — is one state,
as it is for `== null`.

By default a `Field` takes the expected row's value, so an expected row that does not carry the field
(a `TikField<T>` in state `Absent`) **unsets** it on the router. That is right when your expected rows are complete
(an absent `comment` means "no comment"). When they come from somewhere that may simply lack a field — another
RouterOS version, a partial source — give the field its own rule:

```cs
var original = connection.LoadAll<IpUpnpInterface>();
var expected = new[] { new IpUpnpInterface { Interface = "ether1", Type = UpnpInterfaceType.External } };

connection.CreateMerge(expected, original)
    .WithKey(i => i.Interface.ToString())
    .Field(i => i.ForcedIp, (wanted, current) => wanted.IfAbsent(current))   // absent: keep what is there
    .Field(i => i.Type)
    .Save();
```

The function decides the comparison too: a row whose merged value equals its current one is not an update — nothing
is sent, nothing logged.

RouterOS also leaves a field out of rows it does not apply to — mangle `passthrough` is printed on `mark-*` rules, not on
`jump` or `return`, and a field this RouterOS version or hardware lacks is printed nowhere. An expected row that assigns
such a field never equals the loaded one, so **every run would update the row**. Leave those rows alone with
`IfPrintedIn`:

```cs
var loadedRules = connection.LoadAll<FirewallMangle>();
var expectedRules = new[]
{
    new FirewallMangle { Chain = "prerouting", Action = FirewallMangle.ActionType.Jump, JumpTarget = "shaper", Comment = "to-shaper" },
};

connection.CreateMerge(expectedRules, loadedRules)
    .WithKey(r => r.Comment.ToString())
    .Field(r => r.Action)
    .Field(r => r.Passthrough, (wanted, current) => wanted.IfPrintedIn(current))   // not printed: does not apply
    .Save();
```

A field that is merely unset is left out as well — `IfPrintedIn` then never writes it. Use it for fields that do not
apply to some rows, not for optional ones. (Writing an unset field is fine without any rule: the router prints it from
then on, and the next run is equal.)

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
rows on the router so their order matches the order of your expected list**. On an ordered menu the order of
your expected list is not cosmetic, it *is* the configuration.

Each rule moves at most once and the longest run of rules already in order stays put; a new rule is created
**in place** (`add place-before=`) rather than appended and moved. `Simulate`'s `moveCnt` is the number of
moves. RouterOS can only put a rule in *front* of another, and what follows your section on the router is not
read (that would mean reading the whole table), so nothing is placed after the section's current last rule:
when the last rule changes, that can cost one move more — sending one rule of four to the end is two moves.

Notes:

* `Simulate(out insertCnt, out updateCnt, out deleteCnt)` (three arguments) hides the move count; use the
  four-argument overload when the entity is ordered. A pure reordering reports `0/0/0` on the short overload
  and is easy to mistake for "nothing to do".
* Only the rows you pass in `original` are reordered, and only relative to each other. Rows on the router
  outside the merged subset keep their place, so it is safe to merge one managed section of a large chain:
  the section's last rule stays in front of the rule that followed the section.
* **Dynamic rules** (`dynamic=true`, such as the fasttrack counter rule) are never deleted or moved — RouterOS
  refuses both. A field change you ask for on one is still sent, and the router's refusal comes back.
* `Save()` returns the rows on the router after the save, as far as the merge knows them: everything in `original`
  that was not deleted, with its new values, and the inserted rows, with their ids. A vetoed delete and a dynamic
  row left out of `expected` are in it; a vetoed insert is not. The rows of `expected` come first, in that order,
  and the rows only in `original` follow, so this is not the router's order when those sit among the others. Reload
  when the position matters. `Simulate` returns the same rows, an updated one as a copy with its new values, and
  leaves `original` as it was.

## Merging only a section of a menu

You rarely own a whole firewall chain. The usual pattern is to fence off a managed section with two marker
rules (a disabled `accept` with a recognisable comment at each end), and merge only what lies between them.
Rows outside the section are never loaded, never compared, and never moved.

```cs
var allMangles = tikConnection.LoadAll<FirewallMangle>().ToList();   // List<T>: FindIndex below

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

## Merging part of a list - what `original` covers, and vetoing deletes

A merge only ever deletes rows that are in `original`. So the one rule for merging part of a menu is: **load
`original` with the same filter that describes what `expected` covers** — one chain, one comment tag — and the
rest of the menu is out of reach.

When `expected` is deliberately **partial** — "make sure these rules exist and are right, but leave everything
else in `original` alone" — veto the deletes with `WithOperationFilter`. Rows the filter keeps from being
deleted stay where they are; the merged rows are ordered around them.

```cs
var onRouter = tikConnection.LoadList<FirewallMangle>(
    tikConnection.CreateParameter("chain", "prerouting"));

var mustExist = new List<FirewallMangle>
{
    new FirewallMangle { Chain = "prerouting", Action = FirewallMangle.ActionType.Accept, Comment = "MYAPP-allow-dns" },
};

tikConnection.CreateMerge(mustExist, onRouter)
    .WithKey(m => m.Comment.ToString())
    .Field(m => m.Chain)
    .JustForInsertField(m => m.Action)
    .JustForInsertField(m => m.Comment)
    .WithOperationFilter((operation, oldEntity, newEntity) =>
        operation != TikListMerge<FirewallMangle>.MergeOperation.Delete)   // add and update only
    .Save();
```

The filter can be narrower than "no deletes at all" — delete only rows your application owns, for instance:
`operation != MergeOperation.Delete || oldEntity.Comment.Value?.StartsWith("MYAPP-") == true`.

## Async, and failure part-way

`SaveAsync(cancellationToken)` sends the same commands as `Save()`, in the same order, through the connection's
async surface. RouterOS has no transaction, so neither form is atomic: the commands already sent stay applied
when a later one is refused, or when the token is cancelled (it is checked between commands), and the error is
thrown. **Recovery is to reload `original` and run the merge again** — it compares against what the router
holds now, so the second run does exactly what the first did not get to.

A verb the entity does not offer (`SupportedOperations`) and, with `ValidateWrites`, a field the router does not
take are refused before the first command — and by `Simulate`, which refuses what `Save` would.

```cs
var onRouter = await tikConnection.LoadListAsync<FirewallMangle>(cancellationToken,
    tikConnection.CreateParameter("chain", "prerouting"));
var expected = new List<FirewallMangle>
{
    new FirewallMangle { Chain = "prerouting", Action = FirewallMangle.ActionType.Accept, Comment = "MYAPP-allow-dns" },
};

await tikConnection.CreateMerge(expected, onRouter)
    .WithKey(m => m.Comment.ToString())
    .Field(m => m.Chain)
    .SaveAsync(cancellationToken);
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
      switch (m.Action.Value)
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

* **Build the expected list from your data, not from the router's** — the merge does the diffing.
* **Run it twice while developing.** The second run on unchanged input must report `0/0/0/0`. If it does not, a value
  does not survive the round trip (the router normalises it, or fills in a default), and every run rewrites the row.
  `Simulate` after `Save` is the cheapest check.
* **Own as little as possible.** Every `.Field(...)` is a field an operator can no longer adjust by hand; prefer
  `JustForInsertField` for starting values.
* It is built from ordinary CRUD plus `move` and `add place-before=`, so it works over every transport.

## See also

* [Create, update, delete](High-level-API-CRUD#saving-a-list) — `SaveListDifferences`, matching by `.id` instead of a key
* [TikField](TikField#the-three-states) — how absent values compare
* [Async and cancellation](Async-and-cancellation)
