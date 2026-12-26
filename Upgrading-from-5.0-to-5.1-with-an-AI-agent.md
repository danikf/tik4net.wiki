# Upgrading from 5.0 to 5.1 with an AI agent

> 🔷 **5.1 is in development; `5.1.0-alpha` is the current prerelease.** See
> [History](History#510-alpha-2026-12) for the full list.

If your project is worked on with an AI coding agent — Claude Code, GitHub Copilot, Cursor, Aider, and the like — you can
hand it the 5.0 → 5.1 upgrade. The prompt below turns the [upgrade guide](Upgrading-from-5.0-to-5.1) into a task list:
update the package, fix the few compile errors, then review what still compiles but means something different.

## Before you run it

- **Commit or stash first**, so the agent's changes land on a clean tree you can review.
- **On 4.x?** Run the [4.x to 5.0 prompt](Upgrading-from-4.x-to-5.0-with-an-AI-agent) first, and check its result.
- **Want your code moved to [TikLink](TikLink)?** That is the optional part B. The agent does it only when you
  change the line `Move to TikLink: no` at the top of the prompt to `yes`, or to the files to move. It needs C# 14
  ([what that means](Upgrading-from-5.0-to-5.1#before-you-start)). Better in a run of its own, once the upgrade is
  committed.

## After it finishes

- **Read the diff** and the agent's list of findings. The agent commits nothing.
- **If you merge bridge ports, WireGuard peers, wireless access lists or channels, hotspot IP bindings or RADIUS servers,
  run the merge in simulate mode against a real router first**: 5.1 also puts those rows in the order of your list.
- **Run your tests.**

---

## The prompt

Copy everything in the box below.

````text
# Agent task: upgrade a .NET project from tik4net 5.0 to tik4net 5.1

Move to TikLink: no

You are upgrading a .NET codebase from **tik4net 5.0.x** to **tik4net 5.1**. Do part A in order. Do part B only if the
line above says `yes` or names files; otherwise do not touch what it covers, and do not raise the C# version.

Authoritative references — read them before touching code:

- Upgrade guide: <https://github.com/danikf/tik4net/wiki/Upgrading-from-5.0-to-5.1>
- Version history: <https://github.com/danikf/tik4net/wiki/History>
- For part B: <https://github.com/danikf/tik4net/wiki/TikLink>

If the project is on tik4net 4.x or older, stop and say so: 4.x → 5.0 is a separate upgrade with its own prompt.

## Working rules

- **Do not commit.** Leave every change in the working tree for the user to review.
- **Keep each file's line endings and encoding** when you edit with shell tools.
- **Do not write to a router** (save, delete, move, merge without simulate) unless the user says so.
- Change only what the upgrade needs. Report anything else you notice.

# Part A — the upgrade

## Step A0 — find what the codebase uses

Search once and put the result in the report. "No hits" lets you skip the items that name that feature; a green build
does not.

- **Target frameworks:** `TargetFramework` in every project and `Directory.Build.props`.
- **Transports:** `TikConnectionType\.\w+`, and the type in the connection strings.
- **Streaming reads:** `LoadWithDurationAsync|LoadUntilDoneAsync|ExecuteListWithDurationAsync|ExecuteListUntilDoneAsync|ExecuteMonitorAsync|AsStreaming|ITikStreamingCommand`.
- **Torch:** `ToolTorch|\.Torch\(|TorchAsync|/tool/torch`.
- **Merges:** `CreateMerge|SaveListDifferences`.
- **Test doubles:** `TikFakeConnection`.
- **Own transports:** `TikConnectionBase|TikCommandConnectionBase`.
- **JSON:** `JsonSerializer` near tik4net entities.

## Step A1 — update the package

1. **Record the baseline.** Build every project and configuration and save the warnings and errors. Judge a build by
   its exit code: the text is in the machine's language.
2. **Look for a second copy of tik4net**: another version in a sibling project, a `HintPath` to `tik4net*.dll`, a
   conditional reference, an installer script that names the DLL. Look in the output folders too: a `bin` left from an
   older build can hold an old `tik4net.dll`, and an installer can take its files from there. All must move to the same version: four helpers changed
   their return type, so a 5.0-built assembly beside the 5.1 DLL throws `MissingMethodException`. Report a copy you may
   not change.
3. **Pick the version.** Read <https://api.nuget.org/v3-flatcontainer/tik4net/index.json>. Use the newest stable `5.1.x`;
   if there is none yet, the newest `5.1.0-` prerelease, and say in the report that it is a prerelease. Write the exact
   version string, not a wildcard. Set it on `tik4net`, `tik4net.testing` and `tik4net.ssh`, whichever are referenced.
   - **A `ProjectReference` to a tik4net checkout** has no version to change. Report the commit the checkout is at
     (`git -C <checkout> log -1 --oneline`) and whether it matches the published version; move it only if the user says so.
   - **A condition that switches between the package and the sources** (on a `CI` variable, say): update the package leg,
     and build **both** legs here and in step A4. The build you run by default covers one of them.
4. **The target framework.** 5.1 ships `netstandard2.0` and `net10.0` builds, no `net8.0`. A `net8.0` / `net9.0` project
   gets the `netstandard2.0` build, which has no streaming reads.
   - Step A0 found no streaming reads: leave the target framework alone.
   - It found some: do **not** retarget on your own. Ask the user to choose `net10.0` or the non-streaming forms
     (`ExecuteListWithDuration`, `LoadWithDuration<T>`, `LoadWithCallbackAsync<T>`). If you cannot ask, leave those errors
     in place and put the question first in the report.
   - In both cases tell the user that .NET 8 and .NET 9 have been out of support since 2026-11-10: a reason to move to
     `net10.0` of its own.
5. **Confirm what was restored**, and put the version in the report.
   - SDK-style project: build with `--no-incremental`, then `dotnet list <project> package`.
   - Old-style (non-SDK) project: neither works there. Restore and build with MSBuild
     (`MSBuild.exe <solution> -restore -t:Rebuild`; `nuget restore` first when it uses `packages.config`), and read the
     version from the `tik4net/<version>` entry in `obj/project.assets.json`, or from `packages.config`.
   - Either way, read the version of **every** `tik4net*.dll` under the output folders and the paths the installer names
     (`(Get-Item <file>).VersionInfo.ProductVersion` in PowerShell). Report the old ones; do not delete them.

## Step A2 — build and fix the compile errors

Build again after each round: one error can hide others.

- **CS1739, `cnt`** on `Ping` / `PingAsync`: the parameter is `count`.
- **CS0266 on `Ping`, `Traceroute`, `RomonPing`, `RomonDiscover`**: they return `IList<T>`. Where the variable is assigned
  a LINQ result later, declare it `IEnumerable<T>`.
- **CS0029, CS0019, CS1503, CS1929, CS1061, CS0453 on `ToolTorch.SrcPort` / `DstPort`**: the type is
  `TikField<TikServicePort?>`. Compare `flow.DstPort.Value?.Number == 8291`; the service name is `.Value?.Name` (null
  over WinBox native). It is null on a flow without ports, such as icmp. Remove code that cut `(winbox)` off the text. Where
  5.0 code had `flow.DstPort.Value ?? ""` for the number as text, write
  `flow.DstPort.Value?.Number.ToString(CultureInfo.InvariantCulture) ?? ""`.
- **CS0029, CS0019, CS0266 on `IpsecProfile.Ppk`**: it is an `IpsecProfile.PpkType` (`No`, `Psk`, `Qkd`, `PskIkeInitial`).
  `false` becomes `No`. The router refused `true`, so ask the user which value such code meant, and report it.
- **CS0121 on `LoadList<T>(null)`, `LoadSingle<T>(null)`, `LoadSingleOrDefault<T>(null)`**: drop the `null`
  (`LoadAll<T>()`, `LoadSingle<T>()`, `LoadSingleOrDefault<T>()`).
- **CS0506 / CS0534 on `Close` or `Dispose`** in a transport of the codebase's own: `Close` becomes
  `protected override void CloseInternal()`, `Dispose` becomes `protected override void DisposeInternal()`.
- **CS0104**: the codebase has a class named like one of the 76 new entities. Qualify it or add a `using` alias. Do not
  replace the codebase's class with the library's; mention in the report that the library now has one.
- **CS0121 on `Reboot`, `Shutdown`, `Run`, `RunScript`, `ExecuteScript`, `StartScript`, `SaveBackup`** or another
  helper: the codebase has its own extension method of that name. Call it as a static method, and report it.
- **CS1061 / CS0246 on a streaming read**: step A1 point 4.

## Step A3 — review what compiles but changed meaning

Do each search even when the build is green. Report every hit as file:line, with what you did or why you left it.

1. **Merges on menus that are ordered now.** Find every `CreateMerge` and `SaveListDifferences` whose entity is
   `BridgePort`, `WireguardPeer`, `WirelessAccessList`, `WirelessChannels`, `HotspotIpBinding` or `Radius`; follow
   generic helpers to their type arguments. 5.0 ignored the order of the expected list there; 5.1 moves the router's rows
   into it. For each, find where the order of the list comes from. If it is arbitrary (a database, a dictionary, a set),
   do not guess the wanted order: report it as **needs a decision**, with the two ways out: sort the list into the
   router's current order before the merge, or accept the list's order.
2. **`Simulate` with three `out` parameters** on such a merge hides the moves. Use the overload with four
   (`inserts, updates, deletes, moves`).
3. **Verbs a menu does not have.** Saving a new `Interface`, `InterfaceEthernet`, `IpService`, `FirewalServicePort`,
   `InterfaceLte` or `IpsecKey`, and deleting one of the first four, throws `InvalidOperationException` before anything
   is sent; 5.0 threw the router's `TikCommandTrapException`. Change a `catch` around such a call.
4. **Torch ports as text, on every transport**: `$"{flow.DstPort}"`, `.ToString()`, string concatenation.
   - CLI transports: the text is now `8291 (winbox)`; it was `8291`. Where it is stored, compared or used as a key, use
     `.Value?.Number`.
   - Binary API and REST: the text was `443 (https)` in 5.0 already, so a lookup by number (a `switch` on `"443"`, a
     dictionary of port names, `int.TryParse`) never matched a port the router has a name for. `.Value?.Number` repairs
     it, and **the program's output changes**: rows that fell into "other" get their name. Report each such site.
5. **REST only: a ping or traceroute monitor without a count** (`LoadWithCallbackAsync<ToolPing>`,
   `<ToolTraceroute>`, or `/ping` through `ExecuteWithCallbackAsync`) throws
   `TikConnectionCapabilityNotSupportedException`; 5.0 gave one echo or round. Add a `count` parameter (1 keeps the 5.0
   result).
6. **CLI transports only (Telnet, SSH, MAC-Telnet, WinBox CLI): several ids in one `.id`** (`"*9,*A"`,
   `string.Join(",", ids)` passed as `.id`). 5.0 removed nothing and reported success; 5.1 acts on every row, and
   throws for one that does not exist. Report each site: rows that silently stayed will now go.
7. **JSON, only for .NET Framework / netstandard2.0 / Unity**: `TikField<T>` is written by System.Text.Json as its value
   (`5`), no longer as `{"State":1,"Value":5,…}`. Find readers of the old shape and stored documents. Newtonsoft.Json is
   not supported.
8. **`TikFakeConnection` predicates that match `"?name="` with nothing after the `=`** for a filter created with a `null`
   value: the word is now `?name`.
9. **Only if the project was on 5.0.0, 5.0.1 or 5.0.2:**
   - from 5.0.0, binary API: a filter parameter whose value is `null` asks "the field is set"; it compared with the
     empty string. For the empty string pass `""`. **First look at reads that feed a merge or a delete**: with a null
     variable such a read matched no row in 5.0.0 and matches every row that has the field now, and those rows are what
     the merge or the loop deletes. Add a null check before the read, and list each site first in the report.
   - from 5.0.1 or older, CLI transports: a ping or traceroute monitor without a count runs until it is cancelled; it
     ended after one echo or round. Check that something cancels it, or add a count.
   - from 5.0.1 or older, WinBox native: raw torch rows use the API's names (`src-port`, `dst-port`, `tx`, `rx`,
     `ip-protocol`).
   - from 5.0.2 or older, WinBox native: a `/file` row's `.id` is `**…` on RouterOS 7.21+; a stored id is stale.

## Step A4 — verify

1. Build every project and configuration (`--no-incremental`, or `-t:Rebuild` with MSBuild; both legs of a conditional
   reference) and compare with the baseline.
2. Run the tests. Name those that need a router or a database and did not run.
3. If a merge exists and the user gave you a router, run it with `Simulate` on unchanged data: inserts, updates, deletes
   **and moves** should be zero. Otherwise list this as a step for the user.
4. Update documents that name the tik4net version (README, AGENTS.md, CLAUDE.md, changelog).

# Part B — optional: move the code to TikLink

Skip this part unless `Move to TikLink` at the top says otherwise. Start only when part A is done and verified.

TikLink is the O/R mapper by menu path: `connection.Link.Ip.Firewall.Filter.LoadAll()` is
`connection.LoadAll<FirewallFilter>()`. The mapper's calls are not deprecated, and both styles mix freely on one
connection. This is a change of style: **the commands sent to the router must stay the same.**

## Step B1 — can the project use it?

- It needs **C# 14**: `net10.0` or `<LangVersion>14</LangVersion>`, and a compiler that knows it. With `dotnet build` that
  is the .NET 10 SDK (`dotnet --version`, and a `global.json` that pins an older one). A project built with **MSBuild** — an
  old-style project always is — takes the compiler from MSBuild: version 18, from Visual Studio 2026 or its Build Tools
  (`MSBuild.exe -version`), whatever SDK is installed. A VB.NET project cannot use it: skip it.
- If you raise `LangVersion`, do that **alone** first, then build and test. In a project that targets less than
  `net10.0`, look for `array.Reverse()`, which can bind to the `Span` method that reverses in place and returns nothing
  (write `Enumerable.Reverse(array)`), and for `array.Contains(x)` inside an expression tree such as an Entity Framework
  query (write `Enumerable.Contains(array, x)`).
- **The build server needs it too.** Look for its definition in the repository (`.github/workflows`, `azure-pipelines.yml`,
  `.gitlab-ci.yml`, a Dockerfile) and for the version there (`dotnet-version`, the image, `global.json`). Where it is a
  version number in the repository, raise it to 10 and say so in the report. Where it is not (a build machine, a shared
  template), ask the user; without an answer stop part B and report it.

## Step B2 — replace the calls

Add `using tik4net.Link;`. Keep `using tik4net.Objects;` in a file that still calls the mapper or names one of its types:
`TikValueList<T>`, `TikListMerge<T>`, `TikField<T>`, `CloneEntity`, `CloneEntityList`, `EntityEquals`, `GetValueOrDefault` on a field
(without it: CS0246, CS1061, CS1501). The entity's own `using` (`tik4net.Objects.Ip.Firewall`) can become unused once nothing in the
file names the class; remove it only if the project treats that as a warning.

Find the node of each entity class in <https://github.com/danikf/tik4net/blob/master/Docs/link-tree.md>: search the
*Node* column for the class name. Do not guess a path. For an entity that is not there (RouterOS 6 only, or the
codebase's own) use `connection.Link.OfList<T>()`, `OfOrderedList<T>()` (`IsOrdered`) or `OfSingle<T>()` (`IsSingleton`).

| Mapper | TikLink (`node` = `connection.Link.…`) |
|---|---|
| `connection.LoadAll<T>()`, `connection.LoadList<T>()` | `node.LoadAll()` |
| `connection.LoadList<T>(filters)` | `node.LoadList(filters)` |
| `connection.LoadSingle<T>()` on a settings menu | `node.LoadSingle()` |
| `connection.LoadSingle<T>(filters)`, `LoadSingleOrDefault<T>(filters)` | `node.LoadSingle(filters)`, `node.LoadSingleOrDefault(filters)` |
| `connection.LoadById<T>(id)`, `LoadByName<T>(name)` | `node.LoadById(id)`, `node.LoadByName(name)` |
| `connection.Save(e)`, `Delete(e)`, `DeleteById<T>(id)` | `node.Save(e)`, `node.Delete(e)`, `node.DeleteById(id)` |
| `connection.Save(e, fields)`, `Save(e, fields, saveMode)` | `node.Save(e, fields)`, `node.Save(e, fields, saveMode)` |
| `connection.Move(e, before)`, `MoveToEnd(e)` | `node.Move(e, before)`, `node.MoveToEnd(e)` |
| `connection.CreateMerge(a, b)`, `SaveListDifferences(a, b)` | `node.CreateMerge(a, b)`, `node.SaveListDifferences(a, b)` |
| `connection.Ping(a, n)`, `Traceroute(a)`, `Torch(i, d)` | `Link.Tool.Ping.Execute(a, n)`, `Link.Tool.Traceroute.Execute(a)`, `Link.Tool.Torch.Execute(i, d)` |
| `connection.RomonPing(id, n)`, `RomonDiscover(d)` | `Link.Tool.Romon.Ping.Execute(id, n)`, `Link.Tool.Romon.Discover.Execute(d)` |
| `connection.GetInterfaceMonitorTrafficSnapshot(i)` | `Link.Interface.MonitorTraffic.Execute(i)` |
| `connection.GetEthernetMonitorSnapshot(i)` | `Link.Interface.Ethernet.Monitor.Execute(i)` |
| `connection.LoadWithCallbackAsync<InterfaceMonitorTraffic>(onRow, token, …)` | `Link.Interface.MonitorTraffic.MonitorAsync(i, onRow, token)` (not in `5.1.0-alpha`) |
| `connection.ExecuteWol(mac)`, `FlushDnsCache()` | `Link.Tool.Wol.Execute(mac)`, `Link.Ip.Dns.Cache.Flush()` |

Every one has an `…Async` twin with the same rename. Where one method uses a node several times, put it in a local:
`var filter = connection.Link.Ip.Firewall.Filter;`.

**Torch with more parameters than the interface keeps every one of them.** `port`, `src-address`, `dst-address`,
`ip-protocol` and the others become properties of `ToolTorchOptions`: `LoadWithCallbackAsync<ToolTorch>(onRow, token, …)` is
`Link.Tool.Torch.MonitorAsync(new ToolTorchOptions(i) { Port = ToolTorchOptions.Any, SrcAddress = "0.0.0.0/0" }, onRow, token)`.
On RouterOS 6 the rows are split by flow because of them; dropping one compiles and returns different rows. `5.1.0-alpha`
has no `ToolTorchOptions`: with that version leave such a call as it is.

**Ping and traceroute with more parameters than the address** likewise: `size`, `interface`, `src-address`, `interval`,
`max-hops` and the others become properties of `ToolPingOptions` / `ToolTracerouteOptions`, and `count` stays an argument:
`Link.Tool.Ping.Execute(new ToolPingOptions(a) { Size = 1400 }, n)`. `5.1.0-alpha` has neither class: leave such a call
as it is with that version.

**A plain read written by hand** (`CreateCommand("/ip/address/print")` and `ExecuteList()`) may become `node.LoadAll()`, but
only if the user asked for it: the code changes from words to typed properties. A hand-written read with `.proplist` reads
only those fields, where `LoadAll()` reads all of them; keep the selection with
`node.LoadList(connection.CreateParameter(".proplist", ".id,list", TikCommandParameterFormat.NameValue))`.

**Leave as they are:** generic code (`LoadAll<T>()` with a type parameter), `CreateCommand` and the other
hand-written commands, `CallCommandSync`, `CreateRawCommand`, `LoadWithCallbackAsync`, `LoadListenWithCallbackAsync`,
`LoadWithDuration`, `DeleteAll<T>`, `DescribeMenu`, the log writers, row verbs with no node (`Renew`, `Release`,
`MakeStatic`, `Enable`, `Disable`, …), and Safe Mode.

If a node has no `Save`, `Delete` or `Move`, the router's menu has no such verb. Do not work around it with `OfList<T>()`;
report the call, which cannot have worked.

## Step B3 — filters (a separate pass)

`node.LoadList` takes the old `CreateParameter` filters unchanged. Turn one into a typed filter only when it is certain
to ask the same:

- `CreateParameter("list", "blocked")` → `x => x.List == "blocked"`; several parameters are joined with `&&`. Find the
  property by its `[TikProperty("…")]` name.
- `CreateParameter("comment", null)` (the field is set) → `x => x.Comment != null`;
  `CreateParameter("-comment", null)` (it is not) → `x => x.Comment == null`.
- **A value from a variable that can be null: leave it.** `CreateParameter("comment", text)` with a null `text` asks for
  the rows with a comment, `x => x.Comment == text` for the rows without one. In a read that feeds a merge or a delete
  neither is what the code meant: report it, and propose a null check before the read.
- `LoadAll().Where(…)` → `LoadList(…)` only when the condition compares fields with values and nothing else uses the full
  list. `StartsWith`, `.Value` and a comparison of two fields stay in LINQ. Fix every **TIK005** warning: that filter
  throws at run time.

## Step B4 — verify

Build and run the tests again. A test on `TikFakeConnection` must pass **unchanged**: a node sends the same commands. A
predicate that no longer matches after step B2 means a wrong node or verb. After step B3 only the filter words may
differ.

**No tests that cover the converted calls?** Compare the commands yourself. In a throwaway console project outside the
repository, reference `tik4net` and `tik4net.testing`, run the old and the new form of each distinct call on a
`TikFakeConnection` of its own (`WithEntities` with a row or two that have an `.id`, `WithNonQuery` for the writes), and
compare `SentCommands`: they must be equal, word for word. Report which calls you compared.

# Final report

- **First line: whether anything was committed** — normally "Nothing committed; the changes are in the working tree for
  your review".
- Decisions the user has to make: the target framework, the order of a merge.
- What step A0 found, and which items you skipped because of it.
- The version before and after, whether it is a prerelease, and any second copy of tik4net.
- Compile errors fixed, by pattern; warnings that are new since the baseline.
- Every step-A3 finding: file:line, what it was, what you did or why you left it.
- Part B, if done: files moved, calls left on the mapper and why, filters converted.
- Anything you could not verify, such as code that needs a router.
````

---

See [Upgrading from 5.0 to 5.1](Upgrading-from-5.0-to-5.1) for the same material with the reasoning behind each change,
and [History](History#510-alpha-2026-12) for the full 5.1 changelog.
