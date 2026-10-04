# High-level API with O/R mapper

The top of tik4net's three API levels, and the recommended one: an internal O/R mapper turns RouterOS
response rows into strongly typed objects — ready-made ones for [169 RouterOS menus](Entity-reference), or
[your own](High-level-API-custom-entities) — so you read and write `iface.Comment` instead of assembling
words. It is what you want for almost everything; drop to the [ADO.NET-like API](ADO.NET-like-API) only
for what has no entity.

The mapper ships in the main **[tik4net](https://www.nuget.org/packages/tik4net)** NuGet package
(as `tik4net.objects.dll`) — there is nothing extra to install. Referencing a separate `tik4net.objects` /
`tik4net.entities` package? See [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0).

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Interface;

var setup = new TikConnectionSetup(HOST, USER, PASS);
using ITikConnection connection = setup.Create(TikConnectionType.Api);

var interfaces = connection.LoadAll<Interface>();
```

Every method of this API is an **extension method on `ITikConnection`** (and `ITikCommand`), so the
[ADO.NET-like API](ADO.NET-like-API) and this one work side by side on the same open connection — you can
drop a level for one call and come straight back. Don't forget the `using tik4net.Objects;` in your class
header, or none of them will appear in IntelliSense.

## Using High-level API
* **[Entity reference](Entity-reference)** — which of the 169 RouterOS menus are covered, and what each class is called
* [Data entities](High-level-API-entities)
* [TikField](TikField) — what an entity property holds: a value, or "the router did not print this"
* [Reading data entities](High-level-API-reading-data)
* [Create, update, delete entities](High-level-API-CRUD)
* [Async CRUD (`LoadAllAsync` / `SaveAsync` / `DeleteAsync`)](High-level-API-async-CRUD)
* [Advanced scenarios](High-level-API-advanced)
* [Entity value types](Entity-value-types) — `TikDuration`, `TikDataRate`, `TikRatePair`, `TikRouterAddress`, and which RouterOS spelling each corresponds to
* [Entity helpers](Entity-helpers) — ping, traceroute, wake-on-LAN, log writes, monitor snapshots and the other non-CRUD verbs
* [How to create custom entity](High-level-API-custom-entities)
* How to [scaffold a custom entity](High-level-API-tools) from a live router

## Single row modify sample
```cs
// SCRIPT equivalent: interface set comment=test [/interface find name=ether1]
private static void ChangeCommentOnInterfaceWithName(ITikConnection connection, string interfaceName, string newComment)
{
  // Load by name (filter)
  var iface = connection.LoadByName<tik4net.Objects.Interface.Interface>(interfaceName);
  // modify iface object + write changes to mikrotik
  iface.Comment = newComment;
  connection.Save(iface);
}
```

```cs
// SCRIPT equivalent: interface set comment=test [/interface find default-name=ether1]
private static void ChangeCommentOnInterfaceWithDefaultName(ITikConnection connection, string defaultName, string newComment)
{
  // Load by default-name (filter)
  var iface = connection.LoadSingle<tik4net.Objects.Interface.Interface>(connection.CreateParameter("default-name", defaultName));
  // modify iface object + write changes to mikrotik
  iface.Comment = newComment;
  connection.Save(iface);
}
```

**Notes - how to find single item**
* Use ```LoadByName``` where name is unique
* Mark item by custom ```comment``` and use filter to find (REMARKS: prefix/suffix/regex are not supported by mikrotik API)
* Use ```LoadAll``` and C# lookup in collection for more complicated scenarios (be careful when reading a large number of rows)
* Create custom small entity for handling large resultsets


## More complex example
```cs
private static void CreateOrUpdateAddressList(ITikConnection connection)
{
  var existingAddressList = connection.LoadList<FirewallAddressList>(
          connection.CreateParameter("list", "TEST-LIST"),
          connection.CreateParameter("address", "192.168.88.1"))
      .SingleOrDefault();
  
    if (existingAddressList == null)
    {
        //Create
        var newAddressList = new FirewallAddressList()
        {
            Address = "192.168.88.1",
            List = "TEST-LIST",
        };
        connection.Save(newAddressList);
    }
    else
    {
         //Update
         existingAddressList.Comment = "Comment update: " + DateTime.Now.ToShortTimeString();

        connection.Save(existingAddressList);
    }
}
```