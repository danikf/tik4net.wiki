# Features
* Easy to [use](How-to-use-tik4net-library) (a few lines of code)
* [R/W access](High-level-API-CRUD)
* Support for [parallel commands](High-level-API-advanced#asynchronous-loading) (like torch)
* [Safe Mode](Safe-Mode) — `SafeModeTake()` / `SafeModeRelease()` / `SafeModeUnroll()` with automatic rollback-on-disconnect (lockout protection)
* **ITikConnection** as unified entry point to router
* [Low-level API](Low-level-API) as other simple mikrotik API libraries
* [ADO.NET like](ADO.NET-like-API) with strong-typed API (connection, commands, parameters)
* [Highlevel O/R mapper like API](High-level-API-with-O-R-mapper)
  1. Strong-typed [objects for Mikrotik entities](High-level-API-entities) (e.q. QueueTree, FirewallMangle, ...)
  2. Support for [ordering lists](High-level-API-CRUD#move) of entities on router
  3. Support for [merging collections](TikListMerge) of mikrotik objects with state on mikrotik router (you could simply prepare expected state and only necessary operations are performed during merge)
  4. [Change tracking](Change-tracking) — `Save` automatically diffs against the snapshot taken at load time and sends only changed fields; no-op saves skip the API call entirely
* Clean design, clear code (of course, it could be always better ...)
* [Unit testing support](Communication-debugging-&-testing) via `tik4net.testing` — `TikFakeConnection` lets you test all API levels without a live router
* [MCP server](MCP-server) — run any command over any transport from an AI assistant (Claude Code/Desktop), with per-transport RAW protocol trace
* **Multiple transport types** behind the same `ITikConnection` interface (see [connection types & capabilities](Connection-types-and-capabilities) for the full capability matrix, and [how `ExecuteXxx` is translated per transport](Command-translation-on-non-API-transports)):
  * `Api` / `ApiSsl` — binary MikroTik API protocol (port 8728/8729)
  * `Rest` / `RestSsl` — HTTP REST API (RouterOS 7.1+, port 80/443)
  * `Telnet` — plain-text CLI via TCP port 23
  * `Ssh` — [encrypted CLI via an SSH shell, TCP 22](SSH-connection) (separate `tik4net.ssh` package)
  * `MacTelnet` — [Layer-2 CLI via UDP 20561](MAC-Telnet-connection) (no IP route needed, EC-SRP5 auth)
  * `WinboxCli` — [encrypted CLI via the WinBox channel, TCP 8291](WinBox-CLI-connection) (EC-SRP5 + AES, no certificates)
  * `WinboxCliMac` — [encrypted WinBox CLI over the MAC layer, UDP 20561](WinBox-CLI-MAC-connection) (no IP route needed)
  * `WinboxNative` — [structured CRUD via native WinBox M2 calls, TCP 8291](WinBox-Native-connection) (no terminal; EC-SRP5 + AES) — ⚠️ **alpha-preview**
  * `WinboxNativeMac` — [structured native WinBox M2 CRUD over the MAC layer, UDP 20561](WinBox-Native-MAC-connection) (no IP route needed; EC-SRP5 + AES) — ⚠️ **alpha-preview**

**Documentation:** 
* For details about tik4net usage see [how to use](How-to-use-tik4net-library) wiki page.
* For CRUD examples see [CRUD examples for all APIs](CRUD-examples-for-all-APIs) wiki page.
* For VisualBasic trivial example see [VB example](VB-trivial-example)
* For error handling and the full exception tree see [Exception handling](Exception-handling).
* **[4.x Roadmap](Roadmap-4x)** — what's coming in the next major version

#Examples:
For mikrotik object manipulation examples (R/W) see [CRUD examples for all APIs](CRUD-examples-for-all-APIs) wiki page.

```cs
// Read and print mikrotik router identity
using (ITikConnection connection = ConnectionFactory.CreateConnection(TikConnectionType.Api))
{
  connection.Open(HOST, USER, PASS);
  ITikCommand cmd = connection.CreateCommand("/system/identity/print");
  Console.WriteLine(cmd.ExecuteScalar());
}
```

```cs
// Creates address-list item
using (ITikConnection connection = ConnectionFactory.CreateConnection(TikConnectionType.Api))
{
  connection.Open(HOST, USER, PASS);
  ITikCommand cmd = connection.CreateCommandAndParameters("/ip/firewall/address-list/add",
    "list", "MY_LIST",
    "address", "192.168.1.1");
  var id = cmd.ExecuteScalar();
  Console.WriteLine("Created item with id {0}", id);
}
```

```cs
// Creates address-list item via highlevel API
using (ITikConnection connection = ConnectionFactory.CreateConnection(TikConnectionType.Api))
{
  connection.Open(HOST, USER, PASS);
  var newAddressList = new FirewallAddressList()
                {
                    Address = ipAddress,
                    List = listName,
                };
  connection.Save(newAddressList);
  Console.WriteLine("Created item with id {0}", newAddressList.Id);
}
```

```cs
// Delete all address-list items with specific name via highlevel API (SaveListDifferences)
using (ITikConnection connection = ConnectionFactory.CreateConnection(TikConnectionType.Api))
{
  var existingAddressList = connection.LoadList<FirewallAddressList>(
    connection.CreateParameter("list", listName)).ToList();
    
  var listClonedBackup = existingAddressList.CloneEntityList(); //creates clone of all entities in list
  existingAddressList.Clear();

  //save differences into mikrotik  (existingAddressList=modified, listClonedBackup=unmodified)
  connection.SaveListDifferences(existingAddressList, listClonedBackup);
}
```

```cs
// Example of async Torch command
using (ITikConnection connection = ConnectionFactory.CreateConnection(TikConnectionType.Api))
{
  connection.Open(HOST, USER, PASS);
  var loadingContext = connection.LoadAsync<ToolTorch>(
    torchItem => Console.WriteLine(torchItem.ToString()),
    error => Console.WriteLine(error.ToString()),                                                
    connection.CreateParameter("interface", interfaceName),   
    connection.CreateParameter("port", "any"),
    connection.CreateParameter("src-address", "0.0.0.0/0"),
    connection.CreateParameter("dst-address", "0.0.0.0/0"));

  Console.ReadLine();
  loadingContext.Cancel();
}
```