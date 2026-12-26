# Version history

> 🔷 **5.0.0 is the first stable 5.x release.** It was preceded by `5.0.0-alpha` through `-alpha7`; the
> sections below it record what each prerelease changed. Going from 5.0 to 5.1? Start at
> [Upgrading from 5.0 to 5.1](Upgrading-from-5.0-to-5.1); from 4.x, at
> [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0); from 3.x, at
> [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0).

## 5.1.0, after 5.1.0-alpha (not released yet)

- **[Torch with typed filters](Monitors-and-streaming#torch-with-filters)**: `ToolTorchOptions` names the interface and the
  traffic (`Port`, `IpProtocol`, `SrcAddress`, …) for `Torch`, `TorchAsync`, `TorchStreamAsync` and `Link.Tool.Torch`.
  `ToolTorchOptions.PerFlow("ether1")` splits the rows by flow on RouterOS 6 too.
- **[Monitors to a callback, on every target framework](Monitors-and-streaming#a-command-to-a-callback)**: `MonitorAsync` on
  `Link.Tool.Ping`, `Traceroute` and `Torch`, `Link.Interface.MonitorTraffic`, `Link.Interface.Ethernet.Monitor` and
  `Link.Interface.PppoeClient.Monitor`, and on the connection `PingMonitorAsync`, `TracerouteMonitorAsync`,
  `TorchMonitorAsync`, `InterfaceMonitorTrafficAsync`, `EthernetMonitorAsync` and `InterfacePppoeClientMonitorAsync`.
- **[Options for ping and traceroute](Entity-helpers#ping-and-traceroute-options)**: `ToolPingOptions` (`Interface`,
  `SrcAddress`, `Vrf`, `Size`, `DoNotFragment`, `Interval`, …) and `ToolTracerouteOptions` (`MaxHops`, `Timeout`,
  `Protocol`, …) in place of the address, on every `Ping…` and `Traceroute…` method and on `Link.Tool.Ping` and
  `Link.Tool.Traceroute`. `Traceroute(options, count)` runs several rounds.
- **WinBox native: ping and traceroute take `interface` and `vrf` on RouterOS 7, ping also `do-not-fragment`, and
  `interval` on RouterOS 6**; they were refused as unknown parameters.
- **CLI transports: `do-not-fragment=yes` on ping and traceroute** is accepted; it was sent with a value, which the
  terminal refuses.
- **CLI transports on RouterOS 6: a traceroute hop that does not answer** reads `last=timeout`; it read `sent=1 ti`,
  `last=meout`.
- **WinBox native: `mac-protocol=any` on torch** is accepted; it was refused, because WinBox calls the value `all`.
- **WinBox native: a PPPoE client can be added**, and its `interface` and `service-name` read and written; the add was
  refused with `TikAlreadyHaveSuchItemException`. Its monitor reports `status`, `uptime`, the addresses and the access
  concentrator in use; it had no `status`, and gave the configured names.
- **Breaking: `IpsecProfile.Ppk` is an enum, `IpsecProfile.PpkType`** (`No`, `Psk`, `Qkd`, `PskIkeInitial`). It was a `bool`, and
  the router refuses `yes`, so no value but `no` could be written.
- **WinBox native: `/ip/ipsec/profile` `ppk` and `/tool/sms` `sim-pin` on RouterOS 7.21**, whose WinBox windows lack them, and
  `ppk=qkd` on 7.25, which read as the window's long label and could not be written.
- **CLI transports: a torch frame longer than the terminal's screen** no longer adds a false flow with the ports `quit|D` and
  `pause|down]`.
- **A cancelled WinBox open no longer leaves a session on the router**, on all four WinBox transports, through a RoMON
  agent too. Cancelled while the router was checking the login, it left a `via=winbox` row in `/user/active`. Closing the
  connection at that moment now waits for the router's answer, at most 3 s.

## 5.1.0-alpha (2026-12)

The first 5.1 prerelease. It has every fix of 5.0.1 to 5.0.3 (their sections are below). Verified on RouterOS 7.25.3: the
full integration suite, 731 tests, with no failures on any of the eleven transports, and the version-sensitive tests on
7.21.5 and 6.49.21.

Coming from 5.0: [Upgrading from 5.0 to 5.1](Upgrading-from-5.0-to-5.1) says what to change, and
[the AI-agent guide](Upgrading-from-5.0-to-5.1-with-an-AI-agent) has it as a prompt. Both cover the optional move of your
code to TikLink.

### New

- **[TikLink](TikLink)** — the router's menu tree as typed properties: `connection.Link.Ip.Firewall.Filter.LoadAll()`,
  `connection.Link.Tool.Ping.Execute(…)`. Needs C# 14 in the calling project.
- **[Typed filters](High-level-API-reading-data#filters)** — `LoadList<T>(x => x.List == "blocked" && x.Disabled == false)`,
  filtered on the router. The new analyzer **TIK005** warns about a condition the router cannot evaluate.
- **[Commands with no entity](Entity-helpers#running-script-text-and-reading-its-output)** — `ExecuteScript` returns what a
  script printed, `StartScript` runs it in the background; `RunScript`, `SaveBackup`, `Reboot` and `Shutdown`, each with an
  async twin. `/execute` is not available over WinBox native.

### Breaking changes

- **The sync command helpers return `IList<T>`**: `connection.Ping`, `Traceroute`, `RomonPing` and `RomonDiscover`
  returned `IEnumerable<T>` over a list that was already complete, as their `…Async` twins and the mapper's loads say
  with `IList<T>`. Source that enumerates the result compiles unchanged; a binary built against 5.0 must be rebuilt.
  `Ping`'s parameter `cnt` is now `count`, so a call naming it (`cnt: 4`) fails to compile.
- **The modern target is `net10.0`, not `net8.0`**: the packages and the MCP tool follow .NET's support window
  (net8.0 ended on 2026-11-10). A `net8.0` or `net9.0` application now resolves the `netstandard2.0` build, which
  works but has no `IAsyncEnumerable` streaming reads (`ExecuteListWithDurationAsync`, `LoadUntilDoneAsync<T>`,
  `StreamAsync`, …): retarget it to `net10.0` to keep them. `tik4net-mcp` needs the .NET 10 runtime.
- **A torch flow's ports are `TikServicePort`**: `ToolTorch.SrcPort` and `DstPort` were `string`, and read
  `8291 (winbox)` over the API and REST but `8291` over the CLI and WinBox native. They are
  `TikField<TikServicePort?>` now — `Number` on every transport, `Name` (`winbox`) where the router sends it, the
  CLI included. Code that compared the string compares `DstPort.Value?.Number`.
- **The netstandard2.0 build has the System.Text.Json converters** for `TikField<T>`, `TikNegatableField<T>` and
  `TikValueList<T>`, which 5.0 had in its net8.0 build only. On .NET Framework and Unity a field was written as
  `{"State":1,"Value":5,…}`, read back absent, and an unparsed one threw; it is `5` now and survives the round trip.
  Code that reads the old shape has to change; a `net8.0` application sees no difference. See [TikField](TikField#json).
- **Six menus are ordered: `BridgePort`, `WireguardPeer`, `WirelessAccessList`, `WirelessChannels`, `HotspotIpBinding` and
  `Radius`.** The router has `move` on them; `Move` was refused. `TikListMerge` and `SaveListDifferences` now also put
  their rows in the order of your list, which 5.0 ignored. See
  [Upgrading from 5.0 to 5.1](Upgrading-from-5.0-to-5.1#six-menus-are-ordered-so-a-merge-moves-their-rows).
- **A verb the menu does not have is refused before anything is sent**, with `InvalidOperationException` instead of the
  router's `TikCommandTrapException`: saving a new `Interface`, `InterfaceEthernet`, `IpService`, `FirewalServicePort`,
  `InterfaceLte` or `IpsecKey`, and deleting one of the first four.
- **`LoadList<T>(null)` and `LoadSingle<T>(null)` fail to compile** (CS0121): `null` fits the typed filter as well as the
  parameters. Drop the argument.
- **`tik4net.testing`: a filter with a `null` value reaches a predicate as `?name`**, as the API sends it; it was
  `?name=`. `WithEntities` also answers `?>`, `?<` and the stack operators, and so typed filters.
- **For a transport of your own: it overrides `CloseInternal`, not `Close`.** `Close` and `Dispose` on
  `TikConnectionBase` are no longer `abstract` / `virtual`, as `Open` is not: `Close` calls the protected abstract
  `CloseInternal`, and `Dispose` the protected virtual `DisposeInternal`, which closes by default. Rename the
  override (`protected override void CloseInternal()`); one of `Dispose` becomes `DisposeInternal`. See
  [Writing your own transport](Writing-your-own-transport#the-shape).
- **REST refuses a ping or traceroute monitor without a count**, with `TikConnectionCapabilityNotSupportedException`
  before anything is sent; 5.0 answered with one echo or one round. RouterOS runs such a command until it is stopped,
  and REST answers only when it ends: give it a `count`.

### Connections

- **`TikConnectionStringBuilder`** composes and reads a connection string key by key: one typed property per key,
  passwords kept as written (`env:`, `file:`, `dpapi:` are never read), `Validate()` / `TryValidate()` without
  reading them, and
  `AppliesTo(transport, key)` for the keys a transport uses. See
  [Connecting to a router](Connecting-to-a-router#composing-one-in-code).
- **Connection string builder** — a desktop app on top of it for Windows, Linux and macOS, attached to each release:
  the form, MNDP discovery, a test connection and warnings for each password source. See
  [Connection string builder](Connection-string-builder).

### Fixes

- **CLI transports: a list, a name or a print position under `.id` names every row it lists.** `remove` with
  `.id=*9,*A` removed nothing and reported success. A row that does not exist is refused, as over the API. WinBox native
  takes the same forms, on row commands and actions too.
- **CLI transports: a missing argument the router asks for is refused at once.** RouterOS 6 prompts for it on the
  terminal, and the command waited out the receive timeout; it throws `TikCommandTrapException` naming the argument.
- **WinBox: cancelling an open ends it at once** on all four WinBox transports; a cancel could wait up to 30 s.
- **WinBox over MAC: a router over its session limit is reported as `WinboxSessionLimitException`** and retried, as
  over TCP, instead of failing with a bad challenge.
- **WinBox CLI through a RoMON agent reads faster**: later reads take 60–160 ms where they took about 1.7 s.
- **WinBox native: a BGP session's capabilities read in the API's order**, by capability code:
  `local.capabilities=mp,rr,enhe,gr,as4` where native read `…,as4,gr`.

### Entities

- **248 entities, 76 more than 5.0** ([Entity reference](Entity-reference)): IPv6 (addresses, routes, firewall, DHCPv6,
  ND), [User Manager](User-Manager-with-TikLink), BGP templates, sessions and VPN, 802.1X, MACsec, VRF, SMB, TFTP, Kid
  Control, the IPv6 tunnels, disks, SMS and MQTT brokers.
- **`BgpConnection` has every field of the menu**; it had seven.
- **`SystemRouterboard` is a singleton**: the menu has one row, read with `LoadSingle<SystemRouterboard>()`.
- **`ToolTraceroute` reads `Error` and `StdDev`**: why a trace stopped short, and a hop's deviation. The CLI does not print
  the error.
- **`FirewallConnection` reads a connection's ports**: `SrcPort`, `DstPort`, `ReplySrcPort`, `ReplyDstPort`, which
  RouterOS 7 prints as fields of their own. RouterOS 6 prints the port in the address (`192.168.4.2:37879`), and
  the new fields are absent there.

## 5.0.3 (2026-12-23)

Fixes on the 5.0 release train; no API change. Verified on RouterOS 7.25.3: the full integration suite, 576
tests, with no failures on any of the eleven transports, and the version-sensitive tests on 7.21.5 and 6.49.21.

- **WinBox and MAC-Telnet logins: correct credentials are no longer refused.** RouterOS drops the leading zero bytes of a
  number before it hashes it, and the library did not. About 1 user in 256 — by the salt the router drew when the
  password was set — could never log in over `WinboxCli`, `WinboxNative`, their MAC variants or `MacTelnet`
  (*invalid user name or password (6)*, *Login failed, incorrect username or password*), while the API and SSH took the
  same credentials. For everyone else 1 login in 128 was refused, which the open's retry hid.
- **Closing a CLI connection types `/quit` only at a prompt.** A login that was cancelled, refused or timed out typed it
  into the login screen, one of the ways a RouterOS 6.49 console stopped serving new sessions until a reboot. Telnet,
  SSH, MAC-Telnet and WinBox CLI.
- **RoMON over Telnet, SSH and MAC-Telnet: a cancelled open ends the relay first.** The cancel closed the connection
  inside the agent's SSH dialogue, which could wedge the console of a RouterOS 6.49 agent. It leaves the dialogue now and
  waits up to 2 s for the router to end the session.
- **WinBox native: a file's `.id` is the API's.** RouterOS 7.21+ names a `/file` row `**…` from its name over the API
  and the CLI; native reported the M2 handle (`*8020015`), so a file read over one could not be addressed by `.id` over
  the other. Native reads, adds and addresses files by the `**` id now, and keeps the handle on RouterOS 6, where the API
  prints it too.
- **WinBox native: a script's `last-started` is read.** Native named it `last-time-started`, the window's label, so
  `SystemScript.LastStarted` was absent for a script that had run.

## 5.0.2 (2026-12-20)

Fixes on the 5.0 release train; no API change. Verified on RouterOS 7.25.3: the full integration suite, 575
tests, with no failures on any of the eleven transports, and the version-sensitive tests on 7.21.5 and 6.49.21.

- **CLI transports: a ping or traceroute monitor without a count streams until cancelled**, as over the binary API
  and WinBox native. `LoadWithCallbackAsync<ToolPing>` / `<ToolTraceroute>` with no count delivered one echo or one
  round and completed. REST keeps its one-echo bound on 5.0.
- **CLI transports: a torch flow with a blank cell is a row.** An icmp, icmpv6 or igmp flow (no ports) was taken for
  an incomplete row and dropped.
- **WinBox native: a torch flow is read and filtered with the API's names** — `ip-protocol`, `src-port`, `dst-port`,
  `tx`, `rx`, `tx-packets`, `rx-packets`, one `src-address` / `dst-address` for both families — so `ToolTorch`'s
  properties are filled, and `ip-protocol=` is accepted as a filter. A port is the bare number.
- **WinBox native on RouterOS 6: torch filters reach their fields** (`src-address=`, `port=`, …), and `port=winbox`
  is 8291.
- **MNDP: a router announcing its IP from several interfaces is one router**, so a MAC-layer connection by IP without
  `RouterMac` finds it. Two routers on one IP are still refused.
- **RoMON over WinBox CLI and WinBox CLI over MAC: the target ending the session** (`/quit`, a logout) raises
  `TikRomonRelayEndedException`, as on the SSH relays, instead of a receive timeout.

## 5.0.1 (2026-12-13)

Fixes on the 5.0 release train; no API change. Verified on RouterOS 7.25.3: the full integration suite, 572
tests, with no failures on any of the eleven transports, and the version-sensitive tests on 7.21.5 and 6.49.21.

- **Binary API: a filter parameter with a `null` value is the bare query word** (`?comment`, the field is set), as
  REST, the CLI transports and WinBox native read it. It went out as `?comment=` (equals the empty string) and
  matched other rows. An empty string is still `?name=`. A filter `?-.id` is no longer refused as a filter on an
  unknown field.
- **WinBox native: a boolean filter matches in either spelling.** `?disabled=yes` matched nothing where the router
  prints `disabled=true`; the API matches both.
- **WinBox native: a traceroute hop reads its own readings** (`sent`, `last`, `avg`, `std-dev`) and the trace's
  `error`. It read the request's `count`, `max-hops` and `timeout` instead, and dropped the error.
- **MAC-Telnet:** a session end that arrives before the read of a command starts is reported as that command's
  end; on a loaded machine the prompt that preceded it was returned as the answer.
- **Safe Mode over Telnet, SSH, MAC-Telnet and WinBox CLI:** closing the connection waits on the closing thread and
  no longer needs a thread-pool thread. With the pool saturated a close took up to 4 s for a router that ended the
  session in 200 ms.
- **WinBox over MAC through a RoMON agent:** the router's transient refusal of a valid login, which arrives there
  as the end of the first request, is retried like any other refused login instead of failing the open.
- **`tik4net.ssh`** pins `Microsoft.Bcl.Cryptography` 10.0.16 on .NET Framework / netstandard2.0 against
  CVE-2026-128145 (GHSA-jhxf-6qff-p2jg).

## 5.0.0 (2026-12-09)

**The first stable 5.x release** — the `5.0.0-alpha7` code plus one fix. What 5.0 brings over 4.x, in one place:
[RoMON](RoMON-connection) relaying through a neighbouring router, one codebase from RouterOS 6.49 to 7.25,
[`TikField`](TikField) properties that know whether the router printed a field, [`DescribeMenu`](Describing-menus),
connection strings with passwords kept out of the configuration, typed [negated matchers and value
lists](Value-lists-and-negated-matchers), the analyzers TIK001–TIK004, SSH private-key login,
[`TikListMerge`](TikListMerge), filtered CLI reads run on the router, and monitors that return a `Task`. The two
**WinBox native** transports remain **experimental**. Verified on RouterOS 7.25.3: the full integration suite, 572
tests, with no failures on any of the eleven transports, and the version-sensitive tests on 7.21.5 and 6.49.21.

- **WinBox native reads a date the router reports as "never" as absent**, as the API does. An unsigned
  certificate template's `InvalidBefore` / `InvalidAfter` read `1970-01-01` plus the router's timezone offset: the
  router sends the epoch in its own timezone, and it was decoded as a moment.
- The analyzer rules TIK001–TIK004 are shipped (`AnalyzerReleases.Shipped.md`).

## 5.0.0-alpha7 (2026-11)

Tested on RouterOS 7.25.2. Coming from `5.0.0-alpha6`, two renames fail to compile (the
`tik4net.Objects.TikSystem` namespace and `IsSafeModeHeld`), so does code that names a transport class, which is
internal now, and `ValueOrDefault`, now `GetValueOrDefault(fallback)`; a monitor is a `Task` with a
`CancellationToken`, so `ExecuteWithCallback`, `Cancel`, `CancelAndJoin` and the mapper's `LoadWithCallback` /
`LoadListenWithCallback` fail to compile with their replacement named; `ConnectionFactory` draws an obsolete warning; a
connection timeout of zero throws; a transport of your own overrides `OpenInternal` rather than `Open`;
three behaviours changed, each from a wrong answer to an error, and `DebugEnabled` traces in the shipped package.

### Connections and commands

- **Breaking, `tik4net.testing`: `TikFakeConnection` acts only on the features its flags declare.** With `SafeMode`
  cleared, `SafeModeTake` / `SafeModeRelease` / `SafeModeUnroll` throw `TikConnectionCapabilityNotSupportedException`;
  with `RawCommand` cleared, so do `CallCommandSync`, `CallCommandAsync` and `CreateRawCommand`. They acted regardless,
  so code that reached a feature by casting passed on the fake where the router has no such feature.
  `CreateRawCommand` asks for `RawCommand` on every connection; each transport that implements the raw facet declares
  it. See [Unit testing without a router](Unit-testing-without-a-router#capabilities-and-async-code).
- **`TikFakeConnection.WithCapabilitiesOf(TikConnectionType)` gives the fake another transport's flags**, read from that
  transport, less what the fake cannot back (`MenuSchema`, `CancelInFlight`, and `Streaming` on netstandard2.0). The
  default set is the binary API's, read the same way, so on net8.0 it now includes `Streaming`.
- **Breaking, for a transport of your own: it overrides `OpenInternal` / `OpenInternalAsync`.** The public `Open` and
  `OpenAsync` on `TikConnectionBase` are no longer virtual: they read the password's prefix (`plain:` and `dpapi:`,
  refusing `env:` and `file:`) and hand `OpenInternal` the password itself. A transport derived from
  `TikCommandConnectionBase` used to receive `plain:secret` from a setup and no prefix reading at all. See
  [Writing your own transport](Writing-your-own-transport#the-shape).
- **A cancelled `ExecuteWithCallbackAsync` stops even when the thread pool is busy.** The stop the token asks for
  waited for a thread-pool thread; on .NET Framework, which adds one only about every half second while its threads
  are blocked, a cancel under load could wait for seconds. It is sent on a thread of its own.
- **Breaking: a monitor returns a `Task`.** `ITikCommand.ExecuteWithCallbackAsync(onRow, cancellationToken)` replaces
  `ExecuteWithCallback(onRow, onError, onDone)` and the command's `Cancel` / `CancelAndJoin`. The token stops the run,
  from any thread, the row callback included. The task completes when the command ends by itself or the connection is
  closed, is cancelled by the token, and faults with the classified trap, `TikCommandFatalException` for a lost
  connection, or the callback's own exception; it ends only once the command no longer runs. On `net8.0`,
  `ExecuteMonitorAsync` gives the same run as an `IAsyncEnumerable`. The mapper's forms are `LoadWithCallbackAsync` and
  `LoadListenWithCallbackAsync`. The old names are `[Obsolete(error: true)]` and name the replacement. See
  [Monitors and streaming](Monitors-and-streaming#running-monitors) and
  [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#monitors-return-a-task).
- **Breaking: `ITikCommand` is slimmer.** `Connection` is get-only. `ExecuteList`, `ExecuteListWithDuration` and
  `ExecuteListUntilDone` return `IList<ITikReSentence>`, and `ExecuteList()` and `ExecuteList(fields)` are one member.
  `ExecuteListUntilDone()` waits as long as the command runs, and `ExecuteListUntilDone(timeout)` takes a positive
  timeout or `Timeout.InfiniteTimeSpan`. The `out` overload of `ExecuteListWithDuration` is gone: the rows read before an
  abort are `TikCommandAbortException.ReceivedRows`. `ExecuteScalarOrDefault(default, target)` takes a `null` target.
- **Closing a MAC-Telnet connection under a running monitor ends it at once**, and the task completes, as on Telnet
  and SSH. The read waited out `ReceiveTimeout` (30 s) and then reported the connection lost.
- **`ExecuteSingleRow` on a `get` answers on the binary API and on `TikFakeConnection`.** It sent the command's
  parameters as filters there, and the router answered `TikNoSuchItemException`.
- **Breaking: a callback that throws ends its monitor, the same way on every transport.** An exception from the row
  callback stops the command as a cancel does, no further row is delivered, and the monitor's task faults with it.
  Before, the binary API swallowed the exception and kept delivering rows, a CLI `ping` left the terminal mid-command for
  the next command to misread, and on the polled transports a throwing error or done callback ended the process. See
  [Monitors and streaming](Monitors-and-streaming#running-monitors).
- **Breaking: WinBox native fails an open whose `.jg` catalog cannot be read**, with `TikConnectionLoginException`,
  after trying again on a new session. Before, the connection opened on built-in names alone, where counters read `0`
  and monitors were unknown: wrong values rather than errors. See [WinBox native](WinBox-Native-connection#catalog-cache).
- **Breaking: the CLI transports refuse a parameter name or path segment the CLI would read as more than one word**,
  with `ArgumentException`. A RouterOS name is letters, digits, `-`, `.` and `_` (a field name may also hold `/`, as
  `basic-rates-a/g` does); a name such as `comment]; /system reboot` was typed into the terminal as it was, where the
  binary API sends it as one inert word. A row id that is not `*` and hex digits is quoted, as a value is.
- **`DebugEnabled` writes its trace through `System.Diagnostics.Trace`**, so it works in the shipped (Release) package,
  where it wrote nothing. The login password of the binary API is written as `=password=<redacted>`. See
  [Communication debugging](Communication-debugging).
- **The typed connections carry their settings.** `ITikCliConnection` has `CliReadPageSize`, `CliFieldSeparator` and
  `CatalogCachePath`; `ITikWinboxNativeConnection` has `CatalogCachePath` and `AllowLegacyWinboxLogin`. They needed a
  cast to a facet interface before. See [Connection types and capabilities](Connection-types-and-capabilities#the-facets).
- **`connection.ExecuteNonQuery(text)` and `connection.ExecuteScalar(text)` are in `tik4net.dll`**, in
  `TikConnectionCommandExtensions`, and no longer draw the O/R mapper's trimming and AOT warnings (IL2026, IL3050). Code
  recompiles unchanged; an assembly built against an alpha calls them by their old class and must be rebuilt.
- **`ConnectionFactory`'s create and open members are `[Obsolete]`**, as warning CS0618 naming the
  `TikConnectionSetup` call that replaces each one; they behave as before. `RegisterConnectionFactory` is not obsolete.
  See [Connecting to a router](Connecting-to-a-router#connectionfactory).
- **Breaking: the transport classes are internal** (`TelnetConnection`, `RestConnection`, `MacTelnetConnection`,
  the four WinBox ones, `SshConnection`, and their base `CliConnectionBase`); `ApiConnection` already was. Their
  constructors were internal, so nothing could create one, and beyond their interfaces they carried only a
  `DefaultPort` constant. `TikConnectionType.Telnet.DefaultPort()` gives the default port of every type, API and REST
  included, which had none. `TikConnectionBase` and `TikCommandConnectionBase`, the base for a transport of your own,
  stay public. See [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#the-transport-classes-are-internal).
- **`TikCommandTrapException.Code` and `CodeDescription` are declared `string`**, as documented (never `null`); they were
  `string?`, so nullable-enabled code no longer needs a `!` or `??` on them.
- **Breaking: `TikField<T>.ValueOrDefault(x)` is `GetValueOrDefault(x)`**, an extension beside `GetValueOrDefault()` as on
  `Nullable<T>`, on `TikNegatableField<T>` too; `ValueOrDefault` is an obsolete error naming it. The fallback is returned
  for an assigned `null` as well, and the result is not nullable. See
  [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#valueordefault-is-getvalueordefaultfallback).
- **Breaking: a connection timeout is positive or `Timeout.InfiniteTimeSpan`.** `ConnectTimeout`, `ReceiveTimeout`
  and `SendTimeout` throw `ArgumentOutOfRangeException` for zero, another negative span or more than `Int32.MaxValue`
  milliseconds, on the connection, the setup and `TikFakeConnection`, as `HttpClient.Timeout` does and as
  `CancelAndJoin` already did. Zero and negative meant no bound, and `TimeSpan.MaxValue` was shortened. A connection
  string writes `infinite`. `TikFakeConnection`'s receive and send timeouts default to 30 s; they were zero. See
  [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#a-connection-timeout-of-zero-throws).
- **Breaking: `ITikConnection.CreateCommand(TikCommandParameterFormat)` is removed**, an obsolete error naming
  `CreateCommand()` and `DefaultParameterFormat`. The seven factories that remain, and every public member of
  `ITikCommand` and `ITikCommandAsync`, are implemented once, on `TikConnectionBase` and on `TikCommandBase`, which is
  public now and cannot be derived from outside tik4net.
- **Breaking: `TikFakeConnection` derives from `TikConnectionBase`, and `TikFakeCommand` from `TikCommandBase`.** The
  fakes run the transports' own factories, open state, timeouts, row events, running guard and parameter checks rather
  than copies of them. `Capabilities` is read-only and set with `WithCapabilities(params TikConnectionCapability[])`;
  `TikFakeParameter` is removed, as `CreateParameter` makes the parameter every connection makes. An assembly built
  against `tik4net.testing` is rebuilt. See
  [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#tikfakeconnection-withcapabilities-and-no-tikfakeparameter).
- **Breaking: `ITikSafeModeConnection.SafeModeGet()` is the property `IsSafeModeHeld`.** It answers from the client's
  own bookkeeping, as before; `TikFakeConnection.SafeModeActive` is the same property. See [Safe Mode](Safe-Mode).

### Entities and the O/R mapper

- **Breaking: the `/system/*` entities are in `tik4net.Objects.TikSystem`** (was `tik4net.Objects.System`). A
  namespace called `System` inside `tik4net.Objects` hid .NET's `System` in every `tik4net.Objects.*` namespace, so
  code there, your own entities included, had to write `global::System`. Rename the `using`.

### Packages

- **`tik4net.ssh` and `tik4net.testing` depend on exactly their own version of `tik4net`.** They are built against its
  internals, which a newer `tik4net` may change; update the three packages together.

## 5.0.0-alpha6 (2026-11)

Coming from `5.0.0-alpha5`? The entries marked **Breaking** are what to change; the
[upgrade guide](Upgrading-from-4.x-to-5.0) has each of them, and
[the AI-agent guide](Upgrading-from-4.x-to-5.0-with-an-AI-agent) lists them by prerelease.

### Security

- **Passwords by reference.** A password can name where it is instead of holding it: `dpapi:BASE64` (Windows DPAPI,
  made by `TikPassword.ProtectWithDpapi`), `env:NAME`, `file:PATH` (one line, at most 1 KiB), and `plain:TEXT` for a
  password that begins with one of these words. A connection string reads all four. The `TikConnectionSetup`
  constructors and `Open` read only `plain:` and `dpapi:`, so a password a user types cannot read a variable or a file.
  See [Keeping the password out of the configuration](Connecting-to-a-router#keeping-the-password-out-of-the-configuration).
- **Breaking: a password that begins with `plain:`, `dpapi:`, `env:` or `file:`** is read as a reference. Write it as
  `plain:` followed by the password; see
  [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#a-password-that-begins-with-plain-dpapi-env-or-file).
- **tik4net.mcp:** a password reads `env:` and `file:` only for a name that starts with `TIK4NET_`, and never `dpapi:`.

### Connections and commands

- **Breaking: `Create(TikConnectionType.Ssh)` needs no `Tik4NetSsh.Register()`.** Without the `tik4net.ssh` package it
  throws `InvalidOperationException` naming the package. Before, it threw `NotImplementedException`.
- **CLI:** a multi-byte character split across two received chunks reads intact on WinBox CLI, MAC-Telnet, Telnet and
  SSH. Before, it read as two U+FFFD, about once in 25 reads of a non-ASCII file.

### Entities and the O/R mapper

- **Breaking: the sync loads return `IList<TEntity>`** (`LoadAll`, `LoadList`, `LoadWithDuration`), as their async twins
  do. Source-compatible, binary-breaking: rebuild what calls them. See
  [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#the-sync-loads-return-ilisttentity).
- **`DeleteById<T>(id)` / `DeleteByIdAsync<T>(id)`** remove a row by its `.id` without loading it.
- **`Tik.Wire("…")` and `TikField<T>.Parse` / `TryParse`** take the console's spelling: `rule.DstPort =
  Tik.Wire("!22,8291")`. A value the property's type cannot hold is refused. See
  [From the console to tik4net](From-the-console-to-tik4net).
- **`IncludeDetails` is `[Obsolete]`** (CS0618). No transport needs it, and no built-in entity sets it. See
  [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#includedetails-is-obsolete).
- **Breaking: `TikSpecialProperties.CliStats`, `CliFlags`, `CliJson` and `CliSensitive` are obsolete errors.** What the
  mapper tells the CLI transports about an entity is no longer a parameter of the command. A hand-built command loaded
  with `command.LoadList<T>()` now reads over the CLI as `connection.LoadList<T>()` does, counters and secrets included.
  See [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#the-cli-marker-constants-are-gone).
- **For a transport of your own:** the mapper's client markers never reach it as words. See
  [Writing your own transport](Writing-your-own-transport).
- **Entity fixes:**
  - `ToolNetwatch` reads `since`, `done-tests` and `failed-tests` over the CLI.
  - WinBox native reads `/routing/bgp/connection` `remote.as` and `/file` `contents`.
  - WinBox native `/ip/neighbor` reports `address4`.
  - WinBox native `/ip/cloud` omits an empty `dns-name`, as the API does.

### tik4net.testing and samples

- **`TikEntityTransportCheck.Compare<TEntity>(reference, others…)`** reads an entity over several live connections and
  names each field one transport misses, with the entity option that brings it back. See
  [Checking an entity on every transport](High-level-API-custom-entities#checking-an-entity-on-every-transport).
- **Samples:** a generic-host `service` command, with one long-lived connection that reconnects. See
  [Building an application](Building-an-application).

## 5.0.0-alpha5 (2026-11)

Coming from `5.0.0-alpha4`? The entries marked **Breaking** are what to change; the
[upgrade guide](Upgrading-from-4.x-to-5.0) has each of them, and
[the AI-agent guide](Upgrading-from-4.x-to-5.0-with-an-AI-agent) lists them by prerelease, under "Already on a 5.0
prerelease?".

### Security

- **CLI: a value cannot break out of its quoted string.** Before, a Ctrl-C or another control key inside a value made
  RouterOS's line editor drop the line typed so far, and the rest of the value ran as a new command as the connection's
  user. This held on all five CLI transports. Non-ASCII text such as `ě` did the same, because its second byte (0x9B)
  is a control sequence to the editor.
  - A control character is now written as a `\XX` escape, and non-ASCII text as its UTF-8 bytes. Both are stored as
    written.
  - A TAB cannot be stored over the CLI on RouterOS 7: it arrives as four spaces. Use the API to store one.
- **Secrets stay out of messages and traces:**
  - A failed API login's exception no longer contains the password.
  - The WinBox CLI trace through RoMON no longer prints the terminal's password.
  - `EntityToString()` prints a field marked `IsSensitive` (a PPP password, a Wi-Fi passphrase, a WireGuard private
    key, …) as `***`.
- **Pinning from configuration.**
  - `SshHostKeyFingerprint` pins the router's SSH host key. Before, SSH accepted any host key.
  - `CertificateFingerprint` pins the API-SSL / REST-SSL certificate without a callback.
  - Both have connection-string keys, and a mismatch throws `TikConnectionHostKeyMismatchException`.

  See [SSH connection](SSH-connection#the-routers-host-key) and
  [Certificate validation](API-connection#certificate-validation).
- **Breaking: WinBox native never falls back to the unencrypted pre-6.43 login on its own.** Before, a router that did
  not answer EC-SRP5, or stayed silent, got the MD5 login, so a man in the middle could force a session in clear. Now
  the open fails, naming the option: set `AllowLegacyWinboxLogin` (`allowLegacyWinboxLogin=true`) for a router before
  RouterOS 6.43. A router over its WinBox session limit is reported as `WinboxSessionLimitException` and retried,
  instead of "EC-SRP5 not supported".
- **Breaking: the catalog cache is under local application data** (`%LOCALAPPDATA%\tik4net`, `~/.local/share/tik4net`).
  It was in the temporary directory, which on Linux is the shared `/tmp`. The old directory is left behind, and the
  first connection to each RouterOS build fetches the catalog again. See
  [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#the-catalog-cache-moved-to-local-application-data).
- **Docs:** [Connection types and capabilities](Connection-types-and-capabilities) has a table of what each transport
  sends in clear.
- **tik4net.mcp:** the router-log side channel (`includeRouterLog`) uses the call's own transport. Before, it used the
  plain API even under an encrypted call.

### Commands and monitors

- **Breaking: a write the binary API cannot finish throws.** This covers `ExecuteNonQuery`, `ExecuteNonQueryAsync`,
  and `Save`, `Delete` and a merge through the mapper. Before, they returned as if the router had run the write.
  - A `Close()` on another thread throws `TikConnectionNotOpenException`.
  - A lost connection throws `TikCommandFatalException`, with the cause as its `InnerException`.

  `/system/reboot` still succeeds: the router answers it before it closes.
- **A quiet binary-API monitor keeps running.** Before, a `/listen` that heard nothing for `ReceiveTimeout` ended with
  "connection lost" and kept running on the router. It now runs until it is cancelled or the connection ends. The API
  socket has TCP keepalive.
- **`CancelAndJoin()` from a command's own callback** cancels and returns. Before, it never returned.
- **CLI: `Cancel()` of a streaming `ping` or `traceroute` stops it at once** with Ctrl-C. Before, the router ran it to
  its `count`, and the console was held the whole time.
- **Binary API fixes:**
  - `Close()` no longer throws or leaks the socket when the router does not answer `/quit`.
  - A late `!done` no longer ends the next run of the same command.
  - Cancelling an awaited command no longer leaves its reply behind for good.
- **WinBox native:** a command in flight when `Close()` runs fails with `TikConnectionNotOpenException`. Before, it
  failed with `ObjectDisposedException` or a `NullReferenceException`.
- **CLI:** a stored U+009B reads back intact. Before, it was taken for a control sequence and dropped along with the
  character after it.
- **Async:** the typed streams `LoadWithDurationAsync<T>` and `LoadUntilDoneAsync<T>` (`IAsyncEnumerable<T>`, net8.0),
  and the awaitable helpers `PingAsync`, `TracerouteAsync`, `RomonDiscoverAsync`, `RomonPingAsync` and the
  `Get…MonitorSnapshotAsync` methods.
- **Performance:** a binary-API read decodes 1000 rows in about a sixth of the CPU time, through a buffered reader and
  a word split without a regex. The change tracker's snapshot takes about half the memory, and a long CLI read no
  longer re-strips the whole answer on every poll.

### Entities and the O/R mapper

- **Breaking: the domain verbs are connection extensions.** For example, `lease.MakeStatic(connection)` becomes
  `connection.MakeStatic(lease)`, and `ToolPing.Execute(connection, …)` becomes `connection.Ping(…)`. The old
  spellings compile with CS0618. See
  [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#domain-verbs-are-connection-extensions).
- **Breaking: eleven more durations are `TikField<TikDuration?>`** (were `string`). They are `DnsCache.Ttl`, the
  hotspot active times, `WirelessSecurityProfile.GroupKeyUpdate` and others; see
  [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#eleven-more-durations-are-a-tikduration).
- **Breaking: `DhcpServerConfig.StoreLeasesDisk` is a `TikDuration`.** `StoreLeasesDiskType` is obsolete. Its
  `Immediately` constant was the string `"never"`.
- **Breaking: `GenerateIpsecKey` takes an `IpsecKeySize`.** The string overload is obsolete.
- **Breaking: a missing MAC throws.** `new MacAddress("")` and `ExecuteWol("")` throw `ArgumentException`. Before, the
  text became `00:00:00:00:00:00`, and WoL woke that address.
- **Breaking, for your own entities:**
  - The positional `[TikEntity]` constructor is gone: name the options.
  - `SetKeepsUnnamedHalf` and `SetKeepsUnnamedMembers` are one `SetBehaviour = TikListSetBehaviour.…`.
- **`FirewallNat` maps every matcher the router offers on NAT** (47 shared with the filter table, such as
  `DstAddressList`, `ConnectionMark` and `Limit`), plus NAT's own `RandomisePorts`, `SameNotByDst` and the SOCKS5
  fields.
- **Analyzers:** a new warning, TIK004, marks a mapper call with a type that has no `[TikEntity]`. Such a call compiles
  and throws when it runs.
- **Breaking, for a transport of your own:** `ITikTlsConnection` has `CertificateFingerprint` and
  `ITikSshKeyConnection` has `SshHostKeyFingerprint`.

## 5.0.0-alpha4 (2026-11)

Coming from `5.0.0-alpha3`? The entries marked **Breaking** are what to change; the
[upgrade guide](Upgrading-from-4.x-to-5.0) has each of them. Every fix of [4.0.4](#404-2026-11-08) is in this release
too.

- **Breaking: REST on RouterOS older than 7.1 fails at the open.** `Open` throws `TikConnectionProtocolMismatchException`,
  and so does any answer to its probe that is not JSON. It used to succeed, with `TikNoSuchCommandException` on the first
  command. See [REST connection](REST-connection#troubleshooting).
- **REST:** a failed request is an error whatever its body: a 500 with no body read as an empty table, and a failed add
  as a missing id. A 200 that is not rows (a proxy's page, malformed JSON) is `TikCommandUnexpectedResponseException`; it
  read as no rows or escaped as a `JsonException`.
- **REST:** non-ASCII text reads back as it was written, on every transport. A comment `ř` was sent as `\u0159`, which
  RouterOS stores as one code-page byte, and that came back unreadable over REST and the API alike.
  `ITikConnection.Encoding` now applies to REST too.
- **REST:** `=name` parameters lose the `=`, `get number=` addresses the row (it read the whole table), an id holding `/`,
  `?` or `#` is escaped in the URL (it addressed something else), `remove` and `unset` without `.id` are forwarded to
  the router, and `set` on a list of ids no longer reports 404 for a change it applied.
- **REST:** a read of a path with no verb asks the router whether it is a menu or a command, once per connection:
  `/ppp/profile` is read and `/tool/profile` is run, and a command no list had heard of works.
- **Breaking: the protocol, group and policy sets are enum lists.** PPP `Authentication`/`Allow`, `IpsecProfile.DhGroup`,
  the script, scheduler and group `Policy`, and the wireless, CAPsMAN and wifi `AuthenticationTypes` and `DhGroups` were
  `string`. The router prints them in its own order, so a merge of a value in any other order wrote it on every run; a
  list of an enum's members compares by members. `L2tpClient.AuthMethod` is gone. See
  [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#multi-value-fields-are-tikvaluelistt).
- **Breaking: the cipher, algorithm, method and rate sets are enum lists.** IPsec proposal and profile algorithms,
  hotspot `LoginBy`, `Radius.Service`, OSPF `Redistribute`, `BgpPeer.AddressFamilies`, the OVPN server's `Auth`/`Cipher`,
  the SSTP `Ciphers`, the wifi, wireless and CAPsMAN ciphers, wifi access-list `Days`, the wireless and CAPsMAN rate and
  HT MCS lists, and the certificate's `KeyUsage`/`TrustStore` were `string`. The router prints them in its own order,
  so a merge of a value in any other order wrote it on every run. The lists whose order it keeps
  (`IpsecIdentity.EapMethods`, `BgpConnection.Templates`, the OVPN push routes, the VHT MCS lists) are
  `TikValueList<string>`. See [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#multi-value-fields-are-tikvaluelistt).
- **Breaking: the radio chain lists and the DHCP alert's `ValidServer` are lists.** `WifiConfiguration.Chains`/`TxChains`,
  `CapsManConfiguration.RxChains`/`TxChains` and `InterfaceWireless.HtRxchains`/`HtTxchains` are `TikValueList<int>`,
  `DhcpServerAlert.ValidServer` is `TikValueList<string>` (were `string`). The router prints them sorted, so a merge of
  a value in any other order wrote it on every run; the new `TikPropertyAttribute.RouterSortsMembers` makes a merge
  compare such a list by its members, for any item type.
- **Entities:** `SystemNtpClient` reads what RouterOS 6 prints: `PrimaryNtp`, `SecondaryNtp`, `ServerDnsNames`, and
  the read-only `DynamicServers`, `PollInterval`, `ActiveServer`, `LastUpdateFrom`, `LastUpdateBefore` and
  `LastAdjustment`.
- **MAC-layer transports:** a session the router drops while an `ExecuteWithCallback` runs ends that callback in
  `errorCallback`. WinBox CLI over MAC reopened it as if it had gone idle, and the listen carried on unaware;
  MAC-Telnet already reported it. See [MAC-layer transports](MAC-layer-transports#behaviour-to-know).
- **Entities:** `Save` clearing a field of a singleton sends no empty `.id`. The router answers `no such command`, on REST
  too, where the client threw `InvalidOperationException`.

### Entities and the O/R mapper

- **Breaking: every mapped property except `.id` is a `TikField<T?>`, your own entities included.** A plain property
  is refused when the entity's metadata is built, naming the form to write. `UnsetOnDefault`, `TikEnumUnknown`,
  `GetUnknownWord`, the `[Flags]` enum path and the accessor's `DefaultValue`, `HasDefaultValue` and `IsNullable` are
  gone; the accessor's and metadata's constructors are internal. See
  [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#your-own-entities).
- **Breaking: `Parse` throws and `TryParse` does not, on every value type.** A word a type does not know is refused,
  and a mapped field reads it as `Unparsed`; `TikDataRate.TryParseNumber` and `TikDuration.ParseTimeSpan` name the
  narrower questions. An empty word reads Absent on a type that has no empty value. See
  [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#parse-throws-and-tryparse-does-not-on-every-value-type).
- **Breaking: `TikTimeHelper` is gone and `TimeSpan` is no wire type.** The three `Uptime` properties and
  `DhcpServerLease.ExpiresAfter` are `TikDuration`; `48:00:00` reads `2d`, as the API prints it. See
  [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#the-uptimes-and-a-leases-expiry-are-a-tikduration).
- **Breaking: fields the router only reports have no public setter.** `InterfaceVlan.MacAddress` and `L2Mtu`,
  `BridgePort.ExternalFdb`, `DhcpServerLease.SrcMacAddress`, `DhcpServerOption.RawValue`, `BgpPeer.RemoteId`,
  `IpAddress.Dynamic` and `Invalid`, and every property of `SystemRouterboard`, `HotspotActive` and
  `CapsManRegistrationTable`. An assignment fails to compile; it was dropped by `Save` or refused as "unknown
  parameter". See [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#more-fields-the-router-only-reports-are-read-only).
- **Breaking: `InterfaceEthernet.FlowControlAuto` is gone.** It was `[Obsolete(error)]` since 3.x, and RouterOS no
  longer has the field.
- **Breaking: an update of `UserGroup.Policy` denies what it leaves out.** RouterOS changes only the policies a set
  names, so assigning the granted policies kept every other one the group had. The new
  `TikPropertyAttribute.SetKeepsUnnamedMembers` sends the policies the loaded value had and the new one omits, negated;
  an update of a group that was never loaded is refused before anything is sent.
- **`Save`:** setting a loaded field back to Absent sends nothing (it went out as an empty value or an unset); an
  assigned `null` on an entity this connection never loaded unsets the field (it was dropped); and after a partial
  `.proplist` load, a field outside the list that you assign is sent (it was dropped).
- **`TikListMerge`:** `Save`, `SaveAsync` and `Simulate` refuse a menu without the verb they need, and with
  `ValidateWrites` a field the router does not take, before the first command, as `SaveListDifferences` does; a merge
  used to delete rows and then fail. `Save` and `Simulate` return the rows on the router afterwards.
- **Mapper:** `LoadWithDuration` rows are change-tracked, so a `Save` of one sends only what changed (it sent every
  writable field). The sync loads, `Save`, `Delete`, `SaveListDifferences`, `Move` and `MoveToEnd` refuse a `null`
  connection with `ArgumentNullException`. New: `connection.LoadWithCallback<T>(onItem, onError, onDone, filters)`.
- `TikPath.Parent` of a one-segment path is the root `/`; it was the path itself.

### Commands (every transport)

- **Breaking: `CreateRawCommand` extends `ITikRawSentenceConnection`**, the facet `CallCommandSync` is on, not
  `ITikConnection`, where it compiled on REST and WinBox native and threw at run time. A caller holding a plain
  `ITikConnection` gets CS1929 and pattern-matches for the facet.
- **Breaking: `onDone` means success.** `ExecuteWithCallback` and the callback loads call it only when the command ended
  without an error, on every transport; the binary API called it after a trap, the other transports after any error.
  A lost connection ends a monitor in `errorCallback` on the polled transports too. `Cancel()` still ends it in
  `onDone`, and so does your own `Close()`, now on the binary API as well. See
  [Monitors and streaming](Monitors-and-streaming).
- **`ExecuteNonQuery` discards what the command prints**, as ADO.NET does, and throws only for a trap, a lost
  connection or a timeout. The binary API threw `TikCommandUnexpectedResponseException` for any row, after the router
  had run the command (a 29 MB `/system/package/update/download` was reported as failed), and WinBox native refused a
  read verb without sending it.
- **`ExecuteScalar()` with no target** reads a one-field row only; a row of more fields throws
  `TikCommandUnexpectedResponseException` naming them. The binary API threw LINQ's `InvalidOperationException`, and the
  other transports returned whichever field came first — WinBox native answered `/system/identity/print` with the
  RouterOS version. `ExecuteScalar(target)` of a field the row lacks is `TikSentenceException`, or the default for
  `ExecuteScalarOrDefault`, on the binary API as everywhere else.
- **`ExecuteListUntilDone`** honours its timeout on every transport, and the async form runs on every async transport.
  A trap is the classified exception (`TikNoSuchItemException`, …) and a lost connection a `TikCommandFatalException`;
  the aborts of `ExecuteListWithDuration` and the streams carry the trap or the lost connection as `InnerException`.
- **Parameters:** `ExecuteList(fields)` on a command with its own `.proplist` throws `ArgumentException` before
  sending, and the binary API sends one comma-joined `.proplist` word. A `.proplist` added without a format is the
  field list; the binary API sent it as a filter, and the router answered an empty table. An empty parameter name, and
  an unpaired last name in `AddParameterAndValues` / `CreateCommandAndParameters`, throw `ArgumentException` on every
  transport; the unpaired name was dropped without a word.
- **A running command** refuses a second execute and a change of `CommandText` or `Connection` with
  `InvalidOperationException` on every transport, as the binary API did. The `Connection` setter refuses a connection
  the command cannot run on with `ArgumentException` (was `InvalidCastException`) and a `null` with
  `ArgumentNullException`.
- **Binary API:** a `get` answers its value in a row named after `value-name` (or `ret`, the whole row), as every other
  transport does, and a sentence goes out in one write.
- **Ping:** `ToolPing.Time` and the round trips read to the microsecond on every transport. `TikDuration` reads and
  writes a `us` part; the API's `124us` was an unread word, the CLI's `00:00:00.000124` read `0s` on .NET Framework,
  and WinBox native read the wire's microseconds as a bare number.
- **Safe Mode:** over the binary API a router before 7.18 refuses it with the router's `TikNoSuchCommandException`,
  naming the 7.18 floor. WinBox native holds Safe Mode on RouterOS 6 too, and its refused take or release is a
  `TikCommandException`, not an internal exception.

### CLI transports (Telnet, SSH, MAC-Telnet, WinBox CLI)

- **A cancelled read is interrupted with Ctrl-C** under `Cooperative`: it ends at its deadline and the connection stays
  in step. On RouterOS 6 a cancelled read used to wait out the 30 s deadline.
- **A table read asks for `detail`**, as the API prints every field, and falls back where RouterOS refuses the word.
  `/user/ssh-keys` carries its key.
- **Row data is not an error:** a comment reading `no such item` failed the read, and `ExecuteScalarOrDefault`
  returned the default. A `'='` inside a value of `print as-value` on RouterOS 6 (a script's source) no longer fails
  every read of the menu.
- **An `.id` filter on a name matches no row**, as on the API; RouterOS 7.25's CLI resolves the name and answered with
  the row.
- **Verbs:** a verb the library does not list goes out as `:put [/path verb inputs]` with its inputs (it lost them).
  Torch keeps its interface; ping and traceroute read the API's time, without `.id`.
- **Windowed reads:** a window the router refuses falls back to one command; a `/log` or `/file` window whose rows
  rotate out between its `find` and its `print` is no longer refused as incomplete. `/log` over MAC-Telnet reads in
  windows.
- **The console flags join your login options:** `admin+t` goes out as `admin+tc`, not `admin+t+c`, which RouterOS
  read as colour on. MAC-Telnet logs in with a name carrying options; it was refused as "incorrect username or
  password".
- **A session the router ends is reported at once, as a closed connection.** `/quit` on MAC-Telnet and WinBox CLI
  waited out the 30 s receive deadline; a Telnet or SSH read cut off says the router closed the connection, not
  "did not finish answering within 30000 ms"; SSH throws `TikConnectionReceiveTimeoutException` instead of a bare
  `ObjectDisposedException`. The next command is refused before it is written.
- **WinBox CLI:** a Safe Mode close ends when the router closes the terminal, about 300–450 ms sooner.

### WinBox native

- **A print carries the fields the API's print has**, on RouterOS 6 and 7: a window's record was decoded with the
  keys of every window on its handler (`/ip/settings` reported 79 fields the API does not print), and
  nonpublic slots, unset defaults and status tabs are left out. A field renamed between RouterOS versions is read and
  filtered under this router's spelling.
- **Writes refuse what the API refuses:** a field with no M2 key, or one the window marks read-only, throws
  `TikCommandTrapException` "unknown parameter" (one was refused before sending, the other answered success and sent
  nothing); a value that is not IPv4 on an IPv4 field, and an enum word on a numeric key, are refused instead of
  writing an empty field. See
  [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#winbox-native-a-write-naming-a-field-the-window-lacks-throws-tikcommandtrapexception).
- **Fields:** `/interface/bridge` `admin-mac` writes and reads (it sent `auto-mac=yes`); a MAC like `2:3:4:5:6:7` is
  `02:03:04:05:06:07` (it went out as three bytes); `/user` passwords are set on add and change; `/tool/ping` takes
  `address=`; the CAPsMAN chain lists write; an empty MAC reads `""`.
- **Monitors:** `ExecuteListUntilDone` reads a never-ending monitor until its timeout (it returned the first pass), and
  the callback monitor ends after its `duration=`.
- A move to a destination name no row has is `TikNoSuchItemException`; an interface-subtype add through
  `ExecuteNonQuery` carries its type; `/ppp/aaa` and `/user/aaa` resolve on RouterOS 7.25.

### MAC layer, RoMON and discovery

- **A MAC-layer session takes only its own packets.** A datagram of another session on the segment was appended and
  acknowledged, and its end closed a MAC-Telnet session; WinBox over MAC now sees the router ending the session.
- **WinBox frames are checked against their HMAC**; a corrupted frame that padded correctly decrypted to garbage.
- **RoMON:** a relay open cancelled while the agent connects to the target no longer leaves a session on the target;
  a RouterOS 7.25.0 agent's SSH refusal of a 6.x target is quoted; an agent given by MAC alone is named by its MAC.
- **MNDP:** `Discover` returns one result per MAC, so routers sharing an IP are each returned, and `FindMacByHost`
  answers `null` when two routers announce the host's IP.
- **Connection string:** `routerMac` with `romon.host` is refused, and an overflowing timeout is an
  `ArgumentException`. `DescribeMenu` no longer remembers a failed ask until reconnect.

### tik4net.testing, analyzers, MCP

- **Breaking, for tests: `TikFakeCommand` behaves as the binary API's command.** A read's unformatted parameter is a
  filter, an empty or doubled answer throws what a transport throws, a registered trap throws the classified exception
  (`TikNoSuchItemException`), `Cancel()` ends in `onDone`, `WithValue` converts to the field's type, and the fake
  declares `RawCommand`. See [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#test-doubles).
- **Analyzers:** TIK002 covers `TikNegatableValue<T>`; TIK001 reports a `null` literal against a struct wrapper and
  covers `TikValueList<T>`; TIK003 reads an array or collection initializer passed whole.
- **tik4net.mcp:** `add` answers `[{"ret": "<id>"}]`, `mikrotik_call` honours the client's cancellation, and a second
  byte trace while one runs is refused.
- Every number and message is formatted with the invariant culture, and every integer the library parses is read
  that way.

## 5.0.0-alpha3 (2026-10)

Coming from `5.0.0-alpha2`? The entries marked **Breaking** are what to change; the
[upgrade prompt](Upgrading-from-4.x-to-5.0-with-an-AI-agent#the-prompt) has them as a task list (its section
*Already on a 5.0 prerelease?*).

- **MAC-Telnet:** an answer other than a read is refused with `TikConnectionResponseIncompleteException` for packet
  loss only when it is at least 32 KiB and crossed three or more wide gaps in the datagram stream. RouterOS drops
  output only past about 70 KB of an answer, but one lost datagram early in a few-kilobyte answer could score three, so
  a complete answer — a write the router had run — was reported as failed.
- **Telnet and SSH:** a login whose shell prompt did not arrive in time says so: the `TikConnectionLoginException` reads
  "the shell prompt did not arrive within N ms …; the router had sent: '…'". It read "RouterOS CLI login failed", as
  for wrong credentials; a refusal keeps that wording.
- **Binary API:** a login the router resets mid-handshake is retried by the connection itself, so a direct `Open` /
  `OpenAsync` of an `Api` or `ApiSsl` connection rides it out; only `TikConnectionSetup.Create` and `CreateAsync` did.
  See [API connection](API-connection#login).
- **Binary API:** a closed `Api` / `ApiSsl` connection can be opened again. A second `Open` on the same object failed
  at once with `TikConnectionLoginException: Cannot log in. connection closed by the client`; every other transport
  already reopened.
- **Breaking: `CliConnectionBase` cannot be derived outside tik4net.** Its constructor and subclass members are
  `private protected`, and `SafeModeTake`, `SafeModeRelease` and `SafeModeUnroll` are not `virtual`. A transport of your
  own derives from `TikCommandConnectionBase` ([Writing your own transport](Writing-your-own-transport)).
- **"… connection is not open."** is one message on every transport, naming it (`"API connection is not open."`,
  `"MAC-Telnet connection is not open."`); some said only `"Connection is not open."`.
- **Monitors:** an error that is not a router trap reports its type and inner exceptions (`"IOException: …"`) on the
  terminal transports, REST and WinBox native, where some gave only the bare message.
- **MAC-Telnet:** the new login after the router drops an idle session is retried like the first one, so the ~1 % of
  correct logins RouterOS refuses no longer fails a read that follows an idle period.
- **SSH:** a command line ends with one Enter (`\r`), as on MAC-Telnet and WinBox CLI; it ended with CR LF, which the
  router's PTY reads as two, and RouterOS 6.49 then repainted the prompt after the answer. A read over SSH, and one over
  WinBox CLI, now ends by the rule Telnet and MAC-Telnet use: the command's echo, then a prompt that stays last for the
  settle window. SSH could end a read in mid-echo on RouterOS 6.49.
- **`DebugEnabled`** starts as `Debugger.IsAttached` on every transport, as documented. It started `false` on the
  terminal transports and WinBox native.
- **Terminal transports:** an 8-bit CSI (`U+009B`) is stripped from the output like `ESC [`.
- **SSH:** a `Close()` in Safe Mode answers `/quit`'s question with one Enter and `y`, so the changes are unrolled as
  promised, and waits for the router to end the session (up to 3 s), as Telnet does. **Telnet:** a read on a session
  the router has closed ends at once instead of at the receive timeout.
- **`ConnectTimeout` of zero or less** means no bound of its own on every transport: the OS bounds the TCP connect,
  and `ReceiveTimeout` the TLS handshake, the login and REST's open probe. It made the API, Telnet, SSH and WinBox
  fail at once, and left REST's probe unbounded. See [Connecting to a router](Connecting-to-a-router#options).
- **Breaking: an add without its `.id` throws `TikAddIdNotReadException` on every transport.** Over REST, WinBox
  native and the binary API it was a `TikCommandEmptyResponseException` from `ExecuteScalar`, and
  `ExecuteScalarOrDefault` returned the default; it throws there too now, since the row is on the router either way. A
  transport of your own whose `RunAdd` returns no id gets the same exception. See
  [Exception handling](Exception-handling#an-add-whose-id-was-lost).
- **Breaking: Safe Mode means the same on every transport.** Over the binary API a take while held, and a release or
  unroll while nothing is held, send nothing (the router did nothing for them either). WinBox native's
  `SafeModeUnroll()` closes the connection, which rolls back, instead of throwing `NotSupportedException`. See
  [Safe Mode](Safe-Mode#transport-support).
- **Breaking: one open-failure taxonomy.** A failed open is a `SocketException` (nothing answered), a
  `TikConnectionLoginException` or its kin (the router refused, or answered the login with silence), or a
  `TikConnectionProtocolMismatchException` / `TikConnectionSSLErrorException` (another protocol answered); anything
  else is a `TikConnectionLoginException` wrapping it, on every transport. REST threw `IOException` for a refused port
  and an unanswered probe; it now throws the `SocketException` and `TikConnectionLoginNoAnswerException`. The binary
  API let other login failures (a receive timeout, a reset) escape as themselves. See
  [Exception handling](Exception-handling#hierarchy).
- **Terminal transports:** no VT100 reply is sent while RouterOS's change-password prompt is on screen, on Telnet,
  SSH, MAC-Telnet and WinBox CLI alike (only WinBox CLI held them back). Nothing changes in a normal login.
- **WinBox CLI:** a direct login asks for a console without colours (`user+c`), as Telnet, SSH and MAC-Telnet do, so
  RouterOS no longer repaints every prompt and keystroke in colour: about a sixth of the terminal traffic on RouterOS 6.49.
- **`TikConnectionSetup.SupportsRomon`** answers without creating a connection, so `SupportsRomon(TikConnectionType.Ssh)`
  is `true` before `tik4net.ssh` is registered (it threw `NotImplementedException`); an undeclared value throws
  `ArgumentOutOfRangeException`. **Debug output** names each transport (`Telnet>>`, `MAC-Telnet>>`, `WinBox native>>`)
  where the terminal transports all wrote `CLI>>` and WinBox native `WBX>>`.
- **Breaking: `WinboxNativeMacConnection.DefaultPort` is 20561**, the MAC layer's UDP port; it read the inherited TCP
  8291. **A transport of your own** need not write `Open(host, user, password)` and its async twin any more: the base
  opens a built-in transport on its default port and throws `NotSupportedException` for one without (see
  [Writing your own transport](Writing-your-own-transport#the-shape)).
- **Breaking: WinBox native's session mappings are on `ITikWinboxNativeConnection`.** `PathAlias`, `PathOverride`
  and `FieldOverride` are interface members, and the `configure` callback of `CreateWinboxNativeConnection(Async)` /
  `CreateWinboxNativeMacConnection(Async)` takes the interface. Lambdas compile unchanged; a method group typed to the
  concrete class does not. `TikFakeConnection` records the three mappings.
- **Breaking: `TikCommandConnectionBase.TransportDiagnostic` is removed.** Nothing invoked it; `TikWireTrace` is the
  transport-level trace.
- **Breaking, for a transport of your own:** `TikCommandConnectionBase`'s lock is the `protected CommandLock`
  property; it was the field `_cmdLock`.
- **A transport of your own:** a read with `.proplist` returns only the listed fields, whatever `RunPrint` returns —
  the base trims the rows, as it already did for REST, WinBox native and the terminal transports.

## 5.0.0-alpha2 (2026-10)

Coming from `5.0.0-alpha`? The entries marked **Breaking** are what to change; the
[upgrade prompt](Upgrading-from-4.x-to-5.0-with-an-AI-agent#the-prompt) has them as a task list (its section
*Already on a 5.0 prerelease?*).

- **Breaking: a `!` is part of the property's type, never of a value.** A matcher RouterOS negates as a whole is a
  **`TikNegatableField<T>`** (new) instead of a `TikField<T>` marked `Negatable = true`: the firewall, bridge-filter,
  walled-garden and proxy-access matchers. Its `!` reads as `IsNegated`; `TikNegatableField<T>.Not(value)` writes one,
  and a string in the router's spelling is the same value (`rule.SrcAddress = "!10.0.0.0/8"` is `Not("10.0.0.0/8")`).
  A list whose members the router negates one by one has **`TikNegatableValue<T>`** (new) items instead of
  `NegatableMembers = true`: `TcpFlags`, `Hotspot` and `SystemLogging.Topics` are
  `TikValueList<TikNegatableValue<…>>`, a negated member is `TikNegatableValue<T>.Not(x)` (`"!debug"` for a string
  member). `TikValue<T>` loses `Not`, `IsNegated` and `WithoutNegation`, `TikValueList<T>` loses `HasNegatedItems`,
  and `TikValue<T>.FromWire` moves to `TikField<T>.FromWire` for a field. A negation where the router takes none no
  longer compiles. `TikValueList<T>.Not(…)` builds a negated list field, `TikNegatableField<T>.Parse` reads a list
  (`"!,syn,!ack"`), a negated `tcp-flags` list displays as the router spells it (`!,syn`, not `!syn`), and on a plain
  list a `!` is part of the item in `TikValueList<T>.Parse` as it is on a load. In JSON a negated member is its
  spelling (`"!ack"`). TIK003's fix now splits a constant that holds a `!`. See
  [TikField](Value-lists-and-negated-matchers#negated-matchers).
- **Breaking: a refused API login is a `TikConnectionLoginRefusedException`.** A user whose group lacks the `api`
  policy now gets it (`RouterMessage`
  `std failure: not allowed (9)`) from `Create` over `Api`/`ApiSsl`, like every other transport, instead of a
  `TikCommandTrapException`. Every `!trap` answering `/login` maps this way.
- **Breaking: a `TikValueList<T>` item containing `,` is refused** — `new TikValueList<string>("a,b")`, `With("c,d")` and an item
  built with `TikNegatableValue<T>.Not` / `TikValue<T>.FromWire` throw `ArgumentException`. The router separates items with `,`, so such an
  item was sent as two and never equalled the list a load returns: a merge updated the row on every run. Text that
  holds several values goes through `TikValueList<T>.Parse`.
- **Analyzer TIK003** (new) warns about a constant list item containing `,`, with a fix that passes one argument per
  item.
- **RoMON over WinBox-MAC:** a relay open the agent did not answer in time reported "RoMON is not enabled on the agent";
  it is now a `TikConnectionReceiveTimeoutException` naming the step.
- **MNDP discovery:** two `MndpHelper.Discover` calls at once no longer fail (the second threw
  `AddressAlreadyInUse`); a discovery no longer depends on the thread pool (with the pool busy it found nothing or never
  returned); a packet on port 5678 that is not a whole announcement is skipped instead of ending the discovery; and
  `stopWhenFirstFound` returns at the first answer rather than at the next one-second step. See [MNDP](MNDP).
- **Safe Mode over a terminal transport:** a take refused because another session holds Safe Mode now reports at once
  (it waited 30 s, long enough for RouterOS to log an idle MAC-Telnet console out). The RouterOS 6 wording of that
  question is recognised and declined. A `Close()` in Safe Mode over Telnet, MAC-Telnet or WinBox CLI waits for the
  router to end the session (up to 3 s): closing at once could leave a RouterOS 6.49 console unable to serve new logins
  until a reboot. See [Safe Mode](Safe-Mode).
- **MAC-Telnet login:** a login the router ended with nothing on screen ("the router closed the session during
  login.") is retried like a refusal. It is one: RouterOS sends its refusal as a single datagram it never resends,
  and ends the session 1–4 ms later, so a lost refusal looked like an unexplained closure and failed the open.
- **WinBox over TCP:** a connection the router closes or resets before sending anything — how RouterOS refuses one
  over its limit of 100 WinBox/Dude sessions — is retried three times (after 1, 2 and 4 s) and, if the router still
  refuses, says so, instead of "Connection closed unexpectedly". See
  [The WinBox channel](WinBox-CLI-connection#the-winbox-channel).
- **RoMON over WinBox:** a relay link the agent opened but that never answers is detected at open (5 s) and retried on
  a new link, three times, before `TikRomonRelayException` with `TargetDidNotRespond`. A login name with options
  (`user+r`) logs in. See [RoMON connection](RoMON-connection#when-it-fails).
- **RoMON over SSH, Telnet and MAC-Telnet:** the agent closing the session is the relay's end
  (`TikRomonRelayEndedException`) instead of a receive timeout.
- **API login:** a login the router resets mid-handshake is opened again on a new connection by `TikConnectionSetup`
  (3 attempts); an orderly hang-up is still reported as a protocol mismatch.
- **Polled monitors, listens and the torch loop** skip a poll the router answers as incomplete (a MAC-Telnet backlog)
  and fail only after 3 in a row.
- **WinBox terminal open:** a burst of logout pushes (RouterOS sends three to every WinBox session whenever a RoMON relay
  ends) no longer makes the terminal open fail.

## 5.0.0-alpha (2026-10)

The first 5.0 prerelease. There is no 4.1: the changes planned
after 4.0 are too many for a minor version, so they ship as 5.0. Fixes for 4.0 continue as 4.0.x.

### Reading entities across RouterOS versions

- **A word an enum does not know no longer fails the whole read.** On the built-in entities the property reads
  `Unparsed` and keeps the word (see [the entity value model](#the-entity-value-model)). A custom entity with a plain
  enum property can mark a member `[TikEnumUnknown]` (new): the property reads as that member and the router's word
  is kept — `entity.GetUnknownWord(nameof(...))`. A save writes that word back unchanged; an `Unknown` you assign
  yourself throws. See [Entity value types](Entity-value-types#enums).
- **A `string?` field the router did not print reads `null`, not `""`** — a field another RouterOS version does
  not have, or one a CLI print leaves out. A declared `DefaultValue` still fills in. Check for `null` where you
  used a string property directly (`Interface.DefaultName` is `null` on a bridge). An entity saved without being
  loaded no longer sends an empty value for every string nobody set.
- **A field RouterOS renamed reads on both versions:** `TikPropertyAttribute.AlternateNames`.
  `IpService.Address` reads `address` (RouterOS 6) or `available-from` (7); `ToolEmail.Server` reads `server`
  or `address`. A loaded entity saves under the name its router printed.
- **A loaded singleton saves only what changed**, like every other entity. It sent every writable field,
  including the defaults filled in for fields the router lacks, which RouterOS 6 refused.
- **`OvpnServer` is a list entity** (`/interface/ovpn-server/server` holds several named servers on current
  RouterOS 7): it has `Id` and `Inactive`, and is added, saved and deleted like any list. Read it with `LoadAll`,
  not `LoadSingle`. On RouterOS 6 the menu is one unnamed server, which `LoadAll` reads as one row that cannot be
  saved through this entity.
- **`FirewallMangle` maps every matcher** the filter and raw rules have (ports, connection state, TCP flags, address
  types, interface lists, …) and the action fields (`NewConnectionMark`, `NewRoutingMark`, `NewDscp`, `NewMss`,
  `NewTtl`, `SniffTarget`, …), plus `Realm` and `ConnectionNatState`; WinBox native reads and writes them all.
- **`FirewallFilter` maps every matcher the router takes**: `ConnectionNatState`, `Realm`, `InInterfaceList`,
  `OutInterfaceList`, `InBridgePortList`, `OutBridgePortList`, `Priority`, `Tos`, `TlsHost`, `IpsecPolicy` and `Log`.
  `FirewallRaw`'s bridge ports, bridge-port lists, `Limit` and `PacketMark` take a `!` (`TikValue<string>.Not(…)`).
- `tik4net.testing`: `TikFakeConnection.WithEntities` leaves a `null` field out of the row instead of printing
  it empty, as a router does.

### The entity value model

- **`TikField<T>`** (new): a property type that says whether the router printed the field (`Absent` / `Present` /
  `Unparsed`) and keeps a value its type cannot hold. A read never fails on a value from another RouterOS
  version, and a save never sends a value you did not set. See
  [Custom entities](High-level-API-custom-entities#custom-entities).
  `GetValueOrDefault()` reads as on `Nullable<T>`, so `bool d = addr.Disabled.GetValueOrDefault();` compiles unchanged.
- **`TikValueList<T>`** (new): an immutable list of `TikValue<T>` for a field that holds several values, compared
  without regard to order; `TikValueList<T>.Parse("syn,!ack")` reads the router's spelling; `TikPortRange` is a
  port-list item and `TikNumberRange` a number-list item (`vlan-ids`, netwatch `http-codes`). `NegatableMembers` marks a list whose members carry
  their own `!`; `SetKeepsUnnamedHalf` and the `StructuredWrites` capability guard the one text write RouterOS merges
  (`tcp-flags`). See [TikField](Value-lists-and-negated-matchers#value-lists-tikvaluelistt).
- **`TikValue<T>`** (new): one value as the router spells it, the value or the router's word, with its own `!`. A
  `TikField<T>` holds one; `TikValue<T>.Not(value)` and `TikValue<T>.FromWire(word)` write a negated value and a word
  the type lacks. See [TikField](Value-lists-and-negated-matchers#one-list-item-tikvaluet).
- **Breaking: every built-in entity property except `.id` is a `TikField<T?>`.** Reading a value takes `.Value` (or
  `GetValueOrDefault()` / `ValueOrDefault(x)`); a literal assigned to a duration or rate property needs a cast
  (`(TikDuration)"1m"`). Enums have no `Unknown` member any more — an unknown word reads `Unparsed`. `DefaultValue` on
  the built-in entities documents the router's default (corrected against the router) and no longer fills a read or
  decides what an add sends; an add sends what you assigned. See [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0).
- Merge: a field may have its own rule, `Field(x => x.Foo, (expected, current) => …)`; `IfAbsent` keeps the router's
  value where the expected row lacks the field, `IfPrintedIn` leaves rows alone where the field does not apply
  (mangle `passthrough` on a `jump`). See [TikListMerge](TikListMerge).
- **`TikPropertyAttribute.WinboxLabel`** (new): a field's WinBox label, which the `WinboxNative` transport resolves in
  the router's own catalog before its name heuristic (a label the version lacks is ignored). Sent only to connections
  declaring the new **`FieldLabels`** capability. The built-in entities carry labels generated from the catalog. See [Custom entities](High-level-API-custom-entities).
- `EnsureStrict()` / `EnsureAllStrict()` throw, naming the fields, when a load met a value it could not read (or, on
  request, a field the row lacked); `GetValueReport()` lists every field's state. `TikField<T>` serializes with
  System.Text.Json.
- **Breaking: dates are `TikField<DateTime?>`** — the scheduler's start date, the clock's date, and the certificate,
  file, build, user login, script, netwatch and log timestamps (were `string`, spelled per RouterOS version). They read
  both spellings, and a date is written `nov/21/2026`, the one spelling 6.x and 7.x both accept. `TikDateTimeHelper.ToTikValue`
  (new) gives that spelling. See [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0#dates-are-a-datetime).
- **A new entity holds no value.** Six entities (`BridgePort`, `WirelessAccessList`, `HotspotUser`, `IpAccounting`,
  `IpDhcpClient`, `IpDhcpServer`) set some router defaults in their constructors. Those values were then sent on add
  and read back on a loaded row the router had not printed. Constructors set nothing now; the defaults stay
  documented in `DefaultValue`.

### Reaching a router through RoMON

- **Connections through a RoMON agent (new).** Set `TikConnectionSetup.RomonAgentSetup` to a
  `TikRomonAgentSetup` and address the target with `TikRouterAddress.FromRomonId(...)`. The connection logs in to
  the agent over `Telnet`, `Ssh` or `MacTelnet`, runs `/tool romon ssh` there, and continues on the target: reads,
  writes, monitors, polled `listen`, Safe Mode, Tab-completion and the O/R mapper all run on the target.
  `GetRomonConnectionInfo()` describes the route. A connection that logs in to the agent but cannot continue into
  the target throws `TikRomonRelayException` (its `Reason` says why). A relay that ends under an open connection
  (the target logged out, rebooted or left the overlay) throws `TikRomonRelayEndedException` and closes the
  connection, so nothing ever runs on the agent. See [RoMON connection](RoMON-connection).
- **RoMON discover and ping (new):** `ToolRomonDiscover` with `connection.RomonDiscover(seconds)` (each neighbour
  once), `ToolRomonPing` with `connection.RomonPing(id, count)`, and `ToolRomon.CurrentId`, on every transport.

### Ordered lists

- **`TikListMerge` and `SaveListDifferences` reorder with the fewest moves.** Rows already in order stay put and
  every other row moves once. A new row is created in its place (`place-before=`) instead of appended and moved.
  Nothing is placed after the list's last row, so a filtered part of a table is never read in full to find what
  follows it. Dynamic rows (the fasttrack counter rule) are never deleted, moved or used as an anchor.
- **Async list writers (new):** `TikListMerge.SaveAsync`, and `SaveListDifferencesAsync`, `DeleteAllAsync`,
  `MoveAsync` and `MoveToEndAsync` on the connection. There is no transaction: deletes go first, then updates,
  then moves and creates. The token is checked between commands, the first error propagates, and a reload and
  second run finish the job. See [TikListMerge](TikListMerge).

### New entities

- `RadiusIncoming` (`/radius/incoming`): the singleton that accepts RADIUS Disconnect and CoA requests (`accept`,
  `port`, and `vrf` on 7.x).

### Behaviour changes

- **A refused or unreachable port throws `SocketException`**, on `Telnet`, `Ssh`, `WinboxCli` and `WinboxNative`
  as on the binary API, instead of `TikConnectionLoginException` ("Cannot log in"). An SSH connect timeout is
  `SocketException` (`TimedOut`). `Rest` keeps its documented `IOException`.
- **CLI completion: an inline completion yields no tokens.** Where RouterOS completes a unique word, or the prefix
  every candidate shares, in place instead of listing, `CompleteCli` returns nothing and `CompleteCliRaw` returns
  the completed line. It used to return the terminal's echo as tokens.
- **CLI transports: a read the router refuses with a parse error throws `TikCommandTrapException`** carrying the
  router's message. It used to be reported as an incomplete read to retry, which could never succeed.

### Fixes

- WinBox native on RouterOS 6: `/ip/route` reads `gateway-status`, `/routing/ospf/instance` reads `state`,
  `/system/package` reads `bundle` as the package's name, and an IPv6-only `/ip/neighbor` reads its `address`, as
  the API prints them. A route's `scope`, `target-scope`, `routing-mark` and `vrf-interface` stay absent there: 6.x
  sends them only on a per-row read, which native does not make.
- WinBox native: a disabled `/routing/ospf/instance` on RouterOS 7 read as `invalid`; it reads `inactive`, as the API
  prints it.
- WinBox native: an `add`, `remove` or `move` on a menu without that verb (RouterOS 6's single
  `/interface/ovpn-server/server`) threw a generic `TikCommandTrapException`; it throws `TikNoSuchCommandException`, as
  the binary API does.

- WinBox native: a date write (scheduler `start-date`, clock `date`) went out as text, which the router answered OK to
  and ignored; it is sent as the epoch seconds the router stores. On RouterOS 6.x, certificate, file, log and netwatch
  timestamps read as raw second counts; they read as dates.

- **Clearing a comment works on every menu.** Setting a loaded `Comment` to `null` sent an `unset`, which menus such
  as `/interface` do not have (`no such command (unset)`); it now sends `comment=""`, which every menu accepts and
  which reads back as no comment.
- **WinBox native reads what the API prints in four more places.** A WireGuard interface no longer reports its
  public key as `mac-address` (nor a GRE/IPIP tunnel `0`); a mangle rule with no `action` no longer reports
  `passthrough`; and values keep the router's case — SNMP `MD5`/`SHA1`/`AES`/`DES`, certificate
  `subject-alt-name` `IP:…`, traffic-flow `cache-entries` `1M` (read `md5`, `ip:…`, `1m`).
- **Firewall `limit`, `dst-limit`, `tos` and `ipsec-policy` read and write on WinBox native as the API prints
  them.** Native read each WinBox box as a field of its own (`limit=20/min`, `burst=7`, `mode=bit`; `tos=0xbc`,
  `tos-mask=0xf0`; `ipsec-policy=out:none`), lost a negated limit's `!`, and refused to write any of the four; it now
  reports `limit=!20/1m,7:bit`, `dst-limit=30,5,dst-address/1m`, `tos=0xBC/0xF0` and `ipsec-policy=out,none` on
  filter, raw and mangle. The CLI transports spell out the rate the terminal abbreviates (`limit=1M,5:bit` reads
  `1000000,5:bit`).
- **WinBox native leaves out the fields a row's settings switch off**, as the API does: a hotspot profile with
  RADIUS off reports no `radius-*` field (nor `trial-*` / `mac-auth-*` without those login methods), an ethernet port
  with auto-negotiation on no `speed`, and a remote logging action its `syslog-*` / `cef-*` fields only in that
  `remote-log-format`.
- **WinBox native reads and writes more values in the router's own words.** Bonding `mode=802.3ad` and hotspot
  `nas-port-type=wireless-802.11` keep their point (read `8023ad`, `wireless-80211`); ethernet link modes keep their
  case (`100M-baseT-full`, `2.5G-baseX`, read `100m-baset-full`); a remote logging action reports
  `remote-log-format=syslog`, `syslog-time-format` and `add-topics-string` (read `bsd-syslog`, `timestamp-format`,
  `add-topics`); a hotspot user profile reports `rate-limit` (read `rate-limit-(rx/tx)`).
- **WinBox native reports an enslaved interface's `type`** (a bridge port, a bonding slave), named by its type id
  from the other interfaces of the same type. It was missing before; a type no other interface has is still left
  out rather than guessed.
- **A row without a comment reads the same on every transport.** WinBox native, and the CLI transports on
  RouterOS 6, delivered an empty `comment` where the API leaves it out; a `Comment` read `""` there and `null` over
  the API. RouterOS has no empty comment (`comment=""` clears it), so it now reads `null` everywhere.
- **`QueueType.Default` and `BgpInstance.Default` have a private setter.** They are router flags that no `set`
  takes (see 4.0.2 for the read fix).
- **A route's origin flag reads the same over the CLI transports on RouterOS 6 as over the API.** The API names
  only the origin a route has (`connect` on a connected route, `static` on a static one). The CLI transports gave
  every route an explicit `false` for the others, and now leave them out as the API does.
- **`DhcpServerLease.LeaseTime` is a `TikDuration`**, as the server's `LeaseTime` is (it was a `TimeSpan`). Both
  read the API's `1d2h` and the CLI's `1d02:00:00` as one value.
- **A filtered read over the CLI transports is paged like any other.** A read with a filter went out as one
  command however large its answer, which is the shape a MAC-layer transport receives short: 1623 matching mangle
  rules were refused as 1223 read. The filter now goes into each window's `find`, so the windows cover the
  matching rows only.
- **WinBox native reaches RouterOS 6.** It reads the 6.x catalog and finds the windows that moved or were renamed
  there (CAPsMAN, wireless, BGP, accounting, NTP, the wireless and CAP interface lists). It also reads fields under
  their older labels and the keys 6.x sends without declaring them, and uses each window's own read and write
  commands. Dates are still spelled the 7.x way. A mangle rule's `route-dst` is read and written on 6.x as well,
  where WinBox labels it like the rule's `dst-address`. The OSPF instance, NTP client, accounting and BGP
  instance fields read under the API's names, and the OpenVPN ciphers, ethernet `advertise` modes and the simple
  queue's `0/0` limits read as RouterOS spells them.
- **WinBox native runs `/system/reboot` and `/system/shutdown`**, the two actions of the system handler, picked
  by the path's last segment.
- **MAC-Telnet no longer stalls on RouterOS 6.** It now logs in without console colours, as the other terminal
  transports do. RouterOS 6 echoes every typed character by redrawing the whole line, and in colour that echo
  overloaded the router's MAC-Telnet server until reads timed out after 30 s.
- **Paged CLI reads of `/system/package` and `/ip/ipsec/policy` on RouterOS 6** come back with their ids. The
  router leaves `.id` out of a paged print of these menus, so the MAC transports read the 13 packages as one
  row; such a window is now read one id at a time.
- **`CompleteCli` lists a shared prefix on RouterOS 6.** Asked with `frame-types=admit-`, RouterOS 6 lists the
  candidates only on a second Tab; `CompleteCli` returned nothing there and now sends that Tab.
- **`/routing/bgp/advertisements` reads over the CLI transports on RouterOS 6.** Its `print` there takes no
  `as-value`, and the read failed as "incomplete"; it now reads the router's table, with each row's `.id`, and a
  refusal of this kind is reported in the router's own words. The table cuts a long peer name (`lab-b...`); such a
  cut value reads as absent rather than as the name, in every table the CLI transports read.

### tik4net.mcp

- `mikrotik_call` and `mikrotik_cli_complete` reach a router through a RoMON agent (`romonAgentHost`,
  `romonAgentUsername`, `romonAgentPassword`, `romonAgentPort`); `mikrotik_romon_discover` lists the ids an agent
  can reach.
- `allowInvalidCertificate` accepts a router's self-signed certificate on `ApiSsl` and `RestSsl`.
- `connectionString` names the whole connection as one `TikConnectionSetup.FromConnectionString` string — transport,
  router, credentials and a RoMON agent — on `mikrotik_call`, `mikrotik_cli_complete` and `mikrotik_romon_discover`;
  `host`, `username` and `password` are optional when it is given.

5.0 also carries every 4.0.x fix below.

## 4.0.4 (2026-11-08)

Fixes on the 4.0 release train.

- **Streaming reads:** a lost connection ends `ExecuteListUntilDoneAsync` and `ExecuteListWithDurationAsync` with
  `TikCommandAbortException`, carrying the router's `!fatal` message, after the rows already delivered. The stream
  ended as if complete, and a duration read as if its time had run out.
- **Binary API:** a `!fatal` the router sends untagged or on another tag (its answer to `/quit`, for one) ends every
  command in flight with the router's reason. A tagged command reported the EOF that followed instead,
  "connection lost: TikEofException".
- **Binary API:** a command that gave up on a receive timeout no longer leaves its tag open. The router's late answer
  to it is dropped and counted in the next timeout's report; it was reported as a reply the client had failed to pair.
- **Binary API:** a word length of 2³¹ bytes or more is refused with an `IOException` naming it; it was read as
  negative and failed with an `ArgumentOutOfRangeException` from the buffer pool.
- **MAC-Telnet:** a timed receive waits for a datagram before reading it. On Windows a UDP receive that times out
  loses a datagram arriving at that moment, which the router then had to resend, or a lost acknowledgement or session
  end cost a timeout.
- **CLI transports (RouterOS 7.25):** a filter on `.id` whose value is not an id (`*` and hex digits), such as `LoadById` given a name, matches no row, as on the binary API.
  RouterOS 7.25's CLI resolves a name there, so the read returned the named row.
- `TikCommandTrapException.Code` is `"-1"`, never `null`, when the exception is built from a message alone.

Tested on RouterOS 7.25.1. Known there: WinBox native (experimental on 4.0) reports `/ppp/aaa` and `/user/aaa` as not mapped,
because 7.25 retitled their windows; 5.0 maps them.

## 4.0.3 (2026-10-24)

Fixes on the 4.0 release train.

- **MAC-Telnet:** the new login after the router drops an idle session is retried like the first one, so the ~1 % of
  correct logins RouterOS refuses no longer fails a read that follows an idle period.
- **SSH:** a command line ends with one Enter (`\r`), as on MAC-Telnet and WinBox CLI; it ended with CR LF, which the
  router's PTY reads as two, and RouterOS 6.49 then repainted the prompt after the answer. A read now ends by the rule
  Telnet, MAC-Telnet and WinBox CLI use: the command's echo, then a prompt on a line of its own that stays last for the
  settle window. SSH could end a read in mid-echo on RouterOS 6.49.
- **Binary API:** a closed `Api` / `ApiSsl` connection can be opened again. A second `Open` on the same object failed
  at once with `TikConnectionLoginException: Cannot log in. connection closed by the client`, and a session presumed
  dead refused the next session's login; every other transport already reopened.
- **Telnet and SSH:** a login whose shell prompt did not arrive in time says so: the `TikConnectionLoginException` reads
  "the shell prompt did not arrive within N ms …; the router had sent: '…'". It read "RouterOS CLI login failed", as
  for wrong credentials; a refusal keeps that wording.
- **MAC-Telnet:** an answer that ends at a prompt is refused for packet loss with
  `TikConnectionResponseIncompleteException` only when it is at least 32 KiB long and crossed three or more wide gaps
  in the datagram stream. RouterOS drops part of its own output only past about 70 KB of an answer, and a single early
  lost datagram scores a complete short answer as many gaps as a broken one, so a write the router had run was
  reported as failed.

## 4.0.2 (2026-10-05)

Fixes on the 4.0 release train.

- **CLI transports read secrets.** RouterOS 7 leaves a sensitive field out of a terminal `print`, so `Telnet`,
  `Ssh`, `MacTelnet`, `WinboxCli` and `WinboxCliMac` read every password, pre-shared key and RADIUS or IPsec secret
  as `null` where the API returned it. An entity with a sensitive property
  (`[TikProperty(…, IsSensitive = true)]`, now on 46 shipped properties) is read with `show-sensitive`; RouterOS 6,
  which has no such word, is read as before.
- **Saving a loaded `SystemClock` no longer sets the router's clock back.** A loaded singleton sent every
  writable field on save — the time and date it was loaded with included. **A loaded singleton now saves only
  what changed**, like every other entity; under `FullUpdate` a field the router changes by itself (`ChangesOnItsOwn`,
  the clock's `time` and `date`) is compared against the load rather than against a fresh read.
- **`ToolPing` (and other one-shot monitors) work on RouterOS 6 over the CLI transports.** RouterOS 6 has no
  `as-value` on `/ping` or `/tool traceroute` and refused the read; the plain command's table is read instead.
- **CLI transports read the flag fields on RouterOS before 7.20.** There `print as-value` leaves out every flag,
  so `Telnet`, `Ssh`, `MacTelnet`, `WinboxCli` and `WinboxCliMac` read `Disabled`, `Running`, `Dynamic`, `Active`,
  `Invalid`, … as `false` — an interface that was up read as not running. The mapper now names an entity's flags to
  the CLI transports (`TikSpecialProperties.CliFlags`), which read them by name on such a router: one more print per
  read, or on RouterOS 6, which has no `proplist=`, the ids each flag is set on. On 7.20 and later nothing extra is
  sent. A low-level print without the marker still gets only what the router prints. Also for those versions: a
  row id read over the CLI is spelled as the API spells it (`*5A0`, not `*5a0`), so it matches the same row read
  over another transport, and a `where` value containing a dot is quoted (a bare IPv4 was refused on an
  address:port field).
- **Safe Mode over the CLI transports on RouterOS 6.** A granted take threw "already held by another session":
  the check matched the success message `[Safe Mode taken]`, which RouterOS 6 prints. Closing a terminal
  connection that holds Safe Mode now unrolls at once: RouterOS answers `/quit` there with "Quitting will unroll
  changes. Quit? [y/N]", which went unanswered. Over WinBox CLI on RouterOS 6.49 the unanswered question left the
  router's console stuck (every terminal and the API) until a reboot.
- **More of RouterOS 6 reads right over the CLI transports:**
  - A script source, scheduler event or other free-text field survives a round trip. It was stored without its
    line breaks (RouterOS 6 drops a break typed into a quoted value) and read back cut at its first `;`.
  - A `.proplist` name the menu does not have, or a text field no row has a value in, is left out instead of
    reading `false` on every row.
  - A bare `?name` filter ("has a value") matches as over the API; on RouterOS 6 it matched nothing.
  - Polled monitors (`/tool/profile`) and torch stream rows; both were refused, since RouterOS 6 has no
    `as-value` on monitors and no `proplist=` on torch.
  - RoMON discover reads as rows; the plain table's footer and an all-capitals row were misread.
- **A multi-line script no longer breaks a CLI read of `/system/script`.** On RouterOS 7 the CLI transports read a
  table row by row, and a line break in a row's last field (a script's `source`) was taken for the start of the next
  row: on any router holding a multi-line script the read failed.
- **`SafeModeUnroll()` on a router without `/safe-mode/unroll` (before 7.18) closes the connection**, which
  unrolls the changes; `IsOpened` is `false` afterwards. The terminal key it sent, Ctrl+D, unrolls and ends the
  session too, so the connection only looked open and every later command waited out its receive timeout.
- **`QueueType.Default` and `BgpInstance.Default` read over the CLI transports on RouterOS before 7.20.** They are
  router flags, not settings (no `set` takes them), but were declared writable, so the flag read above never asked
  for them: a factory queue type read `null` there and `true` over the API. They are declared read-only now, so a
  save no longer sends them; the setter stays public on 4.0.
- **CLI transports: a filter on a boolean works.** `?disabled=true` (and a mapper filter on a `bool` property) went
  out as `where disabled=true`, which RouterOS refuses (`expected yes or no`) — every boolean filter failed on
  `Telnet`, `Ssh`, `MacTelnet`, `WinboxCli` and `WinboxCliMac`. It is spelled `yes`/`no` now.
- **A value equal to a wrong `DefaultValue` was never sent.** An add leaves out a property equal to its declared
  default, so where the declared default was not the router's, the caller's value was dropped and the router's own
  applied: graphing `StoreOnDisk = false` (router default yes), pppoe-client `KeepaliveTimeout = 60` (10), ovpn-client
  `UsePeerDns = false` (yes), hotspot user profile `SharedUsers = "unlimited"` (1), and others. The defaults of 20
  nullable properties now match a freshly created row on RouterOS 7.24 and the WinBox catalog.
- `IpsecProposal.PfsGroup` reads RouterOS 6's `ec2n155` / `ec2n185`; a proposal using either failed every
  `LoadAll<IpsecProposal>`.
- **REST: a client-side marker is never sent to the router.** On monitor commands, actions, `add` and `set` the
  CLI markers travelled as data words and the router refused the call (`unknown parameter`).
- **REST against a router without REST** (before 7.1, where the web server answers with its HTML error page)
  throws `TikNoSuchCommandException` saying so, instead of reading as an empty table.
- **Polled `listen` (CLI, REST, WinBox native) reports a change made right after the call returns.** The first
  snapshot was read after the handle was handed back, so such a change became part of the baseline.
- **WinBox native: mangle `passthrough`** (and other fields a WinBox window shares between rule actions) is read on
  every rule it applies to.
- CLI transports: `/ip/settings` `icmp-rate-mask` reads as the API spells it (hex, not decimal), and hotspot user
  profile `mac-cookie-timeout` as a duration, not a 1970 date. Tab-completion on RouterOS 7.24 no longer returns
  the typed text as an extra token.
- **A receive timeout on a CLI transport no longer closes the connection.** The session is brought back in step
  (Ctrl-C, then a unique marker read to its prompt) and stays open; only when the marker never comes back is the
  connection closed. A cancel under `AbandonAndClose` still closes it.
- **CLI reads are faster and no longer come back empty under load.** A read ends on the count line the router
  writes last instead of waiting out the settle window (18–28 % less time per command over Telnet, SSH and the MAC
  transports). A prompt the router repaints after writing a console log line into the session no longer ends a
  read before its answer, and such a log line after the answer no longer leaves prompts in the data.
- **A `/file` read over `MacTelnet` or `WinboxCliMac` no longer pulls every file's contents.** A paged read printed
  the contents of every file it named (hundreds of KB with User Manager's files) and died; it now reads the same
  rows and contents (up to 4095 bytes) as the API.
- **`OvpnServer` is a list entity** (`/interface/ovpn-server/server` holds several named servers on current
  RouterOS 7): it has `Id` and `Inactive` and is read with `LoadAll`, not `LoadSingle`. On RouterOS 6 the menu is
  one unnamed server, which `LoadAll` reads as one row without an `Id`.
- `IpAccounting`, `AccountingSnapshot`, `AccountingUncounted` and `AccountingWebAccess` are `[Obsolete]`:
  RouterOS 7 removed `/ip/accounting`.
- WinBox: a receive-timeout message no longer claims "not one byte has arrived" when part of the reply did.
- **`FirewallFilter.ConnectionLimit`, `ConnectionRate` and `ConnectionBytes` are `string?`**, in the API's spelling
  (`10,32`, `0-100000`, `2000000-0`, a `!` included). They were `int` / `long`, which no value the router prints
  fits, so `LoadAll<FirewallFilter>` threw on any router with a rule using one of them. Code that assigned a number
  needs the router's form now: `ConnectionLimit = "10,32"`.
- **WinBox native `/ip/route` leaves out a route a routing filter rejected**, as the API does (it is listed under
  `/routing/route` with `filtered=true`).

## 4.0.1 (2026-09-25)

Fixes on the 4.0 release train.

- **WinBox transports: a large read no longer hangs or cuts the session.** An encrypted frame that ends on a
  full chunk has no terminator after it; the reader waited for one and swallowed the next frame (TCP) or
  stalled (MAC).
- **CLI transports (Telnet, SSH, MAC-Telnet): a successful login is no longer refused because of the banner.**
  RouterOS prints the account's recent critical log lines under the banner, and a failed login elsewhere reads
  `login failure for user …`; that text was taken for the router's answer. A wrong password is still refused
  at once.
- **CLI transports on RouterOS 6: reads no longer return without their output.** RouterOS 6 repaints the
  typed command line, prompt included, after every character, and a read could stop on one of those prompts
  — about a quarter of all entity reads over the WinBox terminal failed as incomplete on 6.49.13.
- **CLI transports on RouterOS before 7.13: free-text fields read reliably on a long-lived connection.** A
  free-text menu with no rows could mark the connection as supporting `:serialize`, and the next such menu with
  rows then failed with `bad command name serialize`.

## 4.0.0 (2026-09-16)

**The first stable 4.x release** — the same code as `4.0.0-beta4`, plus a package icon. What 4.0 brings over
3.x, in one place: eleven transports behind one connection contract (API and API-SSL, REST and REST-SSL,
Telnet, SSH, MAC-Telnet, and WinBox as a terminal or natively, over IP or the MAC layer), a capability model
that fails closed, Safe Mode, change tracking, `TikConnectionSetup` as the single entry point, `net8.0`
alongside `netstandard2.0`, nullable annotations, and the O/R mapper inside the `tik4net` package. The two
**WinBox native** transports remain **experimental**. Verified on RouterOS 7.24.3: the full integration suite,
565 tests, with no failures on any of the eleven transports.

## 4.0.0-beta4 (2026-09)

**Every entity enum was checked against the router's own vocabulary.** One value the mapper does not know
fails the read of the **whole** menu, which is how `mark-routing` and `mstp` reached users as "this table
cannot be loaded". All 161 enum-typed properties, over 69 menus, were compared with what RouterOS 7.24.3
Tab-completes for that field. **Fourteen menus accepted a value no entity could read:**

* **`arp = local-proxy-arp`** on `/interface/bonding`, `/interface/eoip`, `/interface/vlan` and
  `/interface/vrrp` — `/interface/bridge` was fixed in beta3, and these four had the same gap.
* **`/interface/bridge/nat` `action`** — the mapper sent and expected `mark`, which RouterOS neither
  accepts nor sends. It is `mark-packet`, verified by writing a rule and reading it back.
* **`/interface/l2tp-server/server` `use-ipsec`** — likewise `require` for the router's `required`, so any
  server configured to require IPsec could not be read at all.
* `/ip/ipsec/identity` `my-id = dn`, `/ip/ipsec/profile` `hash-algorithm = sha384`,
  `/ip/proxy/access` `action = redirect` and `url-append`, `/ip/hotspot/walled-garden/ip` `action = reject`,
  `/routing/rule` `action = mangle`, `/system/logging/action` `target = script`,
  `/system/leds` `type = interface-speed-2.5G`, `/interface/lte` `sms-protocol = at` and `mbim`, and
  `/interface/wifi/provisioning` `action = use-network-config`.

The measured lists are now a test (`EntityEnumVocabularyTests`), so the vocabularies are pinned rather than
re-derived, and a new enum-typed property has to be measured or explicitly excused.

**`ConnectionFactory.RegisterConnectionFactory` refuses a type it cannot honour.** Every
`TikConnectionType` value except `Ssh` is implemented by tik4net itself, and a registration for one of
them used to be stored and never consulted. It now throws `ArgumentException`, as does an undeclared enum
value. `Tik4NetSsh.Register()` is unaffected.

**`InterfaceBridge` maps the RouterOS 7 bridge.** It carried the 13 fields of the RouterOS 6 menu; it now
maps all of them — comment and disabled, VLAN filtering, MSTP, IGMP/MLD snooping, DHCP snooping, MLAG and
the read-only state. **Breaking:** the constructor no longer seeds router defaults, so an `add` sends only
what the caller assigned, and `TransmitHoldCount` is `int?`. See
[Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0#interfacebridge-covers-the-routeros-7-bridge-and-no-longer-seeds-defaults).

**Trimming.** `TrimmingAnnotationTests` pins the split: `tik4net.dll` declares itself trimmable, and every
public member of `tik4net.objects` that returns entities or is generic over one carries
`[RequiresUnreferencedCode]` and `[RequiresDynamicCode]`. The package description and the README now mark
the two WinBox-native transports experimental, as the wiki already did.

## 4.0.0-beta3 (2026-09)

**Reads that came back wrong without saying so.** The review for 4.0.0 stable, run against a router
carrying a few thousand firewall rules, found more of the kind of defect beta2 closed: answers that looked
complete and were not. Most were on the terminal transports reading large tables, and on what WinBox
native could name. Everything here is a fix; the API freeze holds, and what is new is one option, one
interface, one exception type and one entity property that the fixes needed.

### Terminal (CLI) transports

* **Every read is checked against the router's own count.** A terminal has no framing, so "the answer
  ended at a prompt" was the only evidence a read was whole — and over the MAC layer that evidence was
  measured to be false. A short answer is now refused with the new
  **`TikConnectionResponseIncompleteException`** rather than returned; retry is the answer to it.
* **MAC-layer reads are split into slices.** A 1672-row firewall table came back over `MacTelnet` and
  `WinboxCliMac` with **413 rows and reported success**, or timed out — RouterOS drops part of its own
  output when replaying a backlog. Those two now read 100 rows at a time (that table in about 7 s).
  The new `CliReadPageSize` (on `ITikCliPagedReadConnection` and `TikConnectionSetup`) tunes it, `0`
  turns it off, and it is off by default on the TCP transports. See
  [MAC-layer transports](MAC-layer-transports#large-reads).
* **The WinBox terminal and MAC-Telnet corrupted every read over about 10 KB.** They announced a
  65 535-column terminal, which RouterOS cannot probe, so it wrapped the output itself every 10 002
  characters, mid-value — `FormatException: Value '0,burst-tim'`, and nothing at all in a string field.
  All four terminal transports now report 4096 columns.
* **A receive timeout closes the connection.** The rest of the answer kept arriving and the *next*
  command read it as its own; a terminal cannot resynchronise.
* **A pause mid-frame no longer fails a WinBox terminal read.** RouterOS pauses its output for 10–12 s
  now and then; such a pause had 5 s between frames of one answer, and now gets the receive timeout.
* **`AbandonAndClose` works on `MacTelnet`, `WinboxCli` and `WinboxCliMac`** — it behaved as
  `Cooperative` there, leaving the caller to wait out `ReceiveTimeout`.
* **A table that removes its own rows reads reliably in slices.** RouterOS abandons a slice whose row
  expired mid-print; on the first slice that was taken for a menu that cannot be sliced at all, turning
  slicing off for the whole connection. The slice is simply taken again.
* **Nine entities lost mapped fields over the CLI**, which returns summary columns unless asked for
  `detail`: `PppSecret`, `IpDhcpRelay`, `IpDhcpServer`, `HotspotIpBinding`, `HotspotUser`,
  `FirewallConnection`, `DhcpServerLease`, `DhcpServerNetwork`, `BridgePort` and `InterfaceEthernet`.

### Binary API

* **`.proplist` was discarded** — by `ExecuteList(proplist)` on the API, and by the CLI builder. The API
  and REST now send it; the CLI and WinBox native read the full row and trim client-side, because
  RouterOS refuses a whole CLI read over one unknown field name where the API ignores it.
* **A client-side failure is no longer blamed on the router.** An assembly that failed to load on the
  reader thread (`System.Buffers` without its binding redirect) surfaced as *"the router closed the
  connection"*, advising you to check `/ip/service`. It is now a `TikCommandFatalException` naming this
  machine, and **every lost-connection fatal carries its cause as `InnerException`**.
* **A timeout keeps the rows that already arrived**, on `TikConnectionReceiveTimeoutException.PartialResponse`,
  as every other transport already did.
* **A session that has stopped answering is retired.** Two consecutive commands of complete silence mark
  it unusable; later ones are refused with `TikConnectionSessionClosedException` without being sent.
* **A timeout says which end went quiet** — bytes and sentences received, how long ago each arrived,
  bytes still unread in the socket, and the local port with its address masked (`xx.xx.xx.31:56864`).
* **Monitors hear about failures, and not about your own `Close`.** A timed-out `ExecuteWithCallback`
  monitor stopped silently and now calls the error callback; closing no longer reports *"connection
  lost"* to monitors on other tags.
* **`Dispose` releases the socket when the connection had already dropped**, instead of leaving the
  handle to the finalizer.
* **Command tags carry the process id** (`prefix-pid-stamp-counter`), so two programs' commands can be
  told apart in a router log. Only matters if you parse `.tag` values.

### WinBox native

* **It reports far more of what the API does.** Pairing every API field against the M2 key that moved
  when its value changed cut the fields native could not name from 67 to 16 and corrected eight it named
  wrongly — among them ethernet `disable-running-check` and `orig-mac-address`, VRRP
  `connection-tracking-mode`, the firewall connection's `orig-`/`repl-` pairs and a port's `tx-bpdu`.
* **Values that decoded to the wrong thing**: `arp-timeout` read `0s` for `auto`; durations declared as
  numbers read bare (`burst-time`, `ping-timeout`, `age`); `/system/clock` `time` and
  `/system/scheduler` `start-time` are seconds since midnight; a queue tree's `parent` read as `*10002C1`.
* **A reused request id could hand a late reply to a new reader, as success** — right shape, wrong rows,
  no error. The id is one byte and paged reads wrap it in seconds; one with a reply outstanding is no
  longer reissued.
* **A paged read is bounded as a whole by 4 × `ReceiveTimeout`**, not by one round trip's worth, and a
  timeout says whether any byte arrived for the request or none at all.
* **Three framing defects fixed**: an unencrypted message of 253 bytes or more was framed wrongly; a
  frame that failed to decrypt was reported as the channel closing; and two long-form field types were
  skipped by the wrong length, scrambling the rest of the message.

### REST

* **Concurrent commands on .NET Framework timed out, or got another caller's reply.** RouterOS answers
  only the first of several requests queued on one HTTP connection, and .NET Framework's `HttpClient`
  queues onto a busy connection once two are open. The connection now raises that limit and keeps at
  most eight requests on the wire. .NET 8 was not affected. See
  [Threading and concurrency](Threading-and-concurrency#the-concurrent-transports).
* **Cancelling `OpenAsync`** throws `OperationCanceledException`, not `IOException`.

### Everything else

* **`FirewallMangle` could not read a policy-routing rule.** `ActionType.MarkRouting` had an empty wire
  value, so any table with a `mark-routing` rule failed to load entirely — since v1.2.0. Four more
  actions the router sends are now known, including `FirewallFilter` `FasttrackConnection`, which is in
  RouterOS's **default** firewall.
* **`InterfaceBridge` could not read an MSTP bridge**: `ProtocolModeModes` had no `Mstp`, `ArpMode` no
  `LocalProxyArp`, and one unknown value fails the whole `LoadAll<InterfaceBridge>()`. Both are added,
  and so is **`InterfaceBridge.VlanFiltering`**, without which an MSTP bridge cannot be created at all.
* **MNDP discovery asks every interface**, not whichever one the routing table picked — routers on a
  second segment, behind a VM host or a VPN, went unseen.
* **A MAC-layer login that got no answer now names the adapter it used**: the interface's OS name and
  description, how many candidates a MAC-only session probed, and whether it addressed the router or
  the subnet broadcast.
* **`TikListMerge` without `WithKey`** throws `InvalidOperationException` naming the missing call,
  instead of a `NullReferenceException` inside the merge.
* **Nullable annotations that lied are corrected**: `ITikCommandParameter.Value` is `string?` (a bare
  `?name` filter has no value), `ExecuteListWithDuration`'s `abortReason` is `out string?`,
  `TryGetResponseField` is `[MaybeNullWhen(false)]`, and a trap's `CategoryCode` is never null.
* **Documentation**: every connection type states its threading model, and a new
  [Threading and concurrency](Threading-and-concurrency) page covers sharing a connection.

Verified on **RouterOS 7.24.3**: 1133 unit tests on net8.0 and 1129 on net48, and the full 11-transport
integration matrix — 563 tests per transport, no failures — against a router carrying 1672 firewall rules,
the table these defects were found on.

## 4.0.0-beta2 (2026-09)

**Two defects that reported success.** Both are cases where the library told a caller everything went
fine while nothing happened — the failure mode that costs the most to find, because nothing is red.

* **Read-only entities can be deleted, when the router allows it**
  ([#84](https://github.com/danikf/tik4net/issues/84)). `connection.Delete(pppActive)` threw
  `InvalidOperationException: Can not save R/O entity.` for a `/remove` the router performs happily, so
  disconnecting a PPP user, kicking a HotSpot session or de-authenticating a wireless client had to drop
  to a hand-built command. The cause is that one bool stood for two different questions, and RouterOS
  answers them **per verb, per menu**: `/ppp/active` has `remove` and no `add`/`set`;
  `/routing/ospf/neighbor` has `set` and neither of the others.

  `[TikEntity]` now carries **`SupportedOperations`**, a `[Flags]` `TikEntityOperations`
  (`Add`/`Set`/`Remove`/`Move`, default `All`). The mapper checks it where it decides on the verb — so a
  menu can offer `set` and not `add` — and refuses with a message naming the verb and the path instead
  of "R/O entity". Eight of the 25 read-only entities were declared wrong and are fixed: **`PppActive`,
  `HotspotActive`, `FirewallConnection`, `WirelessRegistrationTable`, `WifiRegistrationTable`,
  `CapsManRegistrationTable` and `IpsecActivePeers` now accept `Delete`**, and `OspfNeighbor` accepts a
  `set` on its `Comment`.

  ```csharp
  var session = connection.LoadSingleOrDefault<PppActive>(
      connection.CreateParameter("name", userName, TikCommandParameterFormat.Filter));

  if (session != null)
      connection.Delete(session);          // disconnects the user
  ```

  **This is the one source break after the freeze, and it is deliberate.** The entity-level
  `IsReadOnly` is `[Obsolete(error: true)]` on both `TikEntityAttribute` and `TikEntityMetadata` —
  a compile error naming its replacement, not a warning, because its getter still compiles and now
  answers `false` for `/ppp/active`: code that kept reading it would silently start offering an edit
  form on a menu whose fields cannot be written. It only affects you if you declare your own entities;
  `IsReadOnly` on `[TikProperty]` is unchanged. 4.0.0 stable is the last moment this is free, and
  leaving a bool that cannot express the router's model would have frozen the defect into 4.x. See
  [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0) and
  [Custom entities](High-level-API-custom-entities).

  **Watch for the run-time half too**: UI that greys out a Delete button for those seven entities will
  stop greying it, and that arrives without a compile error.

* **On the CLI transports, deleting a row that was already gone reported success.** Found while writing
  the test for the above. `Save` and `Delete` against a missing `.id` raise `TikNoSuchItemException` on
  the binary API, REST and native WinBox — and returned normally on Telnet, SSH, MAC-Telnet and both
  WinBox terminal transports. The record selector was the cause, not the error parser: the CLI addressed
  the row with `[find where .id=*N]`, and a `[find]` that matches nothing is not an error, so the router
  removed nothing, printed nothing, and a terminal has no error channel other than what it prints.
  Writes now address the row with `numbers=*N`, which answers `no such item (4)` exactly as the API
  does. It mattered most on precisely the menus the fix above unlocked — the ones whose rows come and go
  on their own between your read and your write. Action verbs (`/system/script/run`) and rows addressed
  by name keep the `[find]` form; both are measured.

* **A wrong-port connection says which mistake you made.** Pointing `Api` at the API-SSL port, or `ApiSsl`
  at the plain API port, is the most reported problem in the issue tracker, and both mistakes produced the
  same unattributable I/O error — `Api` gave a `TikCommandFatalException` reading *"connection lost"*, and
  `ApiSsl` let a raw `IOException` from `SslStream` escape `Open` entirely. Both now raise
  **`TikConnectionProtocolMismatchException`**, whose message names the port that was used and what
  normally listens there, and which carries `Port` and `TlsAttempted` for code. It is deliberately not a
  `TikConnectionSSLErrorException` — that one means TLS was negotiated and went wrong, this one means
  there is no TLS on that port at all, and the fixes are opposites. A refused login still raises
  `TikConnectionLoginException` and a closed port still raises `SocketException`: reaching the new
  exception means the exchange never got as far as an answer.
* **The TLS handshake is bounded by `ConnectTimeout`.** An async handshake does not honour
  `NetworkStream.ReadTimeout`, so `ApiSsl` against a peer that accepts the connection and then says
  nothing — which is one of the two things RouterOS's plain API port does with a ClientHello — waited
  forever. `Open` had no bound on it at all; only the TCP connect ahead of it did.

Everything else in this release is additive — a new exception type and a timeout where there was none.
The freeze holds apart from the single, stated `IsReadOnly` removal above.

Verified on **RouterOS 7.24.2**: 973 unit tests, a full integration pass on the binary API, and the new
`EntityOperationMatrixTest` — which re-measures every narrowed entity declaration against the live
router — green on all eleven transports.

## 4.0.0-beta (2026-09)

**The API freeze.** Everything public is now what 4.0.0 will ship; from here to stable the changes are
fixes, not renames. The release is accordingly small and made mostly of things a freeze makes permanent
if you leave them — a mutable field on a struct, a name that collided, a nullable annotation that lied.

* **`TikSentenceException.Sentence` is `ITikSentence?`.** It was declared non-nullable and the CLI JSON
  parser passed `null!` into it at five sites, because on the CLI transports the exception *is* the
  failure to build a sentence — there is nothing to attach. `ex.Sentence.Words` threw a
  `NullReferenceException` there while the compiler said it was safe. Source-compatible for `catch` and
  for anything that does not dereference it; a nullable-aware caller now gets the warning it should
  always have had.
* **`CancelAndJoin(int)` honours its budget.** Cancelling is two steps and only the second was bounded —
  the `/cancel` round trip ran on the connection's `ReceiveTimeout`, so `CancelAndJoin(2000)` could block
  30 s and throw where the caller asked for 2 s and a `bool`. Observed once on a live router at 62 s. The
  round trip now takes the caller's budget and the join gets what is left. A healthy cancel measures
  0–130 ms.
* **`ConnectionFactory` and `TikConnectionSetup` genuinely agree.** Every `OpenConnection` overload now
  builds a setup and hands it the work, so an option is applied in exactly one place. The divergence this
  found: `ApiConnection` defaulted `SendTimeout` to 0 — an unbounded blocking send — where a setup applied
  30 s. New: `OpenConnection(type, setup)` and `CreateConnection(type, setup)`, so existing factory code
  can state a timeout or a certificate policy without being restructured.
* **Trimming and AOT are declared per assembly.** `tik4net.dll` is `IsAotCompatible` — measured at zero
  analyzer warnings, and with warnings-as-errors that claim is now re-checked on every build.
  `tik4net.objects.dll` cannot be and says so: the mapper reflects over the caller's types, so its surface
  carries `[RequiresUnreferencedCode]` / `[RequiresDynamicCode]` and publishing trimmed produces
  IL2026/IL3050 at the call site rather than a field that silently stops being mapped.
* **`TikInstanceDescriptor.Platform` is a property**, not a public mutable field among ten get-only
  properties. The constructor is internal, so nothing outside the library could set it meaningfully.
  Reads compile unchanged.
* **`tik4net.Objects.TikCommandAsyncExtensions` → `TikObjectsCommandAsyncExtensions`**, so it no longer
  shares a type name with `tik4net.TikCommandAsyncExtensions`. The methods never collided
  (`ExecuteListAsync` against `LoadListAsync<T>`); the type name did.
* **XML docs name the methods that exist.** Ten `///` sites — including the summary on
  `TikConnectionCapability.Listen` — still described the callback monitors as `LoadAsync` /
  `LoadListenAsync`, which have been `[Obsolete(error: true)]` since 4.0. They are `LoadWithCallback` /
  `LoadListenWithCallback`. Also the typos that shipped in the `.xml` doc files (`Comand` ×29,
  `Excecutes`, `sucessfull`, `seperated`, `backgroud`).

Verified for the freeze: release build warning-clean with `-warnaserror`, 953 unit tests on net8.0 and
946 on net48, every C# sample in this wiki and in `README.md` recompiled, and the full 11-transport
integration matrix — 541 tests per transport.

## 4.0.0-alpha6 (2026-08)

A release spent almost entirely on **things the documentation promised and the code did not do**. Most of
what follows is one defect wearing different clothes: an option is accepted, stored, and then never acted
on, with no error to say so. The rest is a rename that was overdue and a wire trace that was printing your
password.

### ⚠️ Security: the wire trace carried the login password

`TikWireTrace` rendered the credential verbatim. It is a public diagnostic, it is what the MCP server
exposes as `traceLevel`, and the documentation tells you to turn it on when a transport misbehaves — so its
output is, by design, the thing people paste into bug reports.

The credential reaches the wire two ways and needed two defences. The binary API sends it as a named word,
so it is redacted by name (`=password=<redacted>`, and `=response=` too, which is replayable). A terminal
transport merely *types* it, and raw bytes on a socket say nothing about what they mean — there the login
code marks the moment instead. The rest of the handshake stays readable, because that is what a login
problem is actually diagnosed from.

### ⚠️ Source-breaking: three callback methods renamed, old names no longer compile

| 3.x | 4.0 |
|---|---|
| `command.ExecuteAsync(callback)` | `ExecuteWithCallback` |
| `connection.LoadAsync<T>(callback)` / `command.LoadAsync<T>(callback)` | `LoadWithCallback` |
| `connection.LoadListenAsync<T>(…)` / `command.LoadListenAsync<T>(…)` | `LoadListenWithCallback` |

All three end in `Async` and **none is awaitable** — they start the command and call you back on a
background thread, while `ExecuteListAsync` / `LoadAllAsync` and friends return a `Task` and land in the
same completion list. `ExecuteAsync` was the last one left; the other two were renamed in an earlier
prerelease.

They are `[Obsolete(error: true)]` rather than warnings on purpose: the old name now denotes a *different
kind of method*, and somebody writing `ExecuteAsync` in 4.0 is reaching for the awaitable one. A warning
would let that compile and hand them a callback they never await. The compiler error names the replacement.
See [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0).

### ⚠️ A query could answer differently depending on your regional settings

The client-side filter evaluator — used by the transports that cannot push a query to the router — compared
numbers with the **current culture**. On a machine whose decimal separator is a comma, both parses of
`?>rate=9.5` against a row holding `10.5` fail, the evaluator falls through to an ordinal string
comparison, and `"10.5"` sorts *before* `"9.5"`. The same query against the same router returned a
different set of rows in Prague than in London, silently.

Fixed, along with the smaller culture-dependent conversions around it, and pinned by a test matrix that
exercises three axes — decimal separator, negative sign and casing — because each breaks different code.

### ⚠️ The entity metadata cache was not thread-safe, and said it was

`TikEntityMetadataCache` carried `Cache is thread-safe` in its own XML doc while doing a double-checked
lock over a plain `Dictionary`, reading outside the lock against an `Add` inside it. A dictionary resize
during that write can hand a concurrent reader the wrong entry or spin it forever. It is a
`ConcurrentDictionary` now; the lock stays, so metadata is still built exactly once.

### Options that now do what they say

* **`SendTimeout` reaches a socket.** Only the binary API ever read it; REST folded it into a combined
  bound and the other nine transports stored it and never looked — `WinboxTcpTransport` even set the
  socket's send timeout from `ReceiveTimeout`. It is applied on `Api`, `Telnet`, `WinboxCli` and
  `WinboxNative` now, and its documentation names the four transports that **cannot** act on it (UDP
  writes and SSH.NET's single operation timeout have no blocking write to bound) rather than implying all
  can.
* **`OpenAsync` takes a `CancellationToken`.** There was none anywhere in the hierarchy; the token on
  `TikConnectionSetup.CreateAsync` was checked once and dropped, because there was no parameter to pass it
  to — so a caller trying to escape a stuck connect waited out `ConnectTimeout` regardless. The docs say
  per transport how far it actually reaches, rather than implying it is uniform.

### Failures that now arrive as themselves

* **Closing a connection under a running command** produced whatever the framework threw — an
  `ObjectDisposedException`, a raw `IOException` — outside the tik4net hierarchy. It is a
  `TikConnectionNotOpenException` now, with the original underneath. `Close` still does not wait for a
  running command (a caller closing to escape a stuck one would be defeated by a Close that blocked first),
  and the message is explicit that **whether the router executed the command is not known**: the bytes may
  have arrived before the socket went. Do not treat an interrupted write as failed.
* **WinBox-native timeouts** threw a bare `System.TimeoutException`, so
  `catch (TikConnectionReceiveTimeoutException)` worked on ten transports and not the eleventh.
* **An unknown sentence type from a newer RouterOS** was a `NotImplementedException` — which reads as "the
  author forgot to finish this" and escaped every `catch (TikConnectionException)`. It is the new
  `TikUnknownSentenceTypeException`, carrying the sentence name and its words, and it says what it means: a
  router newer than the client.

### Surface tightened before the beta freeze

* `MacLayerTransport`, `VtStripper` and `BinaryReaderExtensions` are **internal**. The first was public on
  the theory that a subclass in another assembly needed it to be; that subclass is in an
  `InternalsVisibleTo` friend, so being public bought nothing and would have frozen protected AES session
  keys and raw stream counters into the API.
* `TikConnectionCapability.RawSentences` is **removed** — an alias of `RawCommand` that never shipped
  outside the 4.0 alphas. Bit 8 is left unused so an old persisted value cannot come back meaning something
  else.
* `MndpHelper.FindMacByHost` returns the MAC as a **string**, the spelling `RouterMac` and
  `TikRouterAddress.FromMac` take. It returned `byte[]`, the one shape nothing else accepted — and those
  bytes were parsed from the string in the first place.
* `CreateWinboxNativeMacConnection` takes a **`routerMac` parameter**, like the other two MAC-layer
  factories. It is the first parameter, so an existing call passing a `configure` lambda positionally needs
  a named argument.

### Testing

`TikFakeConnection` implements **every facet and every composite connection interface**, so a method
written the way the documentation recommends — taking `ITikApiConnection` or `ITikCliConnection` rather
than checking `Supports` at run time — finally has something to pass in a test. It also stops handing out
`null` for `CategoryCode`, `CategoryDescription` and `Tag`, which are non-nullable on the interface and
which every real transport fills, so a unit test could fail in the one way a live router cannot.

### Elsewhere

* Assemblies ship with **embedded PDBs and SourceLink**, so a stack trace has file names and line numbers
  and a debugger can step into the exact commit. (Embedded rather than a `.snupkg`: the way the `tik4net`
  package is assembled, a symbol package would have shipped empty.)
* The unit tests gained a **net48 leg**, so the netstandard2.0 assets are executed rather than only
  compiled.
* The facet-versus-capability-flag rule is now written down and true. Three facets carry a flag because
  they cover a *feature* a transport cannot perform; the rest cover *settings* that are meaningless
  elsewhere, where the cast succeeding is already the answer.

## 4.0.0-alpha5 (2026-08)

The WinBox-native transports grow up: after an audit that compares every mapped path against the
binary API **field by field and value by value**, and 61 write probes on top of the reads, the
structured-M2 transports write what they are told and refuse what they cannot express. Also here:
four typed value structs replacing `string` on 28 entity properties, and a handful of CLI parsing
fixes.

### ⚠️ Source-breaking: typed entity properties

Twenty-eight properties that were `string?` are now one of four value types — `TikDuration`,
`TikDataRate`, `TikRatePair` and `TikRouterAddress`. Each converts implicitly to and from `string`,
so assignments and interpolation keep compiling; code that stored one in a `string` variable, or
called a `string` member on it, does not. The point is that RouterOS spells the same value two ways
depending on who asks — `/queue/simple max-limit` is `1000000/2000000` over the API and `1M/2M` over
the CLI transports, a duration is `5s` over the API and `00:00:05` over the CLI — and comparing the
two spellings as text was wrong on every transport pair.

`TikRouterAddress` is the same story one layer down: a router is reached by IP **or** by MAC, and the
two had been carried in one string. The MAC-layer transports were sending to the router's IP when
both were known.

### WinBox native — writes

* **Every array wire type encodes now.** `u32[]`, `string[]`, bitmask sets, `multinumber`,
  `multinumberrange`, tuples, unions, negated elements and pair lists. A value the encoder cannot
  express **throws** instead of being dropped: a dropped element used to send a shorter list, which
  the router accepts without complaint.
* **A `u64` field was written as `u32`** — accepted, answered and ignored by the router. All 356
  fields of that shape were surveyed; nothing else shares it.
* **A field is cleared by naming it**, not by writing an empty value into it (`0xFF0014`).
* **Durations, hex radixes, scaled fixed-point and `s`/`ms` units** all encode and decode the way the
  window declares them, including the `00:05:00` clock form RouterOS prints for `/system/scheduler`.
* **Enum members match exactly first**, case-insensitively only as a fallback — one insensitive pass
  returned whichever of an upper/lower twin came first, which silently flipped `/interface/wireless`
  MAC formats on a read-modify-write.

### WinBox native — reads

* **A paginated read that cannot finish now throws**, naming the rows and pages it is discarding. It
  used to return the pages that fit — a short list indistinguishable from a small table.
* **A dropped MAC-layer session is noticed and the read reissued**, instead of waiting out the full
  receive timeout and reporting "no reply".
* **`last-link-up-time` / `last-link-down-time` read as a 1970 date.** The window declares them on the
  router's uptime clock in hundredths, not as unix-epoch seconds.
* Fields that were missing, mis-named or answered from the wrong window are mapped: `/interface`'s
  MAC address, `/ip/route`'s two address families and its scope columns, `/system/health`'s state
  pair, the wireless security profile's static keys and RADIUS tab, the sniffer's settings,
  `/ip/hotspot`'s `radius-interim-update`, `icmp-type`, and the tabs RouterOS prefixes.
* **`/interface/ethernet auto-negotiation` was writing to the read-only twin** of its own label — the
  router accepted, answered and ignored every write.

### CLI transports

* **`as-value` output is the router talking to a script**, and was being passed on verbatim. It is
  parsed now — and read through `:serialize to=json` where the framing needs it, so a value
  containing a separator no longer shreds the row.
* **An unquoted CLI value is parsed by the parameter's type**, not as text.
* **Reordering a `/routing/rule` in the same second its rows were added wedged RouterOS 7.24's routing
  menus.** The move waits for the rows to settle; the boundary was measured.

### Elsewhere

* **`TikConnectionLoginNoAnswerException`** — the router can open the session and then say nothing,
  which used to surface as a bare timeout with nothing in it.
* Numbers convert under the **invariant** culture, not the calling thread's.
* `tik4net.mcp` states which build answered every call.

Tested and debugged against RouterOS 7.24 (stable), over all eleven transports.

## 4.0.0-alpha4 (2026-08)

A RouterOS-compatibility fix and MCP/SSH gaps closed — no public API changes.

* **RouterOS 7.24 rejects a bare `[find .id=X]`.** Every CLI-based transport (Telnet, SSH,
  MacTelnet, WinboxCli, WinboxCliMac) now builds record selectors as
  `[find where .id=X or name=X]`. RouterOS 7.24 answers the old bare form with "bad parameter
  .id"/"bad parameter name" instead of falling through to the `or` clause; the `where`-qualified
  form still works back to 7.21.4, so this is safe across the whole supported range. Anyone on
  7.24+ using `Save()`/`Delete()`/`Enable()`/`Disable()`/`Move()` over a CLI transport was hitting
  this.
* **`tik4net.mcp` now covers every transport.** `Ssh` and `WinboxNativeMac` are registered at
  startup — `Ssh` previously had no reason to work because its satellite package was never
  referenced by the tool. SSH also gained Tab-completion, matching the other CLI transports.

Tested and debugged against RouterOS 7.24 (stable).

## 4.0.0-alpha3 (2026-08)

The Track D release: the connection surface settles into its 4.0 shape, and two defaults flip.
**Read [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0) before installing** — the two
default changes alter what a working 3.x program does without stopping the compiler.

### ⚠️ Behaviour changes at run time

* **An invalid TLS certificate is now rejected.** `AllowInvalidCertificate` defaults to `false`
  (was `true`) on API-SSL and REST-SSL. A RouterOS device normally presents a self-signed
  certificate, so a connection that opened in 3.x can now fail with a TLS error. Ask for
  "encrypted but unauthenticated" explicitly, or pin the certificate with
  `CertificateValidationCallback`.
* **Synchronous commands are tagged.** `SendTagWithSyncCommand` defaults to `true` (was `false`)
  on the binary API. Every command, login included, carries a `.tag`. This is what makes one
  connection usable from several threads. If you script a fake RouterOS in your own tests,
  **echo the tag back**.
* **`ExecuteScalar` on a command that returns nothing** throws the new
  `TikCommandEmptyResponseException` instead of `TikNoSuchItemException`. It does *not* derive from
  `TikNoSuchItemException`, because after a write an empty answer means success, not "not found".

### ⚠️ Breaking changes in your source

* **One entry point.** `TikConnectionSetup` configures every transport; `ConnectionFactory` is a
  shim over the same registry. Options are applied in one place, and a transport declares what it
  can honour by implementing `ITikTlsConnection` / `ITikMacLayerConnection` /
  `ITikCancellationModeConnection`. No option is set and quietly dropped. `ConnectTimeout` moved
  onto `ITikConnection`; `ReceiveTimeout`, `SendTimeout`, `Encoding`, `SendTagWithSyncCommand`,
  `DebugEnabled` and `RouterMac` now have a home.
* **`ITikConnection` is lifecycle and command factory, and nothing else.** Four members moved to
  facet interfaces: `CallCommandSync` → `ITikRawSentenceConnection`, the Safe Mode methods →
  `ITikSafeModeConnection`, `SendTagWithSyncCommand` → `ITikTaggedConnection`. Extension methods
  keep `conn.CallCommandSync(…)` and the Safe Mode calls compiling. `CallCommandAsync` (the
  `Thread`-returning one) is **removed** — no `System.Threading.Thread` appears in any public
  signature now.
* **Nullable reference types are on** across all four shipping projects, and every mapped
  reference-typed entity property is `string?`. Every writable `bool` is `bool?`, as are the
  numeric and enum properties that carry a router default — `null` means "the router decides",
  which a non-nullable `bool` could not express.
* **`TikConnectionType.Api_v2` / `ApiSsl_v2` are gone.** They were `[Obsolete(error: true)]`, so
  no source could name them.
* **Three `Interface` properties are read-only** (`Type`, `MacAddress`, `FastPath`) — `/interface
  set` does not accept them. `L2Mtu` was added, which it does.

### New

* **The packages multi-target `netstandard2.0;net8.0`.** netstandard2.0 stays for Unity, Xamarin
  and .NET Framework reach; the net8.0 leg is where the modern surface lives.
* **Streaming reads as `IAsyncEnumerable<ITikReSentence>`** (net8.0 only) — `await foreach` over a
  live monitor, with real cancellation.
* **Async CRUD on the O/R mapper** — the same rules, awaited, not a second mapper.
* **Async and cancellation across every transport** — the CLI, REST, MAC and WinBox families no
  longer hold a thread while waiting on the router, and a cancel actually cancels.
* **One sample application** on net8.0, replacing the three old demo projects. The two WinForms
  entity generators are gone; scaffolding entities is now the `entity-generator` agent skill.

### Fixed

Roughly a hundred defects found by running the full suite over all eleven transports. The ones
worth naming:

* **Safe Mode was broken on every CLI transport**, and a timed-out CLI read reported its partial
  output as success. A truncated read now throws, and a timeout says what the other side sent.
* **Monitor / `listen` reads** were broken on every transport but the binary API, each in its own
  way — the command sent, the four-second cut-off, and the capability gate that made ten of eleven
  transports skip the test rather than run it.
* **WinBox Native** decodes what it reads: durations, ages, epochs, MAC addresses, signed and
  unsigned numerics, list families, compound list elements, and one M2 key that carries two fields.
  Action verbs now send their arguments; 86 paths that were never asked about are mapped.
* **REST** could not tell an action verb from a menu name; an address is not a string, and IPv6 is
  its own field type.
* **MAC-layer transports** service their socket between commands, bind to the NIC they name in the
  packet, and reconnect when the router logs the console out.
* **Certificate validation** is wired into API-SSL and REST-SSL; connect and receive are bounded on
  every transport.
* Enum mapping is ~5× faster — the tables are built once per type.

## 4.0.0-alpha2 (2026-07)

### ⚠️ Packaging change

* **The O/R mapper is now part of the `tik4net` package.** It used to be published separately —
  as `tik4net.entities` in 3.6.0 and `4.0.0-alpha` (3.5.0 and earlier carried it inside `tik4net`). The
  `tik4net` package now contains both `tik4net.dll` and `tik4net.objects.dll`.
* **No source changes needed.** Namespaces (`tik4net.Objects`, …) and assembly names are unchanged;
  only the NuGet package layout changed.
* **If you are upgrading, remove any `PackageReference` to `tik4net.objects` or `tik4net.entities`** —
  leaving them in place causes an assembly conflict. See [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0).
* Packages published from now on: `tik4net`, `tik4net.ssh`, `tik4net.testing`, `tik4net.mcp`.

## 4.0.0-alpha (2026-06-17)

First public release of the 4.x line. All packages published on [NuGet.org](https://www.nuget.org/profiles/danikf): `tik4net`, `tik4net.entities`, `tik4net.ssh`, `tik4net.testing`, `tik4net.mcp`.

### New transports
All new transports implement the same `ITikConnection` / `LoadAll<T>()` / `Save<T>()` interface, and all are
_alpha previews_ — see [Connection types & capabilities](Connection-types-and-capabilities):
- **[REST / REST-SSL](REST-connection)** (`Rest`, `RestSsl`) — HTTP REST API, requires RouterOS 7.1+
- **[Telnet](Telnet-connection)** (`Telnet`) — plain-text CLI over TCP 23
- **[MAC-Telnet](MAC-Telnet-connection)** (`MacTelnet`) — encrypted CLI over UDP 20561, no IP route needed (EC-SRP5 auth)
- **[WinBox CLI](WinBox-CLI-connection)** (`WinboxCli`) — encrypted WinBox terminal over TCP 8291 (EC-SRP5 + AES)
- **[WinBox CLI over MAC](WinBox-CLI-MAC-connection)** (`WinboxCliMac`) — same but over the MAC layer (UDP 20561)
- **[WinBox Native](WinBox-Native-connection)** (`WinboxNative`) — structured M2 CRUD over TCP 8291, no terminal
- **[WinBox Native over MAC](WinBox-Native-MAC-connection)** (`WinboxNativeMac`) — native M2 over the MAC layer
- **[SSH](SSH-connection)** (`Ssh`, in separate `tik4net.ssh` package) — encrypted CLI over TCP 22 via SSH PTY

### New features
- **[Change tracking](Change-tracking)** — automatic snapshot on every `Load*`; `Save<T>()` sends only the changed
  fields, and a no-op save skips the call entirely. New types: `TikChangeTracker`, `TikSnapshot`, `TikDefaults`,
  `TikSaveMode`; new extension `connection.ChangeTracker()`.
- **[Safe Mode](Safe-Mode)** — `SafeModeTake()` / `SafeModeRelease()` / `SafeModeUnroll()` with auto-rollback on disconnect, across API / CLI / WinBox transports
- **Streaming monitors** — `ExecuteAsync` / `LoadListenAsync` for live data (WinBox Native; listen poll+diff on CLI transports)
- **`TikConnectionSetup`** — unified connection configuration builder
- **Connection capability model** — `TikConnectionCapability` flags plus `Supports` / `Require`; an unsupported feature fails closed with `TikConnectionCapabilityNotSupportedException`
- **Raw command pass-through** — `connection.CreateRawCommand(raw)` sends a payload in the transport's own dialect. See [CLI raw commands](CLI-raw-commands#two-entry-points)
- **WinBox GUI-name addressing** — opt-in `connection.UseGuiNames = true`, plus `PathAlias(apiPath, winboxMenuPath)`
  to map a whole path by the labels WinBox shows (upgrade-safe, unlike the numeric `PathOverride`).
  See [Session mappings](WinBox-Native-connection#session-mappings)
- **[MCP server](MCP-server)** (`tik4net.mcp`) — run any command over any transport from an AI assistant

### ⚠️ Breaking changes (from 3.6)
- **`Save` defaults to `TikSaveMode.OnlyChanges`** — it diffs against a local snapshot instead of performing a `LoadById` round-trip. An entity not loaded via `Load*` has no snapshot and is sent in full. To restore the 3.x behaviour globally: `TikDefaults.SaveMode = TikSaveMode.FullUpdate;` See [Change tracking](Change-tracking)
- **Exception hierarchy unified** — `TikCommandException` subtypes restructured; review `catch` blocks on specific subtypes
- **SSH is now a satellite package** — add `tik4net.ssh` and call `Tik4NetSsh.Register()` at startup
- **`TikConnectionType.Api_v2` / `ApiSsl_v2`** — still `[Obsolete(error)]` as in 3.6; no action needed unless you haven't migrated yet

---

## 3.6.0 (2026)

### ⚠️ Breaking changes
* **Targets `netstandard2.0` only.** Dropped net35/net40/net452/netcoreapp1.x. Compatible with .NET Framework 4.6.1+, .NET Core 2.0+, .NET 5–9, Xamarin, Unity.
* `LoadListen<T>` renamed to `LoadListenAsync<T>` for naming consistency with `LoadAsync`.

### Packages
* **Three separate NuGet packages** — `tik4net`, `tik4net.entities`, `tik4net.testing`. Installing `tik4net.entities` automatically pulls in `tik4net`. (Note: the assembly file is still named `tik4net.objects.dll`; only the NuGet package ID changed.) *— superseded in 4.0.0-alpha2, which merges the mapper back into `tik4net`.*
* New **`tik4net.testing`** package — `TikFakeConnection` for unit tests without a live router. ([#54](https://github.com/danikf/tik4net/issues/54))

### Core
* `LoadListenAsync<T>` — real-time entity monitoring via `/listen` ([#88](https://github.com/danikf/tik4net/issues/88))
* `ExecuteListUntilDone` — streams sentences until `!done`; fixes false-abort in `ExecuteListWithDuration` ([#48](https://github.com/danikf/tik4net/issues/48))
* `[Flags]` enum support for comma-separated MikroTik fields ([#79](https://github.com/danikf/tik4net/issues/79), [#94](https://github.com/danikf/tik4net/issues/94))
* RouterOS 7.18+ empty sentence responses handled correctly ([#105](https://github.com/danikf/tik4net/issues/105))

### Entities
* WireGuard — `InterfaceWireguard`, `InterfaceWireguardPeer` ([#92](https://github.com/danikf/tik4net/issues/92))
* PPPoE — `InterfacePppoeClient`, `InterfacePppoeClientMonitor` ([#81](https://github.com/danikf/tik4net/issues/81))
* BGP — `BgpConnection`

### Fixed
* Fix reboot/shutdown causing `IOException` ([#100](https://github.com/danikf/tik4net/issues/100))
* Fix regex rejecting empty property values ([#97](https://github.com/danikf/tik4net/issues/97))
* Ignore `.section` progress sentences in `EnsureSingleResponse` ([#96](https://github.com/danikf/tik4net/issues/96))

---

## 3.5.0.0 (2020/01/01)
### Core
* Support .proplist parameter
* ApiCommand - allow to set parameter type via name prefix e.q. =name or ?name
* ApiCommand.ExecuteSingleRowOrDefault #58
* ApiCommand.ExecuteScalar(target), ExecuteScalarOrDefault(...), ExecuteList(proplist)
* ApiCommand.WithParameter builder pattern support
* ApiConnection.DebugEnabled=true when Debugger.IsAttached
* **Exception tree redesign** 
  * TikConnectionNotOpenException, TikConnectionLoginException 
  * TikCommandTrapException
    * TikNoSuchCommandException 
    * TikNoSuchItemException
    * TikAlreadyHaveSuchItemException
    * TikCommandAmbiguousResultException
  * TikCommandFatalException
  * TikCommandAbortException
  * TikCommandUnexpectedResponseException     
* .NET core 2.2

### Entities
* HotspotIpBinding
* EthernetMonitor
* Added FirewallFilter.Bytes, FirewallFilter.Packets
* Interface.LastLinkDownTime, LastLinkUpTime. Credits: nescafe2002 
* IpRoute (dj3mu)
* BGP: BgpAdvertisements, BgpInstance, BgpNetwork, BgpPeer (dj3mu)
* SystemIdentity (dj3mu)
* SystemRouterboard (dj3mu)
* Users: User, UserGroup (dj3mu)
* FirewalServicePort
* Obsolete classes cleanup

### Fixed
* Duplicit response fields workaround. #51
* FirewallFilter.Protocol default value removed - fix #52
* FirewallNat.DstPort/SrcPort is string now (mortengjesing)
* Unification of login process: **Api_v2, ApiSsl_v2 is now obsolete**. Api and ApiSsl will work for both new and old tik version

## 3.4.0.0 (2018/09/26)
### Entities
* tool/traceroute entity + helpers
* tool/ping helpers
### Fixed
* Command.ExecuteWithDuration fix
* InterfaceMonitorTraffic fix

## 3.3.0.0 (2018/09/03)
### Core
* Support for own tag sent to sync commands in commandText
* Native support for entities loaded in different way than /print
* Connection.LoadByName extension
* Connection extension methods for entity static methods
* Connection .ExecuteNonQuery, .ExecuteScalar extensions
* ApiCommand onDoneCallback for LoadAsync
* Connection.SendTagWithSyncCommand option
### Entities
* InterfaceMonitorTraffic
* WirelessChannels, WirelessSniffer ( (c) AsafMag)
* PPP objects
### Fixed
* Exception from conncetion.Close
* Typo in InterfaceWireless
* Correct behavior when connection was forced to close
* Parallel async commands cancel fix

## 3.2.0.0 (2018/07/06)
### Core
* Connection.Open fixed (mentioned by az1984, hardwarematik)
* New **6.43 login process** supported (credits:DaveSchmid)

## 3.1.0.0 (2018/05/01)
### Core
* **XML documentation** embeded also in *.zip
* Connection open timeout support
* small improvements
### Entities
* WOL support

## 3.0.0.0 (2017/12/30)
### Core
* BETA: **Support for NetCoreApp and NetStandard** (functional with Xamarin on Android devices etc.)
* Some bug fixies and updates

## 2.2.0.0 (2017/05/01)
### Core
* multiline response (script) fix. Credits: pmishka
### Entities
* Adding CapsManRegistrationTable entity and support TimeSpan conversion. Credits: sebastienwarin

## 2.1.0.0 (2016/06/08)
### Core
* .NET 4.6

## 2.0.0.0 (2016/05/28)
### Core
* Encoding support
### Entities
* Refactoring - nested classes removed (**breaking change!**)
* DNS objects added
* Ping object

## 1.8.0.0 (2016/02/18)
### Core
* **API-SSL** support (alpha)
* nuget support
### Entities
* Additional hotspot classes (credits: D-Bullock)
* Mikrotik time helper class (credits: D-Bullock)

## 1.6.0.0 (2016/02/02)
### Core
* Added support for formated commands
### Entities
* Bridge entities (InterfaceBridge, BridgeNat, BridgeFilter)

## 1.5.0.0 (2015/10/16)
### Core
* [TikListMerge](https://github.com/danikf/tik4net/wiki/TikListMerge)
### Entities
* FirewallConnection.ConnectionTracking

## 1.4.0.0 (2015/10/28)
### Core
* Fixed word length calculation (credits: h44z)
* Hotspot user management fixed
* Async API refactoring (cleaning)

## 1.3.0.0 (2015/10/16)
### Entities
* Hotspot users
* Interface (eth/wlan) 

## 1.2.2.0
### Entities
* hotspot user entities

## 1.2.0.0
* Enum support (as field values)
* C# entity code generators

## 1.1.0.0
* .NET 3.5, .NET 4.0, .NET 4.5.2

## 1.0.0.0
* Initial release

## 0.9.7.0
* Deprecated (incompatible) version