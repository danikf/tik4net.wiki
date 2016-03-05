The main entry point is mikrotik router connection object (ITikConnection). Instance of connection object should be instancied via factory (ConnectionFactory).
```cs
using tik4net;
// ...
connection = ConnectionFactory.OpenConnection(TikConnectionType.Api, HOST, USER, PASS);
```

When using tik4Net library, you should consider which API you would like to use.
##Low-level API
* [Low-level API](Low-level-API): first option is to use low-level API like other mikrotik libraries do. It allows you to send API commands to mikrotik router and read response to these command.
```cs
// expectes opened connection - see example above
string[] command = new string[] { "/interface/print" };
IEnumerable<ITikSentence> result = Connection.CallCommandSync(command);
// returns list of respose sentences
```

##ADO.NET like API
* [ADO.NET like API](ADO.NET-like-API):

##High-level API with O/R mapper