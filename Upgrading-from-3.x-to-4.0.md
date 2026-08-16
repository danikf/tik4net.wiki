# Upgrading from 3.x to 4.0

The short version: **your code does not change, your package references do.**

Namespaces (`tik4net`, `tik4net.Objects`, …), class names and assembly file names are all the same
as in 3.x. The only thing that moved is how the assemblies are distributed on NuGet.

---

## 1. Remove the `tik4net.objects` package reference ⚠️

This is the one step you must not skip.

In 3.x the O/R mapper was a separate NuGet package. Since 4.0 `tik4net.objects.dll` ships **inside**
the `tik4net` package, so a leftover reference gives you the same assembly from two sources and the
build fails with a conflict — or, worse, silently binds an old 3.x mapper against the 4.0 core.

```diff
- <PackageReference Include="tik4net" Version="3.6.0" />
- <PackageReference Include="tik4net.objects" Version="3.6.0" />
+ <PackageReference Include="tik4net" Version="4.0.0" />
```

Or on the command line:

```
dotnet remove package tik4net.objects
dotnet add package tik4net
```

> **A warning about `tik4net.objects` on nuget.org.** That package ID is currently held by a third
> party, not by this project. It is an unofficial republication of tik4net that we do not control
> or endorse. Do not add it to a 4.x project.

If you were on one of the `4.0.0-alpha` prereleases, the same applies to `tik4net.entities`, the
short-lived name the mapper package had during the 4.0 alphas:

```
dotnet remove package tik4net.entities
```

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
| `tik4net` | `tik4net` | now also contains the O/R mapper |
| `tik4net.objects` | *(gone — part of `tik4net`)* | **remove the reference** |
| `tik4net.entities` (4.0 alphas only) | *(gone — part of `tik4net`)* | deprecated, remove the reference |
| `tik4net.testing` | `tik4net.testing` | unchanged, still separate |
| — | `tik4net.ssh` | new in 4.0, separate because of `Renci.SshNet` |

## Why the merge?

The mapper has no dependencies of its own, so there was never a technical reason to ship it apart
from the core — and in practice almost everyone installed both. One package also removes a
recurring source of confusion between the package ID, the assembly name and the third-party
republication mentioned above.

## Behaviour change: `ExecuteScalar` on a command that returns nothing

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

## Breaking change: every writable `bool` on an entity is now `bool?`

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

## Breaking change: numeric and enum properties that carry a router default are nullable too

The same defect, one type over. The mapper compares a property's serialized value against its declared
default and sends the field when they differ — so an entity whose `int` is `0` while the declared default
says `8080` puts **`0`** on the wire, which the router mostly rejects outright (`value out of range`).
Twenty-six numeric properties did this, among them `IpProxy.Port`, `IpSocks.Port`, `ToolEmail.Port`,
`IpSsh.HostKeySize`, `InterfaceWireguard.ListenPort`, `Certificate.DaysValid` and every `Mtu`.

Thirteen enum properties had the mirror image of it: an untouched enum is its **zero member**, so a
certificate was created with `md5` / 1024 where the router would have chosen `sha256` / 2048, and
`IpsecPolicy.Action` got `none` instead of `encrypt`.

Both are now nullable, and the declared default stays the *router's*:

```cs
var proxy = new IpProxy { Enabled = true };
// Port not assigned → not sent → the router applies 8080
proxy.Port = 3128;      // assigned → sent, as you asked
proxy.MaxSessions = 0;  // assigned → sent — and 0 means *unlimited*, which is why "declare 0 as the
                        //   default" would have been the wrong fix: it makes this line do nothing
```

**What to change in your code.** As with flags, assignments are unaffected; reading the value as a plain
`int` or enum is a compile error:

```cs
int port = proxy.Port;                    // no longer compiles
int port = proxy.Port ?? 8080;            // ✔ your own fallback
int port = proxy.Port.GetValueOrDefault();
if (cert.DigestAlgorithm == Certificate.DigestAlgorithmType.Sha256)   // ✔ still fine
```

Properties whose constructor already assigns the router's default are unchanged — `BridgePort.Priority`
and `BridgePort.PathCost` are set in the constructor, so a fresh entity already agrees with what it
declares and nothing spurious was ever sent.

## Other 4.0 changes

Package layout is only part of the release. For the new transports (REST, Telnet, SSH, MAC-Telnet,
WinBox CLI and native) and the API changes, see [Version history](History) and
[Connection types and capabilities](Connection-types-and-capabilities).

## Still stuck?

Open an [issue](https://github.com/danikf/tik4net/issues) with your `.csproj` package references
and the exact build error.
