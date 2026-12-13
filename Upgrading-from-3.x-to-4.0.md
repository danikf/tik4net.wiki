# Upgrading from 3.x to 4.0

The short version: **fix your package references first, then two run-time defaults, then a handful
of compile errors.**

Namespaces (`tik4net`, `tik4net.Objects`, …), class names and assembly file names are all the same
as in 3.x — nothing was renamed. What changed is how the assemblies are distributed on NuGet, two
connection defaults that were unsafe or surprising, and a set of entity properties that are now
nullable because the router really does leave fields out.

Start with the package steps below; they are the ones that stop the build outright. Then read
[Behaviour changes at run time](#behaviour-changes-at-run-time) — those two change what your program
does without the compiler saying a word.

> **Going straight to 5.0?** Do this page first, then [Upgrading from 4.x to 5.0](Upgrading-from-4.x-to-5.0).

> **Want an AI coding agent to do the upgrade?** There is a companion page,
> [Upgrading from 3.x to 4.0 with an AI agent](Upgrading-from-3.x-to-4.0-with-an-AI-agent), with a
> ready-to-paste prompt that walks Claude Code / Copilot / Cursor / Aider through every step on this
> page. Commit first, then review its diff and run your tests — and smoke-test a real connection,
> because the TLS default change is a run-time failure no agent or compiler can see.

---

## 1. Remove the separate mapper package reference ⚠️

This is the one step you must not skip.

In 3.6.0 the O/R mapper was a separate NuGet package, `tik4net.entities`, whose assembly is
`tik4net.objects.dll`. Since 4.0 `tik4net.objects.dll` ships **inside** the `tik4net` package, so a
leftover reference gives you the same assembly from two sources and the build fails with a conflict —
or, worse, silently binds an old 3.x mapper against the 4.0 core.

```diff
- <PackageReference Include="tik4net" Version="3.6.0" />
- <PackageReference Include="tik4net.entities" Version="3.6.0" />
+ <PackageReference Include="tik4net" Version="4.0.0" />
```

Or on the command line:

```
dotnet remove package tik4net.entities
dotnet add package tik4net
```

On 3.5.0 and earlier there is no mapper package to remove: the `tik4net` package carried both
assemblies, as it does again since 4.0. Only bump its version.

> **A warning about `tik4net.objects` on nuget.org.** That package ID has never been published by this
> project. It is held by a third party, as an unofficial republication of tik4net that we do not control
> or endorse. If your project references it, remove it the same way; do not add it to a 4.x project.

## 2. Check your `using` directives — spoiler: they are fine

Nothing to do here. This still works unchanged:

```cs
using tik4net;
using tik4net.Objects;
using tik4net.Objects.Ip;
using tik4net.Objects.Interface;
```

The assembly is still called `tik4net.objects.dll`, so `Assembly.Load("tik4net.objects")` and any
`<Reference Include="tik4net.objects" />` in old-style projects keep working too.

## 3. Rebuild

```
dotnet restore --force
dotnet build
```

`--force` matters: NuGet caches the old resolution and can otherwise keep a stale
`tik4net.objects.dll` in `obj/project.assets.json`.

---

## Package map, 3.x → 4.0

| 3.x | 4.0 | Note |
|---|---|---|
| `tik4net` | `tik4net` | now also contains the O/R mapper (as it did up to 3.5.0) |
| `tik4net.entities` (3.6.0, and `4.0.0-alpha`) | *(gone — part of `tik4net`)* | **remove the reference** |
| `tik4net.objects` (third-party republication) | *(gone — part of `tik4net`)* | not ours; remove the reference |
| `tik4net.testing` | `tik4net.testing` | unchanged, still separate |
| — | `tik4net.ssh` | new in 4.0, separate because of `Renci.SshNet` |

## Why the merge?

The mapper has no dependencies of its own, so there was never a technical reason to ship it apart
from the core — and in practice almost everyone installed both. One package also removes a
recurring source of confusion between the package ID, the assembly name and the third-party
republication mentioned above.

## Behaviour changes at run time

These two do not stop the compiler. They change what a working 3.x program does, so read them before
anything else.

### An invalid TLS certificate is now rejected

`AllowInvalidCertificate` defaults to **`false`** (was `true`) on API-SSL and REST-SSL. A RouterOS
device normally presents a **self-signed** certificate, so a connection that worked in 3.x can now
fail to open with a TLS error.

```cs
// 3.x behaviour, stated explicitly
var setup = new TikConnectionSetup(host, user, pass) { AllowInvalidCertificate = true };
using var conn = setup.Create(TikConnectionType.ApiSsl);
```

Better than trusting everything, if you know which router you are talking to — pin its certificate:

```cs
var setup = new TikConnectionSetup(host, user, pass)
{
    CertificateValidationCallback = (sender, cert, chain, errors) =>
        cert != null && cert.GetCertHashString() == expectedThumbprint,
};
```

The callback wins outright when set; `AllowInvalidCertificate` is then ignored. Both options reach
API-SSL and REST-SSL alike.

### Synchronous commands are tagged

`SendTagWithSyncCommand` defaults to **`true`** (was `false`) on the binary API. Every command —
including the login sentence — now carries a `.tag` word, and RouterOS echoes it back. This is what
makes one connection usable from several threads: without it, concurrent synchronous commands
cross-deliver rows to the wrong caller, which is a wrong *answer* rather than an error.

Nothing needs changing for it. Turn it off only if you need the 3.x bytes on the wire:

```cs
var setup = new TikConnectionSetup(host, user, pass) { SendTagWithSyncCommand = false };
```

If you script a fake RouterOS in your own tests, **echo the tag back** — a reply that does not carry
the request's tag is now addressed to nobody and the caller waits for its receive timeout.

### `ExecuteScalar` on a command that returns nothing

In 3.x, calling `ExecuteScalar()` on a command that succeeds **without returning a value** — every
`set` / `unset` / `remove` / `enable` / `disable` / `comment`, i.e. a bare `!done` with no `=ret=` —
threw `TikNoSuchItemException` ("no such item"). That was a fabricated router error: nothing was
missing and the command had in fact applied.

4.0 throws **`TikCommandEmptyResponseException`** instead, whose message names the real cause and
points at `ExecuteNonQuery()`. It does **not** derive from `TikNoSuchItemException`, so a
`catch (TikNoSuchItemException)` no longer swallows it — which is the point: the two mean opposite
things.

```cs
// 3.x and 4.0: the correct call for a command with no return value
connection.CreateCommandAndParameters("/ip/address/set", ".id", id, "comment", "x").ExecuteNonQuery();

// 4.0: if you must use a scalar call, say the value is optional
string ignored = cmd.ExecuteScalarOrDefault();   // null instead of an exception
```

Reads are unchanged: a `print` / `get` that matches nothing still throws `TikNoSuchItemException`,
because there the empty answer really does mean "no such item". Only the verb distinguishes the two
cases — the response is identical — so tik4net decides on the verb, the same way on every transport.

### `Save` uses the local snapshot instead of a round-trip

In 3.x, `Save` always performed a `LoadById` round-trip before the `/set` call to compute the diff. In
4.0 it diffs against the snapshot the entity already carries. The observable difference:

| Scenario | 3.x | 4.0 |
|---|---|---|
| Entity loaded via `Load*`, one field changed | round-trip + sends 1 field | no round-trip, sends 1 field |
| Entity loaded via `Load*`, nothing changed | round-trip + sends 0 fields (no-op `/set`) | no round-trip, no API call |
| Entity created with `new` and id set manually | round-trip + diff | sends all writable fields (no snapshot) |
| Entity created with `new`, no id | insert `/add` | insert `/add` (unchanged) |

Code that relied on the round-trip refreshing entity state before the save behaves differently. To keep
the 3.x behaviour, set `TikDefaults.SaveMode = TikSaveMode.FullUpdate` globally, or pass
`saveMode: TikSaveMode.FullUpdate` per call. See [Change tracking](Change-tracking) for the modes.

## Breaking changes in your source

### Three callback methods were renamed, and the old names no longer compile

| 3.x | 4.0 |
|---|---|
| `connection.LoadAsync<T>(callback)` / `command.LoadAsync<T>(callback)` | `LoadWithCallback` |
| `connection.LoadListenAsync<T>(...)` / `command.LoadListenAsync<T>(...)` | `LoadListenWithCallback` |
| `command.ExecuteAsync(callback)` | `ExecuteWithCallback` |

All three end in `Async` and none of them is awaitable: they start the command and call you back on a
background thread. Meanwhile 4.0 has a real Task-based surface — `LoadListAsync`, `LoadAllAsync`,
`ExecuteListAsync`, `ExecuteScalarAsync` — that lands in the same completion list, so `Load`/`Execute`
offered you two things a keystroke apart where only one worked with `await`.

They are `[Obsolete(..., error: true)]` rather than warnings **on purpose**: the old name now denotes a
different kind of method, and somebody writing `ExecuteAsync` in 4.0 is reaching for the awaitable one. A
warning would let that compile and hand them a background callback they never await. The compiler error
names the replacement.

### Every writable `bool` on an entity is now `bool?`

A flag has three states on the router — `yes`, `no`, and **"you did not say"** — and a `bool` holds two.
That gap was not academic: because the mapper decides whether to send a field by comparing the property
against its declared default, 56 properties whose router default is `yes` were sent as `no` on **every**
create, so `FirewallMangle.Passthrough`, `InterfaceEoip.ClampTcpMss`, `IpsecProfile.NatTraversal` and 53
more silently created rows with the *opposite* of what the router would have chosen.

Writable flags are therefore declared `bool?`. Read-only ones (`Running`, `Dynamic`, `Invalid`, …) are
still `bool` — nothing is ever sent from them.

```cs
var rule = new FirewallMangle { Chain = "forward", Action = ActionType.MarkPacket };
// Passthrough not assigned  → not sent → the router applies its own default (yes)
rule.Passthrough = false;    // assigned    → sent as passthrough=no, as you asked
```

**What to change in your code.** Assignments are unaffected (`x.Disabled = true` still compiles). What
breaks is *reading* a flag as a `bool`, which is a compile error rather than a silent change:

```cs
if (addressList.Disabled)              // was fine, no longer compiles
if (addressList.Disabled == true)      // ✔ "the router says it is disabled"
if (addressList.Disabled ?? false)     // ✔ same, when you want a plain bool
bool disabled = x.Disabled.GetValueOrDefault();
```

Two consequences worth knowing:

* **An explicitly assigned `false` now reaches the router.** Before, it was indistinguishable from
  untouched and was dropped.
* **Clearing a loaded flag to `null` unsets it** on the next `Save` — a field that was loaded *with* a value
  and is now `null` was cleared by you, and that is an instruction. A field that was already `null`, or one
  on an entity you never loaded, is left alone; silence is not an instruction.

### Numeric and enum properties that carry a router default are nullable too

The same defect, one type over. The mapper compares a property's serialized value against its declared
default and sends the field when they differ — so an entity whose `int` is `0` while the declared default
says `8080` puts **`0`** on the wire, which the router mostly rejects outright (`value out of range`).
Twenty-six numeric properties did this, among them `IpProxy.Port`, `IpSocks.Port`, `ToolEmail.Port`,
`IpSsh.HostKeySize`, `InterfaceWireguard.ListenPort`, `Certificate.DaysValid` and every `Mtu`.

Thirteen enum properties had the mirror image of it: an untouched enum is its **zero member**, so a
certificate was created with `md5` / 1024 where the router would have chosen `sha256` / 2048, and
`IpsecPolicy.Action` got `none` instead of `encrypt`.

Both are now nullable, and the declared default stays the *router's*:

<!-- no-compile: the 4.0 API this page upgrades to; since 5.0 IpProxy.Port is a TikValueList<TikPortRange> -->
```cs
var proxy = new IpProxy { Enabled = true };
// Port not assigned → not sent → the router applies 8080
proxy.Port = 3128;                 // assigned, and different from the declared default → sent
proxy.MaxClientConnections = 600;  // assigned, but equal to the declared default → still not sent
```

**What to change in your code.** As with flags, assignments are unaffected; reading the value as a plain
`int` or enum is a compile error:

<!-- no-compile: shown BECAUSE it no longer compiles - that is the upgrade note -->
```cs
int port = proxy.Port;                    // no longer compiles
int port = proxy.Port ?? 8080;            // ✔ your own fallback
int port = proxy.Port.GetValueOrDefault();
if (cert.DigestAlgorithm == Certificate.DigestAlgorithmType.Sha256)   // ✔ still fine
```

Properties whose constructor already assigns the router's default are unchanged — `BridgePort.Priority`
and `BridgePort.PathCost` are set in the constructor, so a fresh entity already agrees with what it
declares and nothing spurious was ever sent.


### Nullable reference types are on, and entity properties say so

`tik4net`, `tik4net.objects`, `tik4net.ssh` and `tik4net.testing` all build with
`<Nullable>enable</Nullable>` now. This does not change what the compiler does to *your* project —
nullability annotations are only enforced where you have opted in yourself — but if you do build with
nullable enabled, you will see new warnings wherever code dereferences a tik4net type without checking
it first.

The part every consumer will notice: every mapped reference-typed property on every `[TikEntity]` class
is now nullable. This is the truthful annotation, not a formality — a RouterOS record only carries the
fields the router actually sent, a partial `.proplist` load populates fewer still, and the mapper builds
entities through a parameterless constructor, so a property can be unset at the moment you read it.

```cs
// 3.x
public class Interface
{
    public string Id { get; private set; }
    public string Name { get; set; }
}

// 4.0
public class Interface
{
    public string? Id { get; private set; }
    public string? Name { get; set; }
}
```

If you compile with nullable enabled, this surfaces as a warning everywhere you dereference an entity
field without checking it — that is the point, not a defect. Fix it the way you would fix any nullable
warning: null-check, use `?.`/`??`, or the `!` operator where you know the field is always loaded (for
example a mandatory property right after `LoadAll`). Value-typed properties (`bool?`, `long`, enums) are
unchanged — they were never a source of `NullReferenceException` and carry no new annotation.

A handful of other public members are now annotated to match what their own XML docs always said:
`ITikCommand.ExecuteScalarOrDefault()` (all three overloads) and `ExecuteSingleRowOrDefault()`, and their
async counterparts `ExecuteScalarOrDefaultAsync`/`ExecuteSingleRowOrDefaultAsync` on `ITikCommandAsync`,
now return nullable — they document "returns null when not found" and always did return null.
`ITikConnection.OnReadRow`/`OnWriteRow` are nullable events, and `TikConnectionSetup.RouterMac`,
`TikConnectionSetup.CertificateValidationCallback`, `ITikTlsConnection.CertificateValidationCallback` and
`ITikMacLayerConnection.RouterMac` are nullable — all four were already optional in behaviour.

### `SendTagWithSyncCommand` moved to `ITikTaggedConnection`

It is a binary-API concept (`TikConnectionCapability.Tagging`); the other transports correlate replies
by their own means and implemented it as a property nothing read.

<!-- no-compile: the 3.x line above is the one being retired; it is here to be recognised, not compiled -->
```cs
// 3.x
connection.SendTagWithSyncCommand = true;

// 4.0 — either state it as an option before opening…
var setup = new TikConnectionSetup(host, user, pass) { SendTagWithSyncCommand = true };

// …or ask the connection whether it tags at all
if (connection is ITikTaggedConnection tagged)
    tagged.SendTagWithSyncCommand = true;
```

### Three `Interface` entity properties are read-only

`Type`, `MacAddress` and `FastPath` on `tik4net.objects.Interface` are read-only in 4.0. `/interface
set` accepts only `comment disabled l2mtu mtu name numbers` (RouterOS 7.23), so assigning them built a
command the router refuses. Assign them on the concrete interface menu instead — `InterfaceEthernet`
has a writable `MacAddress`. `Interface` gained `L2Mtu`, which `/interface set` does accept.

### `InterfaceBridge` covers the RouterOS 7 bridge, and no longer seeds defaults

`InterfaceBridge` mapped 13 fields of the RouterOS 6 bridge; it now maps the whole RouterOS 7 menu —
`Comment`, `Disabled`, VLAN filtering (`Pvid`, `FrameTypes`, `IngressFiltering`, `EtherType`, `Mvrp`), MSTP
(`RegionName`, `RegionRevision`, `MaxHops`), IGMP/MLD snooping, DHCP snooping, MLAG and the read-only
`ActualMtu`, `MacAddress`, `Running`, `Dynamic`, `Managed`. Adding them changes nothing you wrote. Two
things do:

* **The constructor no longer assigns router defaults.** In 3.x a `new InterfaceBridge()` held `Arp =
  Enabled`, `AgeingTime = "00:05:00"`, `Mtu = "1500"`, `ProtocolMode = Rstp` and five more, and an `add`
  sent them. Now every property starts `null`, an `add` sends only what you assigned, and the router
  applies its own defaults — which on RouterOS 7 are not all the ones the constructor had (`mtu` is `auto`).
  Code that *read* one of those values from a fresh instance, rather than from a loaded one, reads `null`.
* **`TransmitHoldCount` is `int?`**, like every other numeric property with a router default.

<!-- no-compile: shown BECAUSE it no longer compiles - that is the upgrade note -->
```cs
var bridge = connection.LoadAll<InterfaceBridge>().First();
int holdCount = bridge.TransmitHoldCount;          // no longer compiles
int holdCount = bridge.TransmitHoldCount ?? 6;     // ✔ the router's default as your fallback
```

### `TikEntityAttribute.IsReadOnly` is replaced by `SupportedOperations`

Only affects you if you wrote your own entities. `[TikEntity("/log", IsReadOnly = true)]` no longer
compiles; the compiler names the replacement:

```cs
[TikEntity("/log", SupportedOperations = TikEntityOperations.None)]
public class MyLogEntity
{
    [TikProperty(".id", IsReadOnly = true, IsMandatory = true)]
    public string? Id { get; private set; }
}
```

`TikEntityOperations` is a `[Flags]` enum — `Add`, `Set`, `Remove`, `Move`, `All` (the default) — and
`IsReadOnly = true` maps to `None`, `false` to `All`. `IsReadOnly` on **`TikProperty`** is unchanged.

**It is deliberately an error rather than a warning.** One bool could not say what RouterOS actually
does, which is decide per verb: `/ppp/active` has `remove` and no `add`/`set`, so `Delete` on a live
PPP session threw `"Can not save R/O entity."` for a command the router performs happily
([#84](https://github.com/danikf/tik4net/issues/84)). Read back on such a menu the old property would
now answer `false` — correct for "can I remove a row", wrong for "may I show an edit form" — so leaving
it as a warning would let that change of meaning through silently.

**Watch for this at run time too.** Seven shipped entities — `PppActive`, `HotspotActive`,
`FirewallConnection`, `WirelessRegistrationTable`, `WifiRegistrationTable`,
`CapsManRegistrationTable`, `IpsecActivePeers` — now accept `Delete`, which 3.x refused.
UI that greyed out a Delete button for them will stop greying it. That is the fix, arriving without a
compile error.

### `CallCommandAsync` means something else now

The 3.x `[Obsolete]` entry point of that name returned a `System.Threading.Thread`, and it is removed — no
`Thread` appears in any public tik4net signature. Use `ITikCommand.ExecuteWithCallback` for the callback form.

**The name is now the awaitable low-level call**, a member of `ITikRawSentenceConnection` beside
`CallCommandSync`, returning `Task<IList<ITikSentence>>` and taking a `CancellationToken`. Code that used
the 3.x method will not compile against it — the signature is different in every respect — which is the
intent: the two do not do the same thing.

### Implementing `ITikConnection` yourself

The interface is now lifecycle, configuration and command factory. If you implement it — a custom
transport, or a hand-written test double — you no longer have to provide raw sentences or safe mode,
and you must add `ConnectTimeout`:

| Member | Where it lives in 4.0 | Capability |
|---|---|---|
| `CallCommandSync` (both overloads) | `ITikRawSentenceConnection` | `RawCommand` |
| `SafeModeTake` / `Release` / `Unroll` / `Get` | `ITikSafeModeConnection` | `SafeMode` |
| `SendTagWithSyncCommand` | `ITikTaggedConnection` | `Tagging` |
| `CallCommandAsync` *(the `Thread` one)* | removed — the name now belongs to the awaitable low-level call | — |
| `ConnectTimeout` *(new)* | `ITikConnection` | — |

**Calling** them changed too, and this is the part to look at when 3.x code stops compiling. There is no
shim on a plain `ITikConnection` — a call that compiled on every transport and threw on most of them was
a compile error traded for a runtime one. Two replacements, by whether you know the transport:

```cs
// Known while writing the code — the transport's own factory returns a type that has the members.
using tik4net.Api;
using var conn = setup.CreateApiConnection();          // ITikApiConnection
conn.CallCommandSync("/system/identity/print");
conn.SafeModeTake();

// Chosen at runtime — pattern-match for the facet you need.
using var conn = setup.Create(transportFromConfig);    // ITikConnection
if (conn is ITikRawSentenceConnection raw) raw.CallCommandSync(/* … */);
if (conn is ITikSafeModeConnection safe) safe.SafeModeTake();
```

Each transport has a composite interface — `ITikApiConnection`, `ITikRestConnection`,
`ITikCliConnection`, `ITikMacCliConnection`, `ITikWinboxNativeConnection`,
`ITikWinboxNativeMacConnection` — carrying exactly the facets that transport has, so what is available is
visible in IntelliSense instead of discovered by exception. See
[Connection types and capabilities](Connection-types-and-capabilities).

`connection is ITikSafeModeConnection` and `connection.Supports(TikConnectionCapability.SafeMode)` answer
the same question for the transports; `Supports` additionally covers what the ROUTER's version allows,
which no type can know.

### Two helper classes are gone from the public surface

Both were plumbing, so this only matters if a compile error names one of them:

- **`InterfaceMonitorConnectionExtensions`** is now **`InterfaceMonitorTrafficConnectionExtensions`** — every
  entity's helper class is named after the entity it serves. The method is unchanged, so
  `connection.GetInterfaceMonitorTrafficSnapshot("ether1")` still compiles; only a call spelled out through
  the class name needs the new name.
- **`BinaryReaderExtensions`** (namespace `tik4net.Mndp`) is internal. It was the MNDP packet reader's
  helper, not an API; read MNDP results through `MndpHelper` instead.

### `tik4net.testing`

`TikFakeConnection` implements `ITikRawSentenceConnection` and `ITikSafeModeConnection`, and its
default capability set now includes `SafeMode` (clear it to test the branch where a transport has
none). It also implements `ITikTaggedConnection`, so `SendTagWithSyncCommand` is still there and still
settable — there is no wire underneath, so it changes nothing about what the fake returns, which is what
lets code under test set it without knowing. The 3.x thread-based `CallCommandAsync(rows, tag, callback)`
is internal now; the `ITikRawSentenceConnection` overloads of that name are public, and
`TikFakeCommand.ExecuteWithCallback` works as before. See
[Unit testing without a router](Unit-testing-without-a-router) for the current surface.

## New in 4.0, nothing to migrate

### One entry point: `TikConnectionSetup`

`TikConnectionSetup` carries every connection option, including ones that had no home before —
`ReceiveTimeout`, `SendTimeout`, `Encoding`, `DebugEnabled` and `RouterMac`:

```cs
var setup = new TikConnectionSetup(host, user, pass)
{
    ConnectTimeout = TimeSpan.FromSeconds(5),
    RouterMac = "AA:BB:CC:DD:EE:FF",     // MAC-layer transports; skips a 5 s MNDP discovery
};
using var conn = setup.Create(TikConnectionType.MacTelnet);
```

The first argument is a `TikRouterAddress` rather than a host string, so the router can be named by MAC
instead — which is what makes the MAC-layer transports usable against a router that has **no IP address
at all**:

```cs
var setup = new TikConnectionSetup(TikRouterAddress.FromMac("AA:BB:CC:DD:EE:FF"), user, pass);
using var conn = setup.Create(TikConnectionType.MacTelnet);
```

A bare string still converts implicitly and is read for what it looks like, so existing
`new TikConnectionSetup(host, user, pass)` code compiles and behaves unchanged. `TikConnectionSetup.Host`
is now `string?` — it is `null` for a MAC-only setup.

`ConnectionFactory` still works and is still supported. It now builds a `TikConnectionSetup` internally
and hands the work to it, so both routes configure a connection through the same code and every transport
is reachable from either. The short `OpenConnection(type, host, user, password)` overloads still have
nowhere to state an option — that is the reason to prefer `TikConnectionSetup` in new code — but the new
`OpenConnection(type, setup)` and `CreateConnection(type, setup)` overloads take one, so existing
`ConnectionFactory` code can state an option without being restructured around a different entry point.

`ConnectTimeout` is on `ITikConnection` now, so it applies on every transport rather than on the few
that happened to declare it. Which option reaches which transport is a table in
[Connection types and capabilities](Connection-types-and-capabilities), and a unit-test matrix keeps
it true.

### The packages now multi-target `net8.0` too

`tik4net`, `tik4net.ssh` and `tik4net.testing` build for `netstandard2.0;net8.0` and every `.nupkg` carries
both `lib/netstandard2.0/` and `lib/net8.0/`. This is **not a breaking change for anyone** — `netstandard2.0`
is not going away, so .NET Framework, Xamarin and Unity consumers keep working exactly as before. A consumer
on .NET 8+ now gets the `net8.0` assembly automatically, which trims dependencies: on that TFM the packages
have **no runtime dependencies at all** (`System.Text.Json` is referenced only on the `netstandard2.0` leg,
where net8.0's shared framework already carries it).

### Streaming reads as `IAsyncEnumerable<ITikReSentence>` — net8.0 only

`ITikStreamingCommand.ExecuteListWithDurationAsync` / `ExecuteListUntilDoneAsync`, and the
`TikCommandStreamingExtensions` that reach them from a plain `ITikCommand`, are the async counterparts of
`ExecuteListWithDuration` / `ExecuteListUntilDone` — same `Streaming` capability (binary API only), same end
conditions, but rows reach the caller **as the router sends them** instead of being collected into a list
that is handed over once the read ends:

<!-- no-compile: the 4.0 signature (int seconds); 5.0 takes a TimeSpan, see Upgrading-from-4.x-to-5.0 -->
```cs
using tik4net;   // TikCommandStreamingExtensions

var torch = connection.CreateCommand("/tool/torch",
    connection.CreateParameter("interface", "ether1"),
    connection.CreateParameter("duration", "10"));

await foreach (var row in torch.ExecuteListWithDurationAsync(10, cancellationToken))
{
    Console.WriteLine(row.GetResponseField("tx"));
}
```

A router `!trap`/`!fatal` is thrown out of the enumeration as `TikCommandAbortException` after whatever rows
already arrived. This surface only exists on the `net8.0` build — reaching `IAsyncEnumerable<T>` from
`netstandard2.0` would mean every consumer, including ones who will never call it, taking a dependency on
`Microsoft.Bcl.AsyncInterfaces`. Nothing about the existing synchronous `ExecuteListWithDuration` /
`ExecuteListUntilDone` changes.

### The binary API's word reader rents its buffers

`ApiConnection`'s word reader now rents its scratch buffer from `ArrayPool<byte>.Shared` instead of
allocating a new `byte[]` per word. Not observable from outside the library — this is a lower-allocation
implementation of the same read, not a behaviour change.

### The new transports

4.0 also adds REST, Telnet, SSH, MAC-Telnet and the four WinBox transports (CLI and native, each over
TCP and over the MAC layer). Nothing in 3.x code has to change for them — they are additional values
of `TikConnectionType`. See [Version history](History) and
[Connection types and capabilities](Connection-types-and-capabilities).

## Still stuck?

Open an [issue](https://github.com/danikf/tik4net/issues) with your `.csproj` package references
and the exact build error.
