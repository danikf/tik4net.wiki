# Upgrading from 4.x to 5.0

> 🔷 **5.0 is in prerelease** (`5.0.0-alpha7`); 4.0 is the current stable release. See
> [History](History#500-alpha-2026-10) for the full list.

The short version: **every entity property is now a `TikField<T?>`. Fix the compile errors that raises, then review
the places that still compile but mean something different.**

Package IDs, namespaces, class names and the connection API are all the same as in 4.0, except that
`CreateRawCommand` needs the raw facet ([table below](#3-fix-the-compile-errors)). What changed is the type of
every mapped entity property: it now says whether the router printed the field. Most of the upgrade is mechanical,
and the compiler finds all of it. The part it cannot find is [code that compiles but changed
meaning](#what-compiles-but-changed-meaning). That part matters most if you merge or diff entity lists.

> **Want an AI coding agent to do the upgrade?** There is a companion page,
> [Upgrading from 4.x to 5.0 with an AI agent](Upgrading-from-4.x-to-5.0-with-an-AI-agent), with a
> ready-to-paste prompt that walks Claude Code / Copilot / Cursor / Aider through every step on this
> page. Commit first, then review its diff and its list of behaviour-review findings — and run a merge in
> simulate mode against a real router, because a changed merge result is what no agent or compiler can see.

---

## 1. Update the package

Change the `tik4net` reference to the newest 5.0 version on nuget.org (and `tik4net.testing` if you use it). While 5.0 is a prerelease, name the version exactly (`5.0.0-alpha7`): a floating version skips prereleases. Nothing else in the package layout
changed: the O/R mapper still ships inside `tik4net`. Update every leg of a conditional reference too (a `CI`
package reference beside a local project reference, say): a leg left on 4.x no longer compiles against 5.0 code.
Documentation and agent instructions in your project that prescribe 4.x idioms (`x.Disabled ?? false`) need the
same update.

## 2. The entity value model

Every property of a built-in entity except `.id` is a `TikField<T?>`: `string?` became `TikField<string?>`, `bool?`
became `TikField<bool?>`, an enum `TikField<TheEnum?>`, and so on. A `TikField<T>` knows what the router sent:

| `State` | Meaning | `.Value` |
|---|---|---|
| `Absent` | the router did not print the field | `null` |
| `Present` | a value | the value |
| `Unparsed` | printed, but `T` cannot hold the word (say, an enum member this version does not know) | throws `TikUnparsedValueException`; the word is in `RawValue` |

```cs
var rule = connection.LoadAll<FirewallMangle>().First();

string? comment = rule.Comment.Value;                // null when the router printed no comment
bool disabled = rule.Disabled.GetValueOrDefault();   // like Nullable<T>: false when absent or unparsed
string chain = rule.Chain.Value ?? "";              // your own fallback
bool isJump = rule.Action == FirewallMangle.ActionType.Jump;   // compares a present value
bool noComment = rule.Comment == null;               // "has no value": absent, or null

rule.Comment = "managed";                            // assignment stays implicit
rule.Comment = null;                                 // clears the field on save
```

`ToString()` is the router's own spelling (`jump`, not `Jump`), and `""` when absent. The full model, including
`TryGetValue`, value lists and strictness, is in
[Custom entities](High-level-API-custom-entities#custom-entities).

Two consequences reach beyond the property type:

- **A field the router did not print reads absent**, not as the type's default and not as the property's
  `DefaultValue`. `DefaultValue` on the built-in entities documents the router's default and does nothing else.
- **An add sends exactly what you assigned.** Nothing is sent because it is "mandatory" or because it is the
  type's default.

## 3. Fix the compile errors

Each error has one mechanical rewrite. **Build again after each round**: a lambda with a binding error hides the
errors behind it, and a project whose dependency failed is not compiled at all, so a second, smaller round is
normal.

| Error | 4.x code | 5.0 code |
|---|---|---|
| CS9135 | `switch (rule.Action) { case ActionType.Jump: … }`, `x switch { … }` | `switch (rule.Action.Value)`: throws on an unparsed value, usually right for an action; otherwise check `State` first |
| CS1503, CS0029 | a property passed as or assigned to `string` (`Foo(rule.Comment)`, `string s = r.Name`) | `.Value` (may be `null`; keep the null handling the code already has) |
| CS1503, CS0029 | a property passed as or assigned to a non-nullable `long`, `int`, `bool` (a 4.x non-nullable property such as torch `Tx`) | `.GetValueOrDefault()`: absent reads `0`/`false`, as in 4.x. `.Value` is `long?` and fails again |
| CS1503 | `string.Equals(r.Chain, x, …)`, `string.IsNullOrEmpty(r.Comment)` | `r.Chain.Value`, `r.Comment.Value` |
| CS1929, CS1061, CS0411 | a string member on the property: `r.Comment.StartsWith(…)`, `.Replace(…)`, `.Trim()` | `r.Comment.Value?.StartsWith(…) == true`, or `(r.Comment.Value ?? "")` where 4.x relied on a non-null string |
| CS0019 | `x.Disabled ?? false`, `r.Comment ?? ""` | `x.Disabled.GetValueOrDefault()`, `r.Comment.GetValueOrDefault("")` |
| CS0029 | `list.FirstOrDefault()?.Interface ?? throw …` | `list.FirstOrDefault()?.Interface.Value ?? throw …` |
| CS0023 | `!a.Invalid` (a 4.x non-nullable `bool`) | `!a.Invalid.GetValueOrDefault()` |
| CS0029 | `if (addr.Disabled)` | `addr.Disabled == true` (absent and unparsed are not true) |
| CS0029, CS1662 | `.WithKey(r => r.Name)` and other `Func<T, string>` lambdas | `r => r.Name.ToString()` |
| CS0029 | `.Select(r => r.Name).ToArray()` into `string[]` | `.Select(r => r.Name.Value)` |
| CS0029 | a literal assigned to a rate or duration: `MaxLimit = "1M/2M"`, `e.Timeout = "none"` | `(TikRatePair)"1M/2M"`, `(TikDuration)"none"`: C# applies only one user-defined conversion |
| CS1061 | a member of the inner value: `monitor.Rate.Token`, `x.Rate.HasValue` | `monitor.Rate.Value?.Token`, `x.Rate.Value.HasValue` |
| CS1061 | `rule.ConnectionState.HasFlag(F.Established)` | `rule.ConnectionState.Value?.Contains(FirewallConnectionState.Established) == true`: the field is a [list](#multi-value-fields-are-tikvaluelistt) |
| CS0023 | `x.Time?.ToString()` | `x.Time.Value?.ToString()` |
| CS0117 | `SomeEnum.Unknown` | `prop.State == TikFieldState.Unparsed`, and `prop.RawValue` for the word |
| CS1501 on `GetValueOrDefault()` | `x.Rx.GetValueOrDefault()` in a file without `using tik4net.Objects;` | add the `using`. The message names .NET's dictionary overload, the only one in scope |
| CS1503 on a conditional argument | `Foo(flag ? t.Rx : t.Tx)` | `flag ? t.Rx.GetValueOrDefault() : t.Tx.GetValueOrDefault()` |
| CS1929 on `CreateRawCommand` | `connection.CreateRawCommand(…)` on a plain `ITikConnection` | hold the typed connection (`ITikApiConnection`, `ITikCliConnection`), or `if (connection is ITikRawSentenceConnection raw) raw.CreateRawCommand(…)`: it hangs off the same facet as `CallCommandSync`, so REST and WinBox native, which have no raw level, no longer compile it |
| CS0234, CS0246 | `using tik4net.Objects.System;`, `tik4net.Objects.System.SystemResource` | `tik4net.Objects.TikSystem`: see [the namespace](#the-system-entities-are-in-tik4netobjectstiksystem) |
| CS1061 on `SafeModeGet` | `if (connection.SafeModeGet())` | `if (connection.IsSafeModeHeld)` |
| CS0619 on `ValueOrDefault` | `r.Comment.ValueOrDefault("")` (a 5.0 prerelease) | `r.Comment.GetValueOrDefault("")`: see [below](#valueordefault-is-getvalueordefaultfallback) |
| CS0122 on a transport class | `TelnetConnection.DefaultPort`, `WinboxNativeConnection` as a type | `TikConnectionType.Telnet.DefaultPort()`; the typed interface: see [the transport classes](#the-transport-classes-are-internal) |
| CS0619 on `ExecuteWithCallback`, `Cancel`, `CancelAndJoin` | `cmd.ExecuteWithCallback(onRow, onError, onDone)` … `cmd.CancelAndJoin()` | `await cmd.ExecuteWithCallbackAsync(onRow, cts.Token)`, stopped by `cts.Cancel()`: see [monitors return a `Task`](#monitors-return-a-task) |
| CS0619 on `LoadWithCallback`, `LoadListenWithCallback` | `connection.LoadWithCallback<T>(onItem, onError, filters…)` | `connection.LoadWithCallbackAsync<T>(onItem, cts.Token, filters…)`, `LoadListenWithCallbackAsync<T>(onChange, onDeleted, cts.Token, filters…)` |
| CS0619 on `ExecuteListWithDuration` | `cmd.ExecuteListWithDuration(d, out bool aborted, out string? reason)` | `cmd.ExecuteListWithDuration(d)` in a `try`; `catch (TikCommandAbortException ex)`: `ex.Message` is the reason, `ex.ReceivedRows` the rows read before it |
| CS0200 on `Connection` | `cmd.Connection = other;` | create the command on the connection it runs on: `other.CreateCommand(cmd.CommandText)`. The setter accepted no other connection anyway |
| CS1503 on `ExecuteListUntilDone` | `cmd.ExecuteListUntilDone(null)`, or a `TimeSpan?` argument | `cmd.ExecuteListUntilDone()` to wait as long as it runs, `ExecuteListUntilDone(timeout)` with a positive `TimeSpan` |
| CS0506 / CS0534 on `Open` | `public override void Open(string host, int port, string user, string password)` on your own `TikCommandConnectionBase` transport | `protected override void OpenInternal(…)`, and `OpenInternalAsync` for `OpenAsync`: see [below](#a-transport-of-your-own-it-overrides-openinternal) |
| CS1929 on `CreateRawCommand` | `myTransport.CreateRawCommand(…)` on your own `TikCommandConnectionBase` transport that declares `RawCommand` | implement `ITikRawSentenceConnection` on it (`CallCommandSync` / `CallCommandAsync`, the raw sentence level): the flag and the facet go together, see [Writing your own transport](Writing-your-own-transport#capabilities) |

`x.Disabled.GetValueOrDefault()`, written for a 4.x `bool?`, compiles unchanged and keeps its meaning.

## What compiles but changed meaning

None of these produce a compiler error. Search for each one, in production code and in tests.

### Equality through `object`

A `TikField<T>` never equals a plain `T` through `object`: `object.Equals`, `CollectionAssert.AreEqual` /
`AreEquivalent`, a `HashSet<object>`, FluentAssertions' `.Should().Be(…)`. Compare `.Value`. MSTest's generic
`Assert.AreEqual(FirewallMangle.ActionType.Jump, rule.Action)` stays correct (`T` is inferred as the `TikField`).
The direct calls — `object.Equals`, `Assert.AreEqual(object, object)`, a plain value's `Equals(object)` — are the one
exception to "no compiler error": the package's analyzer reports them as warning **TIK001**, with a fix to `.Value`.

**`Assert.IsNull(entity.Prop)` and `Assert.IsNotNull(entity.Prop)` take `object`**: the struct is boxed and never
null, so `IsNull` always fails and `IsNotNull` always passes, checking nothing. Write
`Assert.IsNull(entity.Prop.Value)` or `Assert.IsTrue(entity.Prop == null)`. The analyzer reports these calls (and
xUnit's `Null`/`NotNull`) as warning **TIK002**, with a fix to `.Value`.

A new warning, **TIK004**, marks a mapper call with a type that has no `[TikEntity]` — `connection.LoadAll<MyDto>()`,
`"abc".EntityToString()`. 4.x compiled such a call too, and it threw `ArgumentException` when it ran: pass the entity
class ([Custom entities](High-level-API-custom-entities#compile-time-check-tik004)).

A flag the router prints only when it is set reads absent otherwise, and absent is not `false`: `x.Dynamic == false`
matches no such row. Write `!x.Dynamic.GetValueOrDefault()`.

### Formatting

`$"{rule.Action}"`, `string.Format("{0}", rule.Action)` and `"x" + rule.Comment` print the router's word (`jump`,
not `Jump`) and `""` for an absent value. That is harmless where both sides of a comparison are formatted the same
way, such as a merge key. It matters where the text is stored, or compared with text made elsewhere.

`entity.EntityToString()` prints a field marked `IsSensitive` (a PPP password, a Wi-Fi passphrase, a WireGuard
private key, …) as `***` when it has a value, so the text is safe to log. 4.x printed the secret. Read the property
itself where you need the value.

### Reads that relied on a default

In 4.x a field the router did not print read as the type's default or the property's `DefaultValue`; now it reads
absent. `ToolEmail.Port` on a router that prints no port read `25` and is now absent. Where the default is what
your code means, say so:

```cs
var email = connection.LoadSingle<ToolEmail>();
int port = email.Port.Value ?? 25;
```

### Expected rows in a merge or a diff

This is the one that can rewrite a router. When you build entities in memory and compare them with rows loaded
from the router (`CreateMerge`, `SaveListDifferences`, your own diffing), check each assigned property: **does the
router print that field for this kind of row?**

A mangle `jump`, `return` or `accept` rule has no `passthrough`, so the router prints none. In 4.x an expected
`Passthrough = true` compared equal, because the missing field read as its default. In 5.0 the loaded row has it
absent, so the rows differ and **every run updates the row**. Remove such assignments, or give the field a merge
rule that leaves the rows it does not apply to alone:

```cs
var expected = new List<FirewallMangle>();
var current = connection.LoadAll<FirewallMangle>();

connection.CreateMerge(expected, current)
    .WithKey(r => r.Comment.ToString())
    .Field(r => r.Chain)
    .Field(r => r.Action)
    .Field(r => r.Passthrough, (e, c) => e.IfPrintedIn(c))
    .Simulate(out int inserts, out int updates, out int deletes);
```

Use `IfPrintedIn` only for fields that do not apply to some rows; on an optional field that is merely unset it
would never write the value. A milder, one-time variant needs no fix. Many fields are printed only once they hold a
value, so an expected `Log = false` against a row where `log` was never set is written once, and later runs are
equal. **Run the merge with `Simulate` against unchanged data first**: it should report no updates.

An expected row that leaves a field out still unsets it on the router, as in 4.x. Where the expected rows come from
a source that may lack the field, keep the router's value with `(e, c) => e.IfAbsent(c)`. See
[TikListMerge](TikListMerge).

### Adds and singleton saves send only what you assigned

4.x sent some fields you did not assign: a field marked `IsMandatory`, and on a singleton saved without being
loaded, every non-nullable field (`tls=no` on `/tool/e-mail`). 5.0 sends what you assigned. An add that now fails
with `missing …` names the field to assign.

### Test doubles

A fake router that prints every field, `""` for the empty ones, now loads `Present("")`, which is not equal to an
absent or `null` expected value. Make the fake leave out fields with no value, as RouterOS does. `tik4net.testing`'s
`TikFakeConnection.WithEntities` does.

A trap registered with `WithTrap` throws the type a transport throws for its text. `"no such item"` is now a
`TikNoSuchItemException`, not the base `TikCommandTrapException`, so `Assert.ThrowsException<TikCommandTrapException>`,
which matches the exact type, fails on such a message: name the subclass.

`TikFakeConnection` declares the binary API's flags by default, `RawCommand` and, on net8.0, `Streaming` among them. A
test that asserted `Supports(TikConnectionCapability.RawCommand)` is false on a fresh fake clears the flag first; a test
whose code under test takes another path when `Streaming` is declared clears it, or gives the fake the transport it
means with `WithCapabilitiesOf(TikConnectionType.X)`. A member behind a cleared flag throws
`TikConnectionCapabilityNotSupportedException` (`SafeModeTake` and the other two without `SafeMode`, `CallCommandSync`,
`CallCommandAsync` and `CreateRawCommand` without `RawCommand`): a test that cleared the flag and then used the feature
names the flag again, or asks `Supports` first, as the code under test should.

`TikFakeCommand` sends and reads what the binary API's own command does, so a test sees what a router-facing command
produces:

- **The rows it records are the API's.** An unformatted parameter of a read is a filter, `?disabled=yes` (it was
  `=disabled=yes`); `.tag` is sent as `.tag=7`; every parameter is recorded; a path gets its
  leading `/`; `ExecuteList(fields)` and `ExecuteScalar(target)` send `=.proplist=…`. An `AssertWasSent` written
  against the old rows of a read is updated to the filter form.
- **An answer means what it means on a router.** A bare `!done` is `TikNoSuchItemException` after a read,
  `TikCommandEmptyResponseException` after another verb and `TikAddIdNotReadException` after `add`; a single-row read
  with no row is `TikNoSuchItemException`; `ExecuteScalarOrDefault` throws on two rows and after an `add` with no id,
  where it returned the default; a missing or doubled row under `ExecuteScalar(target)` is a tik4net exception, not
  LINQ's `InvalidOperationException`. A trap ends `ExecuteListWithDuration` in `TikCommandAbortException`, and the
  `out` overload reports it instead of throwing.
- **`WithEntities` answers the read.** A filter selects the rows and `.proplist` keeps the fields it names, so
  `LoadList` with a filter and `LoadById` among several rows return what a router would. A read it cannot evaluate
  (`?#`, `?>`, `count-only`, …) throws `InvalidOperationException`; script that one with `WithResponse`.
- **One run at a time.** A second execute, or a change of `CommandText`, while a callback command runs throws
  `InvalidOperationException`, and so does a command with no text.
- **The connection can be closed.** After `Close()` or `Dispose()` a command throws `TikConnectionNotOpenException`
  and a running callback ends in `onDone`; `Open` opens it again. `OnReadRow` and `OnWriteRow` fire, and `Encoding`
  defaults to UTF-8.
- **`Capabilities` refuses `MenuSchema`**, which the fake cannot back, with `ArgumentException`. `Streaming` can be
  added on net8.0.
- **`WithValue` takes the plain value** (`.WithValue("dynamic", true)`), converting a number to the field's type;
  it threw `ArgumentException` on every mapped field but `.id`.

### Values the library could not read

`.Value` throws on an unparsed value; `GetValueOrDefault()` treats it as "no value". Where your code must not act on
a value it could not read (a firewall action, a queue kind), check after loading:

```cs
var rules = connection.LoadAll<FirewallMangle>().EnsureAllStrict();
```

`EnsureAllStrict` throws, naming the fields; `GetValueReport()` lists every field's state.

### Errors that used to pass silently

Each of these was a wrong answer with no error in 4.x; 5.0 throws, or does what the documentation already said.

- **A row callback that throws** (`ExecuteWithCallbackAsync`, `LoadWithCallbackAsync`, `LoadListenWithCallbackAsync`)
  stops the command and faults the task with your exception, on every transport. On the binary API 4.x swallowed the exception and went on
  delivering rows; a callback that must survive a bad row catches inside itself. See
  [Monitors and streaming](Monitors-and-streaming#running-monitors).
- **A WinBox native open whose `.jg` catalog cannot be read** throws `TikConnectionLoginException` instead of opening
  on built-in names alone, where counters read `0` and monitors were unknown. A `CatalogHandlerCount == 0` check after
  the open can go.

- **A streamed read cut by a lost connection** (`ExecuteListUntilDoneAsync`, `ExecuteListWithDurationAsync`) throws
  `TikCommandAbortException` after the rows it delivered, instead of ending as if complete. A loop that ended
  quietly when the router went away now throws out of the `await foreach`.
- **A missing MAC** (`new MacAddress(null)`, `new MacAddress("")`, the conversion from such a `string`) throws
  `ArgumentException` instead of becoming `00:00:00:00:00:00`, so `connection.ExecuteWol("")` no longer wakes the zero
  MAC; `ExecuteWol` throws `ArgumentNullException` / `ArgumentException` before sending anything. A null `MacAddress`
  converts to a null `string`. Write `new MacAddress()` where the zero MAC is meant.
- **A merge that would fail part-way on a missing verb** (`TikListMerge.Save`, `SaveAsync`): a merge that updates on
  a menu without `set`, or (with `ValidateWrites`) inserts a field the router does not take, is refused before its
  first command instead of after its deletes. `Simulate` refuses the same merge.
- **What a merge returns** (`Save`, `SaveAsync`, `Simulate`) is the rows on the router afterwards, as their
  documentation says. A row whose insert your filter vetoed is gone from the result, and a row whose delete it vetoed
  and a dynamic row left out of `expected` are now in it, after the expected rows. `Simulate` returns an updated row
  as a copy with its new values, not the original with its old ones.
- **A merge over a list of enum members** (`ConnectionState`, `TcpFlags`) settles: the same members in the router's
  order are no change, where it used to send a `set` on every run. Any other list still compares in order.
- **A merge `Field` that is not a mapped property** is refused with `ArgumentException` when you declare it, instead
  of a `NullReferenceException` at `Save`.
- **A merge `Field` callback** runs once per row, not up to three times.
- **A `FromWire` value in an expected row** equals a loaded value with the same text, where the merge used to write it
  on every run.
- **A save of a field you assigned after a partial `.proplist` load** is sent. A field outside the list was left
  out of the change set, so `Save` could send nothing and return normally.
- **An assigned `null` on an entity this connection did not load** (an `.id` you set, a deserialized or cloned
  entity) unsets the field, as it does on a loaded one, instead of being dropped. A `TikListMerge` over rows you
  built yourself unsets an absent expected value the same way.
- **Rows from `connection.LoadWithDuration<T>`** are tracked like every other load, so saving one under
  `TikSaveMode.OnlyChanges` (the default) sends only the fields you changed, not every writable field.
- **`TikCommandTrapException.Code` is never null.** A `TikNoSuchItemException` from a single-row load that found
  nothing, and a trap you build from a message, report `-1` / `category not provided`, as a router trap without a
  category does. `ex.Code == null` no longer singles them out; catch `TikNoSuchItemException` instead.
- **An unpaired name in `CreateCommandAndParameters` / `AddParameterAndValues`** (`"name", "x", "comment"`) throws
  `ArgumentException` instead of dropping the last name without a word. `TikFakeConnection` does the same.
- **A second execute of a command that is still running** throws `InvalidOperationException` ("Command is already
  running.") on every transport, as it did on the binary API. On REST, the CLI transports and WinBox it used to go
  ahead, and the first run to finish cleared `IsRunning` under the other; changing `CommandText` under a running
  command went through too. Give each concurrent call its own command.
- **A `.proplist` parameter added without a format** (`AddParameter(".proplist", "name")`) is the field list on
  the binary API too. A read sent it as the filter `?.proplist=name`, and the router answered an empty table; the
  other transports already read it as the field list.
- **`ExecuteList(fields)` on a command that already has its own `.proplist`** throws `ArgumentException` on every
  transport, before anything is sent. The binary API always did; REST, the CLI transports and WinBox used the
  command's `.proplist` and dropped the fields argument without a word. Name the fields in one place.
- **`ExecuteListUntilDone` on the binary API** throws `TikCommandFatalException` when the connection is lost, not
  `System.IO.IOException`: catch `TikCommandFatalException` (or `TikConnectionException`). A router error there is the
  specific trap type (`TikNoSuchItemException`, …), a subclass of the `TikCommandTrapException` it was, so existing
  `catch` blocks still match. A monitor's task faults with the same specific types.
- **`ExecuteListUntilDone(timeout)` off the binary API** honours the timeout: a read still running when it passes
  throws `TikCommandAbortException` ("Command did not finish within N second(s).") instead of running on to the
  connection's receive timeout. On a CLI connection under `Cooperative` cancellation a read is interrupted with Ctrl-C,
  so the exception comes at the deadline.
- **`ExecuteListUntilDone(timeout)` on a command that never ends by itself** (`/tool/torch`) over WinBox native
  reads it until the timeout and throws `TikCommandAbortException`, as the binary API does. It returned one snapshot.
  For a snapshot, call `ExecuteList()`.
- **A `TikCommandAbortException` from a bounded read** that the router or a lost connection ended carries the cause as
  its `InnerException`; the type and the message are unchanged.
- **Assigning `ITikCommand.Connection`** a connection the command cannot run on throws `ArgumentException` (it was the
  cast's `InvalidCastException`), and a null throws `ArgumentNullException` instead of being kept until the next
  execute. A running command still refuses the change first, with `InvalidOperationException`.
- **`ExecuteNonQuery` on a command that prints rows** succeeds and discards them on every transport, as ADO.NET's
  `ExecuteNonQuery` does. The binary API threw `TikCommandUnexpectedResponseException` ("Single response sentence
  expected.") after the router had already run the command (a `/system/package/update/download` reported as failed
  after the download), and WinBox native refused a `print` / `get` with `NotSupportedException`. A router error still
  throws.
- **`ExecuteScalar(target)` on the binary API when the row lacks the field** (a name the menu does not have; the
  router answers an empty row) throws `TikSentenceException` ("Field '…' is not in the row the router returned."), and
  `ExecuteScalarOrDefault(default, target)` returns the default, as on every other transport. Both threw LINQ's
  `InvalidOperationException` ("Sequence contains no matching element"); the async forms too.
- **`ExecuteScalar()` with no field named, on a row with more than one value field** (other than `.id`), throws
  `TikCommandUnexpectedResponseException` on every transport and on `TikFakeCommand`, and so do
  `ExecuteScalarOrDefault()` and the async forms. The binary API threw LINQ's `InvalidOperationException`; the other
  transports returned the first field, whichever the transport printed first (WinBox native answered
  `/system/identity/print` with the RouterOS version). Name the field: `ExecuteScalar("name")`. A row of `.id` and
  one field answers the field, a row of `.id` alone its `.id`, on every transport.
- **A parameter with an empty name** (`AddParameter("", value)`, `CreateParameter("", value)`, or an empty name in
  `AddParameterAndValues` / `CreateCommandAndParameters`) throws `ArgumentException` when it is created, on every
  transport and on `TikFakeConnection`, as it did on the binary API. REST, the CLI transports and WinBox native built
  it and sent a nameless word, and the fake accepted it.
- **A connection lost under a monitor faults its task** with `TikCommandFatalException`, on every transport. A CLI
  transport that closed the connection itself after a failed read (Telnet, when the router dropped the session) ended
  the 4.x command in `onDone`, as if the caller had closed it.
- **A session the router drops under a running monitor on WinBox CLI over MAC** faults its task, as on MAC-Telnet. 4.x logged in again as if the session had gone idle, and
  the callback carried on unaware, through an administrator removing the session too. A plain command still logs in
  again after the router's idle logout. See [MAC-layer transports](MAC-layer-transports#behaviour-to-know).
- **Closing the connection under a running monitor on the binary API completes its task**, as on every other
  transport. 4.x called neither callback there.
- **Cancelling a monitor on `TikFakeConnection` cancels its task**, as on every transport; 4.x's `Cancel()` there called
  neither callback. A script without a `TikFakeDoneSentence` runs until it is cancelled, as a monitor does.
- **A write interrupted by `Close()` or a lost connection, on the binary API,** throws (`ExecuteNonQuery`,
  `ExecuteNonQueryAsync`, and so `Save`, `Delete` and a merge through the mapper). 4.x reported it as success, as if the
  router had run it: a `Close()` on another thread now throws `TikConnectionNotOpenException`, as on the other
  transports, and a lost connection `TikCommandFatalException` with the cause as its `InnerException`. Whether the
  router ran the write is not known either way. A command after which the router ends the session itself
  (`/quit`) is still a success, and so is `/system/reboot`, which the router answers before it closes.
- **A quiet monitor on the binary API keeps running** (`ExecuteWithCallbackAsync`, `LoadWithCallbackAsync`,
  `LoadListenWithCallbackAsync`). 4.x ended a command that said nothing for `ReceiveTimeout` (30 s) — a `/listen` on a table
  nobody changed — with "connection lost" in the error callback, and left it running on the router. It now runs until it
  is cancelled or the connection ends, as on every other transport; a `ReceiveTimeout` raised only to keep a listen alive
  can go back to its default.
- **A session the router ends itself, on the binary API,** reaches every command in flight with the router's reason
  (`session terminated on request`), as the documentation already said. The router announces it with a `!fatal`
  that carries no tag, or another command's tag; those commands got "connection lost: TikEofException" from the
  socket closing after it. The exception type, `TikCommandFatalException`, is unchanged.

## Your own entities

Convert your `[TikEntity]` classes to `TikField<T?>`: a plain mapped property other than `.id` is refused when the entity
is first used (`ArgumentException`, naming the form to write). It gives them the same absent / present / unparsed states
as the built-in entities.

- Every `[TikProperty]` except `.id` becomes `TikField<T?>`, in the nullable form (`TikField<int>` is refused when
  the entity is first used). In a project without nullable reference types write `TikField<string>`.
- Remove `IsMandatory` from those properties (it stays on `.id`) and `UnsetOnDefault` altogether: what they did is now
  the default behaviour, and assigning `null` unsets a field.
- **Delete constructor assignments of mapped properties.** On a `TikField` property such a value is `Present`: it
  is sent on every add, and every loaded entity, built through the same constructor, reads it for a field the
  router did not print. Keep the default in `DefaultValue`.
- Remove the enum's `[TikEnumUnknown]` member, and replace `GetUnknownWord`: the attribute and the method are gone, an
  unknown word reads `Unparsed` with the word in `RawValue`.
- A `[Flags]` enum becomes `TikField<TikValueList<MyEnum>?>` over a plain enum, and a `TimeSpan` becomes
  `TikField<TikDuration?>`: both are refused as a field's value.
- A custom `ITikTypeConverter` that throws for a word it cannot hold makes that value `Unparsed` instead of failing
  the load.
- `TikField<T>` serializes with System.Text.Json on net8.0. Newtonsoft.Json and netstandard2.0 have no converter:
  serialize `.Value`.
- The positional constructor `[TikEntity(path, loadCommand, format, isReadOnly, isOrdered, includeDetails,
  isSingleton)]` is gone (CS1729). Name the options: `[TikEntity(path, LoadCommand = …, LoadDefaultParameterFormat = …,
  IsOrdered = …, IsSingleton = …)]`, and `isReadOnly: true` becomes
  `SupportedOperations = TikEntityOperations.None`. Leave out what was the default (`"/print"`, `Filter`, `false`),
  and `includeDetails` whatever its value (see [`IncludeDetails` is `[Obsolete]`](#includedetails-is-obsolete)).

See [Custom entities](High-level-API-custom-entities).

## Other breaking changes

### Multi-value fields are `TikValueList<T>`

A field that holds several values is a `TikField<TikValueList<T>?>` — an immutable list compared without regard to
order, each item a `TikValue<T>` — or, where the router negates the members one by one, a `TikNegatableValue<T>` with
its own `!`. On the firewall rules:

| Property | 4.x | 5.0 |
|---|---|---|
| filter `ConnectionState` | `FirewallFilter.ConnectionStateType` (`[Flags]`) | `TikValueList<FirewallConnectionState>` |
| filter/raw `SrcAddressType`, `DstAddressType` | `string` | `TikValueList<FirewallAddressType>`, negatable |
| filter/raw/NAT `DstPort`, `SrcPort`, filter/raw `Port`; walled garden and proxy access `DstPort` | `string` | `TikValueList<TikPortRange>` |
| NAT `ToPorts` | `long` | `TikPortRange?` — one port or one range: `new TikPortRange(8000, 8010)` |
| NAT `DstPortStr`, `SrcPortStr` (and the `long` `DstPort`/`SrcPort` that parsed them) | `string` / `long` | `DstPort`, `SrcPort` as above |
| filter/raw `Hotspot` | `string` | `TikValueList<TikNegatableValue<FirewallHotspotMatch>>`, a `!` per member |
| filter/raw `TcpFlags` | `string` | `TikValueList<TikNegatableValue<FirewallTcpFlag>>`, a `!` per member and on the whole list |

```cs
var rule = new FirewallFilter
{
    Chain = "input",
    Action = FirewallFilter.ActionType.Accept,
    Protocol = "tcp",
    DstPort = new TikValueList<TikPortRange>(22, 8291),
    ConnectionState = new TikValueList<FirewallConnectionState>(FirewallConnectionState.Established, FirewallConnectionState.Related),
};
```

The same holds for every other field the router keeps as a list, across 39 entities: `TikValueList<string>`, except
`IpProxy.Port` and `FirewalServicePort.Ports` (`TikPortRange`), `BridgeVlan.VlanIds` and `ToolNetwatch.HttpCodes`
(`TikNumberRange`: `10`, `20-30`), `HotspotUserProfile.AdvertiseInterval` (`TikDuration`) and `IpSsh.Ciphers`
(`SshCiphers`). Among them are `IpDns.Servers`, `IpService.Address`, `QueueSimple.Target`,
`QueueTree.PacketMark`, `BridgeVlan.Tagged`/`Untagged`, `InterfaceList.Include`/`Exclude`,
`InterfaceBonding.Slaves`, the DHCP network's `DnsServer`/`Gateway`/`NtpServer`, `PppProfile.DnsServer`,
`IpPool.Ranges` and `WireguardPeer.AllowedAddress`. `SystemLogging.Topics` is a `TikValueList<TikNegatableValue<string>>`,
whose members take a `!` each: `new TikValueList<TikNegatableValue<string>>("info", "!debug")`. Where 4.x code
assigned `"a,b"`, write `new TikValueList<string>("a", "b")`; where it compared a string, compare `.ToString()` or the
items.

The sets of protocols, groups and policies are lists of an enum's members, which a merge compares by members because
the router prints them in its own order (`mschap2,pap` reads back `pap,mschap2`):

| Property | 4.x | 5.0 |
|---|---|---|
| PPTP, L2TP, SSTP and PPPoE server `Authentication`, `SstpClient.Authentication`; `PptpClient`, `L2tpClient` and `InterfacePppoeClient` `Allow` | `string` | `TikValueList<PppAuthentication>` |
| `IpsecProfile.DhGroup` | `string` | `TikValueList<IpsecDhGroup>` |
| `SystemScript.Policy`, `SystemScheduler.Policy` | `string` | `TikValueList<SystemScriptPolicy>` |
| `UserGroup.Policy` | `string` | `TikValueList<TikNegatableValue<UserPolicy>>`, a `!` per member |
| `WirelessSecurityProfile.AuthenticationTypes`, `CapsManSecurity.AuthenticationTypes`, `CapsManConfiguration.SecurityAuthenticationTypes` | `string` | `TikValueList<WirelessAuthenticationType>` |
| `WifiSecurity.AuthenticationTypes`, `WifiSecurity.DhGroups` | `string` | `TikValueList<WifiAuthenticationType>`, `TikValueList<WifiDhGroup>` |
| `IpsecProposal.AuthAlgorithms` | `string` | `TikValueList<IpsecAuthAlgorithm>` |
| `IpsecProposal.EncAlgorithms` | `string` | `TikValueList<IpsecProposalEncAlgorithm>` |
| `IpsecProfile.EncAlgorithm` | `string` | `TikValueList<IpsecProfileEncAlgorithm>` |
| `HotspotServerProfile.LoginBy` | `string` | `TikValueList<HotspotLoginMethod>` |
| `Radius.Service` | `string` | `TikValueList<RadiusService>` |
| `OspfInstance.Redistribute` | `string` | `TikValueList<RoutingRedistribute>` |
| `BgpPeer.AddressFamilies` | `string` | `TikValueList<BgpAddressFamily>` |
| `OvpnServer.Auth`, `OvpnServer.Cipher` | `string` | `TikValueList<OvpnAuth>`, `TikValueList<OvpnCipher>` |
| `SstpServer.Ciphers`, `SstpClient.Ciphers` | `string` | `TikValueList<SstpCipher>` |
| `WifiSecurity.Encryption`, `WifiAccessList.Days` | `string` | `TikValueList<WifiCipher>`, `TikValueList<WifiAccessListDay>` |
| `WirelessSecurityProfile.UnicastCiphers` and `GroupCiphers`, `CapsManSecurity.Encryption`, `CapsManConfiguration.SecurityEncryption` | `string` | `TikValueList<WirelessCipher>` |
| `InterfaceWireless` `BasicRatesB`, `BasicRatesAG`, `SupportedRatesB`, `SupportedRatesAG`; `CapsManConfiguration` and `CapsManInterface` `RatesBasic`, `RatesSupported` | `string` | `TikValueList<WirelessRate>` |
| `InterfaceWireless` `HtBasicMcs`, `HtSupportedMcs`; `CapsManConfiguration` and `CapsManInterface` `RatesHtBasicMcs`, `RatesHtSupportedMcs` | `string` | `TikValueList<WirelessHtMcs>` |
| `Certificate.KeyUsage`, `Certificate.TrustStore` | `string` | `TikValueList<CertificateKeyUsage>`, `TikValueList<CertificateTrustStore>` |

The lists whose order the router keeps are `TikValueList<string>`, compared in order: `IpsecIdentity.EapMethods` (the
order the methods are tried), `BgpConnection.Templates`, `OvpnServer.PushRoutes` and `PushRoutesIpv6`, and the VHT MCS
lists of `InterfaceWireless` (`VhtBasicMcs`, `VhtSupportedMcs`) and CAPsMAN (`RatesVhtBasicMcs`,
`RatesVhtSupportedMcs`), one range per spatial stream.

The lists the router sorts whose members are numbers or addresses rather than words are declared
`RouterSortsMembers`, so a merge compares them by members as well (`2,0,1` reads back `0,1,2`):

| Property | 4.x | 5.0 |
|---|---|---|
| `WifiConfiguration.Chains`, `TxChains`; `CapsManConfiguration.RxChains`, `TxChains`; `InterfaceWireless.HtRxchains`, `HtTxchains` | `string` | `TikValueList<int>` |
| `DhcpServerAlert.ValidServer` | `string` | `TikValueList<string>` |

`L2tpClient.AuthMethod`, an enum no property used, is gone: use `PppAuthentication`. A group's policy reads every
policy, the ones the group lacks negated (`read,write,test,!local,…`), and the value you assign is the group's whole
set: assigning the granted ones alone leaves the group with those and no other. RouterOS's own `set` changes only the
policies it names, so the mapper sends every policy the loaded value had and yours leaves out as denied. That needs the
loaded value: saving a group you never loaded (an entity you built and gave an `Id`) with a `Policy` throws
`InvalidOperationException` before anything is sent.

```cs
var group = connection.LoadAll<UserGroup>().Single(g => g.Name.Value == "operators");
group.Policy = new TikValueList<TikNegatableValue<UserPolicy>>(UserPolicy.Read, UserPolicy.Test);   // read and test, nothing else
connection.Save(group);
```

An item cannot contain `,`: `new TikValueList<string>("a,b")` throws `ArgumentException`, because the router would
read it as two items. A constant like that is warning **TIK003**, but a variable is caught only at run time, so check
where each value you put into a list comes from. Text that may hold several values goes through
`TikValueList<string>.Parse(text)`.

### Negated matchers are `TikNegatableField<T>`

A matcher RouterOS negates with a `!` — the firewall rules' addresses, interfaces, ports, marks and states, bridge
filter and NAT matchers, walled-garden and proxy-access rules — is a `TikNegatableField<T>`, which reads the `!` as
`IsNegated` rather than as part of the value. A 4.x assignment in the router's spelling compiles unchanged and keeps
its meaning, and now also reads back as what it is:

```cs
var rule = new FirewallFilter { Chain = "input", SrcAddress = "!10.0.0.0/8" };
Console.WriteLine(rule.SrcAddress.IsNegated);       // True
Console.WriteLine(rule.SrcAddress.Value);           // 10.0.0.0/8
```

Code that compared the string with its `!` (`rule.SrcAddress == "!10.0.0.0/8"`) keeps working; code that took the
`!` off by hand (`.Substring(1)`) reads `.Value` and `.IsNegated` instead. A number or a list has no string
spelling: `TikNegatableField<int?>.Not(22)`, `TikValueList<TikPortRange>.Not(22, 8291)`.

### Value-list strictness

`TikStrictness.UnknownFlagWords` is `UnknownListItems`, and a report item's `UnknownFlagWords` is `UnknownItems`. Over the
API, REST and the CLI, a `tcp-flags` update that would leave one half (plain or negated members) on the router is
refused before sending — see [TikField](Value-lists-and-negated-matchers#value-lists-tikvaluelistt).

### A password that begins with `plain:`, `dpapi:`, `env:` or `file:`

A password is now read through its prefix ([Keeping the password out of the configuration](Connecting-to-a-router#keeping-the-password-out-of-the-configuration)):
in a connection string all four; in `new TikConnectionSetup(…)`, `new TikRomonAgentSetup(…)`, `ConnectionFactory`
and `ITikConnection.Open(…)` `plain:` and `dpapi:`, while `env:` and `file:` throw `ArgumentException`. A password that
really begins with one of them (case-insensitively) is written with `plain:` in front — `TikPassword.Plain(password)`
does it. Pass a password a user typed through `TikPassword.Plain` so that nothing in it is read as a prefix. Any other
password, `abc:def` included, is sent as before. A third-party `ITikConnection` opened by a setup receives the password
itself, with `plain:` in front only in the case above.

### A refused or unreachable port throws `SocketException`

`Telnet`, `Ssh`, `WinboxCli` and `WinboxNative` throw the `SocketException` itself, as the binary API always did,
instead of wrapping it in `TikConnectionLoginException` ("Cannot log in"). An SSH connect timeout is a
`SocketException` with `SocketError.TimedOut`. A `catch (TikConnectionLoginException)` meant for "the router is not
there" needs a `catch (SocketException)` as well. `Rest` throws the `SocketException` too, instead of an `IOException`,
and a REST open whose probe gets no answer is a `TikConnectionLoginNoAnswerException`. Over the binary API, a failure
during the login that is none of these (a receive timeout, a reset) is a `TikConnectionLoginException` wrapping it,
where it used to escape as itself.

### A refused API login throws `TikConnectionLoginRefusedException`

Over `Api` and `ApiSsl`, a login the router refuses with a `!trap` — a user whose group lacks the `api` policy, say —
throws `TikConnectionLoginRefusedException` (a `TikConnectionLoginException`, with the router's text in
`RouterMessage`), as on every other transport. It used to be a `TikCommandTrapException`; a `catch` for that around
`Create` or `Open` no longer sees it.

### CLI completion: an inline completion yields no tokens

Where RouterOS completes a unique word, or the prefix all candidates share, in place instead of listing,
`CompleteCli` returns nothing and `CompleteCliRaw` returns the completed line. 4.x returned the terminal's echo as
tokens.

### Generic reads over a CLI connection say what the API says

- `CreateCommand("/interface/print").ExecuteList()` carries every field, where it carried the summary columns.
  Answers are larger, up to twice on `/interface`.
- `/ping` and `/tool/traceroute` through `ExecuteList` read the terminal's table. `time` is `100us`, as on the API, not
  `00:00:00.000100`, and the rows have no `.id`. `sent`, `received`, `packet-loss` and the round trips are on the last
  row and on every twentieth; the API has them on every row.
- A comment reading `no such item`, `error: x` or `failure: x` no longer fails the read of its table. `get` and a raw
  command keep looking for those words, because one line has no shape to tell a value from a refusal.
- A verb the library has no shape for goes out as `:put [/path verb inputs]` with its parameters, not as a print with
  them dropped: `/ip/address/find` answers its ids.
- A nag that will not go away over Telnet or SSH says the password must be changed, as on the MAC-layer transports.

### A CLI read the router refuses with a parse error throws `TikCommandTrapException`

4.x reported it as an incomplete read to retry, which could never succeed. The exception carries the router's
message.

### A CLI name that is not a RouterOS name is refused

Over Telnet, SSH, MAC-Telnet and the WinBox CLI transports, a parameter name, a filter name or a path segment holding a
character outside letters, digits, `-`, `.` and `_` (and `/` inside a field name) throws `ArgumentException` before
anything is sent. Such a name was typed into the terminal unquoted, where a `;` or a `]` in it changed the command.

### `connection.ExecuteNonQuery(text)` and `ExecuteScalar(text)` live in `tik4net.dll`

The class is `tik4net.TikConnectionCommandExtensions`; it was the mapper's `tik4net.Objects.TikConnectionExtensions`.
A call written as an extension method recompiles unchanged. Rebuild an assembly compiled against 4.x that calls them,
and rename an explicit `TikConnectionExtensions.ExecuteNonQuery(connection, …)`.

### The `/system` entities are in `tik4net.Objects.TikSystem`

`SystemResource`, `SystemIdentity`, `SystemScript` and the other `/system/*` entities moved from
`tik4net.Objects.System`: a namespace of that name hid .NET's `System` inside every `tik4net.Objects.*` namespace.
Rename the `using`. Entities of your own in a `tik4net.Objects.*` namespace no longer need `global::System`.

### `CreateCommand(defaultParameterFormat)` is removed

`ITikConnection.CreateCommand(TikCommandParameterFormat)`, a command with a default format and nothing else, is gone; a
call fails to compile (CS0619) with the replacement named. Call `CreateCommand()` and set `DefaultParameterFormat`, or
pass the format with the command text: `CreateCommand(commandText, defaultParameterFormat, parameters)`.

### `TikFakeConnection`: `WithCapabilities`, and no `TikFakeParameter`

`TikFakeConnection` derives from `TikConnectionBase` and its commands from `TikCommandBase`, as every transport's do, so
an assembly built against `tik4net.testing` 4.x is rebuilt. Two things change in source:

| 4.x code | 5.0 code |
|---|---|
| `new TikFakeConnection { Capabilities = X }`, `fake.Capabilities = X` | `new TikFakeConnection().WithCapabilities(X)`, `fake.WithCapabilities(X)` |
| `fake.Capabilities \|= X` | `fake.WithCapabilities(fake.Capabilities, X)` |
| `fake.Capabilities &= ~X` | `fake.WithCapabilities(fake.Capabilities & ~X)` |
| `new TikFakeParameter(name, value, format)` | `fake.CreateParameter(name, value, format)` — the same parameter class every connection makes |

`Capabilities` is read-only (CS0200 on an assignment). `WithCapabilities` replaces the set with the union of its
arguments and refuses `MenuSchema`, as the setter did. Whatever else the fake shares with the transports now behaves as
theirs does: a command on a closed fake throws `TikConnectionNotOpenException` with the message
`TikFakeConnection connection is not open.`, a command's `ToString()` lists its parameters as the transports' do, and
`DebugEnabled` defaults to `true` under an attached debugger, writing the rows to `Trace`.

### Safe Mode: `SafeModeGet()` is `IsSafeModeHeld`

The question is a property, `ITikSafeModeConnection.IsSafeModeHeld`, with the same answer: whether this connection
holds Safe Mode, as the client tracks it. On `TikFakeConnection` it replaces `SafeModeActive` too.

### The typed CLI and WinBox native connections carry their settings

`ITikCliConnection` now includes `ITikCliPagedReadConnection`, `ITikCliFieldSeparatorConnection` and
`ITikCatalogCacheConnection`; `ITikWinboxNativeConnection` includes `ITikCatalogCacheConnection` and
`ITikWinboxLegacyLoginConnection`. A cast such as `((ITikCliPagedReadConnection)cli).CliReadPageSize` still compiles
and is no longer needed. A class of your own that implements `ITikCliConnection` or `ITikWinboxNativeConnection` must
add the new properties.

### `OvpnServer` is a list entity

`/interface/ovpn-server/server` holds several named servers on current RouterOS 7. `OvpnServer` has an `Id`, and is
read with `LoadAll`, not `LoadSingle`.

### Two flags are read-only

`QueueType.Default` and `BgpInstance.Default` have a private setter: the router reports them and no `set` takes
them.

### More fields the router only reports are read-only

These have a private setter, because the router answered `unknown parameter` to an assignment on `Save`:

- `InterfaceVlan.MacAddress`
- `BridgePort.ExternalFdb`, which also no longer declares a default
- `DhcpServerLease.SrcMacAddress`
- `DhcpServerOption.RawValue`; assign `Value` and the router computes it
- `BgpPeer.RemoteId`
- every property of `SystemRouterboard`

And these had a public setter whose assignment `Save` dropped without a word: `InterfaceVlan.L2Mtu`, `IpAddress.Dynamic`
and `IpAddress.Invalid`, and every property of `HotspotActive` and `CapsManRegistrationTable`.

`SystemNtpClient.Mode` stays writable: RouterOS 7 takes it, and RouterOS 6 answers `unknown parameter`.

### `InterfaceEthernet.FlowControlAuto` is gone

The property is removed; RouterOS no longer has the field. It has been a compile error since 3.x, so code that
builds against 4.x does not use it. Use `FlowControlTx` and `FlowControlRx`.

### `DhcpServerLease.LeaseTime` is a `TikDuration`

As on `IpDhcpServer.LeaseTime`. Assign `(TikDuration)TimeSpan.FromHours(1)` or `(TikDuration)"1h"`, and read the
length of time as `lease.LeaseTime.Value?.Value`.

### The uptimes and a lease's expiry are a `TikDuration`

`SystemResource.Uptime`, `WirelessRegistrationTable.Uptime`, `CapsManRegistrationTable.Uptime` and
`DhcpServerLease.ExpiresAfter` were `TimeSpan`, which cannot hold a word the router prints in place of a length. Read the
length of time as `resource.Uptime.Value?.Value`.

### Eleven more durations are a `TikDuration`

These fields were `string` and are `TikField<TikDuration?>`:
- `IpDhcpServer.DelayThreshold`;
- `WirelessSecurityProfile.GroupKeyUpdate` and `RadiusMacCaching`;
- `HotspotUserProfile.StatusAutorefresh`;
- `WirelessRegistrationTable.LastActivity`;
- `HotspotActive.UpTime`, `IdleTime`, `SessionTimeLeft` and `IdleTimeout`;
- `DnsCache.Ttl` and `DnsCacheAll.Ttl`.

Assign `(TikDuration)"5m"` or `(TikDuration)TimeSpan.FromMinutes(5)`, and read the length of time as
`x.Ttl.Value?.Value`. A word the router prints in place of a length reads as `Special`: `radius-mac-caching=disabled`
is `TikDurationSpecial.Disabled`. `SystemNtpClient.SystemOffset` stays a `string`, because the router writes it as a
signed count of milliseconds with no unit.

### `DhcpServerConfig.StoreLeasesDisk` is a `TikDuration`

The field holds an interval or the words `immediately` / `never`. `DhcpServerConfig.StoreLeasesDiskType` is obsolete
(warning CS0618), and its constants no longer convert to the field (CS0029):

| 4.x code | 5.0 code |
|---|---|
| `config.StoreLeasesDisk = DhcpServerConfig.StoreLeasesDiskType.Immediately` | `config.StoreLeasesDisk = TikDuration.FromSpecial(TikDurationSpecial.Immediately)` |
| `config.StoreLeasesDisk = DhcpServerConfig.StoreLeasesDiskType.Never` | `config.StoreLeasesDisk = TikDuration.FromSpecial(TikDurationSpecial.Never)` |
| `config.StoreLeasesDisk = "5m"` | `config.StoreLeasesDisk = (TikDuration)TimeSpan.FromMinutes(5)` (or `(TikDuration)"5m"`) |
| `config.StoreLeasesDisk == "never"` | `config.StoreLeasesDisk.Value?.Special == TikDurationSpecial.Never` |

In 4.x `StoreLeasesDiskType.Immediately` was the string `"never"`: code that assigned it turned storing off. Check
what such code meant before rewriting it.

### `GenerateIpsecKey` takes an `IpsecKeySize`

The key size is `IpsecKeySize.Bits2048` (the default), `Bits4096` or `Bits8192` — the sizes the router takes.
`GenerateIpsecKey(name, "4096")` still compiles with warning CS0618; write `GenerateIpsecKey(name, IpsecKeySize.Bits4096)`.
`GenerateIpsecKey(name)` is unchanged.

### `TikTimeHelper` is gone

| Was | Is |
|---|---|
| `TikTimeHelper.FromTikTimeToTimeSpan(text)` | `TikDuration.ParseTimeSpan(text)` |
| `TikTimeHelper.FromTikTimeToSeconds(text)` | `TikDuration.ParseTimeSpan(text).TotalSeconds`; it refuses `none`, which read 0 |
| `TikTimeHelper.ToTikTime(seconds)` | `TikDuration.FromTimeSpan(TimeSpan.FromSeconds(seconds)).ToString()`; zero is `0s`, not `none` |

### `Parse` throws and `TryParse` does not, on every value type

`TryParse` answers whether `Parse` would throw, as on `int`. Two uses change meaning without a compile error:

- `TikDataRate.TryParse("unlimited", …)` is `true` now. Code that used it to ask "is this a number" calls
  `TikDataRate.TryParseNumber`, or checks `HasValue`.
- `TikDuration.Parse`, `TikDataRate.Parse` and `TikRatePair.Parse`, and so the implicit conversions from `string`, throw
  `FormatException` on a word the library does not know, where they kept it as a token. `TikDuration.FromToken` and
  `TikDataRate.FromToken` keep such a word; on a loaded field it reads `Unparsed`.

### An empty value reads absent

A typed field the router prints empty (`timeout=`) reads `Absent` where it read an assigned `null` or `Unparsed("")`: it
carries no value, and a save does not touch it. A `string` still reads `""`, a list the empty list, and a presence flag
`true`. A `bool` not declared a presence flag stays `Unparsed("")`, because being printed may be its value.

### The mapper's metadata is the mapper's

`new TikEntityMetadata(type)` and `new TikEntityPropertyAccessor(…)` are internal: use `TikEntityMetadataCache.GetMetadata<T>()`.
`TikEntityMetadata.LoadDefaultParameterFormat` has no public setter. `TikEntityPropertyAccessor` no longer has `DefaultValue`,
`HasDefaultValue`, `UnsetOnDefault` and `IsNullable`. Read a declared default from the property's `TikPropertyAttribute`.

### The bridge priorities are a `TikHexNumber`

`InterfaceBridge.Priority` (was `string`) and `BridgePort.Priority` (was `int`) are `TikField<TikHexNumber?>`. The API
prints them in hex (`0x8000`) and the CLI before RouterOS 7.24 in decimal (`32768`); both read to the same number,
and it is written in hex, because RouterOS 7.24 refuses a decimal port priority. Assign `new TikHexNumber(0x80)`,
and read the number as `port.Priority.Value?.Value`. See [Entity value types](Entity-value-types#tikhexnumber).

### Dates are a `DateTime`

`SystemScheduler.StartDate`, `SystemClock.Date`, `Certificate.InvalidBefore`/`InvalidAfter`, `File.CreationTime`/
`LastModified`, `SystemResource.BuildTime`, `SystemPackage.BuildTime`, `User.LastLoggedIn`, `SystemScript.LastStarted`,
`ToolNetwatch.Since` and `Log.Time` are `TikField<DateTime?>` (were `string`). They read the same on every RouterOS
version (7.x `2026-11-21`, 6.x `nov/21/2026`), with `DateTimeKind.Unspecified`, and a date is written as `nov/21/2026`,
which every version accepts. Assign `new DateTime(2026, 11, 21)`, read `scheduler.StartDate.Value`. A 6.x log entry
from today prints only its time (`18:51:48`) and reads `Unparsed`, the text kept in `RawValue`. A
`DateTime` property of your own entity is written the same way (it was written `2026-11-21` before). See
[Custom entities](High-level-API-custom-entities#choosing-a-property-type).

### The `/ip/accounting` entities are `[Obsolete]`

`IpAccounting`, `AccountingSnapshot`, `AccountingUncounted` and `AccountingWebAccess` compile with warning CS0618:
RouterOS 7 has no `/ip/accounting`, so they work on RouterOS 6 only, as `BgpPeer` does. Code that talks to
RouterOS 6 keeps them and suppresses the warning (`#pragma warning disable CS0618`); a build that treats warnings
as errors fails until it does.

### `IncludeDetails` is `[Obsolete]`

`IncludeDetails` compiles with warning CS0618 and no built-in entity sets it. No transport needs it:
the binary API prints every field of a row with or without `=detail=`, the CLI transports add `detail` to a table
read themselves, and REST and WinBox native ignore it. An entity that still sets it still sends the word, so on a
menu that refuses `detail` (many singletons do) its load fails over the API. Delete the setting.

### `ConnectionFactory`'s create and open members are `[Obsolete]`

`ConnectionFactory.OpenConnection`, `OpenConnectionAsync` and `CreateConnection` compile with warning CS0618 and
behave as before. `TikConnectionSetup` is the one entry point, and each warning names the call that replaces the
member: `ConnectionFactory.OpenConnection(type, host, user, pass)` is
`new TikConnectionSetup(host, user, pass).Create(type)`. The full table is in
[Connecting to a router](Connecting-to-a-router#connectionfactory). `RegisterConnectionFactory` is not obsolete.

### A filter on a field the menu does not have throws

`TikUnknownFieldException` (`Use` = `Filter`, the names in `Fields`) replaces the transport's own answer, which was no
rows on the API and REST and every row on the CLI transports. A filter that relied on "no rows" for a field another
RouterOS version lacks now has to pick the field the router has — see
[RouterOS versions](RouterOS-versions#renamed-fields). The check is skipped where the router cannot describe the menu
(RouterOS 6 over the API, a menu without `get`).

### Connection timeouts are a `TimeSpan`

`ITikConnection.ConnectTimeout`, `ReceiveTimeout` and `SendTimeout` were `int` milliseconds; they are `TimeSpan`, as on
`TikConnectionSetup`. `connection.ReceiveTimeout = 5000` becomes `connection.ReceiveTimeout = TimeSpan.FromSeconds(5)`.
A timeout of `0` or less, which meant no bound, becomes `Timeout.InfiniteTimeSpan`: a connection and setup timeout is
positive or infinite, as `HttpClient.Timeout` is, and zero or another negative span throws `ArgumentOutOfRangeException`
([below](#a-connection-timeout-of-zero-throws)).

### A connection timeout of zero throws

`ConnectTimeout`, `ReceiveTimeout` and `SendTimeout`, on the connection, on `TikConnectionSetup` and on
`TikFakeConnection`, take a positive span of at most `Int32.MaxValue` milliseconds, or `Timeout.InfiniteTimeSpan` for no
bound of their own. `TimeSpan.Zero` and negative spans meant no bound; they throw `ArgumentOutOfRangeException` now, and
so does a span the setter used to shorten to `Int32.MaxValue` milliseconds (`TimeSpan.MaxValue`), so the getter returns
what was set. In a connection string, `connectTimeout=0` throws `ArgumentException`; write `connectTimeout=infinite`.
`TikFakeConnection`'s `ReceiveTimeout` and `SendTimeout` default to 30 s, as every transport's do; they were zero.

### Command durations and timeouts are a `TimeSpan`

The rest of the surface took time as `int` seconds or milliseconds; it takes a `TimeSpan` too.

| 4.x | 5.0 |
|---|---|
| `cmd.ExecuteListWithDuration(30)` (s) | `cmd.ExecuteListWithDuration(TimeSpan.FromSeconds(30))` |
| `cmd.ExecuteListUntilDone(timeoutSec: 30)` | `cmd.ExecuteListUntilDone(TimeSpan.FromSeconds(30))` |
| `ExecuteListWithDurationAsync(10, ct)`, `ExecuteListUntilDoneAsync(20, ct)` (s) | `TimeSpan.FromSeconds(10)`, `TimeSpan.FromSeconds(20)` |
| `connection.LoadWithDuration<T>(3, …)` (s) | `connection.LoadWithDuration<T>(TimeSpan.FromSeconds(3), …)` |
| `connection.RomonDiscover(3)` (s) | `connection.RomonDiscover(TimeSpan.FromSeconds(3))`, or `RomonDiscover()` |
| `TikConnectionReceiveTimeoutException.TimeoutMilliseconds` | `.Timeout`; `.Timeout.TotalMilliseconds` for the number |

`ExecuteListUntilDone(timeout)` takes a positive timeout or `Timeout.InfiniteTimeSpan`; zero or another negative span
throws `ArgumentOutOfRangeException`. A negative duration reads as zero, as a negative number of seconds did. The
monitor's `CancelAndJoin(2000)` has no `TimeSpan` form: a monitor is stopped by its token, and `task.Wait(timeout)`
bounds the wait (it throws for the cancelled run) — see [monitors return a `Task`](#monitors-return-a-task).

### One snapshot method per monitor

The static `InterfaceMonitorTraffic.GetSnapshot(connection, name)`, `EthernetMonitor.GetSnapshot(…)` and
`InterfacePppoeClientMonitor.GetSnapshot(…)` are gone. Call the extension instead:
`connection.GetInterfaceMonitorTrafficSnapshot(name)`, `GetEthernetMonitorSnapshot`,
`GetInterfacePppoeClientMonitorSnapshot`. Same read, same result.

### Domain verbs are connection extensions

The verbs that lived on entity classes compile with warning CS0618 (a build that treats warnings as errors fails),
naming their replacement. Each still sends the same command; only the spelling moves to a connection extension, as
CRUD is spelled (`connection.Save(entity)`):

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

See [Entity helpers](Entity-helpers).

### `Guard` and `LinqEx` are internal

The argument checks (`Guard.ArgumentNotNull`, …) and `ToDictionaryEx` were public helpers in the `tik4net` namespace,
not part of the router API. Use your own checks and `Enumerable.ToDictionary`.

### `ValueOrDefault` is `GetValueOrDefault(fallback)`

The 5.0 prereleases read a field with a fallback as `ValueOrDefault(x)`; it is an obsolete error now, naming
`GetValueOrDefault(x)`, which `TikField<T>` and `TikNegatableField<T>` have beside `GetValueOrDefault()`, as `Nullable<T>`
has both. It returns the fallback for an assigned `null` too, where `ValueOrDefault` returned the `null`, and its result is
not nullable: `string s = rule.Comment.GetValueOrDefault("")` raises no nullable warning.

### The transport classes are internal

`TelnetConnection`, `RestConnection`, `MacTelnetConnection`, `WinboxCliConnection`, `WinboxCliMacConnection`,
`WinboxNativeConnection`, `WinboxNativeMacConnection`, `SshConnection` and their base `CliConnectionBase` are internal,
as `ApiConnection` was. A connection is created by `TikConnectionSetup` and held as its typed interface:

| 4.x code | 5.0 code |
|---|---|
| `TelnetConnection.DefaultPort` (and the other transports') | `TikConnectionType.Telnet.DefaultPort()` — every type has one, the API's 8728 and REST's 80 included |
| a variable, parameter or cast of `WinboxNativeConnection`, `TelnetConnection`, … | `ITikWinboxNativeConnection`, `ITikCliConnection`, `ITikMacCliConnection`, `ITikRestConnection`, … ([Connection types and capabilities](Connection-types-and-capabilities)) |
| `connection is TelnetConnection` | `connection is ITikCliConnection` for what it can do; for which transport it is, keep the `TikConnectionType` the code created it with |

The interfaces carry every member the classes had; the documentation that lived on the classes, such as the rules of
`UseGuiNames` and each transport's thread safety, is on the interfaces. `TikConnectionBase` and
`TikCommandConnectionBase`, the base for [a transport of your own](Writing-your-own-transport), stay public.

### `CliConnectionBase` cannot be derived outside tik4net

Its constructor and its subclass members are `private protected`, and `SafeModeTake`, `SafeModeRelease` and
`SafeModeUnroll` are no longer `virtual`. A transport of your own derives from `TikCommandConnectionBase`; see
[Writing your own transport](Writing-your-own-transport). The command-factory members (`CreateCommand`,
`CreateParameter`, …) are implemented once on `TikConnectionBase`; calls to them are unchanged.

### An add without its `.id` throws `TikAddIdNotReadException`

An add the router accepted without naming the new row throws `TikAddIdNotReadException` on every transport. Over
REST, WinBox native and the binary API it used to be a `TikCommandEmptyResponseException` from `ExecuteScalar`, and
`ExecuteScalarOrDefault` returned the default; it now throws too, because the row is on the router either way. See
[Exception handling](Exception-handling#an-add-whose-id-was-lost).

### Safe Mode: WinBox native's unroll closes the connection

`SafeModeUnroll()` over `WinboxNative` and `WinboxNativeMac` closes the connection, which rolls back, instead of throwing
`NotSupportedException`; `IsOpened` is `false` afterwards. Over the binary API a take while Safe Mode is held, and a
release or unroll while none is, send nothing, as on every other transport. See [Safe Mode](Safe-Mode#transport-support).

### The catalog cache moved to local application data

`TikConnectionSetup.DefaultCatalogCachePath` — where WinBox native keeps the router's `.jg` catalog and the terminal
transports their menu grammar — is `tik4net` under the user's local application data on every OS: `%LOCALAPPDATA%\tik4net`
on Windows, `$XDG_DATA_HOME/tik4net` or `~/.local/share/tik4net` on Linux and macOS. 4.x used the temporary
directory, which on most Linux hosts is the shared `/tmp`, where another local user could plant files the transports
trust. An existing `%TEMP%\tik4net` (or `/tmp/tik4net`) is left behind and not read; the first connection to each
RouterOS build fetches the catalog again (about ten seconds on WinBox native). Delete the old directory when you like.
A `CatalogCachePath` you set yourself is unchanged.

### WinBox native: a router without EC-SRP5 is refused unless you opt in

4.x fell back to the pre-6.43 MD5 login whenever the router did not answer EC-SRP5, or stayed silent, and that
session is not encrypted. 5.0 fails the open instead (`TikConnectionLoginException`, naming EC-SRP5 and the option).
Only routers before RouterOS 6.43 need the legacy login; for one, set `AllowLegacyWinboxLogin = true` (connection
string `allowLegacyWinboxLogin=true`) and accept a session in clear. See
[Routers before 6.43](WinBox-Native-connection#routers-before-643).

### The WinBox native MAC transport's default port is 20561

`WinboxNativeMacConnection.DefaultPort` read the inherited TCP port 8291. The class is
[internal now](#the-transport-classes-are-internal): `TikConnectionType.WinboxNativeMac.DefaultPort()` is the MAC
layer's UDP 20561, and `TikConnectionType.WinboxNative.DefaultPort()` the TCP 8291.

### WinBox native's `configure` callback takes the interface

`CreateWinboxNativeConnection(Async)`'s `configure` is an `Action<ITikWinboxNativeConnection>`, and
`CreateWinboxNativeMacConnection(Async)`'s an `Action<ITikWinboxNativeMacConnection>`; `PathAlias`, `PathOverride` and
`FieldOverride` are members of `ITikWinboxNativeConnection`. A lambda (`c => c.PathAlias(…)`) compiles unchanged. A
method passed by name whose parameter is `WinboxNativeConnection` / `WinboxNativeMacConnection` takes the interface
instead; an implementation of `ITikWinboxNativeConnection` of your own gains the three methods.

### WinBox native: a write naming a field the window lacks throws `TikCommandTrapException`

A `set`, `add` or action argument (a monitor's input too) whose name has no WinBox field — a misspelling, a field
another RouterOS version has, a router-computed state such as `dynamic` — throws `TikCommandTrapException` with the
message `unknown parameter <name>`, the binary API's trap for the same command, before anything is sent. It was a
`WinboxFieldResolutionException`, which is now its `InnerException`: tik4net cannot tell a field the router does not
have from one its catalog mapping lacks, and the inner message says how to add a `FieldOverride` for the second. A
`catch (WinboxFieldResolutionException)` around a write stops matching; catch `TikCommandTrapException` and look at
`InnerException`. A value the encoder cannot write, and a read, still throw `WinboxFieldResolutionException`.

A write of a field the window marks read-only throws the same trap, where native used to answer success and send
nothing; so does an argument a snapshot monitor does not take, which used to be ignored. A few marked fields the API's
`set` or `add` takes are sent rather than refused: `/system/script` `owner`, `/file` `type`, `/interface` `l2mtu`,
`/interface/ethernet` `orig-mac-address` and `mac-address`, `/interface/wireguard` `vrf`, `/ip/ipsec/policy`
`sa-src-address` and `sa-dst-address`, `/ip/route` `vrf-interface`.

### `TransportDiagnostic` is gone

`TikCommandConnectionBase.TransportDiagnostic` was never invoked: a callback set there received nothing. Remove it;
for transport-level output use [`TikWireTrace`](Communication-debugging#byteframe-level-wire-tracing-tikwiretrace).

### A transport of your own: two facets gained a pin

`ITikTlsConnection` has `CertificateFingerprint` and `ITikSshKeyConnection` has `SshHostKeyFingerprint` (both
`string?`). A class of your own implementing either one no longer compiles until it adds the property; apply the pin
in your handshake, or leave it unused where the class has no TLS / SSH, as the plain `Api` instance of `ApiConnection`
does.

### A transport of your own: the lock is `CommandLock`

`TikCommandConnectionBase`'s `protected readonly SemaphoreSlim _cmdLock` is the property
`protected SemaphoreSlim CommandLock { get; }`. Rename the uses; nothing else about it changes.

### A transport of your own: it overrides `OpenInternal`

`Open` and `OpenAsync` on `TikConnectionBase` are not virtual. They read the password's
[prefix](Connecting-to-a-router#keeping-the-password-out-of-the-configuration) and call
`protected abstract void OpenInternal(string host, int port, string user, string password)` and
`OpenInternalAsync(…, CancellationToken)` with the password itself; the overloads without a port are
`protected virtual`. Rename the overrides and make them `protected`. Remove a `TikPassword.Resolve` at the start of
your `Open`: the password has already been read, and a password that itself begins with `plain:` would lose it.

### The sync loads return `IList<TEntity>`

`LoadAll`, `LoadList` and `LoadWithDuration` (on a connection, and `LoadList` / `LoadWithDuration` on an `ITikCommand`)
return `IList<TEntity>`, as their async twins do; 4.x returned `IEnumerable<TEntity>`. The result was always a list
read to its end before the call returned, and now says so: enumerating it again, or indexing it, sends nothing.

Code that uses `var`, `foreach`, LINQ or an `IEnumerable<T>` variable compiles unchanged; rebuild, since the return
type is part of the binary signature. A `.ToList()` straight after a load only copies the list and can go, unless
the code calls a `List<T>`-only member on the result (`FindIndex`, `Sort`, `RemoveAll`).

### The command reads return `IList<ITikReSentence>`

`ExecuteList`, `ExecuteListWithDuration` and `ExecuteListUntilDone` return `IList<ITikReSentence>`, as `ExecuteListAsync`
does; 4.x returned `IEnumerable<ITikReSentence>`. `ExecuteList()` and `ExecuteList(fields)` are one member now
(`params string[]`). Code that uses `var`, `foreach` or LINQ compiles unchanged; rebuild, and a `.ToList()` straight after
the read can go.

### Monitors return a `Task`

`ExecuteWithCallback` returned `void`, reported its ending through two more callbacks, and was stopped through the
command (`Cancel`, `CancelAndJoin`). 5.0 has one shape for it: `ExecuteWithCallbackAsync(onRow, cancellationToken)`
returns a `Task` that ends when the run does, and the token stops it — from any thread, the row callback included. The
old members are `[Obsolete(error: true)]` and name the replacement.

| 4.x | 5.0 |
|---|---|
| `cmd.ExecuteWithCallback(onRow)` | `Task run = cmd.ExecuteWithCallbackAsync(onRow, cts.Token);` |
| `errorCallback: e => …` | `try { await run; } catch (TikCommandTrapException e) { … }` (a lost connection is `TikCommandFatalException`) |
| `onDoneCallback: () => …` | the code after `await run` |
| `cmd.Cancel()` | `cts.Cancel()` |
| `cmd.CancelAndJoin()` | `cts.Cancel();` then `await run` (it throws `OperationCanceledException`) |
| `cmd.CancelAndJoin(timeout)` | `cts.Cancel(); try { joined = run.Wait(timeout); } catch (AggregateException) { joined = true; }` — a cancelled run ends `Canceled`, so a bare `Wait` throws |
| `connection.LoadWithCallback<T>(onItem, onError, onDone, filters…)` | `connection.LoadWithCallbackAsync<T>(onItem, cts.Token, filters…)` |
| `connection.LoadListenWithCallback<T>(onChange, onDeleted, onException, filters…)` | `connection.LoadListenWithCallbackAsync<T>(onChange, onDeleted, cts.Token, filters…)` |
| `command.LoadWithCallback<T>(…)`, `command.LoadListenWithCallback<T>(…)` | `command.LoadWithCallbackAsync<T>(…)`, `command.LoadListenWithCallbackAsync<T>(…)` |

```cs
using var cts = new CancellationTokenSource();
Task run = connection.CreateCommand("/interface/listen")
    .ExecuteWithCallbackAsync(row => Console.WriteLine(row.GetResponseFieldOrDefault("name", "")), cts.Token);

Console.ReadLine();
cts.Cancel();
try { await run; }
catch (OperationCanceledException) { }   // stopped by the token
```

* The task completes when the command ended by itself or you closed the connection, is cancelled when the token
  stopped it, and faults with the router's error (the specific trap type), `TikCommandFatalException` for a lost
  connection, or your callback's own exception. It ends only once the command no longer runs, so the command may be
  run again at once.
* Code that cannot `await` waits with `run.GetAwaiter().GetResult()`, or `run.Wait(timeout)` for a bounded wait. Both
  throw when the run was cancelled — `OperationCanceledException`, and `AggregateException` from `Wait` — so a
  shutdown that cancels and then waits catches it.
* A monitor nothing awaits keeps its task, and the error callback becomes a continuation that runs only on a fault:

  ```cs
  Task run = cmd.ExecuteWithCallbackAsync(onRow, cts.Token);
  _ = run.ContinueWith(t => onError(t.Exception!.InnerException!),
      CancellationToken.None, TaskContinuationOptions.OnlyOnFaulted, TaskScheduler.Default);
  ```

  A cancel or a close does not call it. A former `onDone` is a second continuation with
  `TaskContinuationOptions.NotOnFaulted`.
* A callback that stopped its own run with `cmd.CancelAndJoin()` cancels the token instead; nothing else changes.
* The callback still runs on the transport's thread. See [Monitors and streaming](Monitors-and-streaming#running-monitors).

### SSH needs no `Register()`

Referencing `tik4net.ssh` is enough for `TikConnectionType.Ssh`: tik4net loads the package the first time the type is
asked for. `Tik4NetSsh.Register()` still works and can stay. Without the package, `Create(TikConnectionType.Ssh)`
throws `InvalidOperationException` naming it, where 4.x threw `NotImplementedException`; a value that is not a
declared `TikConnectionType` is `InvalidOperationException` too. Change a `catch (NotImplementedException)` around
`Create` to `InvalidOperationException`.

### The CLI marker constants are gone

`TikSpecialProperties.CliStats`, `CliFlags`, `CliJson` and `CliSensitive` are `[Obsolete]` as errors. The mapper no
longer adds them as parameters: it hands the CLI transports what it takes from the entity's attributes
(`IncludeCliStats`, `IsFreeText`, `IsSensitive`, the flag fields) beside the command, and nothing reads a parameter
of those names any more. A command that added one by hand drops the `AddParameter` line; there is no replacement to
call. A `TikFakeConnection` test that expected such a row to be missing now finds no such row, because nothing adds
it.

A command you build yourself and load with `command.LoadList<T>()` (or `LoadSingle`, `LoadWithDuration`, …) now reads
over the CLI transports as `connection.LoadList<T>()` does: with the entity's counters, secrets and flags, which 4.x
left out on that path. Over the binary API, REST and WinBox native nothing changes.

## New in 5.0, nothing to migrate

- **The console's spelling for any property:** `rule.DstPort = Tik.Wire("!22,8291")`, `server.LeaseTime =
  Tik.Wire("1d")` parse the text for the property and refuse what its type cannot hold; `TikField<T>.Parse` /
  `TryParse` do the same as methods. The `(TikDuration)"1d"` casts keep working. See [TikField](TikField#writing).
- **Delete by `.id`:** `connection.DeleteById<FirewallFilter>(id)` (and `DeleteByIdAsync`) removes a row whose `.id`
  you hold, without loading it first. See [CRUD](High-level-API-CRUD).
- **RoMON:** reach a router through a neighbouring MikroTik. See [RoMON connection](RoMON-connection).
- **Pinning from configuration:** `SshHostKeyFingerprint` pins the router's SSH host key (4.x accepted any), and
  `CertificateFingerprint` pins its API-SSL / REST-SSL certificate without a callback; both have connection-string
  keys. See [SSH connection](SSH-connection#the-routers-host-key) and
  [Certificate validation](API-connection#certificate-validation).
- **Ordered lists:** `TikListMerge` and `SaveListDifferences` reorder with the fewest moves and create rows in place;
  the list writers have async twins. See [TikListMerge](TikListMerge).
- **Renamed fields** read on both RouterOS versions (`TikPropertyAttribute.AlternateNames`), and
  `TikPropertyAttribute.WinboxLabel` names a field for the WinBox native transport.
- **`ExecuteListUntilDoneAsync`** runs on every transport that declares `AsyncCommands`; off the binary API it yields the
  awaited list (not streamed). It threw `TikConnectionCapabilityNotSupportedException` (`Streaming`) there.
- **`FirewallNat` maps every matcher the router offers on NAT** (`DstAddressList`, `ConnectionMark`, `Limit`, `Time`,
  …), declared as on `FirewallFilter`, and NAT's own `RandomisePorts`, `SameNotByDst`, `Socks5Server`, `Socks5Port`
  and `SocksifyService`. 4.x mapped only some of them; a raw command that set the others can become a property.
- **`ExecuteMonitorAsync`** (`net8.0`) hands a monitor's rows to an `await foreach`; leaving the loop stops the run.
  See [Monitors and streaming](Monitors-and-streaming#running-monitors).
- **`TikCommandAbortException.ReceivedRows`** carries the rows a bounded read delivered before it was aborted.
- **`ExecuteSingleRow` on a `get`** works on the binary API and on `TikFakeConnection`. It sent the command's parameters
  as filters there, and the router answered `TikNoSuchItemException`.
- **Typed async streams** (`net8.0`): `LoadWithDurationAsync<T>` and `LoadUntilDoneAsync<T>` return
  `IAsyncEnumerable<T>`, on the connection and on a command. See [Monitors and streaming](Monitors-and-streaming#bounded-reads).
- **Cancelling a streaming `ping` / `traceroute` on a CLI transport** stops it at once (Ctrl-C) and frees the
  console for the next command. 4.x stopped delivering rows but the router ran the command to its `count`, with the
  console held the whole time.
- **Awaitable helpers:** `PingAsync`, `TracerouteAsync`, `RomonDiscoverAsync`, `RomonPingAsync` and the three
  `Get…MonitorSnapshotAsync`. See [Entity helpers](Entity-helpers#awaiting-a-helper).

## Still stuck?

Open an issue on [GitHub](https://github.com/danikf/tik4net/issues) with the compiler error and the line it points at.
