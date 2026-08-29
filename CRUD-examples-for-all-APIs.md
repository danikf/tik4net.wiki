# CRUD examples for all APIs
<!-- sample-connection: ITikApiConnection -->

The same four operations — create, load, update, delete — written side by side at each of tik4net's
three API levels, so you can see what each level costs you and pick one. Use it as a lookup table; the
[Getting started](Getting-started) tutorial is the place to begin if this is your first program.

## Opening the connection

Every snippet below assumes an open connection, opened once:

```cs
using tik4net;
using tik4net.Api;

var setup = new TikConnectionSetup(HOST, USER, PASS);

// ITikApiConnection is an ITikConnection that also carries the raw-sentence facet the
// low-level snippets need. On another transport, name that transport's factory instead.
using (ITikApiConnection connection = setup.CreateApiConnection())
{
    // ... the snippets below go here ...
}
```

`CallCommandSync` is a member of **`ITikRawSentenceConnection`**, which `ITikApiConnection` inherits —
there is no shim for it on a plain `ITikConnection`. On a transport with no command language of its own
(REST, WinBox native) that facet is absent entirely. See [Low-level API](Low-level-API).

> The **mid-level (`ITikCommand`) and high-level (O/R mapper)** snippets are not API-specific — the same
> code runs over all 11 transports. The **low-level `CallCommandSync`** ones are: that level is written in
> the transport's own language, so the API sentence rows below belong to `Api`/`ApiSsl`, the CLI transports
> take RouterOS CLI text instead, and REST and WinBox native do not offer it at all. See
> [Low-level API](Low-level-API#the-low-level-api-is-written-in-the-transports-own-language).
> For one task written at all three levels *and* carried across every transport, with the differences that
> do exist, see [One task on every transport and API level](One-task-on-every-transport-and-API-level).

## Create entities
Create IP address via [Low-level API](Low-level-API)
```cs
var response = connection.CallCommandSync("/ip/address/add", "=address=192.168.1.1/24", "=interface=eth1");
string id = ((ITikDoneSentence)response.Single()).GetResponseWord();
```

Create IP address via [ADO.NET like API](ADO.NET-like-API)
```cs
var createCommand = connection.CreateCommandAndParameters("/ip/address/add", 
        "address", "192.168.1.1/24",
        "interface", "eth1");
var id = createCommand.ExecuteScalar();
```

Create IP address via [Highlevel O/R mapper like API](High-level-API-with-O-R-mapper)
```cs
using tik4net.Objects;
// ...
var address = new tik4net.Objects.Ip.IpAddress()
{
    Address = "192.168.1.1/24",
    Interface = "eth1"
};
connection.Save(address);
```

## Load entities
Load 192.168.1.1/24 IP address details via [Low-level API](Low-level-API)
```cs
var response = connection.CallCommandSync("/ip/address/print", "?=address=192.168.1.1/24");
var itemId = response.OfType<ITikReSentence>().Single().GetId();
var itemInterface = response.OfType<ITikReSentence>().Single().GetResponseField("interface");
```

Load 192.168.1.1/24 IP address details via [ADO.NET like API](ADO.NET-like-API)
```cs
var loadCmd = connection.CreateCommandAndParameters("/ip/address/print", "address", "192.168.1.1/24");
var response = loadCmd.ExecuteList();
var itemId = response.Single().GetId();
var itemInterface = response.Single().GetResponseField("interface");
```

Load 192.168.1.1/24 IP address details via [Highlevel O/R mapper like API](High-level-API-with-O-R-mapper)
```cs
using tik4net.Objects;
// ...
var ipAddress = connection.LoadSingle<tik4net.Objects.Ip.IpAddress>(connection.CreateParameter("address", "192.168.1.1/24"));
var itemId = ipAddress.Id;
var itemInterface = ipAddress.Interface;
```

## Update entities
Update IP address with given .id - set the comment via [Low-level API](Low-level-API)
```cs
// expectation: we know item .id in format *A
var response = connection.CallCommandSync("/ip/address/set", "=comment=test comment", $"=.id={id}");
// should return single ITikDoneSentence sentence, returns ITikTrapSentence sentence when there is a problem
```

Update IP address with given .id - set the comment via [ADO.NET like](ADO.NET-like-API)
```cs
// expectation: we know item .id in format *A
var updateCmd = connection.CreateCommandAndParameters("/ip/address/set", 
   "comment", "test comment", 
   TikSpecialProperties.Id, id);
updateCmd.ExecuteNonQuery();
// throws exception when there is a problem
```

Update IP address with given .id - set the comment via [Highlevel O/R mapper like API](High-level-API-with-O-R-mapper)
```cs
using tik4net.Objects;
// ...
// expectation: we know item .id in format *A
var address = connection.LoadById<tik4net.Objects.Ip.IpAddress>(id);
address.Comment = "test comment";
connection.Save(address);
// throws exception when there is a problem
```

## Delete entities
Delete IP address with given .id via [Low-level API](Low-level-API)
```cs
// expectation: we know item .id in format *A
var response = connection.CallCommandSync("/ip/address/remove", $"=.id={id}");
// should return single ITikDoneSentence sentence, returns ITikTrapSentence sentence when there is a problem
```

Delete IP address with given .id via [ADO.NET like API](ADO.NET-like-API)
```cs
// expectation: we know item .id in format *A
var deleteCmd = connection.CreateCommandAndParameters("/ip/address/remove", TikSpecialProperties.Id, id);
deleteCmd.ExecuteNonQuery();
// throws exception when there is a problem
```

Delete IP address with given .id via [Highlevel O/R mapper like API](High-level-API-with-O-R-mapper)
```cs
using tik4net.Objects;
// ...
// expectation: we know item .id in format *A
var ipAddress = connection.LoadById<tik4net.Objects.Ip.IpAddress>(id);
connection.Delete(ipAddress);
// throws exception when there is a problem
```

### Delete entity with specific value
Delete IP address 192.168.1.1/24 via [Low-level API](Low-level-API)
```cs
var findResponse = connection.CallCommandSync("/ip/address/print", "?=address=192.168.1.1/24");
var id = findResponse.OfType<ITikReSentence>().Single().GetId();
var deleteResponse = connection.CallCommandSync("/ip/address/remove", $"=.id={id}");
// should return single ITikDoneSentence sentence, returns ITikTrapSentence sentence when there is a problem
```

Delete IP address 192.168.1.1/24 via [ADO.NET like API](ADO.NET-like-API)
```cs
var loadCmd = connection.CreateCommandAndParameters("/ip/address/print", "address", "192.168.1.1/24");
var findResponse = loadCmd.ExecuteList();
var id = findResponse.Single().GetId();
var deleteCmd = connection.CreateCommandAndParameters("/ip/address/remove", TikSpecialProperties.Id, id);
deleteCmd.ExecuteNonQuery();
// throws exception when there is a problem
```
Delete IP address 192.168.1.1/24 via [Highlevel O/R mapper like API](High-level-API-with-O-R-mapper)
```cs
using tik4net.Objects;
// ...
var ipAddress = connection.LoadSingle<tik4net.Objects.Ip.IpAddress>(connection.CreateParameter("address", "192.168.1.1/24"));
connection.Delete(ipAddress);
// throws exception when there is a problem
```



## Links
* [Mikrotik API WIKI](http://wiki.mikrotik.com/wiki/Manual:API)
* [CRUDTest.cs](https://github.com/danikf/tik4net/blob/master/tik4net.integrationtests/CrudTest.cs) in sources