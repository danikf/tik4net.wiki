# CRUD examples for all APIs
<!-- sample-connection: ITikApiConnection -->

The same four operations — create, load, update, delete — written side by side at each of tik4net's
three API levels, so you can see what each level costs you and pick one. Each ends with the O/R mapper reached by
menu path, [TikLink](TikLink) (5.1, in development, C# 14). Use it as a lookup table; the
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

* The **ADO.NET-like**, **O/R mapper** and **TikLink** snippets run unchanged on all 11 transports.
* The **low-level** snippets are API sentence words — `Api`/`ApiSsl` only. The CLI transports take console text at
  that level, and REST and WinBox native have no low level; see [Low-level API](Low-level-API).
* One task across every transport: [One task on every transport and API level](One-task-on-every-transport-and-API-level).

## Create entities
Create IP address via [Low-level API](Low-level-API)
```cs
var response = connection.CallCommandSync("/ip/address/add", "=address=192.168.1.1/24", "=interface=eth1");
string id = ((ITikDoneSentence)response.Single()).GetResponseWord();
```

Create IP address via [ADO.NET-like API](ADO.NET-like-API)
```cs
var createCommand = connection.CreateCommandAndParameters("/ip/address/add", 
        "address", "192.168.1.1/24",
        "interface", "eth1");
var id = createCommand.ExecuteScalar();
```

Create IP address via [O/R mapper](High-level-API-with-O-R-mapper)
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

Create IP address via [TikLink](TikLink)
```cs
using tik4net.Link;
// ...
connection.Link.Ip.Address.Save(new tik4net.Objects.Ip.IpAddress { Address = "192.168.1.1/24", Interface = "eth1" });
```

## Load entities
Load 192.168.1.1/24 IP address details via [Low-level API](Low-level-API)
```cs
var response = connection.CallCommandSync("/ip/address/print", "?=address=192.168.1.1/24");
var itemId = response.OfType<ITikReSentence>().Single().GetId();
var itemInterface = response.OfType<ITikReSentence>().Single().GetResponseField("interface");
```

Load 192.168.1.1/24 IP address details via [ADO.NET-like API](ADO.NET-like-API)
```cs
var loadCmd = connection.CreateCommandAndParameters("/ip/address/print", "address", "192.168.1.1/24");
var response = loadCmd.ExecuteList();
var itemId = response.Single().GetId();
var itemInterface = response.Single().GetResponseField("interface");
```

Load 192.168.1.1/24 IP address details via [O/R mapper](High-level-API-with-O-R-mapper)
```cs
using tik4net.Objects;
// ...
var ipAddress = connection.LoadSingle<tik4net.Objects.Ip.IpAddress>(connection.CreateParameter("address", "192.168.1.1/24"));
var itemId = ipAddress.Id;
var itemInterface = ipAddress.Interface;
```

Load 192.168.1.1/24 IP address details via [TikLink](TikLink)
```cs
using tik4net.Link;
// ...
var ipAddress = connection.Link.Ip.Address.LoadSingle(a => a.Address == "192.168.1.1/24");   // filtered on the router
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

Update IP address with given .id - set the comment via [ADO.NET-like API](ADO.NET-like-API)
```cs
// expectation: we know item .id in format *A
var updateCmd = connection.CreateCommandAndParameters("/ip/address/set", 
   "comment", "test comment", 
   TikSpecialProperties.Id, id);
updateCmd.ExecuteNonQuery();
// throws exception when there is a problem
```

Update IP address with given .id - set the comment via [O/R mapper](High-level-API-with-O-R-mapper)
```cs
using tik4net.Objects;
// ...
// expectation: we know item .id in format *A
var address = connection.LoadById<tik4net.Objects.Ip.IpAddress>(id);
address.Comment = "test comment";
connection.Save(address);
// throws exception when there is a problem
```

Update IP address with given .id - set the comment via [TikLink](TikLink)
```cs
using tik4net.Link;
// ...
// expectation: we know item .id in format *A
var addresses = connection.Link.Ip.Address;
var address = addresses.LoadById(id);
address.Comment = "test comment";
addresses.Save(address);
```

## Delete entities
Delete IP address with given .id via [Low-level API](Low-level-API)
```cs
// expectation: we know item .id in format *A
var response = connection.CallCommandSync("/ip/address/remove", $"=.id={id}");
// should return single ITikDoneSentence sentence, returns ITikTrapSentence sentence when there is a problem
```

Delete IP address with given .id via [ADO.NET-like API](ADO.NET-like-API)
```cs
// expectation: we know item .id in format *A
var deleteCmd = connection.CreateCommandAndParameters("/ip/address/remove", TikSpecialProperties.Id, id);
deleteCmd.ExecuteNonQuery();
// throws exception when there is a problem
```

Delete IP address with given .id via [O/R mapper](High-level-API-with-O-R-mapper)
```cs
using tik4net.Objects;
// ...
// expectation: we know item .id in format *A
var ipAddress = connection.LoadById<tik4net.Objects.Ip.IpAddress>(id);
connection.Delete(ipAddress);
// throws exception when there is a problem
```

Delete IP address with given .id via [TikLink](TikLink)
```cs
using tik4net.Link;
// ...
// expectation: we know item .id in format *A
connection.Link.Ip.Address.DeleteById(id);
```

### Delete entity with specific value
Delete IP address 192.168.1.1/24 via [Low-level API](Low-level-API)
```cs
var findResponse = connection.CallCommandSync("/ip/address/print", "?=address=192.168.1.1/24");
var id = findResponse.OfType<ITikReSentence>().Single().GetId();
var deleteResponse = connection.CallCommandSync("/ip/address/remove", $"=.id={id}");
// should return single ITikDoneSentence sentence, returns ITikTrapSentence sentence when there is a problem
```

Delete IP address 192.168.1.1/24 via [ADO.NET-like API](ADO.NET-like-API)
```cs
var loadCmd = connection.CreateCommandAndParameters("/ip/address/print", "address", "192.168.1.1/24");
var findResponse = loadCmd.ExecuteList();
var id = findResponse.Single().GetId();
var deleteCmd = connection.CreateCommandAndParameters("/ip/address/remove", TikSpecialProperties.Id, id);
deleteCmd.ExecuteNonQuery();
// throws exception when there is a problem
```
Delete IP address 192.168.1.1/24 via [O/R mapper](High-level-API-with-O-R-mapper)
```cs
using tik4net.Objects;
// ...
var ipAddress = connection.LoadSingle<tik4net.Objects.Ip.IpAddress>(connection.CreateParameter("address", "192.168.1.1/24"));
connection.Delete(ipAddress);
// throws exception when there is a problem
```

Delete IP address 192.168.1.1/24 via [TikLink](TikLink)
```cs
using tik4net.Link;
// ...
var addresses = connection.Link.Ip.Address;
addresses.Delete(addresses.LoadSingle(a => a.Address == "192.168.1.1/24"));
```



## See also

* [Getting started](Getting-started) — the same operations as a first project
* [MikroTik API manual](https://help.mikrotik.com/docs/display/ROS/API)
