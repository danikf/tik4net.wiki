# One task on every transport and API level

One task, written at each of the three API levels, and what changes when the same code runs over each of the 11
transports. Use it to see the levels side by side, and to know what to expect before you switch transport.

The same code is compiled in CI as
[`tik4net.examples/OneTaskEveryTransportExamples.cs`](https://github.com/danikf/tik4net/blob/master/tik4net.examples/OneTaskEveryTransportExamples.cs),
and was run against a live RouterOS 7.24 router on every transport.

## The task

> Find the interface whose comment is `managed-by-tik4net`, keep its `.id`, and write a new comment back — addressing
> the row by that `.id`.

Keeping the `.id` between the two steps is what real code does when it reads a row, decides, and writes back. It is
also where the levels differ: the low level hands you an `.id` string, the ADO.NET-like level a row you take it from,
and the O/R mapper an object that carries it.

## Before you run it

```
# the row the samples look for (undo with comment="")
/interface set [find default-name=ether1] comment="managed-by-tik4net"
```

The user needs `read` and `write`, plus the policy of the transport — see
[policies per transport](Connection-types-and-capabilities#router-side-services-and-policies). A missing policy often
looks like a wrong password.

## Low level — API

The binary API's own words. A refusal comes back as a `!trap` sentence, not as an exception, so check for it.

```cs
using System.Linq;
using tik4net;
using tik4net.Api;

using ITikApiConnection connection = new TikConnectionSetup(HOST, USER, PASS).CreateApiConnection();

var row = connection.CallCommandSync("/interface/print", "?comment=managed-by-tik4net")
    .OfType<ITikReSentence>().SingleOrDefault();
if (row != null)
{
    string id = row.GetId();                                         // "*2"
    var reply = connection.CallCommandSync("/interface/set", "=.id=" + id, "=comment=managed-by-tik4net (checked)");

    var trap = reply.OfType<ITikTrapSentence>().FirstOrDefault();
    if (trap != null)
        Console.WriteLine("refused: " + trap.Message);
}
```

## Low level — CLI transports

The same call on `Telnet`, `Ssh`, `MacTelnet`, `WinboxCli`, `WinboxCliMac` takes **console text**. A refusal throws.

```cs
using System.Linq;
using tik4net;
using tik4net.Telnet;

using ITikCliConnection connection = new TikConnectionSetup(HOST, USER, PASS).CreateTelnetConnection();

var row = connection.CallCommandSync(
        ":put [/interface print detail as-value where comment=\"managed-by-tik4net\"]")   // a raw read asks for as-value itself
    .OfType<ITikReSentence>().SingleOrDefault();
if (row != null)
    connection.CallCommandSync("/interface set " + row.GetId() + " comment=\"managed-by-tik4net (checked)\"");
```

REST and WinBox native have no command language, so this level does not exist there.

## ADO.NET-like

Portable: the same code on all 11 transports. The `Execute*` call decides whether a parameter is a filter (read) or a
value (write).

```cs
using tik4net;

using ITikConnection connection = new TikConnectionSetup(HOST, USER, PASS).Create(TikConnectionType.Api);

var row = connection.CreateCommandAndParameters("/interface/print", "comment", "managed-by-tik4net")
    .ExecuteSingleRowOrDefault();                        // null when nothing matches
if (row != null)
    connection.CreateCommandAndParameters("/interface/set",
        "comment", "managed-by-tik4net (checked)",
        TikSpecialProperties.Id, row.GetId()).ExecuteNonQuery();   // throws when the router refuses
```

## O/R mapper

Portable, and the entity carries its `.id` — you never handle it.

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Interface;

using ITikConnection connection = new TikConnectionSetup(HOST, USER, PASS).Create(TikConnectionType.Api);

var iface = connection.LoadSingleOrDefault<Interface>(connection.CreateParameter("comment", "managed-by-tik4net"));
if (iface != null)
{
    iface.Comment = "managed-by-tik4net (checked)";
    connection.Save(iface);                              // sends =comment= only — change tracking
}
```

The same through [TikLink](TikLink) (5.1, in development, C# 14) — the mapper by menu path, with the filter written
as a lambda the router evaluates:

```cs
using tik4net;
using tik4net.Link;

using ITikConnection connection = new TikConnectionSetup(HOST, USER, PASS).Create(TikConnectionType.Api);

var interfaces = connection.Link.Interface;
var iface = interfaces.LoadSingleOrDefault(i => i.Comment == "managed-by-tik4net");
if (iface != null)
{
    iface.Comment = "managed-by-tik4net (checked)";
    interfaces.Save(iface);
}
```

## Running it on another transport

Only the line that opens the connection changes:

```cs
var setup = new TikConnectionSetup(HOST, USER, PASS)
{
    RouterMac = "AA:BB:CC:DD:EE:FF",     // MAC-layer transports only; without it MNDP finds the router
    AllowInvalidCertificate = true,      // ApiSsl / RestSsl with the router's self-signed certificate
};
using ITikConnection connection = setup.Create(TikConnectionType.WinboxCli);   // any of the 11
```

`Ssh` needs the `tik4net.ssh` package referenced — see [SSH](SSH-connection#package).

## What actually differs

The task succeeds on every transport; what differs is the shape of the reply.

| | `Api` · `ApiSsl` | `Rest` · `RestSsl` | CLI transports | `WinboxNative` · `WinboxNativeMac` |
|---|---|---|---|---|
| Filter by comment | on the router | on the router | on the router (`where`) | locally, after reading the table |
| `.id` | `*2` | `*2` | `*2` | `*2` |
| Low level | API words | — | console text | — |
| A refusal at the low level | `ITikTrapSentence`, no exception | — | throws | — |
| A refusal at the other levels | throws | throws | throws | throws |
| Fields on a bare raw `print` | all | all | summary columns only — add `detail` | all |

* **Error handling written against `ITikTrapSentence` stops checking anything off the API** — the other transports
  throw instead. The ADO.NET-like level and the mapper are the portable way to handle errors.
* **A raw console `print` shows the summary columns** (8 fields of an `/interface` row, 14 with `detail`; counters
  need `print stats`). The O/R mapper is unaffected: the CLI transports add `detail` to its reads themselves and
  entities declare `IncludeCliStats`, so a typed `Interface` is complete everywhere.

## See also

* [CRUD examples for all APIs](CRUD-examples-for-all-APIs) — create, read, update, delete per level
* [Connection types & capabilities](Connection-types-and-capabilities) — which transport can do what
* [Command translation](Command-translation-on-non-API-transports) — what each call becomes on the wire
