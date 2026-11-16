# Create, update and delete with the O/R mapper

Writing typed entities back to the router: `Save` inserts or updates, `Delete` removes, and the list methods
save a whole list — including its order — in as few commands as possible. Reading is on
[Reading data](High-level-API-reading-data).

```cs
using tik4net.Objects;
using tik4net.Objects.Ip.Firewall;

var rule = new FirewallFilter
{
    Chain = FirewallFilter.ChainType.Forward,
    Action = FirewallFilter.ActionType.Accept,
    Comment = "allow LAN",
};
connection.Save(rule);              // add — rule.Id is filled in

rule.Comment = "allow LAN to WAN";
connection.Save(rule);              // set — sends only comment

connection.Delete(rule);
```

With only the `.id` in hand (stored earlier, or from a command's reply), `connection.DeleteById<FirewallFilter>(id)`
sends the same `remove` without loading the row. The type argument names the menu; an `.id` no row has is refused
by the router, as for `Delete`.

## The methods

| Method | Does |
|---|---|
| `Save(entity)` | `add` when the entity has no `Id`, otherwise `set` (and `unset` for fields you set to `null`) |
| `Delete(entity)` | `remove` by `.id` |
| `DeleteById<T>(id)` | the same `remove`, for an `.id` you hold without loading the row |
| `DeleteAll<T>()` | removes every row of the menu; returns how many |
| `SaveListDifferences(modified, original)` | applies the difference between two lists — adds, sets, removes and, on ordered menus, moves |
| `Move(entity, before)` / `MoveToEnd(entity)` | reorders a row in an ordered menu |

Each has an `…Async` form — see [async variants](#async-variants).

## `Save`

* **An add** sends exactly the properties you assigned — nothing else, not even a router default. A field the
  router requires on add is one you assign.
* **An update** of a loaded entity sends only the fields changed since the load; if nothing changed, nothing is
  sent. See [Change tracking](Change-tracking) for the rules and the save modes.
* Setting a loaded property to `null` unsets the field on the router.
* A singleton (`/system/identity`, `/ip/dns`, …) is saved without an `.id`.
* A menu that does not offer the verb (`set` on a read-only table, `add` on a singleton) is refused before
  anything is sent, naming the verb — the [entity reference](Entity-reference#markers) marks such menus.

```cs
var r = connection.LoadById<FirewallFilter>("*1");
r.Comment = "WAN in";
connection.Save(r);                 // /ip/firewall/filter/set =.id=*1 =comment=WAN in
```

## Saving a list

Keep a copy of the list as loaded, change the list, and save the difference:

```cs
var list = connection.LoadList<FirewallAddressList>(connection.CreateParameter("list", "MY-LIST"));
var original = list.CloneEntityList();

list.RemoveAt(0);
list.Add(new FirewallAddressList { Address = "192.168.1.1", List = "MY-LIST" });
list[0].Comment = "new comment";

connection.SaveListDifferences(list, original);   // one remove, one add, one set
```

* Rows are matched by `.id`. To match by a business key (an address, a name) and control which fields are
  compared, use [List merge](TikListMerge) instead.
* There is no transaction: if the router refuses the third of five commands, the first two stay applied and the
  error is thrown. Reload and save again — the difference is computed from what the router holds, so the second
  run finishes the job.

## Ordered entities

In an **ordered** menu the position of a row is part of the configuration — firewall `filter`, `mangle`, `nat`
and `raw`, bridge filter and NAT, `/routing/rule`, `/routing/filter/rule`, `/ip/ipsec/policy`, `/queue/simple`,
`/ip/dns/static` and others (marked ⁴ in the [entity reference](Entity-reference)). There
`SaveListDifferences` also applies the **order of the list**:

```cs
var rules = connection.LoadList<FirewallMangle>(connection.CreateParameter("chain", "prerouting"));
var backup = rules.CloneEntityList();

rules.Insert(0, rules[2]);          // promote a rule to the top
rules.RemoveAt(3);

connection.SaveListDifferences(rules, backup);    // fields and positions now match the list
```

* Reordering without touching a field is a change like any other, and each rule moves at most once.
* A new rule is created in its place (`place-before`), not appended and moved. Keep the entity instances you passed
  in until the save returns: a new rule placed before another new one is positioned by the `.id` the first add wrote back.
* The list can be part of a chain: rules not in the list keep their positions.
* Dynamic rules the router made itself are never moved or removed.

To move one row: `connection.Move(rule, ruleToPlaceItBefore)` or `connection.MoveToEnd(rule)`.

## Async variants

`SaveAsync`, `DeleteAsync`, `DeleteByIdAsync`, `DeleteAllAsync`, `SaveListDifferencesAsync`, `MoveAsync` and `MoveToEndAsync` send
the same commands in the same order as their synchronous forms, and follow the same rules — an unchanged entity
sends nothing, an add writes the new `.id` back.

```cs
var address = await connection.LoadByIdAsync<tik4net.Objects.Ip.IpAddress>("*1", cancellationToken);
address.Comment = "WAN";
await connection.SaveAsync(address, cancellationToken: cancellationToken);   // the token by name: Save has optional parameters before it
await connection.DeleteAsync(address, cancellationToken);
```

A list save checks the token between commands; what was already sent stays applied. More in
[Async and cancellation](Async-and-cancellation).

## See also

* [Change tracking](Change-tracking) — what `Save` sends, and the save modes
* [List merge](TikListMerge) — sync a list by business key with the fewest changes
* [TikField](TikField#writing) — assigning values, `null` and negated values
* [Exception handling](Exception-handling) — what a refused write throws
