First option is to use low-level API like other mikrotik libraries do. It allows you to send API commands to mikrotik router and read response to these command. If you are not sure about API syntax, see [this wiki page](https://github.com/danikf/tik4net/wiki/Communication-debugging-&-testing) and [mikrotik documentation](https://wiki.mikrotik.com/wiki/Manual:API). REMARKS: **API** is not the same as **console**.

The main entry point is the MikroTik router connection object (**ITikConnection**). An instance of the connection object should be instantiated via a factory (**ConnectionFactory**).

`CallCommandSync` itself lives on **`ITikRawSentenceConnection`**, which every shipped transport
implements; `connection.CallCommandSync(...)` on a plain `ITikConnection` keeps compiling via an
extension method that casts for you and throws `TikConnectionCapabilityNotSupportedException` if the
connection does not implement the interface (`connection.AsRawSentenceConnection()` does the same cast
explicitly).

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
## `CallCommandAsync` is gone

The low-level asynchronous entry point — `connection.CallCommandAsync(rows, tag, callback)` — is
**removed as of 4.0**. It handed back a `System.Threading.Thread`, which a caller could neither await,
nor cancel meaningfully, nor observe a failure on; the only way to stop it was to know the `tag` you
passed in and call `CancelAsyncCommand` with it. No `Thread` appears in any public tik4net signature now.

Two replacements, depending on what you want:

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

`ExecuteAsync` is exactly what `CallCommandAsync` was being used to build, and it works on every transport
that reports [`Listen`](Connection-types-and-capabilities#capabilities) rather than on the binary API alone.
The awaitable form is gated on [`AsyncCommands`](ADO.NET-like-API#task-based-commands-executeasync), which
every shipped transport reports.

`CallCommandSync` is **not** deprecated — a raw sentence exchange has no replacement and is still the right
tool when you need one.
