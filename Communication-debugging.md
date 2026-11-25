# Communication debugging

Watch what your code and the router are actually saying to each other. There are two levels: the
**protocol words** each command exchanges, and the **raw bytes** underneath them. Reach for this when a
call does something you did not expect and the exception is not enough — a field that arrives empty, a
transport that disagrees with the API baseline, or a terminal that hangs. To run tests with no router at
all, see [Unit testing without a router](Unit-testing-without-a-router) instead.

## Watching the exchange (`OnReadRow` / `OnWriteRow`)

When a debugger is attached the complete communication is written through `System.Diagnostics.Trace`, which
shows it in the Output window — `ITikConnection.DebugEnabled` defaults to `Debugger.IsAttached`, and
`TikConnectionSetup.DebugEnabled` (or `debug=true` in a connection string) overrides it. Any `TraceListener` your
application adds receives the same lines. Each line starts with the transport's name and the direction:
`API>> /system/identity/print`, `MAC-Telnet<< …`. The login password of the binary API is written as
`=password=<redacted>`.

To handle the traffic yourself, hook **OnWriteRow** and **OnReadRow** on the **ITikConnection** object.
<!-- no-compile: a handler declaration shown together with the line that hooks it up -->
```cs
        // ....
        connection.OnWriteRow += Connection_OnWriteRow;
        // ....

        private void Connection_OnWriteRow(object sender, TikConnectionCommCallbackEventArgs e)
        {
            Console.WriteLine(e.Word);
        }
```

> ⚠️ **On the binary API these events carry your login password in clear text** — the login is an ordinary
> sentence. Do not write such a trace to a log file, crash report or bug tracker unfiltered. The `DebugEnabled`
> trace and [`TikWireTrace`](#byteframe-level-wire-tracing-tikwiretrace) redact the login credential; neither
> redacts other secrets a command sends (`=secret=`, a pre-shared key), so do not leave `DebugEnabled` on while
> trace output is persisted. The other transports do not pass login credentials through these events.

The same **OnReadRow / OnWriteRow** events back the [MCP server](MCP-server)'s `traceLevel='words'` option
(also reachable as the legacy `includeRawTrace=true`), which renders the raw words for **every** transport
(API words, REST HTTP, CLI text, or WinBox M2). See the [MCP server](MCP-server) page for the per-transport
trace format — it is the easiest way to compare a transport against the API baseline and spot a mis-mapped
field.

## Trying out API syntax

If you are not sure about API syntax and want to test it, use the sample app's `console` command — it
takes raw API words at a prompt and echoes every word in both directions:

```bash
dotnet run --project samples/tik4net.samples -- console --host 192.168.88.1 --user admin
```

See [samples/tik4net.samples](https://github.com/danikf/tik4net/tree/master/samples/tik4net.samples) (it
also has `torch` for a streaming read and `crud` for the O/R mapper, all over any transport via
`--transport`).

Alternatively, the [MCP server](MCP-server) (`Tools/tik4net.mcp`) lets you run any command over any
transport and see the response (and, optionally, the raw protocol trace) from an MCP client such as
Claude Code.

## Byte/frame-level wire tracing (`TikWireTrace`)

`OnReadRow` / `OnWriteRow` show cleaned words. For a transport-level hang or desync you need the layer underneath —
the exact bytes, terminal pulls, frame chunks, and the prompt and timeout decisions. `tik4net.Diagnostics.TikWireTrace`
is a process-wide sink for that, off by default (one null check). Install one around the code you want to trace:

<!-- no-compile: the sink class and the block that installs it, shown as one listing -->
```cs
using tik4net.Diagnostics;

sealed class ConsoleSink : ITikWireTraceSink
{
    public void Emit(string channel, TikWireDir dir, byte[] data, int offset, int count, string note)
    {
        string arrow = dir == TikWireDir.Send ? ">>" : dir == TikWireDir.Recv ? "<<" : "--";
        string body  = TikWireTrace.Escape(data, offset, count);   // printable ASCII + <ESC>/<CR>/<LF>/<XX>
        Console.WriteLine($"{channel} {arrow} {body}{(note is null ? "" : $"  ({note})")}");
    }
}

using (TikWireTrace.Capture(new ConsoleSink()))
{
    using var conn = new TikConnectionSetup(host, user, pass).CreateWinboxCliConnection();
    conn.CallCommandSync(new[] { "/interface/print", "detail" });
}   // sink uninstalled on dispose
```

Channels (the `channel` argument identifies the emit site):

| Channel | Layer | Emitted by |
|---------|-------|------------|
| `wbxcli.mepty`  | WinBox CLI terminal payload (keystrokes, pulls, VT100, prompt/settle notes) | `WinboxCli`/`WinboxCliMac` |
| `wbxtcp.frame`  | WinBox M2 chunked frames (tag `0x06` encrypted / `0x01` raw), emitted once a frame is **complete** | all WinBox transports      |
| `wbxtcp.sock`   | the layer below `wbxtcp.frame`: one note per blocking socket read entered (`read want=N into T/C`) and one `Recv` per read that returned (`got=N`). A trailing note with no `Recv` after it is a reader waiting on a router that sent nothing; a `Recv` short of its `want` is a frame arriving in pieces | WinBox transports over TCP (8291) |
| `telnet.sock`   | raw Telnet socket bytes (pre-IAC-filtering)                                  | `Telnet`                   |
| `mactelnet.udp` | MAC-Telnet UDP packet payloads (by packet type)                             | `MacTelnet`/`WinboxCliMac` (MAC layer) |
| `ssh.pty`       | raw SSH shell-stream bytes, plus prompt-settle / truncation notes            | `Ssh`                      |
| `api.word`      | binary-API word bodies                                                       | `Api`/`ApiSsl`             |
| `wbx.codec`     | notes only — a value the decoder could not read as a number (an enum, a flag set, a reference, an `.id`, a subtype discriminator) and therefore left as raw wire text, or a reference table it could not read | `WinboxNative`/`WinboxNativeMac` |
| `wbx.catalog`   | notes only — `.jg` catalog entries that could not be parsed, and a catalog that ended up empty | all WinBox transports |
| `wbxclimac.session` | notes only — a session that had to be reopened, and undecryptable/malformed M2 frames dropped by the MAC receive path | `WinboxCliMac`/`WinboxNativeMac` |
| `rest.http`     | notes only — an HTTP error body that is not JSON and is therefore reported verbatim | `Rest`/`RestSsl`           |
| `cli.json`      | notes only — the router refused `:serialize to=json`, so this connection falls back to `as-value` (pre-7.13) | all CLI transports |
| `cli.cancel`    | notes only — an in-flight cancel under `TikCancellationMode.AbandonAndClose` closed the connection | all CLI transports |

`TikWireDir` is `Send` / `Recv` / `Note` (a `Note` has no payload — e.g. `prompt seen @59ms`,
`settled -> return @225ms`, `TIMEOUT @…`). The sink's `Emit` is called on whatever thread does the I/O
(for WinBox-native that is the multiplexer reader thread), so keep the implementation thread-safe; the
passed buffer is not retained after the call, so copy out (via `TikWireTrace.Escape`) if you need to keep it.
The [MCP server](MCP-server)'s `traceLevel='bytes'` option is just this sink wrapped around one call, with a
`--- WIRE TRACE (bytes) ---` section appended to the response.

There is one sink per process. Nested captures restore the outer one; captures that overlap on different threads
share it (the latest still open gets the events), so trace one command at a time. Closing a capture always
uninstalls its own sink.

**Review a trace before you paste it.** It leaves out the login credentials and the password words of the binary
API (`=password=`, `=response=`, `=new-password=`, `=confirm-password=`) and the password a terminal transport
types at login. It does not leave out other secrets a command carries — `=secret=`, a pre-shared key, a private
key, a password typed into a terminal command.

## Checking what a load met

What an O/R-mapper read met — values it could not parse, mapped fields no row carried, fields the
router sent that nothing maps — is reported by the mapper itself, on request or for every read.

A load does not fail on a value it could not read. Where your code must not act on such a value, a firewall action
or a queue kind, say so after loading:

```cs
var rules = connection.LoadAll<FirewallMangle>().EnsureAllStrict();      // throws, naming every Unparsed field
var identity = connection.LoadSingle<tik4net.Objects.TikSystem.SystemIdentity>().EnsureStrict();
foreach (var item in identity.GetValueReport())                            // every field: state and raw word
    Console.WriteLine(item);
```

`TikStrictness.Absent` also refuses a field the row did not carry, except the ones you name as allowed to be
missing; `TikStrictness.UnknownListItems` refuses a list holding an item its type cannot hold.

### Every read, without asking

To see drift wherever it happens, not only where you check, attach a sink to the connection. It gets a
`TikEntityReadReport` for every entity read that found something, and nothing for a clean one:

```cs
connection.SetEntityDiagnostics(report => Console.WriteLine(report));
// IpRoute (/ip/route/print, 12 rows): absent from every row: routing-table; unmapped: routing-vrf
```

* `UnparsedFields`: values the property's type could not hold, with the router's word and how many rows had one.
* `FieldsAbsentFromEveryRow`: mapped fields no row carried. A field this version does not have, or has renamed, or
  prints only for some rows and none of these. Fields your own `.proplist` did not ask for are left out.
* `UnmappedFields`: fields the router sent that no property maps. A renamed field appears here under its new name,
  next to the old one in `FieldsAbsentFromEveryRow`. Empty on WinBox native, whose windows carry fields the API never
  prints.

A row delivered by a callback or a listen is reported on its own (`IsComplete` is `false`), so it has no
"absent from every row". The sink runs on the loading thread before the load returns; an exception it throws is
ignored. One sink per connection; `ClearEntityDiagnostics()` removes it.

## See also

* [Unit testing without a router](Unit-testing-without-a-router) — `TikFakeConnection`, tests with no hardware
* [MCP server](MCP-server) — the same traces from an MCP client, over any transport
* [Command translation on non-API transports](Command-translation-on-non-API-transports) — what the words become on each transport
* [Exception handling](Exception-handling) — when the exception *is* enough
