# Command translation on non-API transports

You write every command in the API's form — a path like `/ip/address/print`, API field names, `?filter` and `=value`
parameters — whatever the transport. On `Api`/`ApiSsl` it goes on the wire as it is. On every other transport tik4net
**translates** it: into a console line, a WinBox message or an HTTP request, and the answer back into the rows the
O/R mapper expects. This page shows what a call becomes, and the few places where that shows through.

```cs
connection.CreateCommand("/ip/address/print",
    connection.CreateParameter("interface", "ether1")).ExecuteList();
```

| Transport | What goes on the wire |
|---|---|
| `Api`, `ApiSsl` | `/ip/address/print` `?interface=ether1` — as written |
| CLI transports | `:put [/ip address print as-value where interface=ether1]` (plus a row count, see below) |
| `Rest`, `RestSsl` | `GET /rest/ip/address?interface=ether1` |
| `WinboxNative`, `WinboxNativeMac` | `getall` on the IP Address window, then the filter applied locally |

To see the exact form on your connection, attach a trace — [Communication debugging](Communication-debugging).

## How a call becomes a verb

The **last path segment is the verb**, and the method you call decides how its answer is read:

| You call | Verb | Becomes |
|---|---|---|
| `ExecuteList`, `ExecuteSingleRow`, `ExecuteScalar`, `Load*` | `print` (or none) | a read |
| the same, on a monitor (`ping`, `traceroute`, `monitor-traffic`, …) | the monitor | one bounded reading |
| `ExecuteScalar` on `…/add` | `add` | an insert returning the new `.id` |
| `ExecuteNonQuery` | `set`, `remove`, `unset`, `move`, `enable`, `disable`, `comment`, an action | a write |
| `ExecuteWithCallbackAsync`, `LoadWithCallbackAsync`, `LoadListenWithCallbackAsync` | `print`, `listen`, a monitor | a running monitor — see [Monitors and streaming](Monitors-and-streaming) |

## On the CLI transports

| You send | Console line |
|---|---|
| `/ip/address/print ?disabled=false` | `:put [/ip address print as-value where disabled=no]` |
| `/ip/address/add =address=10.0.0.1/24 =interface=ether1` | `:put [/ip address add address=10.0.0.1/24 interface=ether1]` — prints the new `.id` |
| `/ip/address/set =.id=*1 =comment=lan` | `/ip address set numbers=*1 comment=lan` |
| `/ip/address/remove =.id=*1` | `/ip address remove numbers=*1` |
| `/system/script/remove =.id=*1,backup` | `/system script remove numbers="*1,backup"` |
| `/system/script/run =.id=*1` | `/system script run "*1"` |
| `/interface/get =.id=*2 =value-name=name` | `:put [/interface get number=*2 value-name=name]` |
| `/interface/monitor-traffic =interface=ether1` | `:put [/interface monitor-traffic interface=ether1 once as-value]` |

* A read also prints the router's own row count, and a read that comes back short throws
  `TikConnectionResponseIncompleteException` instead of returning fewer rows.
* On RouterOS 7 each row is read with `:serialize`, so values keep their `;`, quotes and line breaks.
* A value is quoted unless it is a plain word, and inside the quotes every character outside printable ASCII is
  typed as `\XX`, the hex escape of its bytes in the connection's `Encoding`: the console's line editor would act
  on a control byte, or on a C1 byte inside a UTF-8 character such as `ě`, even there. A value therefore cannot
  break out of its string. One thing it cannot carry: a TAB on RouterOS 7, which the router stores as spaces.
* Secret fields are read with `show-sensitive`; free-text fields (file contents, scripts) through `:serialize to=json`.
* The rows a command runs on are its `.id`, read as over the API: one `*N` handle, a name, a print position, or a
  comma-separated list of them. A write names them with `numbers=`, any other command as its first argument, quoted
  unless it is one handle; a row that is not there answers `TikNoSuchItemException`, as over the API.
* Errors in the console text map to the API's exception types.
* More: [CLI transports](CLI-transports); writing such lines yourself: [CLI raw commands](CLI-raw-commands).

## On REST

| Verb | HTTP |
|---|---|
| `print` | `GET /rest/ip/address` (with filters: `POST …/print`) |
| `add` | `PUT /rest/ip/address` |
| `get` | `GET /rest/ip/address/*1?.proplist=comment` |
| `set` | `PATCH /rest/ip/address/*1`; a singleton or several rows `POST /rest/<path>/set` |
| `remove` | `DELETE /rest/ip/address/*1`; by `numbers` `POST /rest/<path>/remove` |
| `unset` | `POST /rest/ip/address/unset` with `{".id":"*1","value-name":"comment"}` |
| other verbs, actions | `POST /rest/<path>` |

A call that expects no rows (`ExecuteNonQuery`) POSTs its whole path as an action — that is what makes
`connection.LogError(…)` (`/log/error`) work. A read of a path with no verb asks the router once per connection
(`/console/inspect`) whether it is a menu or a command: `/ppp/profile` is read, `/tool/profile` is run. See
[REST connection](REST-connection).

## On WinBox native

Paths and fields are mapped to the numbers WinBox uses, from the router's own catalog; `print` → `getall`,
`set`/`add`/`remove`/`move` → the same M2 commands, `enable`/`disable`/`comment`/`unset` → an M2 `set`. A filter is
applied to the rows locally — the whole table is read. See [WinBox native](WinBox-Native-connection).

## What shows through

* **Same results, same exceptions** on every transport; only speed and [capabilities](Connection-types-and-capabilities#capability-matrix) differ.
* **A malformed parameter row is refused** with `ArgumentException` (`"…\naddress=10.0.0.1/24"` — one `=` short), because
  these transports must understand a row before they can translate it. The API would let the router judge it.
  API markers such as `.tag` are ignored.
* **`.proplist`** returns only the listed fields everywhere; a name the menu does not have is ignored.
* **An unformatted parameter of a `print`** is a filter, through `ExecuteScalar` as through `ExecuteList`, on every
  transport. On the API, parameters that name one of `print`'s own arguments (`count-only`, `detail`, `from`, …) stay arguments.
* **`ExecuteScalar`** reads a value from a `print` row, never with `get`. A `get` with no `value-name` returns the
  whole row as one string, on the API too — use `print` for a record.
* **`unset` and `comment` exist only on menus that declare them** (`/ip firewall filter` has `unset`, `/interface`
  does not) — on the API as well. Check with Tab completion before suspecting the translation.
* **`get` on a missing row, or of a field the row leaves unset,** is not found on every transport: no rows from
  `ExecuteList`, `TikNoSuchItemException` from `ExecuteScalar`. The API answers both with a bare `!done`, so they
  cannot be told apart there.
* **Binary file contents** (`/file` `contents` of an image) do not survive any transport intact; `contents` is for
  text files.

## RouterOS versions the translation absorbs

| RouterOS | What differs | What the translation does | Transports |
|---|---|---|---|
| 6.x | `print` has no `proplist=` | flags read as id lists | CLI |
| before 7.1 | no REST | the open refuses with `TikConnectionProtocolMismatchException` | REST |
| before ~7.10 | dates printed `jul/25/2026 10:24:52` | both forms read; a form every version takes is written | all |
| before 7.13 | no `:serialize` | `as-value`; free-text fields read per row with `get` | CLI |
| before 7.18 | no scriptable `/safe-mode` | a CLI unroll closes the connection; API Safe Mode needs 7.18 | CLI, API |
| before 7.20 | no flags in `print as-value`; lowercase ids | flags read separately; ids upper-cased | CLI |

None of it compares version numbers: each difference is written in a form every version accepts, or recognised from
the router's own answer once per connection. See [RouterOS versions](RouterOS-versions).

## See also

* [Connection types & capabilities](Connection-types-and-capabilities)
* [CLI transports](CLI-transports) · [REST connection](REST-connection) · [WinBox native](WinBox-Native-connection)
* [CLI raw commands](CLI-raw-commands) — sending the console's own syntax, `CreateRawCommand`
* [Communication debugging](Communication-debugging) — the translated wire form
