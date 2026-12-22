# Upgrading from 4.x to 5.0 with an AI agent

> 🔷 **5.0.0 is the first stable 5.x release.** See
> [History](History#500-2026-12-09) for the full list.

If your project is worked on with an AI coding agent — Claude Code, GitHub Copilot, Cursor, Aider, and the like —
you can hand it the 4.x → 5.0 upgrade. The prompt below turns the [upgrade guide](Upgrading-from-4.x-to-5.0) into a task list: update the package,
fix the compile errors the new entity value model raises (each has one mechanical rewrite), then review the handful
of places that still compile but mean something different.

It was written from two real upgrades: a .NET Framework 4.7.2 Windows-service solution that merges firewall and
queue rules onto routers with `CreateMerge` (about 30 compile errors in two rounds, all mechanical, plus one behaviour change that would
have rewritten every rule on the first run), and a net9.0 console tool (about 20 sites in one file, two rounds), and
refined on two prerelease-to-prerelease upgrades. Namespaces, type names, the
connection API and the package layout are unchanged from 4.0, except that `CreateRawCommand` needs the raw facet.

## Before you run it

- **Commit or stash first**, so the agent's changes land on a clean tree you can review.
- **Already on a 5.0 prerelease?** The same prompt covers it: the agent fixes whatever the build reports, searches
  for the behaviour changes of the prereleases you cross (the section after step 1), and then verifies.
- If the project has **its own `[TikEntity]` classes**, the agent converts them to `TikField<T?>` (step 3 of the prompt):
  a plain mapped property other than `.id` is refused when the entity is first used.
- If your code **merges or compares entity lists** (`CreateMerge`, `SaveListDifferences`, your own diffing), say so
  in the prompt: that is where the upgrade can compile cleanly and still be wrong.

## After it finishes

- **Read the diff**, and above all the agent's list of behaviour-review findings (step 5 of the prompt). The agent
  commits nothing; its report says so.
- **Run a merge in simulate mode against a real router** before the first save: `Simulate(out …)` should report
  zero updates when nothing changed in your data. A non-zero count on an unchanged expectation is the trap in step 5.4
  of the prompt — an expected row assigns a value the router does not print for that row.
- **Run your tests.** A test that compares an entity property with `Assert.AreEqual(value, entity.Prop)` compiles
  and now always fails (wrapper vs. value) — that is the good case; `object.Equals` in production code fails
  silently.

---

## The prompt

Copy everything in the box below.

````text
# Agent task: upgrade a .NET project from tik4net 4.x to tik4net 5.0

You are upgrading a .NET codebase from **tik4net 4.0.x** to **tik4net 5.0**. Work through the steps in order.
Do not skip the review in step 5 or the verification in step 6.

Authoritative references — read them before touching code:

- Upgrade guide: <https://github.com/danikf/tik4net/wiki/Upgrading-from-4.x-to-5.0>
- Entity value model: <https://github.com/danikf/tik4net/wiki/High-level-API-custom-entities>
- Version history: <https://github.com/danikf/tik4net/wiki/History>

## What changed (the one thing)

Every mapped entity property (except `.id`) is now `TikField<T?>` instead of `T` / `T?`:
`string?` → `TikField<string?>`, `bool?` → `TikField<bool?>`, an enum → `TikField<TheEnum?>`, and so on.
A `TikField<T>` knows whether the router printed the field:

- `State`: `Absent` (the router did not print it), `Present`, or `Unparsed` (printed, but `T` cannot hold the word —
  e.g. an enum member this tik4net version does not know). `RawValue` holds that word.
- `.Value` — the value; `null` when absent; **throws `TikUnparsedValueException`** when unparsed.
- `.GetValueOrDefault()` — like `Nullable<T>`: `false`/`0` for a value type, `null` for a reference type. Never throws.
- `.GetValueOrDefault(fallback)`, `.TryGetValue(out v)` — tolerant forms.
- `== x` compares a present value; `== null` means "has no value". `ToString()` is the router's own spelling
  (`jump`, not `Jump`; `""` when absent).
- Assignment is implicit: `rule.Comment = "x"`, `rule.Disabled = true`, `row.Interface = null` all compile.
- A field that holds **several values** is `TikField<TikValueList<T>?>`: an immutable list, compared without regard to
  order. Firewall ports are `TikValueList<TikPortRange>`, bridge `VlanIds` and netwatch `HttpCodes`
  `TikValueList<TikNumberRange>`, `connection-state` `TikValueList<FirewallConnectionState>`,
  most other lists (DNS servers, queue targets, VLAN members, address lists, logging topics) `TikValueList<string>`.
  Build one with `new TikValueList<string>("a", "b")`, or from the router's spelling with
  `TikValueList<TikNegatableValue<FirewallTcpFlag>>.Parse("syn,!ack")` (there is no implicit string → list conversion); change one with `.With(x)` /
  `.Without(x)` and assign the result back. Each item is a `TikValue<T>`: a value, or a word `T` lacks (`IsWord`, `RawValue`). On a list whose members the router negates one by one (`tcp-flags`, `hotspot`, logging `topics`) `T` is a `TikNegatableValue<…>`, with its own `IsNegated` (`flag.Value.IsNegated`).
- A matcher RouterOS negates (`src-address=!10.0.0.0/8`) is a `TikNegatableField<T>`. A 4.x string in the router's
  spelling (`rule.SrcAddress = "!10.0.0.0/8"`) compiles unchanged and reads back `IsNegated`, with `.Value` the
  address; keep it. A negated number is `TikNegatableField<T>.Not(x)`, a negated list `TikValueList<TikPortRange>.Not(22, 8291)`;
  a negated list member `TikNegatableValue<FirewallTcpFlag>.Not(FirewallTcpFlag.Ack)` (`"!debug"` for a string member). Code that stripped the `!` by hand
  (`.Substring(1)`, `.StartsWith("!")`) reads `.Value` and `.IsNegated`.

Other changes that follow from it:

- Enums have no `Unknown` member any more (an unknown word reads `Unparsed`).
- `DefaultValue` on an entity property is documentation only: a load no longer fills a field the router did not
  print with it, and an add sends exactly what you assigned.
- Custom entities (your own `[TikEntity]` classes) are **not** changed by the package: their plain `T?` properties
  keep the 4.x behaviour. Converting them is optional and recommended — step 3.

## Working rules

- **Do not commit.** Leave every change in the working tree for the user to review; the final report says that
  nothing was committed.
- **Keep each file's line endings and encoding** (CRLF or LF, a BOM or none) when you edit with shell tools. Git's
  `LF will be replaced by CRLF` messages on Windows are not a defect; do not "fix" them.
- **A warning is fixed like an error.** A CS0618 that is new since the step-1 baseline and whose message names a
  tik4net replacement is rewritten by its pattern in step 2, not only reported.

## Step 0 — find what the codebase uses

Much of this prompt covers features a given codebase never touches. Search once, up front, and put the result in the
report:

- **Transports:** `TikConnectionType\.\w+` and the connection strings' type. An item naming only transports not in
  that list is skipped.
- **Monitors:** `ExecuteWithCallback|LoadWithCallback|LoadListenWithCallback|CancelAndJoin`. No hits: skip the
  monitor pattern in step 2 and the monitor items of step 5 item 12.
- **Test doubles:** `TikFakeConnection|TikFakeCommand`. No hits: skip every item about the fake.
- **Own entities:** `\[TikEntity`. No hits: skip step 3.
- **Own transports:** `TikCommandConnectionBase|CliConnectionBase|: *ITikConnection\b`. No hits: skip every
  "transport of your own" item.
- **Merges and diffs:** `CreateMerge|SaveListDifferences|Simulate\(`. No hits: skip step 5 item 4 and step 6 point 3.
- **Raw commands:** `CreateRawCommand|CallCommandSync|CallCommandAsync`. No hits: skip the raw-facet items.

Skip by these searches only, never because the build is green: a *(behaviour)* item does not show in the build.

## Step 1 — update the package

**Before changing anything, record the build's warnings.** Build each project and configuration you will build in
step 6 and save the list of warnings (code, file, line). The final report names only warnings that are **new** after
the upgrade; a warning from a project that does not reference tik4net (an MSB3243 assembly conflict, say) is not the
upgrade's. Judge a build by its exit code, not by its text: `dotnet` and MSBuild print in the machine's language, so
"Build succeeded" may not appear (or set `DOTNET_CLI_UI_LANGUAGE=en` for the run).

**Look for a second copy of tik4net.** Search every project the build compiles — sibling-repository
`ProjectReference`s included — for another tik4net: a `PackageReference` on a different version, a `ProjectReference`
to a tik4net checkout, or a `<Reference>` / `HintPath` to a `tik4net*.dll` (in `libs/`, `packages/`, a shared folder).
Search the installer and packaging too — WiX `.wxs`, Inno Setup `.iss`, `.nuspec`, deploy and copy scripts, `Content`
/ `None` items with `CopyToOutputDirectory` — for an entry naming `tik4net*.dll`, or an assembly of the codebase's own
that wraps tik4net: such a list ships whatever DLL it names, whatever the build restored. An entry that no project
in the build references (a wrapper DLL built elsewhere, or no longer built at all) is still a finding: the build never
produces it, so the installer ships a stale copy or fails. Report it; do not skip it as "not referenced".
Two versions in one output folder build and fail at run time (5.0's sync loads return `IList<T>`, so a 4.x-built
assembly calling them throws `MissingMethodException`). Bring every copy to the same version, or report the ones you
may not change.

Then look up the newest published stable 5.x version at
<https://api.nuget.org/v3-flatcontainer/tik4net/index.json> (the last `5.` entry with no `-` suffix), and use that
**exact** version string (e.g. `5.0.0`): a wildcard like `5.0.x` is not a version NuGet accepts. A local build of tik4net master can differ from what is published; upgrade against the published package
unless the user says otherwise.
Change the `tik4net` package reference to that version (and `tik4net.testing` if used). Keep the reference form the
project already uses (SDK `PackageReference`, non-SDK `<PackageReference><Version>`, or a source `ProjectReference`).
Update every leg of a conditional reference (e.g. a `CI` PackageReference beside a local ProjectReference) to the
same version, and build each leg; a leg left on 4.x no longer compiles. If that version cannot be restored, say so in
the report.

**A source reference** (`ProjectReference` to a tik4net checkout) has no version to change. Report the commit or tag
the source is at (`git -C <tik4net checkout> log -1 --oneline`) and whether it matches the published version you
looked up: `git -C <tik4net checkout> describe --tags --exact-match` names `v<version>` (e.g. `v5.0.0`) only
when it does. Where the project builds against both (a conditional reference), a checkout on another commit means the
two legs compile against different libraries — say so in the report. Upgrade the checkout only if the user says so.

**Confirm what was restored.** A green build proves nothing about the version when nothing was rebuilt. After
changing the reference, restore and build with `--no-incremental` (MSBuild: `/t:Rebuild`), then check the resolved
version: `dotnet list <project> package`, or the `tik4net/<version>` entry in `obj/project.assets.json`. Neither is
enough on its own: `dotnet list package` does not work for a non-SDK (.NET Framework) project, and `obj/` can hold a
stale `project.assets.json`. Also read the version of the `tik4net.dll` that landed in each output folder
(`(Get-Item <output>\tik4net.dll).VersionInfo.ProductVersion` in PowerShell); this also catches a second copy that
overwrote it. Put the versions in the report.

Do not add `tik4net.objects` or `tik4net.entities` references — the mapper ships inside the `tik4net` package.

## Already on a 5.0 prerelease?

If the project already builds against a 5.0 build, the 4.x → 5.0 work (steps 2–5) is done; only the changes between
prereleases are left.

**From `5.0.0-alpha7` the bump is the version number only.** Do step 1, build, check the single `5.0.0-alpha7` →
`5.0.0` item at the end of this section (it applies only if step 0 found a WinBox native transport), update the
documents that name the version (rule 3 below), then go to step 6. Read the rest of this section and steps 2–5 only if
the build reports something.

From an earlier prerelease, three rules, in this order:

1. **The build: fix everything it reports, whatever version you started from.** Do step 1, build, and fix every new
   error and warning with the step-2 table **and the patterns listed after it**. The version headings below say when a
   change landed; do not use them to decide whether to fix what the build shows. A leg that already failed before the
   bump (a source checkout ahead of the package, say) is part of the baseline: record its errors in step 1 and report
   which of them the upgrade fixed.
2. **The searches: only for the versions you cross.** Items marked *(behaviour)* compile unchanged and mean something
   else at run time. For every version newer than the one you started from, do the search each *(behaviour)* item
   names, even when the build is green, and put each search and its hits (or "none") in the report. An item that
   names a transport step 0 did not find is "not applicable": record that and skip its search.
3. **The documents that name the version.** Search README, AGENTS.md, CLAUDE.md, changelogs and similar files for the
   old version string (e.g. `5.0.0-alpha7`) and update the ones that state the current version. Leave history entries
   (a changelog line, "upgraded from … on …") as they are. An outdated AGENTS.md misleads the next agent.

Then go to step 6. Skip steps 3–5 unless the build fails in a way the items below do not explain, or the user asks
for the full review.

**A local build of master from before `5.0.0-alpha`** (before 2026-10-04): the property type was called
`TikValue<T>`; it is now `TikField<T>`, and `TikValue<T>` is the type of one **list item**. Code that only reads
`.Value` / `.GetValueOrDefault()` keeps compiling. Rename an explicit `TikValue<T>` used as a *property* type (your own
entities, helper signatures) to `TikField<T>`, then continue with the `5.0.0-alpha` → `alpha2` items.

**`5.0.0-alpha` → `5.0.0-alpha2`:**

- *(compile)* **Negation is in the type.** A property declared with `Negatable = true` (your own entities) is a
  `TikNegatableField<T>`; drop the option. `TikValue<T>.Not(x)` / `TikValue<T>.FromWire(w)` assigned to a field
  becomes `TikNegatableField<T>.Not(x)` / `TikField<T>.FromWire(w)`.
- *(compile)* **Negated list members are their own item type.** `NegatableMembers = true` is gone: declare the list
  `TikField<TikValueList<TikNegatableValue<T>>?>` and write a negated member as `TikNegatableValue<T>.Not(x)`
  (`"!debug"` for a string). `TcpFlags`, `Hotspot` and `SystemLogging.Topics` are such lists.
  `TikValue<T>.Not`, `TikValue<T>.IsNegated`, `WithoutNegation` and `TikValueList<T>.HasNegatedItems` are gone;
  `TikValue<T>.FromWire(w)` list items stay.
- *(behaviour)* **A list item containing `,` throws `ArgumentException`** — at run time, so a clean build does not show it, and
  warning TIK003 catches only a constant. Find every `new TikValueList<…>(x)`, `TikNegatableValue<…>.Not(x)`,
  `TikValue<…>.FromWire(x)` and `.With(x)` whose argument is not a constant, trace where `x` comes from (config,
  database, user input, another router field), and where it can hold several comma-separated values use
  `TikValueList<T>.Parse(x)` instead. List each site and its source in the report.
- *(behaviour)* **A refused API login is a `TikConnectionLoginRefusedException`.** Over `Api` / `ApiSsl`, a user whose group lacks
  the `api` policy (and any other `!trap` answering `/login`) used to surface as `TikCommandTrapException` from
  `Create` / `Open`. Search for `catch (TikCommandTrapException` around connection creation and catch
  `TikConnectionLoginException` (the base of the refused exception) there instead, or as well.

**`5.0.0-alpha2` → `5.0.0-alpha3`:**

- *(behaviour)* **An add without its `.id` throws `TikAddIdNotReadException` on every transport.** Search for
  `catch (TikCommandEmptyResponseException` around an add's `ExecuteScalar`, and for an add's `ExecuteScalarOrDefault`
  whose default is checked: both now see `TikAddIdNotReadException`. Handle it as *Exception handling* describes (look
  the row up by a field the add set; never retry the add).
- *(behaviour)* **WinBox native's `SafeModeUnroll()` closes the connection** instead of throwing `NotSupportedException`. Search for
  `catch (NotSupportedException` around it; after the call, check `IsOpened` and open a new connection to continue.
- *(behaviour)* **One open-failure taxonomy.** A REST open to a port that refuses is a `SocketException` (was `IOException`), and
  one whose probe gets no answer is a `TikConnectionLoginNoAnswerException` (was `IOException`). Over the binary API a
  login failure that is neither a refusal nor a protocol mismatch (a receive timeout, a reset) is a
  `TikConnectionLoginException` wrapping it. Search for `catch (IOException` around REST opens.
- *(compile)* **WinBox native's `configure` takes the interface.** A method group passed as `configure` to
  `CreateWinboxNativeConnection(Async)` / `CreateWinboxNativeMacConnection(Async)` whose parameter is
  `WinboxNativeConnection` / `WinboxNativeMacConnection` takes `ITikWinboxNativeConnection` /
  `ITikWinboxNativeMacConnection` instead; lambdas need nothing. A class of your own implementing
  `ITikWinboxNativeConnection` adds `PathAlias`, `PathOverride` and `FieldOverride`.
- *(compile)* **`TransportDiagnostic` is gone** (it was never invoked). Delete every assignment to it; where the output was
  wanted, use `TikWireTrace`.
- *(compile)* **A transport of your own derived from `TikCommandConnectionBase`:** rename `_cmdLock` to `CommandLock`.
- *(compile)* **A transport of your own: `Open` / `OpenAsync` are not virtual** (CS0506, CS0534). Rename the overrides to
  `protected override void OpenInternal(…)` / `protected override Task OpenInternalAsync(…, CancellationToken)`, the
  portless ones too, and delete any `TikPassword.Resolve` at their start: `OpenInternal` receives the password itself.
- *(compile)* **`WinboxNativeMacConnection.DefaultPort`** no longer compiles (the class is internal, see
  `5.0.0-alpha6` → `5.0.0-alpha7`); where it was meant as the TCP port, use `TikConnectionType.WinboxNative.DefaultPort()`,
  otherwise `TikConnectionType.WinboxNativeMac.DefaultPort()` (UDP 20561).
- *(compile)* **`CliConnectionBase` cannot be derived outside tik4net** (CS0122 on its constructor or members, CS0115 on
  an `override` of `SafeModeTake` / `SafeModeRelease` / `SafeModeUnroll`): apply the Step 2 pattern for it.

**`5.0.0-alpha3` → `5.0.0-alpha4`:**

- *(behaviour)* **Plain mapped properties are refused.** Every `[TikProperty]` except `.id` on the project's own entities is a
  `TikField<T?>` or `TikNegatableField<T?>`: do step 3. `.id` is a `string`. `UnsetOnDefault`, `[TikEnumUnknown]` and
  `GetUnknownWord` are gone; a `[Flags]` enum or a `TimeSpan` as a field's value is refused.
- *(compile)* **`TikTimeHelper` is gone.** `FromTikTimeToTimeSpan(x)` → `TikDuration.ParseTimeSpan(x)`; `FromTikTimeToSeconds(x)` →
  `TikDuration.ParseTimeSpan(x).TotalSeconds`, and check for a word first, since `none` read 0 and now throws;
  `ToTikTime(n)` → `TikDuration.FromTimeSpan(TimeSpan.FromSeconds(n)).ToString()`, where zero is `0s`, not `none`: a
  caller relying on `none` writes `TikDuration.FromSpecial(TikDurationSpecial.None)`.
- *(compile)* **`Uptime` and `DhcpServerLease.ExpiresAfter` are `TikField<TikDuration?>`** (were `TimeSpan`): read
  `x.Uptime.Value?.Value` for the `TimeSpan?`.
- *(behaviour)* **`TryParse` means "`Parse` would not throw", on every value type.** Search for `TikDataRate.TryParse`: it is `true` for
  `unlimited` now; where it asked "is this a number", call `TikDataRate.TryParseNumber(text, out long number)`.
- *(behaviour)* **`TikDuration.Parse`, `TikDataRate.Parse`, `TikRatePair.Parse` and the implicit conversions from `string` throw
  `FormatException` on a word the library does not know.** Search for code reading `Kind == TikValueKind.Unknown` after a
  read: such a word now reads `State == TikFieldState.Unparsed`, with the word in `RawValue`. To send one, write
  `TikDuration.FromToken(word)` or `TikDataRate.FromToken(word)`.
- *(behaviour)* **An empty value on a typed field reads `Absent`** (it read an assigned `null` on a duration, a rate, a pair or a hex
  number, and `Unparsed("")` on a number, an enum or a range). A `string` still reads `""`, a list the empty list, a
  presence flag `true`, and a `bool` not declared one stays `Unparsed("")`.
- *(compile, behaviour)* **The protocol, group and policy sets are enum lists** (were `string`): the servers' and `SstpClient`'s
  `Authentication` and the clients' `Allow` → `TikValueList<PppAuthentication>`; `IpsecProfile.DhGroup` →
  `TikValueList<IpsecDhGroup>`; `SystemScript.Policy` and `SystemScheduler.Policy` → `TikValueList<SystemScriptPolicy>`;
  `UserGroup.Policy` → `TikValueList<TikNegatableValue<UserPolicy>>`; the wireless and CAPsMAN `AuthenticationTypes`
  → `TikValueList<WirelessAuthenticationType>`; `WifiSecurity.AuthenticationTypes` and `DhGroups` →
  `TikValueList<WifiAuthenticationType>` and `TikValueList<WifiDhGroup>`. Replace `"a,b"` with
  `new TikValueList<…>(X.A, X.B)` and a string comparison with `.ToString()` or the items. `L2tpClient.AuthMethod` is
  gone: use `PppAuthentication`. Search for every assignment to `UserGroup.Policy`: the value is now the group's whole
  set (the mapper denies every policy the loaded value had and the new one leaves out), so code that assigned only the
  policies to ADD to an existing group now revokes the rest; rewrite it to add to the loaded value
  (`group.Policy.Value!.Without(TikNegatableValue<UserPolicy>.Not(UserPolicy.X)).With(UserPolicy.X)`). A save of a group
  that was never loaded, with a `Policy`, throws `InvalidOperationException`; load it first. List each site in the
  report.
- *(compile)* **The cipher, algorithm, method and rate sets are enum lists** (were `string`): `IpsecProposal.AuthAlgorithms` →
  `TikValueList<IpsecAuthAlgorithm>`, `IpsecProposal.EncAlgorithms` → `TikValueList<IpsecProposalEncAlgorithm>`,
  `IpsecProfile.EncAlgorithm` → `TikValueList<IpsecProfileEncAlgorithm>`, `HotspotServerProfile.LoginBy` →
  `TikValueList<HotspotLoginMethod>`, `Radius.Service` → `TikValueList<RadiusService>`, `OspfInstance.Redistribute` →
  `TikValueList<RoutingRedistribute>`, `BgpPeer.AddressFamilies` → `TikValueList<BgpAddressFamily>`, `OvpnServer.Auth`
  and `Cipher` → `TikValueList<OvpnAuth>` and `TikValueList<OvpnCipher>`, the SSTP `Ciphers` →
  `TikValueList<SstpCipher>`, `WifiSecurity.Encryption` → `TikValueList<WifiCipher>`, `WifiAccessList.Days` →
  `TikValueList<WifiAccessListDay>`, the wireless security profile's `UnicastCiphers`/`GroupCiphers` and the CAPsMAN
  `Encryption`/`SecurityEncryption` → `TikValueList<WirelessCipher>`, the wireless and CAPsMAN legacy rate lists →
  `TikValueList<WirelessRate>`, their HT MCS lists → `TikValueList<WirelessHtMcs>`, `Certificate.KeyUsage` and
  `TrustStore` → `TikValueList<CertificateKeyUsage>` and `TikValueList<CertificateTrustStore>`. `IpsecIdentity.EapMethods`,
  `BgpConnection.Templates`, `OvpnServer.PushRoutes`/`PushRoutesIpv6` and the VHT MCS lists become
  `TikValueList<string>`. Rewrite them as for the sets above.
- *(compile)* **The radio chain lists and the DHCP alert's MACs are lists** (were `string`): `WifiConfiguration.Chains`/`TxChains`,
  `CapsManConfiguration.RxChains`/`TxChains` and `InterfaceWireless.HtRxchains`/`HtTxchains` → `TikValueList<int>`
  (`"0,1"` becomes `new TikValueList<int>(0, 1)`), `DhcpServerAlert.ValidServer` → `TikValueList<string>`. A merge
  compares them by members, so code that sorted the value to keep a merge from resending it can drop the sort.
- *(behaviour)* **A dropped session under a running callback on `WinboxCliMac` ends in the error callback**; alpha3 logged in again
  and the callback carried on. Search for `ExecuteWithCallback` / `LoadWithCallback` on that transport and report each
  one that relied on surviving a drop.
- *(compile)* **`new TikEntityMetadata(type)` is internal:** use `TikEntityMetadataCache.GetMetadata<T>()`. A read of an accessor's
  `DefaultValue` becomes a read of the property's `TikPropertyAttribute`; `HasDefaultValue`, `UnsetOnDefault` and
  `IsNullable` are gone.
- *(compile)* **`CreateRawCommand` is on `ITikRawSentenceConnection`** (CS1929 on a plain `ITikConnection`): apply the
  Step 2 pattern for it.
- *(compile)* **`InterfaceEthernet.FlowControlAuto` is gone** (CS1061, CS0117 in an object initializer; it was an `[Obsolete(error)]` member already):
  delete the use. RouterOS has no such field.
- *(behaviour)* **REST on RouterOS before 7.1 fails at the open** with `TikConnectionProtocolMismatchException` (it
  opened, and the first command threw `TikNoSuchCommandException`). Search for `TikConnectionType.Rest` /
  `RestSsl` and for a `catch (TikNoSuchCommandException)` around the first command after a REST open; report each one
  that can reach a RouterOS 6 router, and catch the open's exception there instead.
- *(behaviour)* **`onDone` means success**: `ExecuteWithCallback` / `LoadWithCallback` call it only when the command
  ended without an error (or by `Cancel()` / your own `Close()`). Search for every `onDone` / `onDoneCallback` argument
  and handle it as Step 5 item 12 says.
- *(behaviour)* **`TikFakeCommand` behaves as the binary API's command** (tests only): a read's unformatted parameter
  is a filter, an empty or doubled answer throws, a registered trap throws the classified exception
  (`TikNoSuchItemException`), `Cancel()` ends in `onDone`, `WithValue` converts to the field's type, and the fake
  declares the binary API's flags (`RawCommand`, and `Streaming` on net8.0). A member behind a cleared flag throws
  `TikConnectionCapabilityNotSupportedException` (Safe Mode without `SafeMode`; `CallCommandSync`, `CallCommandAsync`,
  `CreateRawCommand` without `RawCommand`). Run the tests that use `TikFakeConnection`; a newly red one usually asserted
  what the old fake did, not what a router does — handle it as Step 5 item 7 says, and report each test you changed.

**`5.0.0-alpha4` → `5.0.0-alpha5`:**

- *(compile)* **`SetKeepsUnnamedHalf` / `SetKeepsUnnamedMembers` are one `SetBehaviour`** on `[TikProperty]` (CS0246 or CS0117):
  - `SetKeepsUnnamedHalf = true` → `SetBehaviour = TikListSetBehaviour.KeepsUnnamedHalf`;
  - `SetKeepsUnnamedMembers = true` → `SetBehaviour = TikListSetBehaviour.KeepsUnnamedMembers`;
  - delete either one where it was `false`.
- *(compile)* **The positional `[TikEntity]` constructor is gone** (CS1729): do step 3's item 9.
- *(compile)* **Eleven `string` durations are `TikField<TikDuration?>`** (CS0029 on an assignment, CS0019 on a string comparison):
  - `IpDhcpServer.DelayThreshold`;
  - `WirelessSecurityProfile.GroupKeyUpdate` and `RadiusMacCaching`;
  - `HotspotUserProfile.StatusAutorefresh`;
  - `WirelessRegistrationTable.LastActivity`;
  - `HotspotActive.UpTime`, `IdleTime`, `SessionTimeLeft` and `IdleTimeout`;
  - `DnsCache.Ttl` and `DnsCacheAll.Ttl`.

  Assign `(TikDuration)"5m"`; read `x.Ttl.Value?.Value` for the `TimeSpan?`, and `.Value?.Special` for a word such as
  `disabled`.
- *(compile)* **The domain verbs on entity classes, `StoreLeasesDisk` and `GenerateIpsecKey(…, "2048")`** give CS0618 or CS0029:
  apply the Step 2 patterns for them.
- *(behaviour)* **A missing MAC throws** (`new MacAddress("")`, `ExecuteWol("")`); a write on the binary API that a `Close()` or a
  lost connection interrupts throws; a quiet binary-API monitor keeps running past `ReceiveTimeout`. Do Step 5's items
  for each one.
- *(behaviour)* **`EntityToString()` prints an `IsSensitive` field as `***`.** Report each place that parsed a secret out of that
  text.
- *(behaviour)* **WinBox native refuses a router that does not answer EC-SRP5** (`TikConnectionLoginException`, naming
  `AllowLegacyWinboxLogin`). Report each connection to a router before RouterOS 6.43; do not set the option on your
  own, since it accepts a session in clear.
- *(behaviour)* **The catalog cache is under local application data** (it was under the temporary directory). Report any code or
  deployment script that pre-seeds, mounts or cleans `%TEMP%\tik4net` or `/tmp/tik4net`.
- *(compile)* **A transport of your own implementing `ITikTlsConnection` or `ITikSshKeyConnection`** must add
  `CertificateFingerprint` or `SshHostKeyFingerprint` (`string?`).
- *(compile)* **New warning TIK004:** handle it as Step 5 says.

**`5.0.0-alpha5` → `5.0.0-alpha6`:**

- *(compile)* **The sync loads return `IList<TEntity>`**: `LoadAll`, `LoadList`, `LoadWithDuration` on a connection, and
  `LoadList` / `LoadWithDuration` on an `ITikCommand` — the type the async twins already returned. Source-compatible
  (`var`, `foreach`, LINQ and an `IEnumerable<T>` variable all keep compiling), binary-breaking: rebuild every project
  that calls them. A `.ToList()` straight on the result only copies the list; drop it unless the code needs a copy of its
  own or calls a `List<T>`-only member on it (`FindIndex`, `Sort`, `RemoveAll`, `ForEach`). Change nothing else.
- **New, nothing to change:** `Tik.Wire("…")` assigns the console's spelling to any property, and
  `TikField<T>.Parse` / `TryParse` exist. Do not rewrite working `(TikDuration)"1d"` casts to it.
- **New, nothing to change:** `DeleteById<T>(id)` / `DeleteByIdAsync<T>(id)` remove a row by its `.id` without loading
  it. Do not rewrite working `Delete(entity)` calls to it.
- *(behaviour)* **`Create(TikConnectionType.Ssh)` needs no `Tik4NetSsh.Register()`**; without the package it throws
  `InvalidOperationException` (was `NotImplementedException`). Change a `catch (NotImplementedException)` around it.
- *(compile)* **`TikSpecialProperties.CliStats` / `CliFlags` / `CliJson` / `CliSensitive` are obsolete errors** (CS0619): delete
  the `AddParameter` / `CreateParameter` that names one; there is no replacement. A hand-built command loaded with
  `command.LoadList<T>()` now gets the entity's counters, secrets and flags over the CLI transports; report such sites,
  change nothing.
- *(compile)* **CS0618 on `IncludeDetails`** in a custom `[TikEntity]`: apply the Step 2 pattern for it.
- *(behaviour)* **A password beginning with `plain:`, `dpapi:`, `env:` or `file:` is read as a reference** (`env:` and
  `file:` throw in a setup's constructor and `Open`). No build error marks it. Handle both sources as Step 2 says: wrap
  a password a user types in `TikPassword.Plain(…)`, and check every configured password for the four prefixes.

**`5.0.0-alpha6` → `5.0.0-alpha7`:**

- *(behaviour)* **A callback that throws ends its monitor on every transport** (`ExecuteWithCallback`,
  `LoadWithCallback`, `LoadListenWithCallback`): the command is stopped, no later row is delivered, and the error
  callback receives the exception. Search for the three calls. Where the row callback can throw and the code expects
  the monitor to go on (the binary API used to swallow the exception), report the site and suggest catching inside the
  callback; change nothing else.
- *(behaviour)* **WinBox native fails an open whose `.jg` catalog cannot be read** (`TikConnectionLoginException`).
  Search for `CatalogHandlerCount`: a check for `0` after an open is dead code now. Report it; remove it only if the
  user agrees.
- *(compile)* **CS0618 on `ConnectionFactory.OpenConnection` / `OpenConnectionAsync` / `CreateConnection`**: apply the
  Step 2 pattern for it. Do the password search of step 2 after this rewrite: it covers both forms.
- *(compile)* **`tik4net.Objects.System` is `tik4net.Objects.TikSystem`** (CS0234 / CS0246): apply the Step 2 pattern.
- *(compile)* **`SafeModeGet()` is the property `IsSafeModeHeld`** (CS1061), and `TikFakeConnection.SafeModeActive` is
  `IsSafeModeHeld` too: apply the Step 2 pattern.
- *(compile)* **`CreateCommand(defaultParameterFormat)` is removed** (CS0619), and **`TikFakeConnection.Capabilities` is
  read-only** (CS0200) with **`TikFakeParameter` gone** (CS0246): apply the Step 2 patterns.
- *(behaviour)* **A connection timeout of zero or less throws** `ArgumentOutOfRangeException` (`ConnectTimeout`,
  `ReceiveTimeout`, `SendTimeout` on the connection, the setup and `TikFakeConnection`; also `TimeSpan.MaxValue`). Search
  for those three assigned `TimeSpan.Zero`, a negative span, `TimeSpan.MaxValue` or a computed span, and for
  `connectTimeout=0` / `receiveTimeout=0` / `sendTimeout=0` in connection strings and configuration. Rewrite a literal
  zero or negative to `Timeout.InfiniteTimeSpan` (`infinite` in a connection string) and `TimeSpan.MaxValue` to
  `Timeout.InfiniteTimeSpan`, without asking; report a computed value that may reach zero.
- *(compile)* **`ValueOrDefault(x)` is an obsolete error** (CS0619): write `GetValueOrDefault(x)`, without asking. It returns
  `x` for an assigned `null` too, where `ValueOrDefault` returned the `null`: where the code relied on telling an
  assigned `null` from the fallback, report the site.
- *(compile)* **The transport classes are internal** (CS0122 on `TelnetConnection`, `RestConnection`,
  `MacTelnetConnection`, `WinboxCli(Mac)Connection`, `WinboxNative(Mac)Connection`, `SshConnection`, `CliConnectionBase`):
  apply the Step 2 pattern.
- *(compile)* **Monitors return a `Task`** (CS0619 on `ExecuteWithCallback`, `Cancel`, `CancelAndJoin`,
  `LoadWithCallback`, `LoadListenWithCallback`, and on the `out` overload of `ExecuteListWithDuration`): apply the Step 2
  monitor pattern, then the monitor sub-items of Step 5 item 12.
- *(compile)* **`ITikCommand.Connection` is get-only** (CS0200) and **`ExecuteListUntilDone` takes no `null`**
  (CS1503): apply the Step 2 patterns.
- *(behaviour)* **The command reads return `IList<ITikReSentence>`** (`ExecuteList`, `ExecuteListWithDuration`,
  `ExecuteListUntilDone`): source-compatible; a second copy of tik4net built against the old signature throws
  `MissingMethodException` (Step 1).
- *(behaviour)* **`ExecuteSingleRow` / `ExecuteSingleRowOrDefault` on a `get`** answer on the binary API and on
  `TikFakeConnection`; they sent the parameters as filters and threw `TikNoSuchItemException`. Search for a `catch` of
  it around such a call, and report each.
- **Packages:** update `tik4net`, `tik4net.ssh` and `tik4net.testing` to the same version; the two satellites accept no
  other.

**`5.0.0-alpha7` → `5.0.0`:**

- *(behaviour)* **WinBox native reads a date the router reports as "never" as absent**, as the API does: an unsigned
  certificate template's `InvalidBefore` / `InvalidAfter` read `1970-01-01` (plus the router's timezone offset).
  **Only if step 0 found `WinboxNative` or `WinboxNativeMac`;** otherwise record "not applicable" and skip the search.
  A hit is a comparison of a date **read from a tik4net entity** (`InvalidBefore` / `InvalidAfter` on a certificate,
  say) with 1970 or `DateTime.MinValue`. Any other `DateTime.MinValue` in the codebase (database code, defaults of its
  own) is not a hit. Report each hit.

[History](https://github.com/danikf/tik4net/wiki/History) lists each prerelease; its entries marked **Breaking** are
the ones this section covers.

## Step 2 — build and fix the compile errors by pattern

Build. An SDK-style project builds with `dotnet build <solution or project> -c <configuration> --no-incremental`, once
per configuration the project uses; where a reference is conditional (a `PackageReference` under `'$(CI)' == 'true'`
beside a local `ProjectReference`, say), build each leg by setting the property the condition reads
(`-p:CI=true`). Non-SDK (.NET Framework) projects need MSBuild, not `dotnet build`
(`msbuild <solution> -restore -t:Rebuild -p:Configuration=<configuration>`). Fix each error with the matching
rewrite below — a warning new since the step-1 baseline too, CS0618 above all; do not invent others. **Build again after each round**: a lambda with one binding error hides the
next one, and a project whose dependency failed is not compiled at all, so expect a second (smaller) round.

| Error | 4.x code | 5.0 code |
|---|---|---|
| CS9135 | `switch (rule.Action) { case ActionType.Jump: … }`, `x switch { … }` | `switch (rule.Action.Value)` (throws on an unparsed value — usually right for an action; otherwise check `State` first) |
| CS1503, CS0029 | a property passed as / assigned to `string` (`Foo(rule.Comment)`, `string s = r.Name`) | `.Value` (may be null — keep the null handling the code already has) |
| CS1503, CS0029 | a property passed as / assigned to a non-nullable `long`, `int`, `bool` (a 4.x non-nullable property, e.g. torch `Tx`) | `.GetValueOrDefault()` — absent reads 0/false as in 4.x; `.Value` is `long?` and fails again |
| CS1503 | `string.Equals(r.Chain, x, …)`, `string.IsNullOrEmpty(r.Comment)`, `Regex.IsMatch(r.Comment)` | `r.Chain.Value`, … |
| CS1929, CS1061, CS0411 | a string member on the property: `r.Comment.StartsWith(…)`, `.Replace(…)`, `.Trim()` | `r.Comment.Value?.StartsWith(…) == true`, or `(r.Comment.Value ?? "")` where 4.x relied on a non-null string |
| CS0019 | `x.Disabled ?? false`, `r.Comment ?? ""` | `x.Disabled.GetValueOrDefault()`, `r.Comment.GetValueOrDefault("")` |
| CS0619 | `connection.CreateCommand(format)` | `connection.CreateCommand()`, then `command.DefaultParameterFormat = format;` (or `CreateCommand(text, format)` where the text is set right after) |
| CS0200 | `new TikFakeConnection { Capabilities = X }`, `fake.Capabilities = X` / `\|= X` / `&= ~X` | `new TikFakeConnection().WithCapabilities(X)`, `fake.WithCapabilities(X)` / `fake.WithCapabilities(fake.Capabilities, X)` / `fake.WithCapabilities(fake.Capabilities & ~X)` |
| CS0246 | `new TikFakeParameter(name, value, format)` | `fake.CreateParameter(name, value, format)` |
| CS0029 | `list.FirstOrDefault()?.Interface ?? throw …` | `list.FirstOrDefault()?.Interface.Value ?? throw …` |
| CS0023 | `!a.Invalid` (4.x non-nullable `bool`) | `!a.Invalid.GetValueOrDefault()` |
| CS0029 | `if (addr.Disabled)`, `bool b = addr.Disabled` | `addr.Disabled == true` (absent/unparsed is not true), or `.GetValueOrDefault()` |
| CS0029, CS1662 | `.WithKey(r => r.Name)` and other `Func<T, string>` lambdas returning a property | `r => r.Name.ToString()` |
| CS0029 | `.Select(r => r.Name).ToArray()` into `string[]` | `.Select(r => r.Name.Value)` |
| CS0029 | `tree.BurstTime = TimeSpan.Zero` (a `QueueTree`), `e.Timeout = "none"` (property `TikField<TikDuration?>`) | `tree.BurstTime = (TikDuration)TimeSpan.Zero`, `(TikDuration)"none"` — C# applies only one user-defined conversion |
| CS1061 | a member of the inner value: `monitor.Rate.Token` (`TikDataRate`), `e.Timeout.Token` (`TikDuration`) | `monitor.Rate.Value?.Token`, `e.Timeout.Value?.Token` |
| CS8370 | `TikField<string?>` in a C# 7.3 project (your own entity) | `TikField<string>` — the `?` is only for nullable-enabled code |
| CS0117 | `SomeEnum.Unknown` | check `prop.State == TikFieldState.Unparsed` (and `prop.RawValue` for the word) |
| CS0023 | `x.Time?.ToString()`, `x.Timeout?.Token` | `x.Time.Value?.ToString()` |
| CS1061 | `x.Rate.HasValue`, `q.MaxLimit.Value.Upload` | `x.Rate.Value.HasValue`, `q.MaxLimit.Value?.Upload` |
| CS0029 | a string assigned to a list property: `rule.DstPort = "22,8291"`, `queue.Target = "10.0.0.0/24"`, `tree.PacketMark = marks`, `dns.Servers = "1.1.1.1,8.8.8.8"` | `new TikValueList<TikPortRange>(22, 8291)`, `new TikValueList<string>("10.0.0.0/24")`, `new TikValueList<string>("1.1.1.1", "8.8.8.8")` — one argument per element; for text in the router's spelling, or a variable that may hold several comma-separated values, `TikValueList<string>.Parse(marks)`. **Never `new TikValueList<string>(s)` with a comma-separated `s`**: an item containing `,` throws `ArgumentException` (warning TIK003 marks a constant one) |
| CS0019, CS1503 | a list property compared with / passed as a string: `rule.DstPort == "22"`, `Foo(queue.Target)` | `rule.DstPort.ToString() == "22"` (the router's spelling), or work with the items: `queue.Target.Value?.Select(t => t.Value)` |
| CS1061, CS1501 | `.Split(',')` on a list property | the list is already split: `.Value?.Select(i => i.Value)` |
| CS0117 | `FirewallFilter.ConnectionStateType.Established` | `FirewallConnectionState.Established` |
| CS0019, CS0029 | `ConnectionState = A \| B` (a `[Flags]` value) | `ConnectionState = new TikValueList<FirewallConnectionState>(A, B)` |
| CS1061 | `rule.ConnectionState.GetValueOrDefault().HasFlag(F.X)` | `rule.ConnectionState.Value?.Contains(F.X) == true` |
| CS1061 | `.UnknownFlagWords`, `.With(flag)` / `.Without(flag)` on a property | on the list: `rule.X = rule.X.Value.With(item)`; words the enum lacks are items with `IsWord` |
| CS0117 | `TikStrictness.UnknownFlagWords`, report item `.UnknownFlagWords` | `TikStrictness.UnknownListItems`, `.UnknownItems` |
| CS0029 | `TikValue<T>.Not(x)` or `TikValue<T>.FromWire(w)` assigned to a property | `TikNegatableField<T>.Not(x)` (or `"!x"` for a string); `TikField<T>.FromWire(w)` |
| CS0029 | a negation assigned to a property that is a `TikField<T>` | that field takes no `!` — RouterOS does not negate it; a leading `!` in a string is text |
| CS0246 | `Negatable` on your own `[TikProperty]` | declare the property `TikNegatableField<T>` and drop the option |
| CS0246 | `NegatableMembers` on your own `[TikProperty]` | declare the list's items `TikNegatableValue<T>` (`TikField<TikValueList<TikNegatableValue<T>>?>`) and drop the option |
| CS0117 | `TikValue<T>.Not(x)` as a list item | `TikNegatableValue<T>.Not(x)`; the list is a `TikValueList<TikNegatableValue<T>>` |
| CS1503, CS0029 | `new TikValueList<FirewallTcpFlag>(…)` / `TikValueList<string>` assigned to `TcpFlags`, `Hotspot`, `SystemLogging.Topics` | `new TikValueList<TikNegatableValue<FirewallTcpFlag>>(…)`, `new TikValueList<TikNegatableValue<string>>(…)` |
| CS0117 | `FirewallNat.DstPortStr` / `SrcPortStr`, or the `long` `DstPort` / `SrcPort` | `DstPort` / `SrcPort` as `TikValueList<TikPortRange>`: `new TikValueList<TikPortRange>(8080)` |
| CS0029 | a number assigned to `FirewallNat.ToPorts`: `nat.ToPorts = 8080` | `nat.ToPorts = new TikPortRange(8080)`; a range `new TikPortRange(8000, 8010)` |
| CS1503 (`bool` → `IEqualityComparer`) | `Assert.AreEqual(expected, e.Name, true)` | `e.Name.Value` |
| CS1501 (GetValueOrDefault takes 0 arguments) | `x.Rx.GetValueOrDefault()` | add `using tik4net.Objects;` — the extension lives there; the message names .NET's dictionary overload |
| CS1503 on a conditional argument | `Foo(flag ? t.Rx : t.Tx)` | convert each branch: `flag ? t.Rx.GetValueOrDefault() : t.Tx.GetValueOrDefault()` |
| CS1929 on `CreateRawCommand` | `connection.CreateRawCommand(…)` on a plain `ITikConnection` | hold the typed connection (`ITikApiConnection`, `ITikCliConnection`), or `if (connection is ITikRawSentenceConnection raw) raw.CreateRawCommand(…)`; on REST and WinBox native there is no raw level — keep the code's existing fallback |
| CS1929 on `CreateRawCommand` | `t.CreateRawCommand(…)` where `t` is the codebase's own `TikCommandConnectionBase` transport declaring `RawCommand` | implement `ITikRawSentenceConnection` on that transport (`CallCommandSync` / `CallCommandAsync`); the flag and the facet go together |

`x.Disabled.GetValueOrDefault()` written for 4.x `bool?` compiles unchanged and keeps its meaning.

Other 5.0 changes to apply while here (search for each):

- `LoadSingle<OvpnServer>()` → `LoadAll<OvpnServer>()` (a list of named servers on RouterOS 7).
- An assignment to `QueueType.Default` / `BgpInstance.Default` (CS0200 or CS0272: the setter is private) → delete it; the router
  never took the field.
- `DhcpServerLease.LeaseTime` is `TikField<TikDuration?>` (was `TimeSpan`): assign `(TikDuration)someTimeSpan`, read
  `lease.LeaseTime.Value?.Value` for the `TimeSpan?`.
- `InterfaceBridge.Priority` (was `string?`) and `BridgePort.Priority` (was `int?`) are `TikField<TikHexNumber?>`:
  assign `new TikHexNumber(0x80)`, read `port.Priority.Value?.Value` for the `long?`.
- `SystemResource.Uptime`, `WirelessRegistrationTable.Uptime`, `CapsManRegistrationTable.Uptime` and
  `DhcpServerLease.ExpiresAfter` are `TikField<TikDuration?>`: read `x.Uptime.Value?.Value` for the `TimeSpan?`.
- `TikTimeHelper` is gone: `FromTikTimeToTimeSpan(x)` → `TikDuration.ParseTimeSpan(x)`, `FromTikTimeToSeconds(x)` →
  `TikDuration.ParseTimeSpan(x).TotalSeconds` (it refuses `none`, which read 0), `ToTikTime(n)` →
  `TikDuration.FromTimeSpan(TimeSpan.FromSeconds(n)).ToString()` (zero is `0s`, not `none`).
- `TikDataRate.TryParse` is `true` for a word such as `unlimited`: where it asked "is this a number", call
  `TikDataRate.TryParseNumber`. `new TikEntityMetadata(type)` → `TikEntityMetadataCache.GetMetadata<T>()`.
- The dates are `TikField<DateTime?>` (were `string`): `SystemScheduler.StartDate`, `SystemClock.Date`,
  `Certificate.InvalidBefore`/`InvalidAfter`, `File.CreationTime`/`LastModified`, `SystemResource.BuildTime`,
  `SystemPackage.BuildTime`, `User.LastLoggedIn`, `SystemScript.LastStarted`, `ToolNetwatch.Since`, `Log.Time`. Assign a
  `DateTime`; replace string parsing of these values with `.Value` (a `DateTime?`). Code that formatted a date for one
  of them assigns the `DateTime` instead — the mapper picks the spelling every RouterOS version accepts.
- CS0618 on a verb on an entity class (the message names the replacement, starting "Use connection."): rewrite to
  the extension, which sends the same command. Mechanical, no behaviour change:

  | 4.x code | 5.0 code |
  |---|---|
  | `Log.Debug(connection, m)`, `Log.Info(…)`, `Log.Warning(…)` | `connection.LogDebug(m)`, `connection.LogInfo(m)`, `connection.LogWarning(m)` |
  | `Log.WriteErrorMessage(connection, m)` | `connection.LogError(m)` |
  | `DnsCache.Flush(connection)` | `connection.FlushDnsCache()` |
  | `ToolPing.Execute(connection, address, count)` | `connection.Ping(address, count)` |
  | `ToolTraceroute.Execute(connection, address)` | `connection.Traceroute(address)` |
  | `client.Release(connection)`, `client.Renew(connection)` (`IpDhcpClient`) | `connection.Release(client)`, `connection.Renew(client)` |
  | `lease.CheckStatus(connection)`, `lease.MakeStatic(connection)` (`DhcpServerLease`) | `connection.CheckStatus(lease)`, `connection.MakeStatic(lease)` |
  | `alert.ResetAlert(connection)` (`DhcpServerAlert`) | `connection.ResetAlert(alert)` |
  | `relay.ResetCounters(connection)` (`IpDhcpRelay`) | `connection.ResetCounters(relay)` |

- CS0618 on `IpAccounting`, `AccountingSnapshot`, `AccountingUncounted` or `AccountingWebAccess`: RouterOS 7 has no
  `/ip/accounting`. Ask the user whether the code targets RouterOS 6; if it does, suppress the warning around the use
  (`#pragma warning disable CS0618`), otherwise the code never worked on RouterOS 7 and they decide what replaces it.
- CS0618 on `IncludeDetails` (a custom `[TikEntity]`): delete the setting, without asking. No transport needs it,
  and on a menu that refuses `detail` it made the load fail over the API.
- CS0234 / CS0246 on `tik4net.Objects.System`: replace it with `tik4net.Objects.TikSystem` everywhere (the `using`
  and any fully qualified name), without asking. Where the codebase's own code under a `tik4net.Objects.*` namespace
  wrote `global::System.` for that reason, the prefix may go; leave it if unsure, it still compiles.
- CS1061 on `SafeModeGet`: `x.SafeModeGet()` → `x.IsSafeModeHeld`, and `fake.SafeModeActive` → `fake.IsSafeModeHeld`,
  without asking.
- CS0122 on a transport class (`TelnetConnection`, `RestConnection`, `MacTelnetConnection`, `WinboxCliConnection`,
  `WinboxCliMacConnection`, `WinboxNativeConnection`, `WinboxNativeMacConnection`, `SshConnection`), without asking:
  `XConnection.DefaultPort` → `TikConnectionType.X.DefaultPort()` (same value; for `WinboxNativeMacConnection` see the
  `5.0.0-alpha3` item); a variable, parameter, field or cast of the class → its typed interface (`ITikCliConnection` for
  Telnet, SSH and WinBox CLI, `ITikMacCliConnection` for MAC-Telnet and WinBox CLI over MAC, `ITikRestConnection`,
  `ITikWinboxNativeConnection`, `ITikWinboxNativeMacConnection`). `x is TelnetConnection` asks which transport it is:
  report the site and ask the user, since no public member answers that; where the code only needs what the
  transport can do, `x is ITikCliConnection` replaces it. A class deriving from `CliConnectionBase` has its own item below.
- CS0618 on a `ConnectionFactory` member: rewrite the call as the warning says, without asking —
  `OpenConnection(type, host, user, pass)` → `new TikConnectionSetup(host, user, pass).Create(type)` (a port →
  `{ Port = port }`), `OpenConnection(type, setup)` → `setup.Create(type)`, `CreateConnection(type, setup)` →
  `setup.CreateUnopened(type)`, the `Async` overloads → `CreateAsync`. `CreateConnection(type)` followed by
  `connection.Open(host, user, pass)` becomes `setup.CreateUnopened(type)` and `setup.Open(connection)`; options set on the
  connection between the two stay where they are. Leave `RegisterConnectionFactory` alone: it is not obsolete.
- A read with a filter, where the field exists on one RouterOS version only: it now throws `TikUnknownFieldException` on
  the other. Do not catch and ignore it — choose the field the router has (`connection.DescribeMenu<T>().ReadableFields`)
  and tell the user where the code filters on a version-specific field.
- CS0029 or CS0618 on `DhcpServerConfig.StoreLeasesDisk` / `StoreLeasesDiskType` (now `TikField<TikDuration?>`):
  `StoreLeasesDiskType.Immediately` → `TikDuration.FromSpecial(TikDurationSpecial.Immediately)`, `.Never` →
  `TikDuration.FromSpecial(TikDurationSpecial.Never)`, a string interval → `(TikDuration)"5m"`; a comparison with a word
  → `.Value?.Special == TikDurationSpecial.Never`. In 4.x `StoreLeasesDiskType.Immediately` was the string `"never"`:
  report each use so the user can confirm which one the code meant.
- CS0618 on `GenerateIpsecKey(connection, name, "2048")` (the string key size): pass `IpsecKeySize.Bits2048`,
  `Bits4096` or `Bits8192` for that number. A string that is none of those three never worked: report it.
- CS0029 on `ConnectTimeout`, `ReceiveTimeout` or `SendTimeout` of a connection (`int` → `TimeSpan`): the number was
  milliseconds, so `= 5000` becomes `= TimeSpan.FromMilliseconds(5000)`, and a read of it in milliseconds is
  `.TotalMilliseconds`. Keep the value; do not round it to seconds. `= 0` or a negative number meant no bound: write
  `= Timeout.InfiniteTimeSpan` (`TimeSpan.FromMilliseconds(0)` throws).
- CS1503 (CS1929 for `connection.LoadWithDuration<T>(n)`) on `ExecuteListWithDuration(n)` / `ExecuteListWithDurationAsync(n)` /
  `LoadWithDuration<T>(n)` / `RomonDiscover(n)` (seconds), CS1739 on `ExecuteListUntilDone(timeoutSec: n)` /
  `ExecuteListUntilDoneAsync(timeoutSec: n)` (seconds): pass `TimeSpan.FromMilliseconds(n)` or
  `TimeSpan.FromSeconds(n)` by the unit the number had. CS1061 on `TimeoutMilliseconds` of
  `TikConnectionReceiveTimeoutException` → `.Timeout` (a `TimeSpan`). `CancelAndJoin(n)` is covered by the monitor
  pattern below; `CancelAndJoin(0)` meant "no bound" on the API, so it becomes an unbounded await.
- CS0619 on `ExecuteWithCallback`, `Cancel`, `CancelAndJoin`, `LoadWithCallback` or `LoadListenWithCallback` (the
  message names the replacement): a monitor is now `Task ExecuteWithCallbackAsync(onRow, cancellationToken)`, and the
  mapper's `LoadWithCallbackAsync<T>(onItem, cancellationToken, filters…)` /
  `LoadListenWithCallbackAsync<T>(onChange, onDeleted, cancellationToken, filters…)`. Rewrite each site, without
  asking:
  - create a `CancellationTokenSource` where the code kept the command to stop it later, and keep the returned
    `Task` beside it (a field where the command was a field);
  - `cmd.Cancel()` → `cts.Cancel()`; `cmd.CancelAndJoin()` → `cts.Cancel()` and then await the task, catching
    `OperationCanceledException`; a `CancelAndJoin()` inside the row callback → `cts.Cancel()`;
  - `cmd.CancelAndJoin(timeout)` → `cts.Cancel(); try { joined = task.Wait(timeout); } catch (AggregateException) {
    joined = true; }`. **Never a bare `task.Wait(timeout)`:** a cancelled monitor ends `Canceled`, so `Wait` throws
    `AggregateException` on every normal shutdown. The `bool` `CancelAndJoin` returned is `joined`; a fault caught
    there is reported where the task is observed (the next item), so the shutdown does not report it again;
  - the error callback → a `catch` around the await (`TikCommandTrapException` and its subclasses for a router
    error, `TikCommandFatalException` for a lost connection, the callback's own exception as itself); `onDone` → the
    code after the await, which runs when the command ended by itself or the connection was closed;
  - where the method cannot become `async`, wait with `task.GetAwaiter().GetResult()`;
  - **a monitor nothing awaits** (the code started it, kept an error callback, and moved on): keep the task, and the
    error callback becomes a continuation — `task.ContinueWith(t => onError(t.Exception!.InnerException!),
    CancellationToken.None, TaskContinuationOptions.OnlyOnFaulted, TaskScheduler.Default)`. A cancel or a close does
    not call it. A former `onDone` becomes a second continuation with `TaskContinuationOptions.NotOnFaulted`: it runs
    when the command ended by itself, was cancelled or its connection was closed.
  The row callback still runs on the transport's thread. A 4.x error or done callback that restarted the monitor
  becomes a loop around the await; report each one you write.
- CS0619 on `ExecuteListWithDuration(duration, out bool wasAborted, out string? abortReason)`: call
  `ExecuteListWithDuration(duration)` inside `try`, and in `catch (TikCommandAbortException ex)` read `ex.Message` (the
  reason) and `ex.ReceivedRows` (the rows read before the abort), without asking.
- CS0200 on `cmd.Connection = x`: the command runs only on the connection that created it. Create it there
  (`x.CreateCommand(cmd.CommandText)`, then the parameters), without asking.
- CS1503 on `ExecuteListUntilDone(null)` or `ExecuteListUntilDone(someNullableTimeSpan)`: `null` →
  `ExecuteListUntilDone()`; a nullable variable → `t.HasValue ? cmd.ExecuteListUntilDone(t.Value) :
  cmd.ExecuteListUntilDone()`. A zero or negative timeout now throws `ArgumentOutOfRangeException`: report a computed
  one that can reach zero.
- `InterfaceMonitorTraffic.GetSnapshot(conn, name)` (and the same on `EthernetMonitor`, `InterfacePppoeClientMonitor`)
  → `conn.GetInterfaceMonitorTrafficSnapshot(name)` / `GetEthernetMonitorSnapshot` / `GetInterfacePppoeClientMonitorSnapshot`.
- `Guard.ArgumentNotNull(…)` / `Guard.…` or `ToDictionaryEx(…)` from `tik4net`: the error is CS0122 ("inaccessible
  due to its protection level"), not "not found" — both are internal now. If the project has a guard helper of its
  own, use it; otherwise a plain null check (`?? throw new ArgumentNullException(nameof(x))`) and `ToDictionary`.
- A class deriving from `CliConnectionBase` (CS0122 on its constructor or members, or CS0115 on an `override`):
  that base is tik4net's own now. Derive from `TikCommandConnectionBase` and implement `RunPrint`, `RunAdd` and
  `RunNonQuery` (wiki: *Writing your own transport*). Report it rather than guessing if the class drove a terminal.
- A `catch (TikConnectionLoginException)` around `Open` that means "the router is not there": `Telnet`, `Ssh`,
  `WinboxCli` and `WinboxNative` now throw `SocketException` for a refused or unreachable port. Add that catch.
- A `catch (TikCommandTrapException)` around `Create` / `Open` over `Api` / `ApiSsl` that handles a refused login
  (a user whose group lacks the `api` policy): the router's `!trap` answering `/login` is now
  `TikConnectionLoginRefusedException`, a `TikConnectionLoginException`, as on every other transport. Catch that.
- Code reading `CompleteCli` tokens after an inline completion: it now returns no tokens; the completed line is
  `CompleteCliRaw`.
- A retry loop around a CLI read that caught "incomplete answer": a parse error the router gives is now
  `TikCommandTrapException`, and retrying it cannot succeed.
- An add's `ExecuteScalar` caught as `TikCommandEmptyResponseException`, or an add's `ExecuteScalarOrDefault` whose
  default is checked: an add the router answered without the new `.id` throws `TikAddIdNotReadException` on every
  transport now. The row is on the router: look it up by a field the add set rather than repeating the add.
- A `catch (NotSupportedException)` around `SafeModeUnroll()` over `WinboxNative` / `WinboxNativeMac`: the unroll now
  closes the connection, which rolls back. Check `IsOpened` afterwards and open a new connection to continue.
- A password passed to `new TikConnectionSetup(…)`, `new TikRomonAgentSetup(…)`, `ConnectionFactory.OpenConnection(…)`
  or `Open(…)`, or written into a connection string: a leading `plain:`, `dpapi:`, `env:` or `file:` (any case) is now
  read as a reference (`env:` / `file:` throw outside a connection string). Run this search after the `ConnectionFactory`
  rewrite above; it finds the calls in both forms, and the connection strings:

  ```text
  new TikConnectionSetup\(|TikRomonAgentSetup\(|ConnectionFactory\.\w+\(|\.Open(Async)?\(|[Pp]assword\s*=
  ```

  Trace where each hit's password comes from:
  - **typed by a user** (a login form, a prompt, a command-line argument): wrap it in `TikPassword.Plain(…)`, so that
    nothing in it is read as a prefix;
  - **from the project's configuration** (config files, settings, a database, secrets stores): check each stored value
    for the four prefixes **without printing it** — report only the key's name and the prefix found, never the value.
    Where a real password begins with one, write `plain:` in front of it in the configuration (or wrap the read in
    `TikPassword.Plain(…)`); a value already written as a reference is meant as one and stays.
  A configuration that wants `env:` / `file:` references in setup code too can pass
  `TikPassword.Plain(TikPassword.Resolve(value))` — only on the user's request, since it reads variables and files.
- A `catch (IOException)` around a REST open: a refused port is now the `SocketException`, a probe without an answer
  `TikConnectionLoginNoAnswerException` (a `TikConnectionLoginException`). Over the binary API, a receive timeout or
  reset during the login is now a `TikConnectionLoginException` wrapping it.

## Step 3 — your own entities (`[TikEntity]` classes in this codebase)

Find every class with `[TikEntity]` in the codebase and convert it: a plain mapped property other than `.id` is refused
when the entity is first used (`ArgumentException` naming the property and the form to write). Per class:

1. **Every `[TikProperty]` except `.id`** becomes `TikField<T?>`: `string?` → `TikField<string?>`, `bool` / `bool?` →
   `TikField<bool?>`, `long` → `TikField<long?>`, `MyEnum` → `TikField<MyEnum?>`, `TikDuration?` →
   `TikField<TikDuration?>`. The value type must be the nullable form — `TikField<int>` is refused when the entity is
   first used. Keep the property name, accessor visibility (`private set` stays) and every other attribute argument.
   In a C# 7.3 / nullable-disabled project write `TikField<string>` (no `?`) for reference types.
   `.id` stays `string`.
2. **Remove `IsMandatory = true` and `UnsetOnDefault = true`** from those properties: `IsMandatory` is refused on a
   `TikField<T>` property (`ArgumentException` naming the property, at first use) and stays only on `.id`, and
   `UnsetOnDefault` is gone. What they did is now explicit:
   an add sends exactly what was assigned (nothing needs to be "mandatory"), and assigning `null` to a property
   unsets the field on update (replace code that relied on assigning the default to unset it).
3. **Keep `DefaultValue`** — it documents the router's default and costs nothing; it no longer fills a read.
   **Delete constructor assignments of mapped properties** (`public MyEntity() { Mode = "none"; }`): on a
   `TikField` property the value is `Present`, so it is sent on every add and — because the mapper builds every
   loaded entity through that constructor — read back for a field the router did not print.
4. **Enums:** remove the `[TikEnumUnknown] Unknown` member (the attribute is gone) — an unknown word now reads as
   `State == Unparsed` with the word in `RawValue`. Rewrite code that tested `== MyEnum.Unknown` to test the state, and
   a call of `GetUnknownWord` to read `RawValue`. A `TimeSpan` property becomes `TikField<TikDuration?>`: it is refused
   as a field's value. A `[Flags]` enum property becomes
   `TikField<TikValueList<MyEnum>?>` over a plain enum (remove `[Flags]` and the bit values): a `[Flags]` enum as a
   `TikField`'s value is refused. Unknown words are items of the list (`IsWord`) and are written back; change the list
   with `.With(item)` / `.Without(item)` and assign the result back.
5. **bool:** a `TikField<bool?>` accepts only the router's words (`true`/`false`/`yes`/`no`); anything else reads as
   `Unparsed` instead of `false`. `IsPresenceFlag` properties read `true` when printed and **absent** (not `false`)
   when not — test them with `== true` or `.GetValueOrDefault()`.
6. **Custom value types** (`ITikTypeConverter` registered via `TikTypeConverters.Register`): on a converted property,
   anything the converter throws for a word (except `NotImplementedException`) makes that value `Unparsed` instead of
   failing the load. Nothing to change in the converter.
7. **Helper members** on the entity (computed properties, `ToString()` overrides, parsing helpers over a mapped
   property) then fail to compile — fix them with the step-2 table. Where a helper parsed a string field, read it
   with `.Value` and keep its null handling, or `.GetValueOrDefault("")` where it treated null as empty.
8. **Serialization:** if these entities are serialized (JSON caches, APIs), a `TikField<T>` needs the
   System.Text.Json converter it ships with (applied through the type's attribute; absent → `null`, unparsed →
   `{"$raw": …}`): on 5.0 in the net8.0 build only, from 5.1 on every target framework. Newtonsoft.Json is not
   supported, nor is the netstandard2.0 build of 5.0: serialize `.Value`.
9. **The positional `[TikEntity]` constructor is gone** (CS1729 on `[TikEntity(path, loadCommand, format, isReadOnly,
   isOrdered, includeDetails, isSingleton)]`): keep the path and name the rest — `LoadCommand = …`,
   `LoadDefaultParameterFormat = …`, `IsOrdered = …`, `IsSingleton = …`; `isReadOnly` `true` →
   `SupportedOperations = TikEntityOperations.None`, `false` → nothing. Drop arguments that equal the default
   (`"/print"`, `TikCommandParameterFormat.Filter`, `false`), and `includeDetails` whatever its value.

After converting, build, then make every custom entity's metadata build once so a refused attribute surfaces now,
not at the first load in production — e.g. a unit test calling
`TikEntityMetadataCache.GetMetadata<MyEntity>()` for each class (it throws `ArgumentException` on a violation).
Then apply steps 4 and 5 to the code that uses these entities, exactly as for the library's.

## Step 4 — do not "fix" what already compiles

These compile and are correct — leave them:

- `r.Name == "x"`, `r.Disabled == true`, `r.Comment == null` (compares a present value / "has no value").
- `Save(entity, new[] { "name", … })` field filters (still honoured; now optional, since an add sends only what was
  assigned).
- Assigning values or `null` to properties.

## Step 5 — review what compiles but changed meaning

Search the whole codebase (production code and tests) for each item below. Fix it where the answer is clear;
otherwise list it in your final report with file:line and the reason. **Do not skip this step even if the build is
green** — none of these produce a compiler error.

**The analyzer warnings (TIK001–TIK004) come only from the NuGet package**: `tik4net.analyzers.dll` ships in the
package under `analyzers/dotnet/cs/`, and a source `ProjectReference` to tik4net does not load it. Read them from a
build that uses the package (the package leg of a conditional reference); on a source-only build, say in the report
that no analyzer ran and rely on the search below.

**TIK004** marks a mapper call with a type that has no `[TikEntity]` (`connection.LoadAll<MyDto>()`,
`x.EntityToString()` on a non-entity). Such a call threw `ArgumentException` on 4.x as well, so it is a path that
never ran: report each one with file:line and pass the entity class. Do not add `[TikEntity]` to a class that is not
a RouterOS menu just to silence it.

One search finds the candidates for points 1 and 2 (run it over production code and tests, then read each hit):

```text
object\.Equals|\.Equals\(|Assert\.(IsNull|IsNotNull|AreEqual|Null|NotNull)|CollectionAssert|\.Should\(\)|Is\.Null|HashSet<object>|== false|\?\? false|\$"[^"]*\{|string\.Format\(
```

and the candidates for point 11:

```text
new TikValueList<|TikNegatableValue<[^>]*>\.Not\(|\.With\(|TikValueList<[^>]*>\.Parse\(
```

1. **Equality through `object`.** `object.Equals(a, rule.X)`, `CollectionAssert.AreEqual/AreEquivalent`,
   `Assert.AreEqual(object, object)` where the two types cannot be unified, `.Should().Be(…)`, a property put into
   a `HashSet<object>` / dictionary key / `Contains` of plain values: a `TikField<T>` never equals a plain `T`
   there. Compare `.Value`. (MSTest's generic `Assert.AreEqual(ActionType.Jump, rule.Action)` is fine: `T` is
   inferred as the `TikField` and the expected value converts to it.) Build warning **TIK001** marks the direct
   calls (`object.Equals`, `Assert.AreEqual(object, object)`, `x.Equals(rule.X)`) and its code fix adds `.Value`;
   the collection, `HashSet` and `.Should()` forms it does not see, so search for those.
   **`Assert.IsNull(entity.Prop)` / `Assert.IsNotNull(entity.Prop)`** take `object`: the struct is boxed and is
   never null, so `IsNull` always fails and — worse — `IsNotNull` always passes. Rewrite as
   `Assert.IsNull(entity.Prop.Value)` / `Assert.IsNotNull(entity.Prop.Value)`, or `Assert.IsTrue(entity.Prop == null)` /
   `!= null`. Build warning **TIK002** marks these calls (and xUnit's `Null`/`NotNull`) and its code fix adds `.Value`;
   NUnit's `Assert.That(x, Is.Null)` and FluentAssertions' `.Should().BeNull()` it does not see, so search for those.
   Also `x.Disabled == false` (and `== false` on any flag the router prints only when set): an absent value is not
   `false`, so the filter matches no row. Use `x.Disabled.GetValueOrDefault() == false` / `!x.Disabled.GetValueOrDefault()`.
2. **Formatting.** `string.Format("{0}", rule.Action)`, `$"{rule.Action}"`, `"x" + rule.Comment` now print the
   router's word (`jump`, not `Jump`) and `""` for an absent value. Harmless when both sides of a comparison are
   formatted the same way (e.g. a merge key); report it where the text is **persisted or compared with text made
   elsewhere** (stored keys, config files, log parsers).
3. **Reads that relied on a default.** In 4.x a field the router did not print read as the type default or as the
   property's `DefaultValue`; now it reads absent. Look for reads of fields that the router prints only sometimes,
   and make the default explicit: `.GetValueOrDefault(x)` / `.GetValueOrDefault()`.
4. **Expected rows in a merge or diff (the important one).** Where the code builds entities in memory and compares
   them with rows loaded from the router (`CreateMerge`, `SaveListDifferences`, own diffing), check every assigned
   property: **does the router actually print that field for this kind of row?** A value the router keeps silent
   (e.g. `Passthrough = true` on a mangle `jump`/`return`/`accept` rule — the router prints `passthrough` only for
   `mark-*`/`change-*`-style actions) used to read back as the `DefaultValue` and compare equal. Now the loaded row
   has it absent, never equal, and **every run updates the row**. Remove such assignments (keep a comment saying
   why), or give the field a merge rule that leaves those rows alone:
   `.Field(x => x.F, (expected, current) => expected.IfPrintedIn(current))` — only for fields that do not apply to
   some rows; an optional field that is merely unset would then never be written.
   A milder variant needs no fix: many fields are printed only once they hold a value (raw `log`, `dscp`, netwatch
   `interval`, most firewall matchers). An expected `Log = false` against a row where the field was never set is
   written **once** — the router then prints it and later runs are equal. Expect that one-time burst on the first
   5.0 run (run `Simulate` first; a DML safety limit may trip once).
   If you cannot tell from the code which fields the router prints, list every assigned field of every expected row
   in the report and say which you could not verify.
5. **Adds and singleton saves send only what was assigned.** A 4.x entity sent some fields unasked: an
   `IsMandatory` field (e.g. `/interface/wifi/provisioning action`, required by the router on add) and, on a
   never-loaded singleton, every non-nullable field (`tls=no` on `/tool/e-mail`). Find each `Save(new …)` of a
   create or a singleton and assign what the router needs; an add that now fails with `missing …` names the field.
6. **An expected row that leaves a field out** unsets it on the router (unchanged from 4.x). If the expected rows can
   come from a source that simply lacks the field, keep the router's value instead:
   `.Field(x => x.F, (expected, current) => expected.IfAbsent(current))`.
7. **Test doubles.** A fake router / stub that prints every field (`""` for none) now loads `Present("")`, which is
   not equal to an absent or `null` expected value. Make the fake omit fields with no value and remove unset fields —
   as RouterOS does — and, where a test covers point 4, omit the fields the router does not print for that row.
   `TikFakeConnection` declares the binary API's flags by default (`RawCommand`, and `Streaming` on net8.0); a test that
   asserted a flag is clear on a fresh fake clears it first, and a test standing in for another transport gives the fake
   its flags with `WithCapabilitiesOf(TikConnectionType.X)`.
8. **Unparsed values.** Where the code must not act on a value it could not read (a firewall action, a queue kind),
   call `entity.EnsureStrict()` / `list.EnsureAllStrict()` after loading, or check `State`. `.Value` throws on an
   unparsed value; `GetValueOrDefault()` silently treats it as "none".
9. **Project documentation and agent instructions** (README, AGENTS.md, CLAUDE.md, comments) that prescribe 4.x
   idioms such as `x.Disabled ?? false`: update them, they no longer compile. Update every place that names the
   tik4net version too (`4.0.2`, `5.0.0-alpha`): search for the old version string — it is the one thing every
   upgrade touches. Leave history entries (a changelog line, an "upgraded on …" note) as they are.

10. **Lists.** Two lists are equal when they hold the same items in any order — the router reorders some (`tcp-flags`).
    Where code compared the 4.x string, it now compares items: an assertion on the exact string should use
    `.ToString()`, which is the router's spelling. Over the API, REST and the CLI, a `tcp-flags` update that would leave
    the plain or the negated members of the old value on the router is refused (`InvalidOperationException`); name at
    least one member of each kind, or write over WinBox native.
11. **List items built from a variable.** A list item containing `,` throws `ArgumentException` at run time; warning
    TIK003 catches only a constant. For every `new TikValueList<…>(x)`, `TikNegatableValue<…>.Not(x)` and `.With(x)`
    whose argument is not a constant, trace where `x` comes from. Where it can hold several comma-separated values
    (a 4.x string that was assigned to the list property whole), use `TikValueList<T>.Parse(x)`. List each site and its
    source in the report.
12. **Errors that used to pass silently.** 5.0 throws where 4.x returned a wrong answer. Find the code that relied on
    the silence and report each site:
    - an `await foreach` over `ExecuteListUntilDoneAsync` / `ExecuteListWithDurationAsync`: a lost connection now
      throws `TikCommandAbortException` after the rows already delivered, instead of ending the loop as complete.
      Code after the loop that treated "the loop ended" as "the read finished" now sees the exception.
    - `TikListMerge.Save` / `SaveAsync` / `Simulate`: a merge needing a verb the entity does not offer (an update on
      a menu without `set`), or, with `ValidateWrites`, a field the router does not take, throws before the first
      command. 4.x deleted rows first and then failed; `Simulate` used to report such a merge as feasible.
    - an entity loaded with `connection.LoadWithDuration<T>` and then saved: it is now tracked, so `Save` sends only
      the changed fields (4.x sent every writable field). Report a site that relied on the full write.
    - `ex.Code == null` / `ex.CodeDescription == null` on a `TikCommandTrapException`: never true any more (`-1` /
      `category not provided`, as for a trap without a category). Where it meant "the library found no row", catch
      `TikNoSuchItemException` instead.
    - `CreateCommandAndParameters(…)` / `AddParameterAndValues(…)` with an odd number of names and values: now
      `ArgumentException` (4.x silently dropped the last name). Count the arguments of every call; for a call that
      passes an array built at run time, trace where the array comes from.
    - `catch (NotImplementedException)` around `Create(TikConnectionType.Ssh)` / `ConnectionFactory`: the refusal is
      now `InvalidOperationException`, and only when the `tik4net.ssh` package is absent (referencing it is enough;
      `Tik4NetSsh.Register()` is optional and may stay). Change the `catch`.
    - one `ITikCommand` executed again while it still runs (from another thread, or while its `ExecuteWithCallbackAsync`
      monitor is active), or its `CommandText` changed meanwhile: now `InvalidOperationException` on
      every transport (4.x refused it only on the binary API). Report each site; the fix is one command per
      concurrent call.
    - a `.proplist` parameter added without a format (`AddParameter(".proplist", …)`, `CreateParameter(".proplist", …)`)
      on a read over the binary API: 4.x sent it as a filter and the read came back empty; 5.0 sends the field list.
      Report each site whose caller relied on the empty answer; nothing else to change.
    - `ExecuteList(fields)` / `ExecuteListAsync(fields, …)` on a command that already carries a `.proplist` parameter
      (`AddParameter(".proplist", …)`, `AddProplistParameter(…)`): now `ArgumentException` on every transport (4.x
      threw only on the binary API and elsewhere dropped the fields argument). Report each site; keep the fields in
      one of the two places.
    - `ExecuteListUntilDone(timeout)` on a non-API transport: the timeout is now honoured and throws
      `TikCommandAbortException` when the read outlives it (4.x ignored it). Report each site whose timeout is shorter
      than the command needs; `ExecuteListUntilDoneAsync` no longer refuses non-API transports (`AsyncCommands` is
      enough), so a `catch (TikConnectionCapabilityNotSupportedException)` fallback around it is dead code there.
    - `catch (IOException)` (or `System.IO.IOException`) around `ExecuteListUntilDone` on the binary API: a lost
      connection is now `TikCommandFatalException`. Change the catch to `TikCommandFatalException` (or
      `TikConnectionException`). A router error there, and the fault of a monitor's task, is now the specific trap
      type (a subclass of `TikCommandTrapException`); an
      `ex.GetType() == typeof(TikCommandTrapException)` test no longer matches it — report such sites.
    - `ex.InnerException` of a `TikCommandAbortException` from `ExecuteListWithDuration(TimeSpan)` or a stream
      (`ExecuteListWithDurationAsync` / `ExecuteListUntilDoneAsync`): when a router error or a lost connection ended
      the read, it now holds the specific trap or the `TikCommandFatalException`. In 4.x it was null; the type and the
      message are unchanged. Report a site that treated a non-null `InnerException` as something else; nothing else
      to change.
    - `ExecuteNonQuery()` / `ExecuteNonQueryAsync()` on a command that prints rows (a `print`, a script's output,
      `/system/package/update/download`): now success on every transport, the rows discarded. 4.x threw
      `TikCommandUnexpectedResponseException` on the binary API after the router had run the command, and WinBox native
      refused a `print` / `get` with `NotSupportedException`. Report each `catch` of either around a non-query, and
      each retry of a command the old exception made look failed.
    - `ExecuteScalar(target)` / `ExecuteScalarOrDefault(default, target)` (and `ExecuteScalarAsync(target)` /
      `ExecuteScalarOrDefaultAsync(default, target)`) on the binary API when the row lacks the field: now
      `TikSentenceException` ("Field '…' is not in the row the router returned.") / the default, as on every other
      transport. 4.x threw `InvalidOperationException` ("Sequence contains no matching element"), from the `OrDefault`
      forms too. Report each `catch (InvalidOperationException)` around such a call; change it to
      `TikSentenceException` (or `TikConnectionException`).
    - a parameter with an empty name (`AddParameter("", …)`, `CreateParameter("", …)`, an empty name in
      `AddParameterAndValues(…)` / `CreateCommandAndParameters(…)`): now `ArgumentException` when it is created, on every
      transport and on `TikFakeConnection` (4.x refused it only on the binary API; REST, the CLI transports and WinBox
      native sent a nameless word, and the fake accepted it).
      Report each call whose name is built at run time and can be empty.
    - `new MacAddress(text)`, the `string` → `MacAddress` conversion, and `ExecuteWol(text)` with a null, empty or
      whitespace MAC: now `ArgumentException` (`ArgumentNullException` for a null in `ExecuteWol`), nothing sent. 4.x
      turned such text into `00:00:00:00:00:00` and woke that MAC. A null `MacAddress` now converts to a null
      `string` (4.x: the zero MAC). Report each call whose MAC can be missing; where the zero MAC is meant, write
      `new MacAddress()`.
    - a monitor rewritten by the Step 2 pattern (`ExecuteWithCallbackAsync`, `LoadWithCallbackAsync`,
      `LoadListenWithCallbackAsync`) ends the same way on every transport and on `TikFakeConnection`; where 4.x
      differed, the 4.x code may have relied on it. The task completes when the command ended by itself **or the
      connection was closed** (on the binary API 4.x called neither callback on a close), is cancelled by the token,
      and faults on a router error **or a lost connection** (4.x called `onDone` after a router error on the binary API
      and after any error elsewhere; a CLI transport that closed the connection itself after a failed read called
      `onDone`). Report each former `onDone` that did cleanup which must also run after a failure (put it in a
      `finally`), each former `onDone` that assumed the command finished on its own rather than being stopped, and each
      test that waited on an `onDone` signal after an expected error.
    - a session the router drops under a running monitor on WinBox CLI over MAC (`WinboxCliMac`): now faults its task,
      as on MAC-Telnet. 4.x logged in again and the callback carried on. Report each monitor on that transport whose
      code relied on surviving a drop (it must now restart the command after the fault).
    - `ExecuteNonQuery()` / `ExecuteNonQueryAsync()` (and so `Save`, `Delete`, `TikListMerge.Save` through the
      mapper) on the binary API when the connection is closed on another thread or lost before the router answers:
      now `TikConnectionNotOpenException` (close) or `TikCommandFatalException` with the cause as `InnerException`
      (loss). 4.x returned as if the write had succeeded. A command after which the router ends the session itself
      (`/system/reboot`) still succeeds. Report each write that can run while another thread closes the connection,
      and each caller that treated a returned write as applied without re-reading it after a disconnect.
    - a monitor on the binary API that stays quiet longer than `ReceiveTimeout`: now keeps running (4.x ended it with
      "connection lost while reading tag …" in the error callback). Report each restart after that message (it is no
      longer needed), and each `ReceiveTimeout` raised only to keep a monitor alive.
    - a monitor on `TikFakeConnection` whose script has no `TikFakeDoneSentence`: it runs until its token is
      cancelled. Report each fake-based test that awaits such a monitor without cancelling it.
    - a row callback that throws: now stops the command and faults the task with that exception, on every transport and
      on `TikFakeConnection`. 4.x swallowed it on the binary API and delivered the next row. Report each callback that
      can throw and whose code expects the monitor to go on.
    - a WinBox native open (`WinboxNative`, `WinboxNativeMac`) whose `.jg` catalog cannot be read: now
      `TikConnectionLoginException`. 4.x opened on built-in names alone, where counters read `0`. Report each
      `CatalogHandlerCount == 0` check (dead code now).

## Step 6 — verify

1. Build every project and configuration (both sides of any `ProjectReference`/`PackageReference` condition) with
   `--no-incremental`, and confirm the restored tik4net version (step 1). Judge each build by its exit code, and
   compare its warnings with the list recorded in step 1.
2. Run the tests; list the ones that only compile (need hardware or a database).
3. If a merge/diff exists and a router is reachable, run it in **simulate** mode against unchanged data and report
   the insert/update/delete counts — they must be zero. Do not save without the user's approval.
4. **No router, or tests that need production:** building every variant plus the step-5 review is all an agent can
   verify. Put the simulate run (point 3) in the report as an explicit step for the user.
5. **A read-only application** (no merges, no saves — a monitor or a report tool): point 3 does not apply. Building
   every variant plus a short run against a router (yours or the user's) is enough.

## Final report

- **First line: whether anything was committed** — "Nothing committed; the changes are in the working tree for your
  review", or, if the user asked you to commit, the commits made.
- What step 0 found: the transports, and which features (monitors, fakes, own entities, own transports, merges, raw
  commands) the codebase uses, so the reader sees which sections you skipped.
- Package versions changed and the version actually restored (or, for a source reference, the commit it is at and
  whether it matches the published version); any second copy of tik4net found (step 1); files touched; compile
  errors fixed by pattern (counts).
- Warnings that are new since the step-1 baseline, each with the project it is in; warnings that were already there
  are not the upgrade's and are not listed.
- Coming from a prerelease: each *(behaviour)* item's search and its hits, "none", or "not applicable" (its
  transport is not used); and the documents whose version string you updated.
- Passwords (alpha6): each connection site and where its password comes from; each configured key whose value begins
  with a prefix, by key name and prefix only.
- Whether the analyzer ran (a package build) and which TIK001–TIK004 warnings it reported.
- Custom entities: which were converted; attributes removed.
- Every step-5 finding: file:line, what it was, what you did or why you left it.
- Anything you could not verify.
````

---

See [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0) for the same material as a narrative with the
reasoning behind each change, and [History](History#500-alpha-2026-10) for the full 5.0 changelog.
