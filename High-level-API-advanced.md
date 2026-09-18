# High-level API — advanced scenarios

`LoadAll` and `Save` cover most work; this page collects what they do not. Come here when you need a
router-side filter, a whole list saved at once (including its order), a command that never ends, or a
reconciliation against expected state.

This page shows you some more advanced techniques:
* **Loading** with filter
* **Loading** with custom advanced filter
* **Saving list** (saving differences)
* **Asynchronous loading**
* **Merging lists**

## Loading with filter
Printing all connections from 192.168.1.2 address:
```cs
var command = connection.CreateCommandAndParameters("/ip/firewall/connection/print",
     "src-address", "192.168.3.103");
var list = command.ExecuteList();
```
### Loading with custom advanced filter
Usage of custom filter (search for **ether** OR **wlan** interface). For details about filtering see [mikrotik API wiki page](http://wiki.mikrotik.com/wiki/Manual:API#Queries).
```cs
var cmd = connection.CreateCommandAndParameters(@"/interface/print
      ?type=ether
      ?type=wlan
      ?#|");
var list = cmd.ExecuteList();
```
### Saving list (saving differences)
The main idea is to remember unmodified list, do some changes and save only differences.
```cs
var existingAddressList = connection.LoadList<FirewallAddressList>().ToList(); // imagine that returns 10 rows
var listClonedBackup = existingAddressList.CloneEntityList(); //creates clone of all entities in list

existingAddressList.RemoveAt(0); //remove first item
existingAddressList.Add(new FirewallAddressList() {Address="192.168.1.1", List="MY-LIST" }); //add new one
existingAddressList[0].Comment = "New comment";

//save differences into mikrotik  (existingAddressList=modified, listClonedBackup=unmodified)
connection.SaveListDifferences(existingAddressList, listClonedBackup); //performs 1 delete, 1 insert and 1 update
```

#### Ordered entities

On an entity declared `IsOrdered` — the IP firewall chains (`filter`, `mangle`, `nat`, `raw`), the bridge
firewall (`/interface/bridge/filter`, `/interface/bridge/nat`), `/routing/rule`, `/routing/filter/rule`,
`/routing/ospf/interface-template`, `/ip/ipsec/policy`, `/ip/proxy/access`, `/queue/simple`, the hotspot
walled garden (both menus), the CAPsMAN and wifi access/provisioning lists, and `/ip/dns/static` — the
**order of the modified list is applied to the router**, moving each rule at most once:

```cs
var rules = connection.LoadList<FirewallMangle>(connection.CreateParameter("chain", "prerouting")).ToList();
var backup = rules.CloneEntityList();

rules.Insert(0, rules[2]);      // promote a rule to the top
rules.RemoveAt(3);

connection.SaveListDifferences(rules, backup);   // fields AND positions now match the list
```

Two things follow from this:

* **Reordering the list is a change like any other.** Moving a rule without touching a single field still
  rewrites the chain — which is the point, because a rule in the wrong position does the wrong thing while
  every field on it reads correct.
* **A new rule goes where the list puts it.** It is created in place (`add place-before=`), not appended and
  moved. Keep the entity instances you passed in: a rule created in front of another new one is placed by the
  `.id` the first create wrote back onto its entity.
* **The list can be part of a chain.** Rules on the router that are not in the lists keep their positions —
  above, the `prerouting` rules move among the other chains' rules, and the last one stays in front of
  whatever followed it.
* **Dynamic rules are left alone.** A rule the router made itself (`dynamic=true`, such as the fasttrack
  counter rule) is never deleted or moved — RouterOS refuses both — so leaving it out of the list is harmless.

On an unordered entity nothing is moved and the list order carries no meaning.

There is no transaction behind a list save: if the router refuses the third of five commands, the first two
stay applied and the error is thrown. Reload the list and save again — the differences are computed from what
the router holds, so the second run finishes the job. `SaveListDifferencesAsync` is the async form, with the
same commands in the same order; its `CancellationToken` is checked between commands.

For building expected state from scratch — where rows are matched by a business key rather than by `.id`,
and where you want per-field control, filters, logging or a dry run — use
[`CreateMerge`](High-level-API-advanced#merging-lists) instead. It reorders the same way.
### Asynchronous loading
The main reason is that sometimes you cannot wait for a result (it never ends). For example with torch, scan, sniffer, ...
Then you have to start listening, handle responses asynchronously, and finally cancel the running operation.

REMARKS: if you want to propagate loaded values to GUI, you should use some kind of synchronization or Invoke, because callbacks are called from non-ui thread.
```cs
ITikCommand torchCmd = connection.CreateCommand("/tool/torch", 
    connection.CreateParameter("interface", "ether1"), 
    connection.CreateParameter("port", "any"),
    connection.CreateParameter("src-address", "0.0.0.0/0"),
    connection.CreateParameter("dst-address", "0.0.0.0/0")
);
torchCmd.ExecuteWithCallback(response => Console.WriteLine("Row: " + response.GetResponseField("tx")));

Console.WriteLine("Press ENTER"); //torch command is running in different thread
Console.ReadLine();
torchCmd.CancelAndJoin(); //stop torch thread
```
### Merging lists
The main idea is that you can prepare expected state on mikrotik router (for example from database) and than you want to somehow update mikrotik to be on the same state. But you want to do it with minimal number of operations. There merge support could help. See [this wiki page](TikListMerge) for details.
