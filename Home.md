# Features
* Easy to use (a few lines of code)
* R/W access
* Support for paralel commands (like torch)
* ITikConnection as unified entry point to router
* ADO.NET like strong-typed API (connection, commands, parameters)
* Highlevel O/R mapper like API
1. Strong-typed objects for Mikrotik entities (e.q. QueueTree, FirewallMangle, ...)
2. Support for ordering lists of entities on router
3. TBD: Support for merging collection of mikrotik objects with state on mikrotik router (you could simply prepare expected state and only necessary operations are performed during merge) 
* Clean design, clear code (of course, it could be always better ...)

`
using (ITikConnection connection = ConnectionFactory.CreateConnection(TikConnectionType.Api))
{
  connection.Open(HOST, USER, PASS);
  ITikCommand cmd = connection.CreateCommand("/system/identity/print");
  Console.WriteLine(cmd.ExecuteScalar());
}
`