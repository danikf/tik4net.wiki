# Change tracking

When you load an entity with any `Load*` method, tik4net takes an automatic **snapshot** of the entity's field values. When you subsequently call `Save`, the snapshot is diffed against the current state of the object and only the changed fields are sent to the router as a `/set` command. If nothing changed, the API call is skipped entirely.

This eliminates an extra `LoadById` round-trip before every update and reduces traffic on heavily modified rule lists.

---

## How it works

```
LoadById<FirewallFilter>("*1")
    │
    └─ router returns fields ──► entity populated
                                 snapshot taken (all field values stored)

rule.Comment = "WAN in"
rule.Disabled = false

Save(rule)
    │
    └─ diff snapshot ─► only "comment" changed
                        sends: /ip/firewall/filter/set =.id=*1 =comment=WAN in
                        skips "disabled" (unchanged)
```

---

## Basic usage

```cs
// Load — snapshot is taken automatically
var rule = connection.LoadById<FirewallFilter>("*1");

// Modify one field
rule.Comment = "WAN in";

// Save — only =comment= is sent to the router
connection.Save(rule);
```

```cs
// No-op: nothing changed → no API call at all
var addr = connection.LoadById<IpAddress>("*3");
connection.Save(addr); // returns immediately, router untouched
```

---

## Save modes

Each `Save` call can specify a `TikSaveMode` to override the default behavior:

| Mode | Behavior |
|---|---|
| `TikSaveMode.Default` | Uses `TikDefaults.SaveMode` (see below) |
| `TikSaveMode.OnlyChanges` | Diff against snapshot; no snapshot → send every writable field that holds a value |
| `TikSaveMode.FullUpdate` | Round-trip `LoadById` to compute the diff; a field the router changes by itself (`ChangesOnItsOwn`, e.g. the clock's `time`) is compared against the load instead |

```cs
// Force full update for this one call
connection.Save(rule, saveMode: TikSaveMode.FullUpdate);

// Explicit field filter still works as before (overrides change tracking)
connection.Save(rule, usedFieldsFilter: new[] { "comment", "disabled" });
```

### Global default

To make one mode the default for the whole application:

```cs
// In your startup / Program.cs
TikDefaults.SaveMode = TikSaveMode.FullUpdate;
```

---

## Coming from 3.x

`Save` no longer round-trips by default — see
[Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0#save-uses-the-local-snapshot-instead-of-a-round-trip).

---

## Advanced: TikChangeTracker API

The tracker is accessible via the `ChangeTracker()` extension method on `ITikConnection`. All methods on the tracker accept the entity instance as key.

```cs
var tracker = connection.ChangeTracker();

// Inspect changes before saving
if (tracker.HasChanges(rule, metadata))
{
    var changes = tracker.GetChanges(rule, metadata);
    foreach (var kv in changes)
        Console.WriteLine($"{kv.Key}: {kv.Value.Old} → {kv.Value.New}");
}

// Mark entity clean — next Save is a no-op
tracker.ResetSnapshot(rule, metadata);

// Remove entity from tracking — next Save sends all fields
tracker.Forget(rule);

// Manually take a snapshot (e.g. after cloning an entity)
tracker.TakeSnapshot(clonedRule, metadata);
```

`TikEntityMetadata` is obtained from `TikEntityMetadataCache.GetMetadata<TEntity>()`.

---

## Edge cases

| Scenario | Behavior |
|---|---|
| `new MyEntity(); Save()` | No id → `/add` insert of the properties you assigned, snapshot taken after |
| `new MyEntity { Id = "*1" }; Save()` | No snapshot → sends every writable field that holds a value; an [absent](TikField) one is never sent |
| Cloned entity (`CloneEntity`) | No snapshot → sends every writable field that holds a value. Call `tracker.TakeSnapshot` to opt in. |
| `Save` twice without changes | Second call is a no-op (snapshot already reset after first save) |
| Read-only properties changed in code | Never included in diff |
| Entity GC'd | Snapshot released automatically (`ConditionalWeakTable`) |
| `LoadWithCallback` | Snapshot taken in the callback, same as synchronous load |
| `LoadListenWithCallback` | No snapshot — push events represent current state, not a prior baseline |
| `LoadWithDuration` | No snapshot — time-windowed results are not intended for save |
| Singleton entity (`IsSingleton = true`) | Snapshot taken; only changed fields are sent (`FullUpdate` compares against a fresh `LoadSingle`); `.id` is not required |
| Multiple threads | `TikChangeTracker` is thread-safe |
| **Loaded on one connection, saved on another** | **Not recommended — see below.** No snapshot on the saving connection → sends every writable field it loaded |

---

## Load and save on the same connection

The snapshot is scoped to the `ITikConnection` the entity was **loaded** on — the tracker is keyed on the
connection (`ConditionalWeakTable`). So this is not the pattern it looks like:

```cs
var entity = apiConnection.LoadById<InterfaceEthernet>("*2");   // snapshot lives on apiConnection
entity.Comment = "changed";
nativeConnection.Save(entity);                                  // no snapshot here
```

Under `TikSaveMode.OnlyChanges` (the default) "no snapshot" means **every writable field the entity holds is
sent**, not just `comment`. Each of those fields carries the value the *loading* transport produced, so anything the two
transports spell differently is written back in the loading transport's spelling.

`TikSaveMode.FullUpdate` does not have this problem — it computes the difference by re-reading the row over
the **saving** connection, so a value is only ever compared against itself. That is a mitigation, not an
endorsement: use one connection for the load and the save.

If you genuinely need to hand an entity between connections, take a snapshot on the target first:

```cs
TikChangeTracker.For(nativeConnection).TakeSnapshot(entity, metadata, null);
```

…but only when the entity's current values are the ones you want treated as the baseline.

---

## Partial .proplist loads (future)

When a load is performed with a restricted `.proplist` (e.g. via the planned TikLink `Select` projection), the snapshot tracks **only the returned fields**. The diff then only covers those fields, leaving unloaded fields untouched on the router.

This mechanism is already in place for forward compatibility — it activates automatically when a partial `.proplist` is detected on the command.
