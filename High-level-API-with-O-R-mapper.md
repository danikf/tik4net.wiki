Third option is to use High-level API with strongly typed entities. This API uses internal O/R mapper to map mikrotik repose sentences to prepared (or yours) objects. This API is in separate dll - so you should reference **tik4net.objects.dll**.

All methods of this API are implemented as **extensions of ITikConnection** and ITikCommand. That means that [ADO.NET like API](ADO.NET-like-API) and High-level API could be used together.

NOTE: do not forget to put ``` using tik4net.Objects; ``` to your class header.

The main entry point is mikrotik router connection object (**ITikConnection**). Instance of connection object should be instancied via factory (**ConnectionFactory**). Command instance should be created via **ITikConnection** methods.

```cs
using tik4net;
using tik4net.Objects;
// ...
connection = ConnectionFactory.OpenConnection(TikConnectionType.Api, HOST, USER, PASS);
var interfaces = Connection.LoadAll<Interface>();
```

##Using High-level API
* [Reading data entities](High-level-API---reading-entities)
* [Create, update, delete entities](High-level-API:-Create,-update,-delete-entities)
* [Andvanced scenarios](High-level-API:-Andvanced-scenarios)
* [How to create custom entity](High-level-API:-How-to-create-custom-entity)
* How to use [provided tools](High-level-API:-provided-tools) to create custom entities

##More complex example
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