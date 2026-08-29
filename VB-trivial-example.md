# Full example from root page converted to VB.NET

1) Add the NuGet package: `tik4net` (contains both the low-level API and the high-level O/R mapper)
2) Replace HOST, USER and PASS by your real credentials.
3) Try the example:
```vb
Imports tik4net
Imports tik4net.Objects
Imports tik4net.Objects.Ip.Firewall

Namespace Test
   Public Class MyTest
      Public Sub TestMikrotik()   
         Dim setup As New TikConnectionSetup(TikRouterAddress.FromHost(HOST), USER, PASS)

         Using connection As ITikConnection = setup.Create(TikConnectionType.Api)
            Dim cmd As ITikCommand = connection.CreateCommand("/system/identity/print")
            Dim identity = cmd.ExecuteScalar()
            Console.WriteLine("Identity: {0}", identity)

            Dim logs = connection.LoadList(Of Log)()
            For Each log As Log In logs
               Console.WriteLine("{0}[{1}]: {2}", log.Time, log.Topics, log.Message)
            Next

            Dim fwf = New FirewallFilter() With { _
               .Chain = FirewallFilter.ChainType.Forward, _
               .Action = FirewallFilter.ActionType.Accept _
            }
            connection.Save(fwf)
         End Using
      End Sub
   End Class
End Namespace
```

NOTE: you can use some web online convertes to convert C# to VB.NET. For example this converter:  http://converter.telerik.com/ 