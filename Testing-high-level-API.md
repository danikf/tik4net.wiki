# Testing with TikFakeConnection — High-level (O/R mapper) API

`TikFakeConnection` intercepts at `CallCommandSync` so the full O/R mapper stack — including
`TikEntityMetadata` reflection, property mapping, boolean/enum conversion, and proplist handling —
runs for real.  You get accurate coverage of your entity definitions without a live router.

## Setup

```cs
using tik4net;
using tik4net.Testing;
using tik4net.Objects;         // extension methods: LoadAll, Save, Delete, …
using tik4net.Objects.Ip;      // your entity namespace
```

## Building fake entity instances

Many entity properties are read-only (private setter) because the router sets them — `.id`,
`dynamic`, `actual-interface`, etc.  The `TikFakeEntityExtensions` class provides fluent helpers
to set these in test setup without raw reflection boilerplate.

### WithId

Convenience shortcut for `.WithValue(".id", id)`. Entity `Id` properties have a **private setter**
(the router owns them), so an object initializer like `new IpAddress { Id = "*1" }` does not compile —
`WithId` is the way to fake them:

```cs
var entry = new FirewallAddressList { List = "BLACKLIST", Address = "10.0.0.1" }
    .WithId("*1");

Assert.AreEqual("*1", entry.Id);
```

### WithValue(tikFieldName, value)

Sets any property by its **MikroTik field name** (the string in `[TikProperty("...")]`).
Pass the plain C# value the field holds — not the wire string — so booleans are `true`/`false`, not `"yes"`/`"no"`.
A number is converted to the field's number type, and `null` leaves the field absent, as a router that does not print
it:

```cs
var addr = new IpAddress { Address = "10.0.0.1/24", Interface = "ether1" }
    .WithId("*1")
    .WithValue("dynamic", true)
    .WithValue("actual-interface", "ether1");
```

If the field name does not exist on the entity, `ArgumentException` is thrown with a list of
available field names to help diagnose typos; a value the field cannot hold throws `ArgumentException` naming the field.

## LoadAll / LoadList

`WithEntities<TEntity>` matches the entity's load command (`/ip/address/print` etc.) and
auto-serializes the supplied objects through `TikEntityMetadata` — the same metadata used when
reading from a real router:

```cs
var conn = new TikFakeConnection()
    .WithEntities(
        new IpAddress { Address = "10.0.0.1/24", Interface = "ether1", Disabled = false }.WithId("*1"),
        new IpAddress { Address = "10.0.0.2/24", Interface = "ether2", Disabled = true  }.WithId("*2"));

IList<IpAddress> addresses = conn.LoadAll<IpAddress>();

Assert.AreEqual(2, addresses.Count());
Assert.AreEqual("10.0.0.1/24", addresses.First().Address.Value);   // compare the value, not the TikField
Assert.IsTrue(addresses.First().Disabled == false);
```

A property you did not assign is left out of the row, as a router leaves out a field it does not print, so it
reads back [absent](TikField): `addresses.First().Comment == null` is true above.

The read is answered as a router answers it. A filter selects the rows — `?name=value` by the field's wire text
(`yes` and `true` are the same boolean), `?-name` when the field is not printed — and `.proplist` keeps the fields it
names:

```cs
var conn = new TikFakeConnection()
    .WithEntities(
        new IpAddress { Address = "10.0.0.1/24", Interface = "ether1", Disabled = false }.WithId("*1"),
        new IpAddress { Address = "10.0.0.2/24", Interface = "ether2", Disabled = true  }.WithId("*2"));

var disabled = conn.LoadList<IpAddress>(conn.CreateParameter("disabled", "true"));
Assert.AreEqual(1, disabled.Count());   // only *2
```

From 5.1 it also evaluates `?>`, `?<` and the stack operators `?#|`, `?#&` and `?#!`, and so answers a
[typed filter](High-level-API-reading-data#filters): `conn.LoadList<IpAddress>(a => a.Disabled == true)`.

A read it cannot evaluate — another stack operation (`?#.`, a numbered copy), or a print argument that changes the rows
(`count-only`, `from`, `where`) — throws `InvalidOperationException` rather than answer it wrongly. Script such a read
with `WithResponse` ([Testing low-level API](Testing-low-level-API)).

## LoadSingle / LoadById

```cs
var conn = new TikFakeConnection()
    .WithEntities(new SystemIdentity { Name = "MyRouter" }); // singleton entity

SystemIdentity identity = conn.LoadSingle<SystemIdentity>();
Assert.AreEqual("MyRouter", identity.Name);
```

```cs
// LoadById sends /print with ?.id=*2, and WithEntities answers it with the one row
var conn = new TikFakeConnection()
    .WithEntities(
        new IpAddress { Address = "10.0.0.1/24", Interface = "ether1" }.WithId("*1"),
        new IpAddress { Address = "10.0.0.2/24", Interface = "ether2" }.WithId("*2"));

IpAddress addr = conn.LoadById<IpAddress>("*2");
Assert.AreEqual("*2", addr.Id);
// An id no row has is TikNoSuchItemException, as on a router.
```

## Save — insert (new entity)

`Save` on a new entity (empty Id) calls `/add` → `ExecuteScalar` to get the new id.
Register `WithScalarResponse` for the `/add` command:

```cs
var conn = new TikFakeConnection()
    .WithScalarResponse(rows => rows.First() == "/ip/address/add", "*5");

var newAddr = new IpAddress { Address = "192.168.88.1/24", Interface = "ether1" };
conn.Save(newAddr);

Assert.AreEqual("*5", newAddr.Id); // id written back by Save
conn.AssertWasSent("/ip/address/add");
```

## Save — update (existing entity)

`Save` on an entity with an id calls `/set`. An entity that was **loaded** via any `Load*`
method carries a [change-tracking](Change-tracking) snapshot, so only changed fields are sent — no
`/print` round-trip. An entity you constructed yourself (no snapshot) sends all writable fields.
Register the entities for the load plus a `/set` handler:

```cs
var conn = new TikFakeConnection()
    .WithEntities(
        new IpAddress { Address = "10.0.0.1/24", Interface = "ether1", Disabled = false }.WithId("*1"))
    .WithNonQuery(rows => rows.First() == "/ip/address/set"); // /set

var existing = conn.LoadById<IpAddress>("*1");   // snapshot taken here
existing.Disabled = true;
conn.Save(existing);                              // sends only =.id= and =disabled=

conn.AssertWasSent("/ip/address/set");
conn.AssertWasSent(rows => rows.Any(r => r.Contains("disabled=yes")));
```

## Delete

```cs
var conn = new TikFakeConnection()
    .WithNonQuery(rows => rows.First() == "/ip/address/remove");

var addr = new IpAddress { Address = "10.0.0.3/24" }.WithId("*3");
conn.Delete(addr);

conn.AssertWasSent("/ip/address/remove");
```

## SaveListDifferences

```cs
var original = new List<IpAddress>
{
    new IpAddress { Address = "10.0.0.1/24", Interface = "ether1" }.WithId("*1"),
    new IpAddress { Address = "10.0.0.2/24", Interface = "ether2" }.WithId("*2"),
};
var backup = original.CloneEntityList();

// Modify: remove *2, add a new one
original.RemoveAt(1);
original.Add(new IpAddress { Address = "10.0.0.99/24", Interface = "ether3" });

var conn = new TikFakeConnection()
    .WithNonQuery(rows => rows.First() == "/ip/address/remove")
    .WithScalarResponse(rows => rows.First() == "/ip/address/add", "*10");

conn.SaveListDifferences(original, backup);

conn.AssertWasSent("/ip/address/remove"); // *2 deleted
conn.AssertWasSent("/ip/address/add");    // new entry added
```

## LoadWithCallbackAsync (streaming)

```cs
var received = new List<string>();

var conn = new TikFakeConnection()
    .WithEntities(
        new ToolTorch().WithValue("tx", 1000L).WithValue("rx", 500L),
        new ToolTorch().WithValue("tx", 2000L).WithValue("rx", 800L));

// The scripted rows end in !done, so the task completes; a router error would fault it.
await conn.LoadWithCallbackAsync<ToolTorch>(item => received.Add(item.Tx.ToString()));

CollectionAssert.AreEqual(new[] { "1000", "2000" }, received);
```

## Stateful test — entity store

When you need the fake to reflect changes made by the code under test (load → save → load again):

```cs
var store = new List<QueueSimple>
{
    new QueueSimple { Name = "Q1", MaxLimit = (TikRatePair)"10M/10M" }.WithId("*1"),
};

var conn = new TikFakeConnection()
    .WithEntities<QueueSimple>(() => store)   // dynamic: re-evaluated on each call
    .WithScalarResponse(rows => rows.First() == "/queue/simple/add", _ =>
    {
        var newId = "*" + (store.Count + 1);
        store.Add(new QueueSimple { Name = "Q2", MaxLimit = (TikRatePair)"5M/5M" }.WithId(newId));
        return newId;
    })
    .WithNonQuery(rows => rows.First() == "/queue/simple/set");

// First load — one queue
Assert.AreEqual(1, conn.LoadAll<QueueSimple>().Count());

// Add a new one
conn.Save(new QueueSimple { Name = "Q2", MaxLimit = (TikRatePair)"5M/5M" });

// Second load — two queues
Assert.AreEqual(2, conn.LoadAll<QueueSimple>().Count());
```

## Verifying calls

```cs
// Was the right command sent?
conn.AssertWasSent("/ip/address/add");

// Was a specific parameter included?
conn.AssertWasSent(rows => rows.Any(r => r.Contains("interface=ether1")));

// How many times was /set called?
Assert.AreEqual(1, conn.GetCallCount("/ip/address/set"));

// Full history for custom assertions
foreach (var cmdRows in conn.SentCommands)
    Console.WriteLine(string.Join(" | ", cmdRows));
```

## See also

* [Unit testing without a router](Unit-testing-without-a-router) — the package, capabilities and typed connections
* [Testing mid-level API](Testing-mid-level-API) · [Testing low-level API](Testing-low-level-API)
