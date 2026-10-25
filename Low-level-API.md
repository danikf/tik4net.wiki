# Low-level API

The lowest of tik4net's three API levels: you write the command in the transport's own language, it is
sent unchanged, and you read the router's raw response sentences. Use it to reach something the O/R mapper
and `ITikCommand` cannot express — a scripting construct, or a menu tik4net has no entity for. For
everyday CRUD the [ADO.NET-like API](ADO.NET-like-API) and the
[O/R mapper](High-level-API-with-O-R-mapper) are less work and portable across transports.

```cs
using tik4net;
using tik4net.Api;

var setup = new TikConnectionSetup(HOST, USER, PASS);
using var connection = setup.CreateApiConnection();     // ITikApiConnection

string[] command = new string[] { "/interface/print" };
IEnumerable<ITikSentence> result = connection.CallCommandSync(command);
// returns list of response sentences
```

* `CallCommandSync` is on **`ITikRawSentenceConnection`**, not on plain `ITikConnection`. Get it from a typed
  factory (`CreateApiConnection()` → `ITikApiConnection`, `CreateTelnetConnection()` → `ITikCliConnection`), or
  pattern-match a connection chosen at run time: `if (conn is ITikRawSentenceConnection raw)`.
* API syntax: the [MikroTik API manual](https://help.mikrotik.com/docs/display/ROS/API); to see what goes over
  the wire, [Communication debugging](Communication-debugging). The API is not the console — its syntax differs.

## The low-level API is written in the transport's own language

This level is deliberately **not** transport-portable, and that is what makes it useful: the command you
write is sent unchanged, so anything the router understands is reachable — including scripting and menus
tik4net has no entity for.

* **`Api` / `ApiSsl`** — rows are API sentence words, exactly as on this page.
* **The CLI family** (`Telnet`, `Ssh`, `MacTelnet`, `WinboxCli`, `WinboxCliMac`) — rows are **RouterOS CLI
  text**: `connection.CallCommandSync(":put [/interface print as-value]")`. Several rows are joined with a
  space. Note that RouterOS prints nothing for a bare `print as-value` at a terminal, so wrap a read in
  `:put [ … ]` yourself; output with no record structure comes back as the `ret` word of one `!done`.
  A complete program and the pitfalls are on [CLI raw commands](CLI-raw-commands).
* **`Rest` / `RestSsl`, `WinboxNative` / `WinboxNativeMac`** — not available. Neither has a command
  language a caller could write, so they do not declare `RawCommand` and do not implement
  `ITikRawSentenceConnection`. Neither raw entry point is on `ITikRestConnection` /
  `ITikWinboxNativeConnection`, so writing either is a **compile error**.

The second entry point is `CreateRawCommand(text)`, an extension on the same `ITikRawSentenceConnection`: the same
raw payload (on the API, words separated by `\n`), but handed back as an `ITikCommand`, so `ExecuteList` /
`ExecuteScalar` / `ExecuteNonQuery` work on it. On a connection chosen at run time, one pattern match answers for
both levels, as `Supports(TikConnectionCapability.RawCommand)` does:

```cs
if (connection is ITikRawSentenceConnection raw)
{
    // the text is in this transport's own language: API sentence words on Api / ApiSsl, a CLI line on the CLI family
    ITikCommand command = raw.CreateRawCommand("/system/identity/print");
}
```

If you want one piece of code that
runs everywhere, use [`ITikCommand`](ADO.NET-like-API) or the
[O/R mapper](High-level-API-with-O-R-mapper) instead — those are the portable levels.

## Reading the response

The answer is a list of sentences. Each has a `Words` dictionary, and its type says what it is:

| Sentence | Router word | Meaning | Members |
|---|---|---|---|
| `ITikReSentence` | `!re` | one data row | `GetResponseField(name)` (throws when absent), `TryGetResponseField`, `GetResponseFieldOrDefault(name, null)`, `GetId()` |
| `ITikDoneSentence` | `!done` | the command finished; the last sentence | `GetResponseWord()` / `GetResponseWordOrDefault(null)` — the `=ret=` value, e.g. a new id |
| `ITikTrapSentence` | `!trap` | the command failed | `Message`, `CategoryCode`, `CategoryDescription` |

A row carries only the fields the router sent — an absent optional field is normal. Pass `null` as the default to
`…OrDefault` when "not sent" is the answer you want.

## More complex example of usage
```cs
using tik4net;
using tik4net.Api;
// ...
using var connection = setup.CreateApiConnection();

string[] command = new string[] { "/interface/print" };
IEnumerable<ITikSentence> result = connection.CallCommandSync(command);

foreach(ITikSentence sentence in result)
{
  if (sentence is ITikTrapSentence)
    Console.WriteLine("An error occurred: {0}", ((ITikTrapSentence)sentence).Message);
  else if (sentence is ITikDoneSentence)
    Console.WriteLine("... DONE ..."); // last sentence
  else if (sentence is ITikReSentence)
  {
    foreach(var wordPair in sentence.Words)
    {
       Console.WriteLine("  {0}={1}", wordPair.Key, wordPair.Value);
    }
  }
  else
    throw new NotImplementedException("Unknown sentence type");
}
```
## Asynchronous low-level commands

`CallCommandAsync` is the awaitable form — same rows, same sentences back, plus a `CancellationToken`:

```cs
using tik4net.Api;
using var conn = setup.CreateApiConnection();          // ITikApiConnection

var sentences = await conn.CallCommandAsync(new[] { "/interface/print" }, cancellationToken);
```

What the token can stop depends on the transport — see [Async and cancellation](Async-and-cancellation).
Commands that keep producing rows are on [Monitors and streaming](Monitors-and-streaming).

## See also

* [ADO.NET-like API](ADO.NET-like-API) · [High-level API with O/R mapper](High-level-API-with-O-R-mapper) — the two portable levels above this one
* [Connection types and capabilities](Connection-types-and-capabilities) — which transports declare `RawCommand`
* [Communication debugging](Communication-debugging) — see the sentences on the wire
