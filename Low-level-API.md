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

If you are not sure about API syntax, see [Communication debugging](Communication-debugging)
and the [MikroTik documentation](https://wiki.mikrotik.com/wiki/Manual:API). REMARKS: the **API** is not
the same thing as the **console**.

`CallCommandSync` lives on **`ITikRawSentenceConnection`**, and there is no shim for it on a plain
`ITikConnection` — a call that compiles on all eleven transports and works on six is worse than one the
compiler rejects. Get it either from the transport's own factory, which returns a type that has it
(`setup.CreateApiConnection()` → `ITikApiConnection`, `setup.CreateTelnetConnection()` →
`ITikCliConnection`), or by pattern-matching a connection whose transport was chosen at runtime
(`if (conn is ITikRawSentenceConnection raw)`).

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
  language a caller could write, so they do not declare `RawCommand`. The two entry points fail
  differently: `CallCommandSync` is not on `ITikRestConnection` / `ITikWinboxNativeConnection` at all,
  so writing it is a **compile error**, while `CreateRawCommand` throws
  `TikConnectionCapabilityNotSupportedException` at run time.

Check with `connection.Supports(TikConnectionCapability.RawCommand)` — one flag gates both raw levels.
If you want one piece of code that
runs everywhere, use [`ITikCommand`](ADO.NET-like-API) or the
[O/R mapper](High-level-API-with-O-R-mapper) instead — those are the portable levels.

## Reading the response

A response sentence is an object with a list of response words (like properties of a loaded object). See the `ITikSentence.Words` dictionary.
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
* **GetResponseField** — throws `TikSentenceException` when the router did not send that field
* **TryGetResponseField**
* **GetResponseFieldOrDefault** — returns `defaultValue` instead. **Pass `null` when "the router did
  not send this field" is the answer you want**: the parameter and the return are `string?`, so a
  non-null default gives you back a non-null `string` and only a `null` default can produce `null`.
  A record carries the fields the router actually sent, so an absent optional field is normal, not an
  error.

## ITikDoneSentence 
Corresponds to the **!done** sentence from the MikroTik router. (The last reply for every sentence is the reply that has first word !done.)

It adds two members to the `ITikSentence` base interface, for the `=ret=` word a command may answer with:
* **GetResponseWord** — throws when the router sent no `=ret=`
* **GetResponseWordOrDefault** — takes and returns `string?` on the same rule as
  `GetResponseFieldOrDefault` above

## ITikTrapSentence 
Corresponds to the **!trap** sentence from the MikroTik router. (When an API sentence fails for any reason, a trap is sent in return accompanied by a message attribute and on some occasions a category argument.) Details about the exception are stored in properties:
* **Message**
* **CategoryCode**
* **CategoryDescription**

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

> Porting 3.x code? The 3.x `CallCommandAsync(rows, tag, callback)` was a different thing — it returned a
> `System.Threading.Thread`. See
> [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0#callcommandasync-means-something-else-now).

Two further entry points, depending on what you want:

<!-- no-compile: elided with … -->
```cs
// a command that keeps producing rows (torch, listen, monitor) — the callback form
ITikCommand cmd = connection.CreateCommand("/interface/monitor-traffic", ...);
cmd.ExecuteWithCallback(re => Console.WriteLine(re.Words["rx-bits-per-second"]));
// ... later
cmd.CancelAndJoin();

// a command with one answer — awaited
IList<ITikReSentence> rows = await connection.CreateCommand("/ip/address/print")
    .ExecuteListAsync(cancellationToken);
```

`ExecuteWithCallback` works on every transport that reports
[`Listen`](Connection-types-and-capabilities#capabilities), not on the binary API alone.
The awaitable form is gated on [`AsyncCommands`](ADO.NET-like-API#task-based-commands-executeasync), which
every shipped transport reports.

## See also

* [ADO.NET-like API](ADO.NET-like-API) · [High-level API with O/R mapper](High-level-API-with-O-R-mapper) — the two portable levels above this one
* [Connection types and capabilities](Connection-types-and-capabilities) — which transports declare `RawCommand`
* [Communication debugging](Communication-debugging) — see the sentences on the wire
