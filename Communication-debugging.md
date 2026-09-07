# Communication debugging

Watch what your code and the router are actually saying to each other. There are two levels: the
**protocol words** each command exchanges, and the **raw bytes** underneath them. Reach for this when a
call does something you did not expect and the exception is not enough — a field that arrives empty, a
transport that disagrees with the API baseline, or a terminal that hangs. To run tests with no router at
all, see [Unit testing without a router](Unit-testing-without-a-router) instead.

## Watching the exchange (`OnReadRow` / `OnWriteRow`)

When a debugger is attached the complete communication is written to the Output window —
`ITikConnection.DebugEnabled` defaults to `Debugger.IsAttached`, and `TikConnectionSetup.DebugEnabled`
overrides it.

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

> ⚠️ **On the binary API these carry your login password in clear text.** The API login is an ordinary
> command sentence, so the `=password=…` word goes through `OnWriteRow` — and through `DebugEnabled`'s
> Output-window trace — with the real password in it. That is accepted rather than filtered: these are a
> verbatim view of the wire, which is what makes them useful for a protocol problem, and hiding one word
> would make the view a half-truth without making the credential any less present in the process.
>
> So treat a handler on them as handling secrets: **do not write it to a log file, a crash report or a bug
> tracker unfiltered**, and do not leave `DebugEnabled` on while `Debug` output is routed somewhere
> persistent. The other transports do not reach these events with credentials — the CLI family sends its
> password outside the row path, REST reports method and path only, and native WinBox starts tracing after
> authentication. [`TikWireTrace`](#byteframe-level-wire-tracing-tikwiretrace) is the diagnostic built for
> capture instead: it redacts the credential, and it covers the transports these events do not.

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

---

## Byte/frame-level wire tracing (`TikWireTrace`)

`OnReadRow`/`OnWriteRow` fire at the **word/sentence** abstraction. For the CLI family that word is
already the ANSI-stripped, cleaned command/response text, and for WinBox-native it is the decoded M2
record — so the exact bytes on the wire, the mepty terminal-output *pull* cadence, VT100 negotiation, M2
frame chunking and the prompt/settle/timeout **decisions** are all invisible above that line. When you are
chasing a transport-level hang or desync (not a mis-mapped field), you need the layer underneath.

`tik4net.Diagnostics.TikWireTrace` is a **process-wide, no-op-by-default** wire-trace sink for exactly that.
It costs a single null check while no sink is installed, so the emit points live permanently in the
transports. Install a sink around the code you want to trace:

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
| `value.token`   | notes only — a [value type](Entity-value-types#words-and-the-difference-from-a-gap) read text it could not parse and does not recognise as a RouterOS word. The value is kept verbatim, so nothing breaks; the note is how the gap becomes findable | every transport |

`TikWireDir` is `Send` / `Recv` / `Note` (a `Note` has no payload — e.g. `prompt seen @59ms`,
`settled -> return @225ms`, `TIMEOUT @…`). The sink's `Emit` is called on whatever thread does the I/O
(for WinBox-native that is the multiplexer reader thread), so keep the implementation thread-safe; the
passed buffer is not retained after the call, so copy out (via `TikWireTrace.Escape`) if you need to keep it.
The [MCP server](MCP-server)'s `traceLevel='bytes'` option is just this sink wrapped around one call, with a
`--- WIRE TRACE (bytes) ---` section appended to the response.

## See also

* [Unit testing without a router](Unit-testing-without-a-router) — `TikFakeConnection`, tests with no hardware
* [MCP server](MCP-server) — the same traces from an MCP client, over any transport
* [Command translation on non-API transports](Command-translation-on-non-API-transports) — what the words become on each transport
* [Exception handling](Exception-handling) — when the exception *is* enough
