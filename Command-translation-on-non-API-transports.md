# Command translation on non-API transports

Every transport in tik4net is used through the **same** [`ITikConnection`](ADO.NET-like-API) /
[`ITikCommand`](ADO.NET-like-API) surface. You build a command against an API-style path
(`/ip/address/print`) with API field names (`src-address`) and call one of the `ExecuteXxx` methods —
exactly as you would on the binary API.

On the binary `Api`/`ApiSsl` transport those calls go straight onto the wire as the native
length-prefixed sentence protocol. On **every other transport** (Telnet, SSH, MAC-Telnet, WinBox CLI,
WinBox Native, REST) the same call has to be **translated** into whatever that transport actually speaks
— a CLI line, an M2 message, or an HTTP request — and the textual/binary reply parsed back into the
`!re`/`!done` sentence model the O/R mapper expects.

This page explains **what gets translated, into what, and in which layer**.

> TL;DR — `ExecuteXxx` → a *verb* (`print`/`add`/`set`/…) → one of three transport hooks
> (`RunPrint` / `RunAdd` / `RunNonQuery`) → a per-transport **builder** turns the path + parameters into
> the wire form → a per-transport **parser** turns the reply back into sentences. Your code never sees
> the difference; only the **capabilities** differ (no streaming / tagging / raw sentences off the binary API).

---

## The layers

```
            your code: conn.CreateCommand("/ip/address/print").ExecuteList()
                                            │
   ┌────────────────────────────────────────┼───────────────────────────────────────┐
   │ ITikCommand  (TikGenericCommand)                                               │
   │  • ExecuteList / ExecuteScalar / ExecuteSingleRow  → read    → RunPrint        │
   │  • ExecuteNonQuery                                 → write   → RunNonQuery     │
   │  • add verb (ExecuteScalar / ExecuteNonQuery)      → insert  → RunAdd          │
   │  • ExecuteWithCallback / LoadWithCallback /                                    │
   │    LoadListenWithCallback                          → monitor → RunMonitorAsync │
   │  • the verb is the LAST path segment (print/add/set/remove/move/…)             │
   └────────────────────────────────────────┼───────────────────────────────────────┘
                                            │  transport-neutral: path + parameters
   ┌────────────────────────────────────────┼───────────────────────────────────────┐
   │ TikCommandConnectionBase — common plumbing for all non-API transports          │
   │  abstract RunPrint(descriptor)    : IList<TikRecordSentence>                   │
   │  abstract RunAdd(descriptor)      : string (the new .id)                       │
   │  abstract RunNonQuery(descriptor)                                              │
   │  + ITikMonitorTransport.RunMonitorAsync  (listen / monitor, where supported)   │
   └────────────────────────────────────────┼───────────────────────────────────────┘
                ┌───────────────────────────┼───────────────────────────┐
                ▼                           ▼                           ▼
   ┌────────────────────────┐  ┌────────────────────────┐  ┌────────────────────────┐
   │ CliConnectionBase      │  │ WinboxNative           │  │ RestConnection         │
   │ Telnet / SSH /         │  │ Connection             │  │ (own builder/parser)   │
   │ MAC-Telnet /           │  │                        │  │                        │
   │ WinBox CLI (+MAC)      │  │ M2 getall/set/…        │  │ GET/PUT/PATCH/DELETE   │
   │                        │  │                        │  │ POST …/<verb>          │
   │ CliCommandBuilder      │  │ WinboxHandlerMap       │  │ RestRequestBuilder     │
   │  → CLI text            │  │  path → [maj,min]      │  │  → URL + JSON          │
   │ CliOutputParser        │  │ WinboxFieldResolver    │  │ System.Text.Json       │
   │  text → sentences      │  │  name ↔ M2 key         │  │  → sentences           │
   └────────────────────────┘  └────────────────────────┘  └────────────────────────┘
                │                           │                           │
         terminal / PTY         encrypted M2 (8291/20561)            HTTP(S)
```

The **transport-neutral** half (top two boxes) is identical for everyone: command parsing, verb
detection, parameter normalization, the `Run*` contract, diagnostics (`OnReadRow`/`OnWriteRow`) and Safe
Mode plumbing all live in `TikGenericCommand` + `TikCommandConnectionBase` (whose open state, timeouts and
row trace come from `TikConnectionBase`, the ancestor the binary API shares). Only the **bottom** box —
build + parse — is transport-specific.

---

## Step 1 — which `ExecuteXxx` calls which hook

`ITikCommand` is implemented once for all non-API transports by `TikGenericCommand`. It looks at the
**verb** (the last segment of the command path) and dispatches to one of the three hooks:

| `ExecuteXxx` | Verb | Hook | Returns |
|---|---|---|---|
| `ExecuteList()` / `ExecuteList(proplist)` | `print` (or none) | `RunPrint` | all matching rows |
| `ExecuteSingleRow()` / `…OrDefault()` | `print` | `RunPrint` | exactly one / null |
| `ExecuteScalar()` / `…OrDefault()` | `print` | `RunPrint` | one field of one row |
| `ExecuteList()` / `LoadList()` | monitor verb (`ping`, `traceroute`, `monitor`, `monitor-traffic`, `profile`) | `RunPrint` → one monitor snapshot | all rows of one reading |
| `ExecuteScalar()` on an `…/add` path | `add` | `RunAdd` | the new `.id` |
| `ExecuteNonQuery()` | `add` | `RunAdd` | — |
| `ExecuteNonQuery()` | `set`/`remove`/`unset`/`move`/`enable`/`disable`/`comment` | `RunNonQuery` | — |
| `ExecuteNonQuery()` | action verb (`run`, `reboot`, …) | `RunNonQuery` | — |
| `ExecuteWithCallback` / `LoadWithCallback` / `LoadListenWithCallback` | `print`/`listen`/monitor | `RunMonitorAsync` *(if supported)* | rows via callback |
| `ExecuteListWithDuration` (streaming) | — | — | **throws** `…CapabilityNotSupportedException` |

Two normalizations happen before the hook is called, identical on every transport:

* **Multi-line command** — a command text like `"/interface/print\n?type=ether"` is split into the path
  plus its rows, which are parsed into typed `?`(Filter)/`=`(NameValue) parameters
  (`NormalizeMultilineCommand`, which delegates the row parsing to `TikCommandRow`).

  The binary API puts a row on the wire verbatim and lets the ROUTER judge it, so a typo there comes back
  as a trap. These transports have to understand the row before they can build CLI text, a REST body or an
  M2 field — so **a row they cannot parse is an `ArgumentException` naming it**, rather than a parameter
  quietly missing from the command. `"/ip/address/add\naddress=10.0.0.1/24"` — one leading `=` short — is
  refused, and so is `"…\n=comment"` (no value, which is `=comment=`); neither can become an add that
  reports success while writing nothing. The one thing still passed over in silence is an API sentence
  **marker** — a row whose name begins with `.`, such as `.tag` or `.proplist` — because those are words
  of the API's own protocol that these transports genuinely cannot express.

  Both spellings of a filter are understood: `?name=value` and the redundant `?=name=value` the API also
  accepts, plus the bare `?name` ("this property is set"), whose value stays `null` rather than becoming
  `""` — a presence test, not an equality test against nothing.
* **Read parameter coercion** — for reads, bare `Default` parameters are promoted to **Filter**
  (`?name=value`) form, because on a read they mean "filter by", not "set" (`ResolveParamsForRead`).

`.proplist` (field trimming) returns only the listed fields on every transport, and a name the menu does not
have is ignored. REST forwards it as `?.proplist=`. The CLI reads the full field set (`print detail`, or a
plain print on a singleton menu, which has no `detail`) and trims the rows itself — RouterOS's own CLI
`proplist=` would refuse the whole read over one unknown name. WinBox native has no field projection on the
wire, so it decodes every field and trims the same way.

---

## Step 2a — CLI family (Telnet · SSH · MAC-Telnet · WinBox CLI · WinBox CLI/MAC)

All five CLI transports share `CliConnectionBase`; they differ only in the socket underneath. The
translation is done by `CliCommandBuilder` (build) and `CliOutputParser` (parse).

### Path translation

API path segments become CLI words — the slashes turn into spaces, the last segment is the verb:

```
/ip/address/print            →  /ip address print
/interface/ethernet/monitor  →  /interface ethernet monitor
```

The same path also indexes MikroTik's **[CLI reference](https://manual.mikrotik.com/docs/cli-reference/)**,
which mirrors the menu tree 1:1 — `/tool/ip-scan` →
<https://manual.mikrotik.com/docs/cli-reference/tool/ip-scan/>. Use it as ground truth for which
arguments a menu accepts, which of them are read-only, and which package a menu needs; it is per-menu and
far terser than the feature pages on help.mikrotik.com.

### Read (`RunPrint`)

A read is wrapped in `:put [ … as-value ]` so RouterOS materialises a machine-readable line (a bare
`print as-value` prints *nothing* to a terminal):

```
ExecuteList() on /ip/address with ?disabled=false
   →  :put [/ip address print as-value where disabled=no]
```

That is the essential shape. What goes on the wire also binds the answer to a variable and prints one more
line stating how many records it holds (`:local d [ … ]; :put $d; :put ("#n=" . [:len $d] …)`), so a reply
that arrives short is refused rather than returned. On the MAC layer (`CliReadPageSize`, 100 by default on
`MacTelnet`/`WinboxCliMac`) a table is read in windows of ids taken with `:pick [/ip address find (…)]`, with the
filter in the window's `find`.

Reply (one line, records concatenated, each starting at `.id=`):

```
.id=*1;address=192.168.88.1/24;network=192.168.88.0;interface=ether1;disabled=false;.id=*2;address=…
```

`CliOutputParser.ParseAsValue` splits this back into `TikRecordSentence` objects (one per `.id=`), which
are returned to the O/R mapper as `!re` sentences.

as-value separates fields with `;` and writes every value raw, so a comment `a; b` or `a;b=c` would read as a
list or as an extra field. Where the router can serialize (RouterOS 7), each row is therefore written on its
own with `:serialize to=dsv delimiter="~^~" options=dsv.remap` — the row's field names on one line, its values
on the next — and a value keeps its `;`, quotes and line breaks. The separator is
`TikConnectionSetup.CliFieldSeparator` (1–3 printable characters; `null` reads as-value only). RouterOS 6 has
no `:serialize`: the connection asks once, with a short probe before its first read, and reads as-value on such a
router, where a value holding `;` is not read intact.

```
.id~^~comment~^~name
*1~^~a; b~^~one
```

**Where-clause translation** (Filter parameters → RouterOS `where`):

| Parameter (API filter) | CLI `where` |
|---|---|
| `?chain=input` | `where chain=input` |
| `?disabled=true` / `?disabled=false` | `where disabled=yes` / `where disabled=no` |
| `?src-address=!10.0.0.0/8` | `where src-address="!10.0.0.0/8"` — the value is literal |
| `?>count=100` | `where count>100` |
| `?<count=100` | `where count<100` |
| `?comment` (no value — "is set") | `where comment~"."` |
| `?comment=` (empty value — "equals empty") | `where comment=""` |
| several filters, no operator | joined with `&&` |
| `?a ?b ?#\|` | `where (a \|\| b)` |
| `?a ?b ?#&` | `where (a && b)` |
| `?a ?#!` | `where !(a)` — this is "not equal" |

A filter value is **literal**, as it is over the API, REST and WinBox native: `?src-address=!10.0.0.0/8` matches
the rule whose src-address is the negated `!10.0.0.0/8`, and a value starting with `>`, `<` or `~` is a value too.
"Not equal" is `?src-address=10.0.0.0/8 ?#!` on every transport — and it also matches a row that has no
src-address at all. A comparison is named by the filter (`?>count=100`), never by the value.

Note `?comment` and `?comment=`: they are **different queries**, exactly as they are over the binary API.
A filter parameter whose value is `null` asks whether the property is set; one whose value is the empty
string asks whether it equals the empty string. On RouterOS 7.23.2 they return complementary row sets, so
the distinction is not cosmetic.

The last three are the API's **postfix query stack** — the operands come first, then the word that
combines them — and it nests: `?a ?b ?#| ?c ?#&` is `where ((a || b) && c)`. Anything left on the stack
unconsumed is `&&`-ed onto the result, which is what a query with no operators at all means. An operator
with nothing under it is an `ArgumentException` rather than a guess.

In a `where` expression a boolean field accepts only `yes`/`no`: `where disabled=false` is a syntax error and
`where disabled="false"` silently matches nothing, so a bare `true`/`false` is spelled `yes`/`no`. The builder
does not know the field's type, so a *string* field compared with the literal text `true` is compared with
`yes` — the one case this translation gets wrong.

Values that contain characters the CLI parser treats as operators (`/` in `192.168.1.1/24`, `:` in MACs)
are quoted in the `where` clause (`QuoteForWhere`), and so is any value containing a `.` — RouterOS before
7.20 parses a bare operand by the field's type, and an address:port field refuses a bare IPv4; quoted and
bare match the same rows on every version; name=value arguments with spaces, `;`, `#`, `"`, `$`,
`\` or a line break are quoted for add/set (`QuoteIfNeeded`). An **empty** value is written as the explicit
`""` literal in both places — a bare `name=` is a RouterOS syntax error as soon as another argument follows
it on the line, so clearing a field needs the quotes.

Quoting alone is not enough, because a RouterOS double-quoted string is not inert — it substitutes
variables and applies escape sequences. tik4net therefore escapes `\` → `\\`, `"` → `\"` and `$` → `\$`
inside the quotes, so a value reaches the router exactly as you wrote it:

```
script.Source = ":put ($a . $b)"
   →  /system script add … source=":put (\$a . \$b)"     stored as  :put ($a . $b)
```

Without that escaping the router rewrites the value **before storing it** — `$a` substitutes to the
(usually empty) console variable, and `C:\temp\new` becomes `C:<TAB>emp<LF>ew`. It fails silently: the
`add` succeeds, the `.id` comes back, nothing traps, and because the damage is in the router's own copy
every transport — including the binary API — reads the corrupted value back. RouterOS has no
single-quoted string form, so escaping is the only mechanism available. A real line break inside a value
is passed through as-is (that is how a multi-line script source round-trips).

**Live counters** — entities flagged with `.cli-stats` are read with **two** queries
(`print detail as-value` for config + `print stats as-value` for byte/packet counters) and merged by
`.id`, because RouterOS exposes those columns only under the `stats` modifier.

**Flag fields before RouterOS 7.20** — RouterOS before 7.20 leaves every flag (`disabled`, `dynamic`,
`running`, `invalid`, `active`, …) out of `print as-value`. On such a router the CLI transports read the
flags an entity maps separately and merge them into the rows by `.id`, so `Interface.Running` and the rest
match the binary API:

* **RouterOS 7 before 7.20** — a second `print … as-value proplist=<flags>` of the same rows.
* **RouterOS 6**, whose `print` has no `proplist=` argument at all — one `:put [/path find (<flag>=yes)]` per
  flag, which answers the ids the flag is set on; every row read is then given the flag explicitly, `true` or
  `false`.

The router is recognised once per connection; on 7.20 and later nothing extra is sent. A flag the menu does
not have is left out, as the binary API leaves it out.

A **singleton** menu needs none of this: its plain read carries its flags on every version. A **low-level**
`print` you build yourself gets the flags it names in `.proplist` (`.proplist=.id,dynamic` reports `dynamic`
on any version, as the binary API does); without a `.proplist` it gets what the router prints — on a router
before 7.20, no flags.

**Row ids before RouterOS 7.20** — RouterOS before 7.20 prints a row id in lowercase hex on the CLI (`*5a0`)
where the binary API prints `*5A0`. The CLI transports return every `.id`, and the id an `add` returns, in the
API's spelling, so an id read over one transport matches the same row read over another.

### Secrets are read with `show-sensitive` on the CLI transports

RouterOS 7 leaves a **secret** field — a pre-shared key, a WEP key, a RADIUS or MSCHAPv2 password, an IPsec
secret — out of a terminal `print`: the field is not empty in `print as-value`, it is **absent**, and `detail`
does not bring it back. The menu's `print` takes a `show-sensitive` modifier that does.

Every shipped property holding such a value is marked `[TikProperty(…, IsSensitive = true)]`, and the O/R
mapper reads an entity that has one with `show-sensitive` on `Telnet`, `Ssh`, `MacTelnet`, `WinboxCli` and
`WinboxCliMac` — so those transports return the secret like `Api`, `Rest` and `WinboxNative` do. RouterOS 6
has no such word and prints secrets without it; a menu that refuses the word is read without it. Whether the
router returns a secret at all still depends on the user's `sensitive` policy, on every transport.

Mark the same on a custom entity. A low-level command (`CreateCommand`, `CallCommandSync`) is sent as written,
so add `show-sensitive` yourself there.

### Free-text fields: the JSON read

`as-value` has **no escaping**. Records are separated by `;`, fields by `;` and `=`, and nothing marks
where a value ends — so a value that itself contains those characters cannot be read back correctly. A
file body is the obvious case: `/file` exposes `contents`, and one HTML or JS file is enough to corrupt
the whole listing (line breaks inside the body become field separators, and the pieces are then re-joined
as multi-value elements, so the text comes back with commas where its newlines were).

RouterOS has a way out, and tik4net uses it. An entity with a property marked
`[TikProperty("…", IsFreeText = true)]` is read through `:serialize to=json`, whose escaping is exact:

```
LoadAll<File>()
   →  :put [:serialize to=json [/file print detail as-value]]

[{".id":"*1","contents":"function f() {\n    var a = {};\n}\n","name":"login.js","size":752}]
```

`CliJsonParser` maps the JSON back to the same string wire form the binary API produces: `true`/`false`
for booleans, `,`-joined elements for arrays (`"key-usage":["key-cert-sign","crl-sign"]` →
`key-cert-sign,crl-sign`), and integers without the fractional part RouterOS sometimes renders
(`"key-size":2048.000000` → `2048`). A value it cannot map — a nested object — throws rather than
reaching the caller as plausible-looking text.

Two caveats worth knowing:

* **RouterOS 7.13+.** `:serialize` was added in 7.13. On an older router the transports detect the
  refusal on the first such read, log it on the `cli.json` trace channel, and read with `as-value` for the
  rest of the connection. The free-text fields are then read again, row by row, with
  `:put ([… get <id> <field>] . "
<marker>")`, which prints the value as stored — so they survive there too,
  one command per row and field, with one difference: a stored CRLF line ending reads as LF.
* **Writing a line break.** A value is written with its line breaks as `
` / `
` escapes inside the quotes.
  RouterOS 7 keeps a line break typed into an open quoted value, but RouterOS 6 drops it.
* **Binary file bodies do not survive any text transport.** A `.gif` in `/file` is serialised like any
  other value, and its raw bytes cannot cross a terminal: measured on 7.23.2, two GIFs lost 75 and 19
  characters in transit while every text file round-tripped exactly. The leftovers are dropped so one
  image cannot fail the whole listing. The binary API mangles the same value in its own way (arbitrary
  bytes decoded as UTF-8), so this is not a CLI-specific limitation — `contents` is only meaningful for
  text files, on every transport.

### Insert (`RunAdd`)

```
/ip/address/add  =address=10.0.0.1/24  =interface=ether1
   →  :put [/ip address add address=10.0.0.1/24 interface=ether1]
```

The `:put [ … ]` wrapper makes RouterOS echo the new record's `.id` (`*N`), which is returned as the
scalar result.

### Update / delete / reorder (`RunNonQuery`)

These address the target row with `numbers=*N`:

```
/ip/address/set  =.id=*1  =comment=lan
   →  /ip address set numbers=*1 comment=lan

/ip/address/remove  =.id=*1
   →  /ip address remove numbers=*1

/ip/firewall/filter/comment  =.id=*1  =comment=web
   →  /ip firewall filter comment numbers=*1 comment=web

/ip/firewall/filter/unset  =.id=*1  =value-name=connection-mark
   →  /ip firewall filter unset numbers=*1 value-name=connection-mark
```

`numbers=` takes an `.id` despite being named for the ordinal, and it is what makes `Save` and `Delete` on a
row that has gone away raise `TikNoSuchItemException` here as they do on the API and REST: a
`[find where .id=*N]` selector removes nothing and says nothing when it matches nothing, and a CLI has no
error channel other than the text it prints. `set`, `remove`, `enable`, `disable`, `move`, `unset` and
`comment` use it; an action verb (`/system/script/run`, which refuses `numbers=`) and a row addressed by
*name* rather than `.id` use `[find where …]` instead — see `Docs/findings-cli.md` §8 in the repository
for the measurements.

### Reading one value (`get`)

`get` is the one verb that does **not** select its row with `[find .id=…]` — RouterOS refuses that here.
It takes `number=`, which accepts an `.id` despite the name, and the field name as `value-name=`:

```
/interface/get  =.id=*2  =value-name=name
   →  :put [/interface get number=*2 value-name=name]        →  "ether1"

/system/identity/get  =value-name=name          (a singleton — no id to give)
   →  :put [/system identity get value-name=name]            →  "CHR"

/interface/get  =.id=*2                          (no field named)
   →  :put [/interface get number=*2]                        →  the whole row as one as-value string
```

The last shape is worth knowing: with no `value-name`, `get` returns the entire row as a **single**
`.id=*2;name=ether1;…` string rather than as a record — which is exactly what the binary API puts in
`=ret=` for the same command. Neither transport gives you a row there, so read it with `ExecuteScalar()`,
and use `print` when you want a record.

`ExecuteScalar()` itself does not go through `get` on any transport: `value-name=.id` is refused by
RouterOS, so a scalar is read by picking the value out of a `print` row instead. The translation above is
for callers who name the `get` verb themselves.

**Every transport honours it**, but only the CLI family sends a `get` — the other two reach the same answer
differently, because `get` is a narrowing of a read rather than an operation of its own:

| transport | how |
|---|---|
| CLI family | `:put [/path get number=*N value-name=field]` |
| REST | `GET /rest/path/*N?.proplist=field` — the row is addressed by URL |
| WinBox native | the window is read as usual, then the row and field are picked from it |

> **One case the binary API cannot answer precisely.** A `get` for a row that does not exist and a `get` of a
> field that is empty are the SAME response on the API — `!done` with an empty `=ret=` — so it returns the
> empty value rather than reporting "not found". The CLI and REST transports can tell the two apart and do
> report not-found. Either way you get nothing usable; only the exception differs.

> **`unset` and `comment` are per-menu commands.** RouterOS exposes them only on menus that declare
> them — `/ip firewall filter` has `unset`, while `/interface` and `/ip firewall address-list` do not,
> and the **binary API refuses the same call on the same menu** with `no such command`. So a failing
> `unset` is usually the menu, not the transport; check with Tab-completion
> (`mikrotik_cli_complete "/ip firewall filter "`) before assuming a translation bug.

A convenience: if you pass a **name** instead of a `*N` handle, the CLI builder widens the selector to
`[find where .id=X or name=X]`, so `set .id=ether1 …` resolves a named record (the binary API/native accept a
name directly; this bridges the CLI gap).

### What the transport does vs. what the core does

* **Core (`CliCommandBuilder`/`CliOutputParser`)** is transport-agnostic: it only produces/consumes
  clean text (data lines `key=value;…`).
* **The transport** (Telnet/SSH/WinBox CLI/MAC-Telnet) is responsible for the terminal mechanics it sees
  *before* the core: stripping ANSI/VT100 escape sequences (`VtStripper`), trimming command echo and the
  `[user@router] >` prompt, and (on a paged PTY) suppressing paging. The core never sees a control byte.
* **Errors** — the reply text is scanned by `CliErrorParser`, which maps `no such item`,
  `already have such…`, `no such command`, `failure:` etc. to the **same** tik4net exception types the
  binary API raises (`TikNoSuchItemException`, `TikAlreadyHaveSuchItemException`, …).

### Synchronous monitors on CLI

A monitor is not only an async thing. `ToolPing.Execute(connection, host, 4)`, `ToolTraceroute.Execute`
and `GetInterfaceMonitorTrafficSnapshot` are plain **synchronous reads** — they ask for a bounded
reading and return the rows. On CLI they are built as a **monitor snapshot**, not as a print:

```
LoadList<ToolPing>(address=127.0.0.1, count=2)
   →  :put [/ping address=127.0.0.1 count=2 as-value]
GetInterfaceMonitorTrafficSnapshot("ether1")
   →  :put [/interface monitor-traffic interface=ether1 once as-value]
```

The distinction matters because the two shapes disagree about what the command's parameters *mean*: a
print turns them into a `where` clause, a monitor emits them as the command's own inputs. Sending a
monitor through the print builder keeps neither: `/ping` goes out as `:put [/ping as-value]` and the
router answers `failure: resolve failed`.

RouterOS 6 has no `as-value` on `/ping` or `/tool traceroute` (`expected end of command`). There the plain
command is sent instead — `/ping address=127.0.0.1 count=2` — and its table is read by column; the rows carry
the same fields.

Two consequences worth knowing:

* **The snapshot modifier is per verb.** `once` for `monitor-traffic`/`monitor`, `count=1` for `ping`
  **and `traceroute`** (traceroute rejects `once` outright — `bad parameter once`), `duration=1` for
  `profile`. Your own `count=`/`once` always wins; the modifier is only appended when you didn't supply
  one.
* **A monitor that prints text but no record is an error**, whatever the wording. RouterOS answers a bad
  `interface=` with `input does not match any value of interface` and nothing else — a phrase no error
  classifier matches, so phrase-matching alone would report it as success with zero rows. Since a
  successful snapshot always prints at least one record, "output with no record" is the signal, and it
  raises `TikCommandTrapException` like the binary API does.

`torch` is the exception: it has no working one-shot CLI form (its `as-value` output is empty and it
rejects the modifier), so a synchronous `ExecuteList` on `/tool/torch` is not supported over CLI — use
`LoadWithCallback`, which drives it through the freeze-frame machinery described below.

### Async / listen / monitor on CLI

A terminal has no server push, so `ExecuteWithCallback`/`LoadWithCallback`/`LoadListenWithCallback` are **emulated by
polling** (that's why CLI reports `Listen` but not `Streaming`):

* `/path/print` (LoadWithCallback) — runs the read once on a worker, emits rows, completes.
* `/path/listen` — re-reads the table on a timer and diffs snapshots by `.id`; an added/changed row fires
  your callback, a vanished `.id` fires a synthetic delete. The first read happens before the call returns and
  reports nothing, so a change made after the call returns is reported.
* a continuous monitor verb (`monitor-traffic`, `profile`, …) — re-issues a one-shot
  `:put [… once as-value]` every ~500 ms.
* a **self-terminating** monitor (`ping`, `traceroute`) — runs the command **once, in its bare
  interactive form**, and emits each row as the router prints it.

  The bare form is deliberate. `:put` is handed an already-complete array, so RouterOS emits **nothing**
  until the command has finished: measured on 7.23.2, `:put [/ping … count=5 as-value]` produced its
  first byte of data at +4019 ms and all five rows at once, while the same ping unwrapped printed a row
  every ~1000 ms. Wrapped, `LoadWithCallback<ToolPing>(count=20)` would deliver 0 rows for 20 s and then all 20;
  bare, it streams, on all five CLI transports.

  The output is RouterOS's fixed-width table rather than an as-value line, read **by column offset** —
  a column can be empty (a timed-out ping row carries only `SEQ`, `HOST` and `STATUS`), so splitting on
  whitespace would map `timeout` onto `size`. Field names are the column headers lower-cased, which is
  exactly what the binary API calls them; if anything this path is more faithful than as-value, since the
  API reports `time=60us` like the table while as-value renders it `00:00:00.000060`. The trailing
  aggregate line (`sent=…/received=…/min-rtt=…`) is a summary of the table rather than a row of it and is
  dropped — as-value never carried those fields either.
* `torch` specifically — its `as-value` form (with `once` or `duration`) prints nothing at all, confirmed
  live, so it's driven by two different torch-only parameters instead:
  * `proplist=…` fixes the field set (the default columns omit `tx-packets`/`rx-packets`).
  * `freeze-frame-interval=N` (with `duration` set to `2×N`, the minimum confirmed live to reliably flush
    a frame) makes torch APPEND a discrete, terminated frame every N seconds instead of redrawing the
    previous one in place over VT100 — turning the output into the same kind of parseable snapshot the
    other monitors produce.

  Two further wrinkles, both handled by the parser rather than avoided: RouterOS reorders the columns to
  its own canonical order regardless of the requested `proplist` order (read back from each frame's own
  `Columns:` declaration, not assumed), and `tx`/`rx` are formatted with a unit suffix (`"599.9Mbps"`,
  `"3.7kbps"`) rather than the raw bps integer the API returns, converted on parse. A resolved port value
  can still embed a space (`"23 (telnet)"`) — the annotation is consumed and discarded. Confirmed working
  live over all four CLI transports (Telnet, SSH, MACTelnet, WinBox CLI).

---

## Step 2b — WinBox Native (M2)

WinBox Native skips the terminal entirely and issues the **binary M2 key–value messages** WinBox itself
uses. The translation problem is different: the M2 protocol addresses things **by number**, not text.
See [WinBox-Native-connection](WinBox-Native-connection) for the full mapping story; in brief:

| Translation | From | To | Source |
|---|---|---|---|
| Path → handler | `/ip/firewall/filter` | `[20, 3]` | live `.jg` menu tree + shipped aliases + session `PathAlias` (text) / `PathOverride` (raw handler) |
| Field name ↔ key | `src-address` | `0x…` key | live `.jg` field table + seeds + aliases + `FieldOverride` |
| Verb → M2 command | `print`/`set`/`add`/`remove`/`move` | `getall`/`set`/`add`/`remove`/`move` cmd | hard-coded protocol constants |
| Verb → M2 command (singleton) | `print`/`set` on an `item` window | `get-singleton`/`set-singleton` cmd — no `.id` is sent | hard-coded protocol constants |
| Verb → M2 command (write-shaped) | `enable`/`disable`/`comment`/`unset` | an M2 `set` — M2 has no separate operation for them (`disabled=true/false`, the comment field, or the named field written empty) | hard-coded protocol constants |
| Value encode/decode | `192.168.1.1/24`, `AA:BB:…`, enum | u32 addr+mask, 6 raw bytes, numeric index/ref-id | `.jg` field *type* (`WinboxFieldResolver`) |

* **Reads** (`RunPrint`) call M2 `getall` (or `get-singleton` for `item` windows), decode each record's
  numeric keys back to API field names, then apply any `?name=value` **Filter parameters in-memory**
  (RouterOS-side filtering is not used) via the same postfix query stack the CLI async path uses.
* **Writes** (`RunNonQuery`/`RunAdd`) resolve the target `.id` (a `*HEX` handle, or a friendly name
  resolved via `getall`) and encode each field by its `.jg` type. A **singleton** window holds one object
  and no record list, so its writes carry no `.id` and go out as `set-singleton`.
* **Errors** — the M2 error code + router text are mapped to the same exception types as the API/CLI
  transports.
* **Async/monitors** — `.jg` `query` windows (torch, profile, ping, traceroute) are polled
  start → poll → cancel on a worker; `listen` is poll+diff, exactly like CLI. `monitor-traffic` has no
  such window and is re-read from the interface record on the same timer.
* **Synchronous monitors** — a monitor window is *not* a table: its rows only exist while a cycle is
  running, so a `getall` on one returns nothing at all. A synchronous read therefore runs one cycle on
  the calling thread and returns what it produced — until the router says the command is finished
  (`ping`, `traceroute`), or until the first pass ends (a continuous window, whose pass is one
  snapshot). `once` is *not* sent: a WinBox window has no such input, the client decides how much to
  read. The wait for "finished" is bounded by `ReceiveTimeout`.

  `/interface/monitor-traffic` has no monitor window in the catalog at all — WinBox shows throughput as
  live columns of the interface list — so both the sync and the async read serve it from the interface
  record, and report the same reading as the binary API at the same moment.

The handler/field **numbers are never hard-coded** — they are read live from the router's version-matched
`.jg` catalog and cached. Only the stable English text bridge (API name ↔ GUI label normalizer +
alias dictionary) ships in the library.

---

## Step 2c — REST

The `Rest`/`RestSsl` transport (`RestConnection`, RouterOS 7.1+) maps the verb to an HTTP method and the
path to a URL, with `System.Text.Json` for the body (`RestRequestBuilder`):

| Verb | HTTP |
|---|---|
| `print` | `GET /rest/ip/address` (filters → query string; filters or input params → `POST …/print`) |
| `add` | `PUT /rest/ip/address` (JSON body) |
| `set` | `PATCH /rest/ip/address/*1` — or `POST /rest/<path>/set` for a singleton, which has no `.id` to put in the URL |
| `remove` | `DELETE /rest/ip/address/*1` |
| `unset` | `POST /rest/ip/address/unset` with `{".id":"*1","value-name":"comment"}` |
| any other verb | `POST /rest/<path>/<verb>` (JSON body) |

> `unset` deliberately does **not** use `PATCH` with a `null` value. RouterOS validates the null
> against the property's *type* before treating it as "clear", so that form works for free-text
> fields but answers `400 value of range expects range of ip addresses` for a typed one. The
> `POST …/unset` form above is the router's own spelling and matches the binary API exactly.

> **"Any other verb" is decided by which method you called, not by the path.** REST cannot tell an action
> verb from a menu name by looking at the text — `/log/error` and `/ip/address` are the same shape. So a
> call that expects **no rows back** (`ExecuteNonQuery()`) treats an unrecognised trailing segment as an
> action and POSTs the path as given; a read keeps the menu meaning and lists it with an implicit
> `print`. The builder has to be told which one called it — otherwise `connection.LogError(…)` goes out
> as `GET /rest/log/error` and RouterOS answers `400 no such command`.
>
> Note the rule POSTs **the whole path**, rather than splitting the last segment off as a verb. Both give
> the same URL, but the split is a guess about which segment names the operation — and for `/tool/wol` the
> whole path *is* the operation.

REST is stateless request/reply: it reports `Crud`, a **polled** `Listen`, `AsyncCommands` and
`CancelInFlight` — no `Streaming`, no Safe Mode. It needs RouterOS 7.1+; on an older router every request
lands on the web server's HTML 404 page, which is refused as `TikNoSuchCommandException` rather than read as
"no such item" (which, for a print, would look exactly like an empty table).

---

## What this means for you

* **Same code, any transport.** `LoadAll<T>()`, `Save`, `Delete`, `ExecuteList`, `ExecuteScalar`,
  `ExecuteNonQuery` behave identically; only performance and the feature set differ.
* **Check capabilities, not transport type.** Streaming monitors, tagged async and raw sentences exist
  **only** on the binary API. Guard with `connection.Supports(TikConnectionCapability.Streaming)` (see
  [Connection types & capabilities](Connection-types-and-capabilities)).
* **Errors are uniform.** Every transport raises the same `TikNoSuchItemException` /
  `TikAlreadyHaveSuchItemException` / `TikNoSuchCommandException` / … types, so `catch` blocks port
  across transports.
* **Diagnostics show the wire form.** Attach `OnWriteRow`/`OnReadRow` (or set `DebugEnabled`) to see the
  translated CLI line / M2 message describe / HTTP request that actually went out — handy when a mapping
  is off. See [Communication debugging](Communication-debugging).

---

## RouterOS versions the translation absorbs

The CLI changed under the translation more than any other protocol, so most version handling lives there. None
of it compares version numbers: each difference is either written in a form every version accepts, or
recognised from the router's own answer once per connection.

| RouterOS | What differs | What the translation does | Transports |
|---|---|---|---|
| 6.x | `print` has no `proplist=` | flags read as id lists (`find (<flag>=yes)`) | CLI family |
| before 7.1 | no `/rest` — the web server answers an HTML 404 | refused as `TikNoSuchCommandException` | REST |
| before ~7.10 | dates printed `jul/25/2026 10:24:52` | both shapes parsed; only `2026-07-25 10:24:52` written | all |
| before 7.13 | no `:serialize` | free-text entities are read with `as-value`, their free-text fields again per row with `get` (see the JSON read above) | CLI family |
| before 7.18 | no scriptable `/safe-mode` | CLI unroll falls back to Ctrl+D; API and native Safe Mode need 7.18 | CLI, API, native |
| 7.18+ | the binary API may send `!empty` before `!done` | skipped | API |
| before 7.20 | no flags in `print as-value`; ids in lowercase hex; a bare `where` operand parsed by the field's type | flags read separately and merged by `.id`; ids upper-cased; dotted values quoted | CLI family |

The binary API and WinBox native absorb their own differences below this layer: the login (the 6.43+ form
and the older challenge/response on the API; EC-SRP5 or legacy MD5 on WinBox) and, for native, a field catalog
read live from the router's own `.jg` files rather than shipped with the library.

---

## Escape hatches

Two features build directly on the translation model above. Both are available since 4.0.

### Raw command pass-through (`CreateRawCommand`)

> The practical side — a complete program over all five CLI transports, and what the router does not tell
> you — is on [CLI raw commands](CLI-raw-commands); the line-writing rules are in
> [CLI tips and tricks](CLI-tips-and-tricks).

For commands the structured mapping doesn't cover (or one-offs you'd rather type verbatim), the
capability-gated factory `CreateRawCommand(raw)` sends a **raw payload in the transport's own native
dialect** — bypassing the builder/mapper — while keeping the normal `ITikCommand` / `ITikReSentence` model.
Raw-ness is a property of the *command* (an internal command **kind**), not a connection mode:

```cs
// payload format depends on the transport (see table)
ITikCommand cmd = conn.CreateRawCommand("/interface print stats as-value");

foreach (ITikReSentence re in cmd.ExecuteList())   // send → parse → sentences
    Console.WriteLine(re.GetResponseField("name"));

string export = conn.CreateRawCommand("/export").ExecuteScalar();   // free-form → raw text

// wrapAsValue:true wraps a bare CLI print in ':put [ … as-value]' so it yields parseable rows
foreach (var re in conn.CreateRawCommand("/ip address print", wrapAsValue: true).ExecuteList()) { /* … */ }
```

| Transport | Raw payload | `ExecuteList` returns | Supported |
|---|---|---|---|
| `Api` / `ApiSsl` | API sentence, `\n`-separated words (`/interface/print\n?type=ether`) | **real** `!re` sentences (lossless) | ✅ |
| CLI family (`Telnet`/`Ssh`/`MacTelnet`/`WinboxCli`/`WinboxCliMac`) | verbatim CLI line | `as-value` parsed to sentences | ✅ |
| `Rest` / `RestSsl` | — (raw JSON possible but low value; verb + path still needed) | — | ❌ throws `CapabilityNotSupportedException` |
| `WinboxNative` / `WinboxNativeMac` | — (M2 is handler + cmd + numeric keys, not a string) | — | ❌ throws `CapabilityNotSupportedException` |

A raw **write** prints nothing when it succeeds, so run it with `ExecuteNonQuery()`:

```cs
conn.CreateRawCommand("/ip firewall filter set [find comment=\"probe\"] disabled=yes").ExecuteNonQuery();
```

`ExecuteScalar()` has no value to return there and throws
[`TikCommandEmptyResponseException`](Exception-handling#empty-response-vs-no-such-item) — the command
still applied; use `ExecuteScalarOrDefault()` when the output is optional.

The structured `ExecuteXxx` path stays the default; this is an explicit escape hatch that reuses the
existing command/sentence abstraction (no parallel string-only API). It is gated by the `RawCommand`
capability, so **REST** and **WinBox Native** — where "raw" would mean a numeric M2 message, not a string —
don't declare it and fail closed; use the **WinBox CLI** transport for raw access over that same encrypted
channel. Parameters added to a raw command are ignored — the whole payload lives in the command text.
(Note: the binary API already exposes a raw path via `CallCommandSync`; the factory is just the unified
`ITikCommand`-shaped front for it, so on the API a raw command needs no flag.)

### Addressing WinBox Native by GUI names

WinBox Native derives API field names from the GUI labels in the `.jg` (lower-case, spaces/`_` → `-`,
abbreviation dots dropped). With `UseGuiNames` you can **also address paths/fields by the GUI name you see
in WinBox** — a label copied straight from the GUI resolves without knowing the exact API spelling:

```cs
var setup = new TikConnectionSetup(HOST, USER, PASS);
// the configure hook runs after the options are applied and before the login
var conn = setup.CreateWinboxNativeConnection(c => c.UseGuiNames = true);   // opt-in; default is strict API-name resolution

conn.CreateCommandAndParameters("/IP/Firewall/Filter/set",
        ".id", id, "Src._Address", "10.0.0.0/24")   // GUI-style path + field names
    .ExecuteNonQuery();
```

The input name is matched verbatim first; only if that misses is the existing label normalizer applied
(so spaces, underscores, abbreviation dots and case all fold to the API form). It is **opt-in per
connection** so it never clashes with strict resolution; session `FieldOverride`/`PathOverride` are checked
first and always win; and decoded output always uses canonical API names regardless of the flag. A read's
filter takes a caption too (`"Chain", "forward"` on `/IP/Firewall/Filter/print`), and a read under a GUI path
answers exactly as under its API path.

To map a whole *path* by its GUI labels — rather than just tolerate GUI spelling of one the library already
knows — use `PathAlias("/ppp/secret", "/ppp/ppp-secret")`; see
[Session mappings](WinBox-Native-connection#session-mappings).
Because the resolver dictionaries are already case-insensitive, what `UseGuiNames` really adds is folding
the WinBox **separators** (space / `_` → `-`, `.` dropped) on the input side.

---

## See also

* [Connection types & capabilities](Connection-types-and-capabilities) — the capability matrix and fail-closed model
* [WinBox-Native-connection](WinBox-Native-connection) — the API↔M2 mapping in depth
* [SSH-connection](SSH-connection) · [MAC-Telnet-connection](MAC-Telnet-connection) · [WinBox-CLI-connection](WinBox-CLI-connection)
* [CRUD examples for all APIs](CRUD-examples-for-all-APIs)
* [One task on every transport and API level](One-task-on-every-transport-and-API-level) — the caller's view of what this page translates
* [Communication debugging](Communication-debugging) — see the translated wire form
