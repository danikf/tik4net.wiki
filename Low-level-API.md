First option is to use low-level API like other mikrotik libraries do. It allows you to send API commands to mikrotik router and read response to these command. If you are not sure about API syntax, see [this wiki page](https://github.com/danikf/tik4net/wiki/Communication-debugging-&-testing) and [mikrotik documentation](https://wiki.mikrotik.com/wiki/Manual:API). REMARKS: **API** is not the same as **console**.

The main entry point is the MikroTik router connection object (**ITikConnection**). An instance of the connection object should be instantiated via a factory (**ConnectionFactory**).

`CallCommandSync` lives on **`ITikRawSentenceConnection`**, and there is no shim for it on a plain
`ITikConnection` — a call that compiles on all eleven transports and works on six is worse than one the
compiler rejects. Get it either from the transport's own factory, which returns a type that has it
(`setup.CreateApiConnection()` → `ITikApiConnection`, `setup.CreateTelnetConnection()` →
`ITikCliConnection`), or by pattern-matching a connection whose transport was chosen at runtime
(`if (conn is ITikRawSentenceConnection raw)`).

> ### The low-level API is written in the transport's own language
>
> This level is deliberately **not** transport-portable, and that is what makes it useful: the command you
> write is sent unchanged, so anything the router understands is reachable — including scripting and menus
> tik4net has no entity for.
>
> * **`Api` / `ApiSsl`** — rows are API sentence words, exactly as on this page.
> * **The CLI family** (`Telnet`, `Ssh`, `MacTelnet`, `WinboxCli`, `WinboxCliMac`) — rows are **RouterOS CLI
>   text**: `connection.CallCommandSync(":put [/interface print as-value]")`. Several rows are joined with a
>   space. Note that RouterOS prints nothing for a bare `print as-value` at a terminal, so wrap a read in
>   `:put [ … ]` yourself; output with no record structure comes back as the `ret` word of one `!done`.
> * **`Rest` / `RestSsl`, `WinboxNative` / `WinboxNativeMac`** — not available. Neither has a command
>   language a caller could write, so they do not declare `RawCommand`, and the call
>   throws `TikConnectionCapabilityNotSupportedException`.
>
> Check with `connection.Supports(TikConnectionCapability.RawCommand)` — one flag gates both raw levels
> (`RawSentences` is an obsolete alias of it). If you want one piece of code that
> runs everywhere, use [`ITikCommand`](ADO.NET-like-API) or the
> [O/R mapper](High-level-API-with-O-R-mapper) instead — those are the portable levels.

```cs
using tik4net;
// ...
connection = ConnectionFactory.OpenConnection(TikConnectionType.Api, HOST, USER, PASS);
string[] command = new string[] { "/interface/print" };
IEnumerable<ITikSentence> result = connection.CallCommandSync(command);
// returns list of response sentences
```
Response sentence is object with list of response words (like properties of loaded object). See ITikSentence.Words dictionary.
```cs
// for example how to load sentences see example above
foreach (var resultItem in result)
  Console.WriteLine(resultItem.Words["name"]);
```

There are three types of response sentences:
* **ITikReSentence** - response sentence from mikrotik router with **!re** data.  It is data sentence (typically when list of entities is requested).
* **ITikDoneSentence** - response sentence from mikrotik router with **!done** status. It is last sentence from sucessfull operation.
* **ITikTrapSentence** - response sentence from mikrotik router with **!trap** status.  This sentence is returned when any error occurs.

NOTE: See [mikrotik wiki](http://wiki.mikrotik.com/wiki/Manual:API) for details about response sentences.

## ITikReSentence
Corresponds to **!re** sentences from the MikroTik router (data replies begin with !re). 
Main methods to read response fields (object properties):
* **GetResponseField**
* **TryGetResponseField**
* **GetResponseFieldOrDefault**

## ITikDoneSentence 
Corresponds to the **!done** sentence from the MikroTik router. (The last reply for every sentence is the reply that has first word !done.)

This sentence is just trivial ancestor of ITikSentence base interface.

## ITikTrapSentence 
Corresponds to the **!trap** sentence from the MikroTik router. (When an API sentence fails for any reason, a trap is sent in return accompanied by a message attribute and on some occasions a category argument.) Details about the exception are stored in properties:
* **Message**
* **CategoryCode**
* **CategoryDescription**

## More complex example of usage
```cs
using tik4net;
// ...
connection = ConnectionFactory.OpenConnection(TikConnectionType.Api, HOST, USER, PASS);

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

**`CallCommandAsync` is the awaitable form of the call on this page** — same rows, same
connection-specific format, same sentences back, plus a `CancellationToken`:

```cs
using tik4net.Api;
using var conn = setup.CreateApiConnection();          // ITikApiConnection

var sentences = await conn.CallCommandAsync(new[] { "/interface/print" }, ct);
```

On the CLI transports the asynchronous form is the implementation and the synchronous one blocks on it, so
the two cannot disagree about what they send. What the token means depends on the transport, and it is the
same contract the `Execute*Async` command surface has: on the binary API cancelling sends `/cancel tag=N`
and the connection stays usable; on a terminal it is honoured before dispatch and deferred to the next safe
point after it, because an abandoned read would leave output for the next command to misparse.

The 3.x `connection.CallCommandAsync(rows, tag, callback)` — which returned a `System.Threading.Thread` —
is a different thing and is gone; no `Thread` appears in any public tik4net signature. See
[Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0#callcommandasync-is-gone) if you are porting code
that used it.

Two further entry points, depending on what you want:

```cs
// a command that keeps producing rows (torch, listen, monitor) — the callback form
ITikCommand cmd = connection.CreateCommand("/interface/monitor-traffic", ...);
cmd.ExecuteAsync(re => Console.WriteLine(re.Words["rx-bits-per-second"]));
// ... later
cmd.CancelAndJoin();

// a command with one answer — awaited
IList<ITikReSentence> rows = await connection.CreateCommand("/ip/address/print")
    .ExecuteListAsync(cancellationToken);
```

`ExecuteAsync` works on every transport that reports
[`Listen`](Connection-types-and-capabilities#capabilities), not on the binary API alone.
The awaitable form is gated on [`AsyncCommands`](ADO.NET-like-API#task-based-commands-executeasync), which
every shipped transport reports.

`CallCommandSync` is **not** deprecated — a raw sentence exchange has no replacement and is still the right
tool when you need one.
