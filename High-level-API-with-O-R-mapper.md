# High-level API with O/R mapper

The top of tik4net's three API levels, and the recommended one: typed entity classes instead of words.
`iface.Comment = "uplink"; connection.Save(iface);` instead of assembling `/interface/set` by hand. Ready-made
entities cover [the common RouterOS menus](Entity-reference); for anything else you can
[write your own](High-level-API-custom-entities).

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Interface;

var setup = new TikConnectionSetup(HOST, USER, PASS);
using ITikConnection connection = setup.Create(TikConnectionType.Api);

foreach (Interface iface in connection.LoadAll<Interface>())
    Console.WriteLine($"{iface.Name}  {iface.Type}  running={iface.Running}");
```

* It ships in the `tik4net` package — nothing extra to install.
* Every method is an **extension method on `ITikConnection`** (and `ITikCommand`): add `using tik4net.Objects;`
  or none of them appears in IntelliSense.
* It runs on all 11 transports, on the same connection as the [ADO.NET-like](ADO.NET-like-API) and
  [low-level](Low-level-API) APIs — drop a level for one call and come back.
* *5.1, in development:* [TikLink](TikLink) reaches the same verbs by the router's menu path —
  `connection.Link.Interface.LoadAll()` is `connection.LoadAll<Interface>()`. It needs C# 14.

## What an entity is

One class per RouterOS menu, one property per field. The class is wired to the router by attributes:

```cs
[TikEntity("/interface")]
public class Interface
{
    [TikProperty(".id", IsReadOnly = true, IsMandatory = true)]
    public string? Id { get; private set; }

    [TikProperty("name")]
    public TikField<string?> Name { get; set; }

    [TikProperty("type", IsReadOnly = true)]
    public TikField<string?> Type { get; private set; }
}
```

* The class name follows the path: `/ip/firewall/filter` → `tik4net.Objects.Ip.Firewall.FirewallFilter`.
* Every property except `.id` is a [`TikField<T>`](TikField) — it knows whether the router printed the field. A
  matcher RouterOS negates (`src-address=!10.0.0.0/8`) is a [`TikNegatableField<T>`](Value-lists-and-negated-matchers#negated-matchers).
  Read the value with `.Value`, `.GetValueOrDefault()` for the type's default, or `.GetValueOrDefault(fallback)`.
* Durations, rates and similar fields have [their own value types](Entity-value-types).

## Pages, in reading order

1. [Reading data](High-level-API-reading-data) — `LoadAll`, `LoadList`, `LoadById`, filters
2. [Create, update, delete](High-level-API-CRUD) — `Save`, `Delete`, lists and their order, async forms
3. [Change tracking](Change-tracking) — why `Save` sends only what changed
4. [TikField](TikField) — what a property holds; lists and negated values
5. [Entity value types](Entity-value-types) — `TikDuration`, `TikDataRate`, …
6. [Entity helpers](Entity-helpers) — ping, wake-on-LAN, log writes and other verbs that are not CRUD
7. [List merge](TikListMerge) — make the router match a desired list with the fewest changes
8. [Entity reference](Entity-reference) — which menus are covered, and their class names
9. [Custom entities](High-level-API-custom-entities) — mapping a menu yourself

Long-running commands (torch, listen) are on [Monitors and streaming](Monitors-and-streaming); the `…Async`
forms on [Async and cancellation](Async-and-cancellation).

## Example: change one row

```cs
using tik4net.Objects;
using tik4net.Objects.Interface;

// CLI equivalent: /interface set [find name=ether1] comment="uplink"
var iface = connection.LoadByName<Interface>("ether1");
iface.Comment = "uplink";
connection.Save(iface);              // sends only comment
```

Finding the row you want:

* `LoadByName` where `name` is unique;
* `LoadSingle` / `LoadSingleOrDefault` with a filter, e.g. on a `comment` you set yourself;
* `LoadAll` plus LINQ for anything the router cannot filter (prefix, regex) — mind large tables.

## Example: create or update

```cs
using tik4net.Objects.Ip.Firewall;

var existing = connection.LoadList<FirewallAddressList>(
        connection.CreateParameter("list", "TEST-LIST"),
        connection.CreateParameter("address", "192.168.88.1"))
    .SingleOrDefault();

if (existing == null)
    connection.Save(new FirewallAddressList { Address = "192.168.88.1", List = "TEST-LIST" });
else
{
    existing.Comment = "seen " + DateTime.Now.ToShortTimeString();
    connection.Save(existing);
}
```

For a whole list kept in sync with a source of truth, use [List merge](TikListMerge) instead.

## See also

* [CRUD examples for all APIs](CRUD-examples-for-all-APIs) — the same operations at all three levels
* [Library overview](How-to-use-tik4net-library) — choosing a level
* [Testing the high-level API](Testing-high-level-API) — the same calls without a router
