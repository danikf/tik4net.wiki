# ADO.NET-like API

The middle of tik4net's three API levels, shaped like the database API .NET developers know: create an
**`ITikCommand`**, add **parameters**, execute it for a scalar, a row or a list. Use it when the
[O/R mapper](High-level-API-with-O-R-mapper) has no entity for what you need but you still want code that runs
over every transport — this level is portable, the [low-level one](Low-level-API) is not.

```cs
using tik4net;

var setup = new TikConnectionSetup(HOST, USER, PASS);
using ITikConnection connection = setup.Create(TikConnectionType.Api);

ITikCommand command = connection.CreateCommand("/system/identity/print");
Console.WriteLine("Router identity: " + command.ExecuteScalar());
```

## Creating a command

```cs
var cmd = connection.CreateCommand("/ip/address/print",
    connection.CreateParameter("interface", "ether1"));

var add = connection.CreateCommandAndParameters("/ip/address/add",
    "address", "10.0.0.1/24",
    "interface", "ether1");            // name, value, name, value, …
```

Names and values alternate; an unpaired name throws `ArgumentException` (as does `AddParameterAndValues`).

A command runs one execute at a time: a second execute while it runs (`IsRunning`), or a change of its
`CommandText` or `Connection`, throws `InvalidOperationException` on every transport. Create one command per
concurrent call.

The path is in API notation (`/ip/address/add`) on every transport; tik4net translates it where the transport
speaks something else ([Command translation](Command-translation-on-non-API-transports)).

## Executing it

| Method | Returns | Use for |
|---|---|---|
| `ExecuteNonQuery()` | nothing: rows the command prints are discarded, as in ADO.NET; throws only on error | writes: `set`, `remove`, `enable`, actions |
| `ExecuteScalar()` | the one value (`=ret=`), e.g. the id of an `add`; on a one-row read, the row's one field other than `.id` (the `.id` when it has no other); throws `TikCommandUnexpectedResponseException` on a row with more — name it with `ExecuteScalar("field")` | `add`, `get`, a single-value read |
| `ExecuteScalarOrDefault()` | the value, or `null` | |
| `ExecuteSingleRow()` | exactly one row; throws on zero or several | a singleton or a filtered read |
| `ExecuteSingleRowOrDefault()` | one row or `null` | |
| `ExecuteList()` | every row, as an `IList`; a `get` is one row named after its `value-name` (`ret`, the whole row as one string, without one), or none for a missing row, on every transport | reads |

```cs
string id = add.ExecuteScalar();

foreach (ITikReSentence row in connection.CreateCommand("/ip/address/print").ExecuteList())
    Console.WriteLine(row.GetResponseField("address") + " on " + row.GetResponseField("interface"));
```

* A write returns nothing: run it with `ExecuteNonQuery`. `ExecuteScalar` on it throws
  [`TikCommandEmptyResponseException`](Exception-handling#empty-response-vs-no-such-item).
* `ExecuteNonQuery` on a command that prints (a `print`, a script's output, the progress rows of
  `/system/package/update/download`) runs it and drops the output, on every transport. A router error still throws,
  even after rows.
* Read a field with `GetResponseField(name)` (throws when absent), `TryGetResponseField` or
  `GetResponseFieldOrDefault(name, null)`; the id with `GetId()`.
* Every method has an `…Async` form — see [Async and cancellation](Async-and-cancellation).
* Commands that keep producing rows (torch, monitor, listen) use `ExecuteWithCallbackAsync` or
  `ExecuteListWithDuration` — see [Monitors and streaming](Monitors-and-streaming).

## Parameters: filter or name-value

RouterOS distinguishes a **filter** (`?name=value` — "only rows where…") from a **name-value** (`=name=value` —
"set this", or a modifier such as `detail`). `TikCommandParameterFormat` says which. When you do not say, a
parameter is a **filter on a read** and a **name-value on a write**.

```cs
// a filter and a modifier on one read
var cmd = connection.CreateCommand("/interface/ethernet/print",
    connection.CreateParameter("name", "ether1"),                                   // filter (read default)
    connection.CreateParameter("detail", "", TikCommandParameterFormat.NameValue)); // modifier

// or set the default for the whole command
connection.CreateCommandAndParameters("/interface/ethernet/print",
    TikCommandParameterFormat.NameValue, "detail", "");
```

Order of precedence: the parameter's own format, then the command's `DefaultParameterFormat`, then the
read/write default.

A `.proplist` parameter is always sent as the field list, whatever its format; `ExecuteList("name", "address")`
builds one for you. Name the fields in one place: `ExecuteList(fields)` on a command that already has its own
`.proplist` throws `ArgumentException` before anything is sent.

Getting it wrong is quiet: a modifier sent as a filter matches no row, so the read succeeds and returns nothing.

## See also

* [Low-level API](Low-level-API) — one level down: the transport's own language, raw sentences
* [High-level API with O/R mapper](High-level-API-with-O-R-mapper) — one level up: typed entities
* [CRUD examples for all APIs](CRUD-examples-for-all-APIs) — the same operations at all three levels
* [Testing the mid-level API](Testing-mid-level-API) — the same calls without a router
* [Exception handling](Exception-handling)
