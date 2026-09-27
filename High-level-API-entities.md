# Data entities

The classes the [O/R mapper](High-level-API-with-O-R-mapper) hands you: one class per RouterOS menu, one
property per field. This page explains what an entity is and how it is wired to the router; to write your
own, see [custom entities](High-level-API-custom-entities).

Data entities are normal classes with properties. Each class corresponds to an entity on the MikroTik router, and each property corresponds to a field of an item on the MikroTik router. 

For example:
API: **/interface**
```
[admin@MikroTik] /interface> print
Flags: D - dynamic, X - disabled, R - running, S - slave 
 #     NAME                                TYPE         MTU
 0  R  ether1                              ether       1500
 1     wlan1                               wlan        1500
```

C# entity: **tik4net.Objects.Interface.Interface**
```cs
public class Interface
{
  public string? Id { get; private set; }
  public TikValue<string?> Name { get; set; }
  public TikValue<string?> Type { get; private set; }     // the router refuses /interface set type=…
  public TikValue<string?> Mtu { get; set; }
}
```

Properties are `TikValue<T?>`: a RouterOS record only carries the fields the router actually sent, so a
property says whether the router printed it (`Absent` / `Present`, or `Unparsed` when the type cannot hold the
word). Read a value with `iface.Name.Value`, or `GetValueOrDefault()` for a fallback; [TikValue](TikValue)
explains the model and why it exists. Only `.id` is a plain `string?`.

To enable O/R mapper functionality we must tell engine names of the fields corresponding to our properties. We have to tell API url as well. So - we have to decorate our entity with attributes:
```cs
[TikEntity("/interface", IncludeDetails = true)]
public class Interface
{
    [TikProperty(".id", IsReadOnly = true, IsMandatory = true)]
    public string? Id { get; private set; }

    [TikProperty("name")]
    public TikValue<string?> Name { get; set; }
 
   // ...
}
```

Finally we could use this entity with O/R mapper:
```cs
var list = connection.LoadAll<Interface>();
```
See [this wiki page](High-level-API-reading-data) for details.

## Which menus are covered

**[Entity reference](Entity-reference)** lists all 169 mapped menus with their class names, and marks
the ones that behave differently — singletons, read-only tables, ordered lists, and the menus that
have [helpers](Entity-helpers) beyond CRUD.

Two more pages complete the picture:

* [Entity value types](Entity-value-types) — `TikDuration`, `TikDataRate`, `TikRatePair` and
  `TikRouterAddress`, and which RouterOS spelling each one corresponds to.
* [Entity helpers](Entity-helpers) — ping, traceroute, wake-on-LAN, log writes, cache flushes,
  monitor snapshots and the rest.

*NOTE:* See [How to create custom entity](High-level-API-custom-entities) if you are missing some entity in tik4net project. You can clone the github repository, create your own entity and share it via "pull request" feature with others.