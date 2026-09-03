# Roadmap — tik4net 4.x

High-level overview of what is planned for future 4.x releases.

## ✅ Shipped in 4.0.0-alpha

The initial **4.0.0-alpha** delivered the items below — each is documented on its own page, so they are only
listed here (see [History](History) for the full release notes):

* [Change tracking](Change-tracking) — snapshot on load, diff-based save
* [Safe Mode](Safe-Mode) — take / release / unroll with rollback-on-disconnect
* [REST](REST-connection) transport (`Rest` / `RestSsl`, RouterOS 7.1+)
* [Telnet](Telnet-connection) and [SSH](SSH-connection) CLI transports (SSH as the satellite `tik4net.ssh` package)
* [MAC-Telnet](MAC-Telnet-connection) — Layer-2 CLI, no IP route needed
* [WinBox CLI](WinBox-CLI-connection) and [WinBox CLI over MAC](WinBox-CLI-MAC-connection) — encrypted terminal CLI
* [WinBox Native M2](WinBox-Native-connection) and [over MAC](WinBox-Native-MAC-connection) — structured CRUD, no terminal ⚠️ *experimental*
* [Raw command pass-through](Command-translation-on-non-API-transports#raw-command-pass-through-createrawcommand) — `conn.CreateRawCommand(raw)`
* [WinBox Native addressing by GUI names](Command-translation-on-non-API-transports#addressing-winbox-native-by-gui-names) — opt-in `UseGuiNames`
* Connection [capability model](Connection-types-and-capabilities) — `Supports` / `Require`, fail-closed
* [MCP server](MCP-server) — run any command over any transport from an AI assistant

## ✅ Shipped in 4.0.0-alpha2

* **Package consolidation** — the O/R mapper moved into the main `tik4net` package; `tik4net.objects` /
  `tik4net.entities` are no longer published. See [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0).

---

## TikLink — async fluent API
A new high-level entry point that wraps the existing connection and entity layers behind a clean, async-first interface:

```cs
await using var link = await TikLink.ConnectAsync("192.168.1.1", "admin", "pwd");

var rules = await link.Ip.Firewall.Filter
    .Where(r => r.Chain == "input")
    .ToListAsync();

var rule = await link.Ip.Firewall.Filter.GetAsync("*1");
rule.Comment = "WAN";
await link.SaveAsync(rule);   // uses change tracking
```

All operations are `async`/`await`. The existing synchronous `ITikConnection` API remains fully supported.

---

## Path-based navigation
The `TikLink` object exposes a typed tree that mirrors the MikroTik CLI hierarchy — `link.Ip.Firewall.Filter`, `link.System.Identity`, `link.Interface`, etc. — instead of requiring a generic `Query<T>()` call.

> **Note:** The tree will initially be hand-written for the most common paths (~50). Automatic generation from `[TikEntity]` attributes via a Roslyn source generator is planned as a follow-up step — we need to explore the complexity first.

---

## Typed command wrappers
First-class wrappers for non-CRUD commands with fluent builders:

<!-- no-compile: proposed API, none of these types exist yet -->
```cs
await link.System.Reboot.ExecuteAsync();

await foreach (var ping in link.Tool.Ping
    .Address("8.8.8.8").Count(5).ExecuteAsync(ct))
{
    Console.WriteLine(ping.Time);
}
```

---

## SyncListAsync with reordering
Bulk sync of a local list against the router, including support for ordered entities (firewall rules, queue trees). Computes the minimal set of add / update / delete / move operations needed to bring the router to the desired state.

---

## Dependency injection integration
`IServiceCollection` extension for ASP.NET Core / generic host applications:

```cs
services.AddTikLink(opt => {
    opt.Host = config["MikroTik:Host"];
    opt.User = config["MikroTik:User"];
    opt.Password = config["MikroTik:Password"];
});
```

Scoped lifetime (DbContext-style). Connection pooling TBD.

---

## Platform targets cleanup
Drop legacy targets (net35 / net40 / netcoreapp1.x are already gone as of 3.6). Shipped in 4.0: the packages multi-target `netstandard2.0` + `net8.0`, and `#nullable` reference types are enabled across the codebase.

**.NET Framework 4.8 remains fully supported** via `netstandard2.0` and will continue to be tested.

---

## Documentation
* **Supported-entities index** — a generated wiki page listing all built-in `[TikEntity]` classes with their API paths, so users can see coverage at a glance.
* ~~**Refresh [High-level API tools](High-level-API-tools)**~~ — done differently: the two WinForms generators were deleted in 4.0 and replaced by the repo's `entity-generator` skill, which reads a live router over any transport. The page now documents the workflow rather than the executables.
* ~~**Compile-checked wiki samples**~~ — **done.** `WikiSampleCompilationTests` in `tik4net.unittests`
  compiles every C# block on this wiki and in the repository README against the current library. It
  found six defects on its first run, among them one broken line repeated on seven transport pages.
  A block that cannot compile (an elided body, a fluent chain, code shown *because* it no longer
  compiles) says so with `<!-- no-compile: why -->`, and a second test fails if such a marker stops
  being necessary. The wiki is its own repository, so the wiki half runs for anyone who has it cloned
  beside the code (or points `TIK4NET_WIKI_DIR` at it); the README half runs in CI.

---

## TikValue — flexible property model *(deferred past 4.0)*
MikroTik uses some property values that a typed enum cannot represent: negations (`!dynamic`),
comma-separated combinations, and strings whose vocabulary changes between RouterOS versions. Today those
properties are `string?`. A `TikValue` wrapper struct could expose them naturally while staying
implicit-convertible from `string`.

> **Deferred to 4.1 or 5.x — it will not land in 4.0.** It is a **breaking change to the entity model**,
> and 4.0 beta is where the entity surface stops moving. Shipping it inside the 4.0 line would either break
> the beta contract or force the release to wait on a design that has not been scoped.

Note that this is a **different problem** from the one the [value types](Entity-value-types) solve. Those
cover a field whose value is *one* thing written several ways — a duration, a rate — including the words
RouterOS writes in place of one (`none`, `unlimited`), which `TikDuration` / `TikDataRate` already hold as
a typed `Special`. `TikValue` is about a field whose value is a *set* or a *negation*, and nothing shipped
in 4.0 addresses that.

---

## 📋 Release chores before 4.0.0 stable

Maintainer checklist — things that cannot be automated and are easy to forget.

* **Deprecate the `tik4net.entities` package on nuget.org.** ⚠️ **Manual, web UI only.**
  There is no CLI command for this — `dotnet nuget` only offers `delete / push / verify / trust / sign / why`,
  so it cannot be scripted into the publish workflow.
  * Where: [nuget.org](https://www.nuget.org/packages/tik4net.entities) → *Manage package* → *Deprecation*
  * Reason: **Legacy**, alternate package: **`tik4net`**
  * **Do this after 4.0.0 stable ships**, not during the prereleases — the alternate-package
    pointer should resolve to a stable version.
  * Background: `tik4net.entities` was the mapper's package ID for the 4.0 alphas only. Since
    `4.0.0-alpha2` the mapper ships inside `tik4net`, so the ID is dead. No replacement package is
    published for it — a single alpha does not justify a permanent empty package on nuget.org.
  * The same applies to `tik4net.objects` **if** that ID is ever recovered (it is currently held by
    a third party, see [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0)). That one *does* have
    real 3.x users, so a forwarding package is worth reconsidering there.

---

## ⚠️ Breaking changes (for release notes)
Running list of behavioural / API-surface changes on the `4.x` line that need to be called out in the 4.0 release notes. Most are source-compatible for typical `try`/`catch` usage; the binary-compatibility notes matter only for plugins/assemblies compiled against 3.x.

### Exception model
- **`TikSentenceException` now derives from `TikConnectionException`** (was `System.Exception`). Catching `TikConnectionException` now also catches malformed-sentence errors — the documented "one root catches everything" contract. *Source-compatible* (a widening: existing `catch (TikSentenceException)` / `catch (Exception)` still work); *binary-breaking* (base type changed).
- **`TikSentenceException.Sentence` is now `ITikSentence?`.** It was declared non-nullable while the CLI
  JSON parser passed `null` into it — a failure there is a failure to build a sentence at all, so there is
  nothing to attach. The type now says so and nullable-aware callers get the warning they should always
  have had. *Source-compatible* for `catch` and for code that does not dereference `Sentence`; a caller
  writing `ex.Sentence.Words` in a nullable-enabled project gets a warning where it previously got a
  silent `NullReferenceException` on the CLI transports. The constructor's `sentence` parameter is now
  optional.
- **`CancelAndJoin(int milisecondsTimeout)` now bounds the whole cancel, not just the join.** The `/cancel`
  it sends first was an ordinary command running on the connection's `ReceiveTimeout`, so a
  `CancelAndJoin(2000)` could block for 30 s and throw where the caller had asked for 2 s and a `bool` —
  measured once on a loaded router at 62 s. The round trip now gets the caller's budget and the join gets
  what is left. *Source-compatible*; the change is in timing. A router that never answers the cancel still
  throws `TikConnectionReceiveTimeoutException` rather than degrading to `false`, because "the cancel was
  never answered" and "the command did not stop in time" are different facts — you just hear the first one
  within the budget now. Pinned router-free by `ApiCancelAndJoinBudgetTests`.
- **Exception serialization removed.** `[Serializable]`, the `ISerializable`/`SerializationInfo` constructors and `GetObjectData` were dropped from `TikConnectionException` and `TikConnectionCapabilityNotSupportedException` (the plumbing was incomplete across leaf types, carried non-serializable members, and `BinaryFormatter` is obsolete on the `netstandard2.0`/`2.1` targets). Code relying on binary/remoting serialization of tik4net exceptions must use `ToString()` / structured logging instead.
- **An `add` over a CLI transport whose `.id` does not come back now throws `TikAddIdNotReadException`**
  instead of returning an empty (or, worse, an arbitrarily-shaped) id. The row is very likely on the
  router either way; what changes is that the caller is told, rather than ending up with an untrackable
  entity and a leftover row. See [Exception handling](Exception-handling#an-add-whose-id-was-lost) for the
  recovery pattern. Code that checked for an empty id after `Save` should catch the exception instead.
- **WinBox Native error mapping changed.** An unrecognized router-reported M2 error now surfaces as **`TikCommandTrapException`** instead of `TikCommandUnexpectedResponseException`, matching the API/CLI/REST generic-error fallback. Callers that special-cased `TikCommandUnexpectedResponseException` for WinBox-native router errors should catch `TikCommandTrapException` (or its base `TikCommandException`) instead.

See [Exception handling](Exception-handling) for the full tree and per-type semantics.

### Value types
- **`TikDataRate.Value` is now `long?`, not `long`, and the implicit conversion to `long` is gone** —
  replaced by an *explicit* `long?`. A rate field can hold a word rather than a number
  (`/interface/ethernet bandwidth` defaults to `unlimited/unlimited`), and the type keeps it in a new
  `Token` property the same way `TikDuration` keeps `none`. Code doing `long x = someRate;` becomes
  `long? x = (long?)someRate;`, and `.Value` is null exactly when `Token` is not. *Source-breaking*, and
  deliberately so: the alternative is a type that answers "how many bits per second is `unlimited`" with a
  number it invented.
- **`TikDataRate.Parse` no longer throws on an unrecognised spelling** — it keeps the value as a `Token`.
  A spelling the type does not read used to fail the load of the whole entity, not just the one property.
  Its `TryParse` stays strict (numbers only), because callers deciding how to put a value on the WIRE need
  to tell a number from a word.
- **`/queue/simple` `rate` and `packet-rate`, and `/interface/ethernet` `bandwidth`, are now
  `TikRatePair?`** rather than `string?`. They were the last string-typed paired rates; the CLI transports
  spell `rate` as `0bps/0bps` where the API says `0/0`, and typed they compare equal.

### Save semantics
- **`Save` default mode changed to `OnlyChanges`** — `Save` diffs against a local snapshot instead of performing a `LoadById` round-trip. Entities not loaded via `Load*` are sent in full. To restore 3.x behavior globally: `TikDefaults.SaveMode = TikSaveMode.FullUpdate;` See [Change tracking](Change-tracking).

### Platform targets
- Legacy targets dropped; since 4.0 the packages carry `netstandard2.0` + `net8.0` with `#nullable` enabled. **.NET Framework 4.8 remains supported** via `netstandard2.0`. (See *Platform targets cleanup* above.)
