# Upgrading from 3.x to 4.0 with an AI agent

If your project is worked on with an AI coding agent — Claude Code, GitHub Copilot, Cursor, Aider,
Windsurf, and the like — you can hand it the whole 3.x → 4.0 upgrade. The prompt below is the
[Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0) guide rewritten as a step-by-step task list an
agent can execute: fix the package references, rename the three callback methods, opt back into the two
flipped run-time defaults, and work through the now-nullable entity reads, then build and verify.

It was written from a real upgrade — a small console app that streams `/tool/torch` over API-SSL — and
the diff it produced was three connection-setup edits, one `LoadAsync` → `LoadWithCallback` rename, a
`bool?` guard and a few `string?` guards. Nothing was renamed at the namespace or type level, so there
is no find-and-replace for the agent to get wrong.

## Before you run it

- **Commit or stash first**, so the agent's changes land on a clean tree you can review.
- Point the agent at this repository's `.csproj`/`.vbproj` files and let it read the linked wiki pages —
  the prompt names them.

## After it finishes

- **Read the diff.** The mechanical parts (package refs, the rename) are safe; the judgement calls are
  where a now-nullable field should fall back to a default versus be treated as always-present.
- **Run your tests**, and build every configuration the project has — a repo that switches between a
  local `ProjectReference` and a NuGet `PackageReference` by an MSBuild condition has *two*.
- **Smoke-test a real connection** if a RouterOS device is reachable. The TLS default change (invalid
  certificates are now rejected) is a run-time failure that neither the compiler nor the agent can see;
  it only shows up when an `ApiSsl` / `RestSsl` connection actually opens against a self-signed cert.

---

## The prompt

Copy everything in the box below.

````text
# Agent task: upgrade a .NET project from tik4net 3.x to tik4net 4.0

You are upgrading a .NET codebase from **tik4net 3.6.x** to **tik4net 4.0** (currently
published as the `4.0.0-alphaN` prerelease line; `4.0.0-alpha6` at time of writing). Work
through the steps below in order. Do not skip the verification build at the end.

Authoritative references — read them before touching code:

- Upgrade guide: <https://github.com/danikf/tik4net/wiki/Upgrading-from-3.x-to-4.0>
- Release notes: <https://github.com/danikf/tik4net/releases>
- Version history: <https://github.com/danikf/tik4net/wiki/History>

Namespaces (`tik4net`, `tik4net.Objects`, …), type names and assembly file names are
**unchanged**. Nothing is a find-and-replace of a namespace. What changes is package
layout, two runtime defaults, three renamed methods, and a large set of entity properties
that became nullable.

---

## Step 1 — Fix package references (this is the step that must not be skipped)

In 3.x the O/R mapper was a separate package. Since 4.0 `tik4net.objects.dll` ships
**inside** the `tik4net` NuGet package. A leftover reference to the mapper package gives
you the same assembly from two sources — the build fails with a conflict, or worse,
silently binds a 3.x mapper against the 4.0 core.

- Remove `tik4net.objects` (3.x mapper package).
- Remove `tik4net.entities` (the name the mapper package had during the very first 4.0
  alpha; later alphas fold it into `tik4net`).
- Keep / add a single `tik4net` reference at the target version.

```diff
-  <PackageReference Include="tik4net" Version="3.6.0" />
-  <PackageReference Include="tik4net.entities" Version="3.6.0" />
+  <PackageReference Include="tik4net" Version="4.0.0-alpha6" />
```

`dotnet remove package tik4net.objects && dotnet remove package tik4net.entities &&
dotnet add package tik4net --prerelease` also works. Because it is a prerelease, pin an
explicit version string; a floating `*` will not pick up prereleases without
`--prerelease` / `<RestoreEnablePackageSourceMapping>` tweaks.

**Gotchas**

- If the project has **both** a local `ProjectReference` to the tik4net source tree and a
  `PackageReference` (e.g. split by an MSBuild condition like `'$(CI)' == 'true'`), update
  **both** arms. The local source tree must be on a 4.0 branch/tag; the package arm gets
  the NuGet version. GitHub Actions sets `CI=true` automatically, so a `'$(CI)' == 'true'`
  condition is already active on every CI build even if nothing sets it explicitly.
- The `tik4net.objects` package ID on nuget.org is currently squatted by a third party —
  never re-add it.
- After changing references run `dotnet restore --force` (or delete `obj/` +
  `project.assets.json`); NuGet caches the old resolution and can keep a stale
  `tik4net.objects.dll`.
- If the project multi-targets or targets .NET 8+, note the 4.0 package now also carries a
  `net8.0` lib with **zero** runtime dependencies (`System.Text.Json` is referenced only
  on the `netstandard2.0` leg). Nothing to do, but expect the dependency graph to shrink.

## Step 2 — `using` directives

Nothing to change. `using tik4net;`, `using tik4net.Objects;`,
`using tik4net.Objects.Ip;` etc. all still resolve, and the assembly is still
`tik4net.objects.dll`.

## Step 3 — Rename the three callback methods (hard compile errors)

The old names are `[Obsolete(..., error: true)]` — they will not compile.

| 3.x | 4.0 |
|---|---|
| `connection.LoadAsync<T>(callback, …)` / `command.LoadAsync<T>(callback, …)` | `LoadWithCallback<T>` |
| `connection.LoadListenAsync<T>(…)` / `command.LoadListenAsync<T>(…)` | `LoadListenWithCallback<T>` |
| `command.ExecuteAsync(callback)` | `ExecuteWithCallback` |

The signatures are otherwise identical — it is a pure rename at the call site. Do **not**
"fix" them by switching to the new awaitable `LoadListAsync` / `LoadAllAsync` /
`ExecuteScalarAsync` unless you actually want to restructure that code around `await`;
those return `Task` and do not take a callback. The callback forms still return a running
`ITikCommand` you keep a handle to and later `CancelAndJoin(...)`.

Also: the old 3.x `CallCommandAsync` that returned a `System.Threading.Thread` is gone.
The name now denotes an awaitable low-level call on `ITikRawSentenceConnection` returning
`Task<IList<ITikSentence>>`. If code used the `Thread`-returning one, move it to
`ITikCommand.ExecuteWithCallback`.

## Step 4 — Runtime default: invalid TLS certificates are now rejected

`AllowInvalidCertificate` now defaults to **`false`** (was effectively `true` for
API-SSL), and in 4.0 it applies to **API-SSL as well as REST-SSL** (through 3.x it only
reached REST). RouterOS devices present a **self-signed** certificate by default, so a
program that opened an `ApiSsl` connection in 3.x without configuring anything will now
fail to connect with a TLS error.

The short `ConnectionFactory.OpenConnection(type, host, port, user, pass)` overloads have
nowhere to pass this. Switch those call sites to build a `TikConnectionSetup`:

```csharp
var setup = new TikConnectionSetup(host, user, pass)
{
    Port = port,                     // omit to use the transport default (API 8728/8729)
    AllowInvalidCertificate = true,  // RouterOS self-signed cert; or pin it, see below
};
using var conn = setup.Create(connType);   // connType: TikConnectionType.ApiSsl / .Api / …
```

Better than blanket-trusting, if the router identity is known — pin the certificate and
leave `AllowInvalidCertificate` alone (the callback wins outright when set):

```csharp
CertificateValidationCallback = (sender, cert, chain, errors) =>
    cert != null && cert.GetCertHashString() == expectedThumbprint,
```

`ConnectionFactory` still exists and is still supported (it builds a `TikConnectionSetup`
internally); there are new `OpenConnection(type, setup)` / `CreateConnection(type, setup)`
overloads so you don't have to abandon it. Plain (non-SSL) `Api` connections are
unaffected — but setting `AllowInvalidCertificate = true` on them is harmless.

**Find every SSL connection site**, not just the obvious one — e.g. a separate
"list interfaces" / "test credentials" helper that opens its own connection.

## Step 5 — Runtime default: synchronous commands are tagged

`SendTagWithSyncCommand` now defaults to **`true`** on the binary API (every command,
including login, carries a `.tag`). This is what makes one connection safe to use from
several threads. **Normally nothing to do.** Two cases where it matters:

- You have a **fake/scripted RouterOS** in tests: it must **echo the request's tag back**
  in replies, or the caller waits out its receive timeout.
- You need the exact 3.x bytes on the wire: set
  `new TikConnectionSetup(...) { SendTagWithSyncCommand = false }`. The property moved off
  `ITikConnection` onto `ITikTaggedConnection` (pattern-match or set it via the setup).

## Step 6 — Nullable entity properties (compile errors when *reading*)

4.0 makes the mapper honest about what RouterOS actually sends. Assignments are
unaffected; **reading** a value at the old type is a compile error.

### 6a. Every *writable* `bool` on an entity is now `bool?`

Three router states (`yes` / `no` / unset) don't fit in `bool`. Read-only flags
(`Running`, `Dynamic`, `Invalid`, …) stay `bool`.

```csharp
// was: if (addr.Disabled)                       // no longer compiles
if (addr.Disabled == true) …                     // "router says disabled"
if (addr.Disabled ?? false) …                    // when you want a plain bool
bool d = addr.Disabled.GetValueOrDefault();
// combining with a read-only bool:
.Where(a => !(a.Disabled ?? false) && !a.Invalid)
```

Behavioural consequence to keep in mind: an explicitly assigned `false` now actually
reaches the router (in 3.x it was indistinguishable from "untouched" and dropped), and
setting a previously-loaded flag to `null` **unsets** it on the next `Save`.

### 6b. ~26 numeric and ~13 enum properties that carry a router default are nullable

`IpProxy.Port`, `IpSocks.Port`, `ToolEmail.Port`, `InterfaceWireguard.ListenPort`,
`Certificate.DaysValid`, every `Mtu`, `IpsecPolicy.Action`, certificate digest/key-size
enums, etc.

```csharp
int port = proxy.Port ?? 8080;                   // was: int port = proxy.Port;
int port = proxy.Port.GetValueOrDefault();
if (cert.DigestAlgorithm == Certificate.DigestAlgorithmType.Sha256) …   // still fine
```

### 6c. Every mapped *reference-typed* entity property is now nullable (`string?`, …)

A RouterOS record only carries the fields the router sent; a `.proplist` load carries
fewer. So `Interface.Name`, `IpAddress.Address`, `ToolTorch.SrcAddress`/`DstAddress`/
`SrcPort`/`DstPort`, `.Id`, etc. are `string?`.

- If **your** project builds with `<Nullable>enable</Nullable>`, you'll get `CS8600` /
  `CS8602` / `CS8604` wherever entity fields flow into non-nullable locals, parameters or
  string operations. Fix at the boundary: guard, `?.`, `??`, or `!` where a field is
  guaranteed present right after the load. Prefer coalescing to a sensible default
  (`?? ""`) when the value feeds keys/formatting.
- If your project does **not** enable nullable, these are invisible — but still review
  hot paths where a now-nullable field is dereferenced.
- `ExecuteScalarOrDefault()` / `ExecuteSingleRowOrDefault()` (and their `…Async` forms)
  are now annotated to return nullable — they always could return null.

## Step 7 — Other source-level breaks (only if the code touches them)

- **`Interface.Type`, `Interface.MacAddress`, `Interface.FastPath` are read-only.**
  `/interface set` never accepted them. Assign on the concrete menu instead
  (`InterfaceEthernet.MacAddress` is writable). `Interface` gained `L2Mtu`, which
  `/interface set` does accept.
- **`Save()` no longer does a `LoadById` round-trip before `/set`** — it diffs against the
  snapshot the entity already holds. Code that relied on `Save()` refreshing the entity
  first will behave differently. Restore the old behaviour globally with
  `TikDefaults.SaveMode = TikSaveMode.FullUpdate` or per call
  (`saveMode: TikSaveMode.FullUpdate`). An entity built with `new` + a manually set `.id`
  now sends **all** writable fields on save (no snapshot to diff against).
- **`ExecuteScalar()` on a command that returns nothing** (`set`/`unset`/`remove`/
  `enable`/`disable`) now throws `TikCommandEmptyResponseException`, not
  `TikNoSuchItemException`, and the two no longer share a base type — a
  `catch (TikNoSuchItemException)` will not catch it. Use `ExecuteNonQuery()` for those
  verbs (correct on 3.x too), or `ExecuteScalarOrDefault()` if you must read a value.
  A `print`/`get` that matches nothing still throws `TikNoSuchItemException`.
- **Implementing `ITikConnection` yourself** (custom transport or hand-written test
  double): `CallCommandSync`, `SafeMode*`, `SendTagWithSyncCommand` moved to
  capability interfaces (`ITikRawSentenceConnection`, `ITikSafeModeConnection`,
  `ITikTaggedConnection`); add a `ConnectTimeout` property. To *call* those members off a
  plain `ITikConnection`, pattern-match for the facet (`if (conn is ITikRawSentenceConnection raw) …`)
  or use the transport's composite interface from its own factory
  (`setup.CreateApiConnection()` → `ITikApiConnection`).
- **`tik4net.testing`**: `TikFakeConnection` no longer has `SendTagWithSyncCommand`; its
  default capability set now includes `SafeMode`.

## Step 8 — Build, fix, verify

1. `dotnet restore --force`
2. `dotnet build` — resolve every error. Expect them clustered in: connection setup
   (Step 4), the callback rename (Step 3), and nullable reads (Step 6).
3. If the repo has **two** build configurations (local `ProjectReference` vs CI
   `PackageReference`), build **both** — e.g. `dotnet build` and
   `CI=true dotnet build -c Release`, plus any `dotnet publish` the CI actually runs
   (single-file / self-contained flags change the trim/reflection surface).
4. Run the test suite.
5. Smoke-test an actual connection against a RouterOS device if one is reachable —
   the TLS default change (Step 4) is a runtime failure the compiler cannot catch.
   A "clear console / no TTY" exception when run under a pipe is not a tik4net failure.

## Step 9 — Update project docs

Update any `CLAUDE.md` / `AGENTS.md` / README that pins the tik4net version or describes
the package layout. Record the non-obvious decisions for the next session: the version,
that the mapper is now bundled (no separate `tik4net.objects`/`tik4net.entities`), the
`AllowInvalidCertificate = true` requirement for API-SSL, and the `LoadWithCallback`
rename.

---

## Checklist

- [ ] `tik4net.objects` / `tik4net.entities` references removed (all build arms)
- [ ] single `tik4net` 4.0 reference, explicit prerelease version
- [ ] `dotnet restore --force` done
- [ ] `LoadAsync` → `LoadWithCallback`, `LoadListenAsync` → `LoadListenWithCallback`,
      `ExecuteAsync(cb)` → `ExecuteWithCallback`
- [ ] every API-SSL / REST-SSL connection site sets `AllowInvalidCertificate = true`
      (or a pinning callback) via `TikConnectionSetup`
- [ ] nullable `bool?` / numeric? / `string?` entity reads fixed
- [ ] `Save()` / `ExecuteScalar()` semantics reviewed if used
- [ ] custom `ITikConnection` impls / fakes updated (tag echo!)
- [ ] all build configurations + publish + tests green
- [ ] runtime smoke test against a router (TLS default)
- [ ] project docs / memory updated
````

---

See [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0) for the same material as a narrative with the
reasoning behind each change, and [History](History) for the full 4.0 changelog.
