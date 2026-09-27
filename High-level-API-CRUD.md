# Create, update and delete with the O/R mapper

Writing typed entities back to the router: `Save` covers both insert and update, `Delete` removes, and a
handful of list-level helpers do the rest. Reading them back is on
[reading data](High-level-API-reading-data).

All data-modify methods are extension methods on **ITikConnection** and **ITikCommand**, and each works with a data entity. For details about entities see [High-level API entities](High-level-API-entities).

* **Save**: Saves entity to mikrotik router.
* **SaveListDifferences**: Advanced version of **Save** which works with whole list of entities. 
* **Delete**: Deletes entity (.id is the key) on mikrotik router.
* **DeleteAll**: Deletes all entities of given type on mikrotik router.
* **Move**: Moves given entityToMove before given entityToMoveBefore.
* **MoveToEnd**: Moves given entityToMove to the end (make it last entity in the list).

> `Save` and `Delete` have awaitable counterparts — `SaveAsync` and `DeleteAsync`, with the same rules.
> See [async CRUD](High-level-API-async-CRUD).

### Save
Saves entity to the MikroTik router. Does insert (**/add**) when the entity has an empty id, and update (**/set** + **/unset**) when an id is present.

An insert sends exactly the properties you assigned, nothing else; a property you set to `null` on a loaded entity
is unset on update. See [TikValue](TikValue) for what a property holds.

When the entity was loaded via any `Load*` method, `Save` automatically diffs against the snapshot taken at load time and sends only the changed fields. If nothing changed, the API call is skipped entirely. See [Change tracking](Change-tracking) for details.

```cs
var firewallFilter = new FirewallFilter()
{
    Chain = FirewallFilter.ChainType.Forward,
    Action = FirewallFilter.ActionType.Accept,
};
connection.Save(firewallFilter);
```

```cs
// Only the changed field is sent to the router
var rule = connection.LoadById<FirewallFilter>("*1");
rule.Comment = "WAN in";
connection.Save(rule); // sends: =.id=*1 =comment=WAN in
```
### SaveListDifferences
Advanced version of **Save** which works with a whole list of entities. On an **ordered** entity (the
firewall chains, routing rules, IPsec policies, `/queue/simple` and the other `IsOrdered` menus) it also
applies the list's ORDER to the router. See
[advanced scenarios](High-level-API-advanced#saving-list-saving-differences) for details.

### Delete
Deletes entity (.id is the key) on mikrotik router.
```cs
var loadedFilter = connection.LoadById<BridgeFilter>(filter.Id);
connection.Delete<BridgeFilter>(loadedFilter);
```
### DeleteAll
Deletes all entities of given type on mikrotik router.
```cs
int deletedCnt = connection.DeleteAll<HotspotUser>();
```
### Move
Moves given entityToMove before given entityToMoveBefore. REMARKS: only some entities supports ordering.
### MoveToEnd
Moves given entityToMove to the end (make it last entity in the list). REMARKS: only some entities supports ordering.