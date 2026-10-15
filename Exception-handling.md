# Exception handling

All exceptions raised by a mikrotik session derive from a single abstract root, **`TikConnectionException`**. Catching that one type lets you handle *anything* the library throws while talking to a router; more specific `catch` clauses let you react to individual failure modes.

```cs
try
{
    connection.Save(addressList);
}
catch (TikAlreadyHaveSuchItemException)
{
    // duplicate – ignore / update instead
}
catch (TikCommandException ex)
{
    // any other command-level error returned by the router
    Console.WriteLine(ex);
}
catch (TikConnectionException ex)
{
    // connection / login / transport-level error
    Console.WriteLine(ex);
}
```

All transports (`Api`, `Rest`, `Telnet`/`Ssh` CLI, `WinboxCli`, `WinboxNative`, …) translate their internal/protocol-specific errors into this **same** set of public exception types, so error handling code is identical regardless of which transport a connection uses.

## Hierarchy

```
System.Exception
└── TikConnectionException                          (abstract) — root: any exception from a mikrotik session
    ├── TikConnectionNotOpenException               command issued on a connection that is not open
    ├── TikConnectionLoginException                 login failed (invalid credentials / auth error)
    │   ├── TikConnectionLoginRefusedException      the router refused the login in its own words
    │   └── TikConnectionLoginNoAnswerException     the router opened the session and then said nothing
    ├── TikConnectionReceiveTimeoutException        no (or only a partial) response within ReceiveTimeout
    ├── TikConnectionResponseIncompleteException    a whole-looking response that is, or may be, missing rows
    ├── TikConnectionSessionClosedException         the session no longer answers; the command did not run
    ├── TikConnectionSSLErrorException              API-SSL not properly configured on the router
    ├── TikConnectionProtocolMismatchException      the peer on that port does not speak this protocol
    ├── TikConnectionCapabilityNotSupportedException feature used on a transport that lacks the capability
    ├── TikRomonRelayException                      logged in to the RoMON agent, could not continue into the target
    ├── TikRomonRelayEndedException                 the RoMON relay ended while the connection was open
    ├── TikSentenceException                        response sentence is not in the expected format
    ├── TikUnknownSentenceTypeException             router sent a sentence type this version does not know
    ├── WinboxFieldResolutionException              WinBox-native field name cannot be mapped to an M2 key
    └── TikCommandException                         (abstract) — error tied to a specific command
        ├── TikCommandTrapException                 router returned an error (!trap) — generic router refusal
        │   ├── TikNoSuchCommandException           invalid command / syntax ("no such command")
        │   │   └── TikPathNotMappedException       WE could not address the path — the router was never asked
        │   ├── TikNoSuchItemException              item with the given id was not found ("no such item")
        │   └── TikAlreadyHaveSuchItemException     duplicate ("already have such …")
        ├── TikCommandFatalException                !fatal, or the connection ended under the command
        ├── TikCommandAbortException                command was aborted / timed out
        ├── TikCommandUnexpectedResponseException   response shape/framing was not what the command expected
        │   └── TikAddIdNotReadException            an add reached the router but its new .id was not read back
        ├── TikCommandEmptyResponseException        a value was asked of a command that returns nothing
        ├── TikCommandAmbiguousResultException      exactly one item expected but more than one was returned
        └── TikUnknownFieldException                a filter or a checked write named a field the menu does not have (or cannot clear)
```

### Nothing answered: `SocketException`

A connection that never reaches the router is not a `TikConnectionException`. When `Open` finds nothing to talk
to — the port refuses the connection (the service is disabled, or it listens elsewhere), the host is unreachable
or does not resolve, or the TCP connect does not complete within `ConnectTimeout` — the TCP transports (`Api`,
`ApiSsl`, `Telnet`, `Ssh`, `WinboxCli`, `WinboxNative`) throw the `System.Net.Sockets.SocketException` itself.
`SocketErrorCode` says which: `ConnectionRefused`, `HostUnreachable`, `HostNotFound`, `TimedOut`. Through a
[RoMON agent](RoMON-connection) the same holds for the agent's port. `Rest`/`RestSsl` report it as an
`IOException` whose message starts with `REST connection failed` (or says the open probe timed out), with the
HTTP stack's exception inside.

`TikConnectionLoginException` is kept for a router that **answered** and refused you, so a `catch` for it never
has to ask whether the credentials or the network were at fault.

## When each is thrown

### Connection / session level — `TikConnectionException` (direct subclasses)

| Exception | Thrown when |
|---|---|
| **`TikConnectionNotOpenException`** | A command is executed before `Open()` (or after the connection was closed) — and also when a `Close()`/`Dispose()` on **another thread** pulls the channel out from under a command that was already running. `Close` does not wait for a running command, on purpose: closing is how you escape a stuck one. The socket exception that produced is kept as `InnerException`, and the message says out loud that **whether the router executed the command is not known** — the bytes may have arrived before the socket went. Do not treat an interrupted write as failed. |
| **`TikConnectionLoginException`** | Authentication fails — wrong user/password, or the router rejects the login handshake. The original cause is wrapped as `InnerException`. On the WinBox transports **and MAC-Telnet** it is thrown only after the login has been [retried](WinBox-CLI-connection#transient-login-refusals-are-retried-automatically), because RouterOS refuses a small share of *valid* logins. |
| **`TikConnectionLoginRefusedException`** | The router refused the login **in its own words**, and went on refusing it. Subclass of `TikConnectionLoginException`, so code catching that is unaffected. `RouterMessage` carries the router’s verbatim text (e.g. `invalid user name or password (6)` over WinBox, `Login failed, incorrect username or password` over MAC-Telnet) and `Transport` says which login it was. **Do not retry on it:** it is raised only *after* the connection has already retried a bounded number of times, so a refusal that reaches you is the one that did not clear — treat it as a credential failure. |
| **`TikConnectionLoginNoAnswerException`** | The router opened the session and then answered **nothing** to a correctly-formed login handshake. Not a refusal — there is no router text to quote — and not a reachability problem either: it is raised only once the router has acknowledged the session, so it is demonstrably answering. `WaitDescription` says what the session had done by then (whether the handshake packet was ever taken, how many resends went into it, which packet types arrived) and `Transport` says which login it was. Retried the same bounded number of times as a refusal, so one that reaches you is the one that did not clear. Seen on MAC-Telnet roughly once in a few hundred logins. |
| **`TikConnectionReceiveTimeoutException`** | The router did not finish answering within `ReceiveTimeout` (default 30 s). On the terminal transports this also covers a **partial** response — one that arrived but never ended at a shell prompt — because returning half an answer as if it were whole is worse than failing: a truncated table is indistinguishable from a short one. The incomplete text is kept on `PartialResponse`, and `Timeout` reports the timeout that elapsed. Raise `ReceiveTimeout` for genuinely slow commands. On a terminal transport the connection brings itself back in step before the exception reaches you — Ctrl-C stops the command and a marker the router prints proves the next read starts at its own prompt — so it stays open and the next command reads its own answer; it is closed only when that fails. The timed-out command itself may have run in part. On the **binary API** the message additionally reports what the socket had been doing: how many bytes and complete sentences the connection has received, and how long ago each of those last happened. Read the two ages together, because they name three different faults that want opposite fixes — both as old as the timeout means nothing arrived at all — which is not the same as the router having sent nothing, and the router's own `/ip/firewall/connection` row for this session settles which, by counting the bytes it believes it sent back; a recent last byte with an old last sentence means a reply is still being delivered, so raise `ReceiveTimeout`; both recent means the connection is busy and this command’s `.tag` is the one not being served. It also reports how many bytes are sitting **unread in the socket buffer** — those three counts are ours, this one is the operating system’s, and it is the only one that can say the router did answer and the client failed to collect it. A sentence reaches a caller only once it is *whole*, so without those counters a router that went quiet and one still sending an enormous row read identically. The timeout bounds **one command waiting for its answer**, not the connection itself: an idle connection with nothing in flight never trips it, and on the binary API each caller's budget runs from its own dispatch, so concurrent commands do not spend each other's. |
| **`TikConnectionResponseIncompleteException`** | (CLI transports) Raised in two situations, and the answer to both is to **retry the command**. **A read whose rows disagree with the router's own count of them:** every read over a CLI transport ends with the router's count of what it sent — a window of a [paged read](MAC-Telnet-connection#large-reads-are-split-into-slices-and-why-they-have-to-be) with the rows it holds, any other read with its record count — and the rows read back must match it. When they do not, or the count never arrived, rows were lost on the way and the read is refused. This check is exact; `LostDatagrams` is `0` and the message names the read and both counts. **A MAC-layer response to any other command, delivered across datagram loss:** the response arrived whole — it ends at a real shell prompt and its byte counter is unbroken — but datagrams were lost while it was being delivered, and it therefore **cannot be trusted to be complete**. The reason is a RouterOS behaviour rather than a client fault: when the client holds its acknowledgement back so a lost datagram is resent, the router answers the backlog replay by discarding a run of its own terminal output and carrying on with an unbroken counter. One measured read of a 1672-row table came back with 413 rows, contiguous by counter, spliced mid-record where the skip happened — so the loss is undetectable from the response, and the packet loss that causes it is the only signal there is. Two things must be true before it is raised: a gap must be **wider than one datagram** (a smaller one is ordinary loss the router refills exactly), and there must be **more than one** of them (a single wide gap is recovered by one retransmit; a sustained run is the state in which the router starts discarding output). `LostDatagrams` says how many such gaps there were and `PartialResponse` carries the text that did arrive — for diagnosis, never as a result. **Retry the command:** the loss is transient and a read that completes without it is exact. Both conditions are empirical thresholds, so a large-but-intact response is occasionally refused too — retrying is the answer either way. For a table this large, prefer a transport that is not on the MAC layer — see [MAC-Telnet connection](MAC-Telnet-connection). A polled monitor or listen (torch, `monitor-traffic`, a listen on a CLI transport) does the retrying itself: a poll refused this way is skipped, since the next poll reads a whole new snapshot, and the refusal reaches the error callback only when three polls in a row are refused. |
| **`TikConnectionSessionClosedException`** | The router's session is no longer usable while the connection object is still open, and the command **did not run**. Two different situations reach it. **The MAC-layer transports** raise it when the router closed the session — [MAC-Telnet](MAC-Telnet-connection#idle-sessions-and-automatic-reconnect), [WinBox CLI over MAC](WinBox-CLI-MAC-connection#dropped-sessions-and-automatic-reconnect) and [WinBox Native over MAC](WinBox-Native-MAC-connection#dropped-sessions-and-automatic-reconnect). The clearest case is the idle logout: RouterOS logs an idle console out after roughly 30 seconds (its own log records it as a normal logout), without closing the UDP socket and without sending an error, so the session just goes quiet. The transport re-opens the session and retries the command by itself, so you will normally never see this — it is thrown when that retry also failed, when [Safe Mode](Safe-Mode) is held, where reconnecting is deliberately not allowed (a new session would neither hold Safe Mode nor let you notice that the old one rolled back), or when the command was not one that may be replayed: WinBox Native over MAC re-runs a read and never a write. There it is only raised when the router never acknowledged the command's bytes, which is what makes "did not run" a statement of fact rather than a guess. **On the binary API** it means something narrower and is not retried for you: the session has answered **nothing at all** to two commands in a row, so the third is refused instead of sent. The socket is still open and RouterOS still executes whatever it receives — it is the replies that are not arriving — so sending would risk a write that ran and could not be confirmed, and would cost another full `ReceiveTimeout` to learn nothing; refusing is what makes "did not run" a fact here too, because the command was never written. The message carries the reader's byte and sentence counters, so it says whether anything arrived and when. Note what it does **not** claim: not that the router stopped sending. That takes the router's own view — the `/ip/firewall/connection` row for the session's `address:port` (which the message names) counts the bytes the router believes it sent in the reply direction, and it has been seen exceeding what reached the client. Recover by opening a new connection: a fresh session to the same router is unaffected, and `Close()` on the old one skips the `/quit` a dead session would not answer either. Do not confuse it with a **partial** read, which stays `TikConnectionReceiveTimeoutException` — a single silent command is not enough to reach this exception, since a `Listen`/monitor command that receives nothing yet looks identical. |
| **`TikConnectionSSLErrorException`** | The TLS handshake fails because API-SSL is not correctly set up on the router. See [SSL connection](SSL-connection). Raised from `Open` and `OpenAsync` alike — they are one implementation of the connect sequence, so a misconfigured router surfaces the same exception either way rather than a bare `AuthenticationException` on one of them. |
| **`TikConnectionProtocolMismatchException`** | The peer on the other end is not speaking the protocol this connection speaks — the plain `Api` transport pointed at the API-SSL port, or `ApiSsl` pointed at the plain API port. Both mistakes look identical on the wire (the handshake simply never completes), so the message names the port that was used and what normally listens there; `Port` and `TlsAttempted` carry the same facts for code. **Deliberately not a `TikConnectionSSLErrorException`:** that one means TLS was negotiated and went wrong, this one means there is no TLS on that port at all, and the two need opposite fixes. A port with nothing listening raises `SocketException` instead, and a router that answers and *refuses* you raises `TikConnectionLoginException` — reaching this exception means the exchange never got that far. A router that **resets** the connection during the login is a different case: RouterOS does that now and then under load, so `TikConnectionSetup.Create`/`CreateAsync` open again on a new connection, up to three attempts in all, and raise this exception only when every attempt was reset. An orderly hang-up is never retried. |
| **`TikConnectionCapabilityNotSupportedException`** | A feature is used on a transport that does not advertise the required [`TikConnectionCapability`](Connection-types-and-capabilities) (e.g. Safe Mode, streaming, listen, tagging, raw commands on a CLI transport). The unsupported `Capability` is exposed on the exception. Check support up front with `connection.Supports(...)`. |
| **`TikRomonRelayException`** | ([RoMON](RoMON-connection)) The agent accepted the login but the connection could not continue into the target. `Reason` says which step failed: target unreachable, RoMON off on the agent, the target refused the login, and so on. Not a `TikConnectionLoginException`; a failed login to the agent itself is. |
| **`TikRomonRelayEndedException`** | ([RoMON](RoMON-connection)) The relay ended under an open connection: the target rebooted, logged the session out or left the overlay. The connection is closed. `CommandMayHaveRun` says whether the command in flight had been sent. |
| **`TikSentenceException`** | A sentence received from the router cannot be parsed or is missing an expected word/field. Usually indicates a protocol mismatch or a malformed response. **`Sentence` is nullable**: the binary API always has a parsed sentence to attach, but the CLI transports parse the router's raw `as-value`/JSON output, where a failure is a failure to build a sentence at all — check it before dereferencing. |
| **`TikUnknownSentenceTypeException`** | The router answered with a sentence type this version of tik4net does not know — anything other than `!re`, `!done`, `!trap`, `!fatal` or `!empty`. This is a **forward-compatibility** signal rather than a bug in your code: RouterOS has added a sentence type before (`!empty` arrived in 7.18) and can do so again, and a client written before the addition has no way to know what it means. `SentenceName` is what the router sent and `Words` is what it carried, so the new type can be reported without having to reproduce it. Binary API only — the other transports do not use sentence framing. |
| **`WinboxFieldResolutionException`** | (WinBox-native only) An API field name cannot be unambiguously mapped to an M2 key — or a value the **router sent** cannot be decoded as the type the catalog says the field has, on a field where every fallback would be a legal-looking answer (an address would become `0.0.0.0`, a netmask prefix `/0`). The message explains how to recover (session override or use a `WinboxCli` connection); see [WinBox native](WinBox-Native-connection#when-the-mapping-cant-be-resolved). |

### Command level — `TikCommandException`

`TikCommandException` is the abstract base for everything that goes wrong while running a specific command. It exposes the offending **`Command`** and overrides `ToString()` to include the command text, parameters and response.

| Exception | Thrown when |
|---|---|
| **`TikCommandTrapException`** | The router answered with an error sentence (`!trap`). This is the generic "router refused the command" type and carries `Code` / `CodeDescription`. It is also the **fallback** for any router-reported error that does not match a more specific subtype, across all transports. |
| **`TikNoSuchCommandException`** | The command path/syntax is invalid (`"no such command"`) — the **router** refused it. |
| **`TikPathNotMappedException`** | The **client** could not address the path on this transport, so nothing was sent. Today only WinBox-native, which needs a path → M2 handler mapping (see [WinBox-Native-connection](WinBox-Native-connection)). It carries `ApiPath` and derives from `TikNoSuchCommandException`, so existing handling keeps working — but catch it *first* if your code reports "this router does not have that feature", because the same path normally works over API and CLI. |
| **`TikNoSuchItemException`** | An operation targets an id that does not exist (`"no such item"`), or `LoadSingle`/`LoadById` finds nothing. |
| **`TikAlreadyHaveSuchItemException`** | An insert collides with an existing record (`"already have such address"`, `"already have device with such name"`, …). |
| **`TikCommandFatalException`** | The router returned a fatal error (`!fatal`), e.g. the session was torn down — or, on the binary API, the connection ended while the command was waiting for its answer. The message says which of three things ended it: `connection lost: …` for the router or the network, *connection closed by the client* when your own code closed it, or *the connection's reader failed on this machine* for an exception on the client's reader thread. The last one is a fault in your process, not on the router — the classic case is an assembly that fails to bind on .NET Framework (`FileLoadException` for `System.Buffers`, `System.Memory` and similar: add the binding redirects). **The original exception is the `InnerException`**, and it carries the details that diagnose it. |
| **`TikCommandAbortException`** | The command was aborted (cancelled) or did not finish within the configured timeout. |
| **`TikCommandUnexpectedResponseException`** | The response did not have the shape the command required (e.g. a single row was expected but several were returned at the protocol level, or framing was wrong). This is a *protocol-shape* error, distinct from a router-reported `!trap`. |
| **`TikAddIdNotReadException`** | An `add` reached the router but no `.id` came back. **The row has very likely been created** — the router did not refuse anything, it answered and the answer had no id in it. See [below](#an-add-whose-id-was-lost). |
| **`TikCommandEmptyResponseException`** | `ExecuteScalar()` was called on a command that **succeeded and has no return value** — see [below](#empty-response-vs-no-such-item). Not a router error: the command applied. Use `ExecuteNonQuery()`, or `ExecuteScalarOrDefault()` when the output is optional. |
| **`TikCommandAmbiguousResultException`** | A single-result API (`LoadSingle`, `ExecuteSingleRow`, …) matched more than one item. The count is included in the message. |
| **`TikUnknownFieldException`** | A read's filter named a field the menu does not have (`Use` = `Filter`), or a write with [`ValidateWrites`](RouterOS-versions#asking-the-router-what-a-menu-takes) on named one the router takes under none of its names (`Use` = `Write`), or cleared one the router can set but not unset, such as a firewall rule's `action` (`Use` = `Unset`). `Fields` lists them. **Nothing was sent.** The library asks the router which fields a menu has before the first filtered read of it; where the router cannot say (RouterOS 6 over the API, a menu without `get`) the filter is sent unchecked. |

### An `add` whose id was lost

`TikAddIdNotReadException` is the one exception on this page that means **the router probably did the
thing**. It occurs only on the CLI transports (Telnet, SSH, MAC-Telnet, WinBox CLI and WinBox CLI over
MAC), and it comes from how a terminal answers: an unframed byte stream terminated by a prompt going
quiet. A reply that arrives after the read has settled is not late — it is gone. The row it named is on
the router, with nothing referring to it.

So do **not** retry the add: that makes a second row. Look the row up by a field the add set — a name or a
comment you chose:

```cs
try
{
    connection.Save(eoip);                       // eoip.Name is "t4n-tunnel-1"
}
catch (TikAddIdNotReadException)
{
    // The add landed; only the id did not come back. Find it by what we set.
    var created = connection.LoadList<InterfaceEoip>()
                            .SingleOrDefault(i => i.Name == eoip.Name);
    if (created != null)
        connection.Delete(created);              // …or keep it, having recovered the id
}
```

The message carries what the router actually said, because "nothing arrived" and "something arrived that
was not an id" are different diagnoses. An add the router **refused** is not this exception — a recognised
router error surfaces as itself (`TikCommandTrapException` and its subtypes), so `catch` order does not
matter here.

Earlier versions returned the missing id as an empty string, and the row then outlived the code that made
it: nothing had an id to delete with. If you have such a router, the leftovers are identifiable by
whatever naming convention your own code used.

### Empty response vs. "no such item"

A router that returns nothing is saying one of two completely different things, and the response
alone cannot tell them apart:

| The command | An empty answer means | tik4net throws |
|---|---|---|
| `print` / `get` / `getall` | nothing matched the filter | `TikNoSuchItemException` |
| anything else (`set`, `unset`, `remove`, `enable`, `disable`, `comment`, `move`, actions, …) | the command **succeeded**; it simply has no return value | `TikCommandEmptyResponseException` |

The shape is identical on the wire — a bare `!done` with no `=ret=` on the binary API, empty output on
the terminal transports — so only the **verb** distinguishes them, and tik4net decides on the verb
identically on every transport.

`TikCommandEmptyResponseException` deliberately does **not** derive from `TikNoSuchItemException`, so a
`catch (TikNoSuchItemException)` cannot mistake a successful write for a missing record. See [Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0#executescalar-on-a-command-that-returns-nothing).

## Transport translation (internal exceptions)

Two exceptions never reach your code — they are internal transport details that are caught and re-thrown as one of the public types above:

- **`TikEofException`** (private, `: IOException`) — the API socket reported end-of-stream mid-read; translated to a `!fatal` / `TikCommandFatalException`.
- **`WinboxM2OperationException`** (internal) — a WinBox-native M2 CRUD call returned a non-zero status. It carries the numeric M2 error code and the router's error string, and `WinboxNativeConnection.TranslateM2Error` maps it to the matching public type:
  - `already exists` → `TikAlreadyHaveSuchItemException`
  - `object nonexistent` / `no such` → `TikNoSuchItemException`
  - anything else → `TikCommandTrapException` (generic router error, same as the API/CLI/REST fallback)

This translation is what guarantees that error-handling code written against the public hierarchy behaves identically on every transport.

## Notes

- The library does **not** implement `[Serializable]` / `ISerializable` on its exception types. The targets (`netstandard2.0`/`2.1`) and modern .NET no longer use `BinaryFormatter`, and several exceptions carry non-serializable members (`ITikCommand`, `ITikSentence`). Use `ToString()` (or your logging framework) to capture full detail.
- `TikCommandException.ToString()` is null-safe with respect to its `Command`.
