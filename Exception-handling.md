# Exception handling

Everything the router or the session causes derives from **`TikConnectionException`**, and every transport
raises the same types for the same situation — so a `catch` written against the API works over SSH, REST or WinBox
unchanged. Catch the root for "anything went wrong", a specific type to react to one case.

```cs
try
{
    connection.Save(addressList);
}
catch (TikAlreadyHaveSuchItemException)
{
    // duplicate — update the existing row instead
}
catch (TikCommandException ex)
{
    // the router refused this command
    Console.WriteLine(ex);          // includes the command, its parameters and the response
}
catch (TikConnectionException ex)
{
    // connection, login or transport problem
    Console.WriteLine(ex);
}
```

## Hierarchy

`TikConnectionException` is the root of every tik4net exception: connection, login and command errors all derive
from it.

```
TikConnectionException                          (abstract) any error from a router session
├── TikConnectionNotOpenException               command on a connection that is not open, or was closed under it
├── TikConnectionLoginException                 the router refused the login
│   ├── TikConnectionLoginRefusedException      … in its own words (RouterMessage)
│   └── TikConnectionLoginNoAnswerException     … by answering nothing to the handshake
├── TikConnectionReceiveTimeoutException        no complete answer within ReceiveTimeout
├── TikConnectionResponseIncompleteException    an answer that is, or may be, missing rows
├── TikConnectionSessionClosedException         the session no longer answers; the command did not run
├── TikConnectionSSLErrorException              TLS negotiated, then failed (untrusted certificate, …)
├── TikConnectionHostKeyMismatchException       the router's SSH host key or certificate is not the pinned one
├── TikConnectionProtocolMismatchException      the port does not speak this protocol
├── TikConnectionCapabilityNotSupportedException the transport lacks the feature
├── TikRomonRelayException                      the RoMON agent could not reach the target
├── TikRomonRelayEndedException                 the RoMON relay ended while open
├── TikSentenceException                        a response could not be parsed
├── TikUnknownSentenceTypeException             a sentence type this version does not know
├── WinboxFieldResolutionException              WinBox native could not map a field or decode a value
└── TikCommandException                         (abstract) error tied to one command — has Command
    ├── TikCommandTrapException                 the router refused the command (!trap)
    │   ├── TikNoSuchCommandException           "no such command"
    │   │   └── TikPathNotMappedException       WinBox native could not address the path; nothing was sent
    │   ├── TikNoSuchItemException              "no such item", or a load by id found nothing
    │   └── TikAlreadyHaveSuchItemException     "already have such …"
    ├── TikCommandFatalException                !fatal, or the connection ended under the command
    ├── TikCommandAbortException                the command was aborted or timed out
    ├── TikCommandUnexpectedResponseException   the response had the wrong shape
    │   └── TikAddIdNotReadException            an add ran, but its new .id was not read back
    ├── TikCommandEmptyResponseException        a value was asked of a command that returns none
    ├── TikCommandAmbiguousResultException      one row expected, several found
    └── TikUnknownFieldException                a filter or checked write named a field the menu does not have
```

**A failed open is one of three answers, on every transport:**

* **Nothing answered** — the port refuses the connection, the host is unreachable or the connect times out: the
  `SocketException` itself (`SocketErrorCode`: `ConnectionRefused`, `HostUnreachable`, `TimedOut`, …), not a
  `TikConnectionException`.
* **The router answered and refused you, or answered the login with silence:** `TikConnectionLoginException` and its
  kin (`…RefusedException`, `…NoAnswerException`).
* **Something answered in another protocol** (the plain API on the API-SSL port, or the reverse):
  `TikConnectionProtocolMismatchException` or `TikConnectionSSLErrorException`.

Anything else that stops an open is a `TikConnectionLoginException` wrapping it, so one `catch` per answer covers
every transport.

**A mistake in your own code or configuration** is a standard .NET exception, thrown before anything is sent:
`ArgumentException` (an unreadable connection string or parameter row), `InvalidOperationException` (a setup that
cannot work, such as a MAC-only address on an IP transport, or `TikConnectionType.Ssh` without the `tik4net.ssh`
package), `NotSupportedException` (a verb the transport cannot
perform, such as the help key on a terminal that has none).

**A mapped value the property cannot hold** is the O/R mapper's own check, made when you read it, not an answer
from the router: `TikUnparsedValueException` (see [TikField](TikField#the-three-states)) and
`TikStrictValueException` derive from `InvalidOperationException`.

## Connection level

| Exception | Thrown when | Do |
|---|---|---|
| `TikConnectionNotOpenException` | a command on a closed connection — or one closed by another thread while the command ran | open a new connection. An interrupted **write** may have run — treat it as unknown |
| `TikConnectionLoginException` / `…RefusedException` | wrong credentials, or a user group without the transport's policy; on WinBox and MAC-Telnet only after the login was [retried](WinBox-CLI-connection#the-winbox-channel). | do not retry — fix the credentials or the [policy](Connection-types-and-capabilities#router-side-services-and-policies) |
| `TikConnectionLoginNoAnswerException` | the router opened the session, then answered nothing to the login (rare, MAC-Telnet), or REST's open probe got no answer within `ConnectTimeout` | retry later |
| `TikConnectionReceiveTimeoutException` | no complete answer within `ReceiveTimeout` (30 s); on a console also a reply that never ended, or one cut off because the connection closed (the message then says so, and whether the command was sent at all) | raise `ReceiveTimeout` for slow commands. A timed-out **write** may have run — treat it as unknown. On a console the connection resynchronises, or is closed if it cannot; `PartialResponse` holds what arrived |
| `TikConnectionResponseIncompleteException` | (CLI) a read whose rows do not match the router's count, or a MAC-layer reply of 32 KiB or more delivered across packet loss | **retry the command**; for big tables prefer a transport not on the MAC layer — see [Large reads](MAC-layer-transports#large-reads) |
| `TikConnectionSessionClosedException` | the session stopped answering, and the command **did not run** — MAC-layer session dropped (and not reopened: Safe Mode, a write on WinBox native), or two silent API commands in a row | open a new connection; the command can be retried safely |
| `TikConnectionSSLErrorException` | the certificate is not trusted | see [Certificate validation](API-connection#certificate-validation) |
| `TikConnectionHostKeyMismatchException` | the SSH host key or the TLS certificate is not the one `SshHostKeyFingerprint` / `CertificateFingerprint` pins: it changed, or something else answers in the router's place. Nothing was sent | do not retry; compare `ActualFingerprint` with what the router shows over a path you trust |
| `TikConnectionProtocolMismatchException` | `Api` on the API-SSL port or the reverse; `ApiSsl` with no certificate on the router; `Rest` on a router older than 7.1, or where the port's answer is not JSON | see [API troubleshooting](API-connection#troubleshooting), [REST troubleshooting](REST-connection#troubleshooting) |
| `TikConnectionCapabilityNotSupportedException` | a feature the transport does not declare (`Capability` says which) | check with `Supports` first — see [Capabilities](Connection-types-and-capabilities#checking-capabilities-at-runtime) |
| `TikRomonRelayException`, `TikRomonRelayEndedException` | see [RoMON connection](RoMON-connection#when-it-fails) | |
| `TikSentenceException` | a response could not be parsed (`Sentence` may be `null` on the CLI) | report it |
| `TikUnknownSentenceTypeException` | (API) a new RouterOS sentence type (`SentenceName`, `Words`) | report it |
| `WinboxFieldResolutionException` | see [WinBox native troubleshooting](WinBox-Native-connection#troubleshooting) | |

## Command level

| Exception | Thrown when | Do |
|---|---|---|
| `TikCommandTrapException` | the router refused the command; `Code` / `CodeDescription`, never null: `-1` / `category not provided` when the router named no category. Fallback for every router error without a more specific type. The same types reach `ExecuteListUntilDone` and the error callback of `LoadWithCallback` / `LoadListenWithCallback` | read the message |
| `TikNoSuchCommandException` | the router does not know the command or path (missing package, older RouterOS) | |
| `TikPathNotMappedException` | WinBox native could not address the path — catch it before `TikNoSuchCommandException` if you report missing features | add a `PathAlias`, or use WinBox CLI |
| `TikNoSuchItemException` | the `.id` does not exist, or `LoadById` / `LoadByName` / `get` found nothing | |
| `TikAlreadyHaveSuchItemException` | an add collides with an existing row | |
| `TikCommandFatalException` | `!fatal`, or the connection ended while the command waited; the message says whether the router, your code or the client's reader ended it | the `InnerException` has the cause — on .NET Framework typically a `FileLoadException` for `System.Memory` / `System.Buffers`: add the binding redirects |
| `TikCommandAbortException` | a bounded read was aborted (router `!trap`, lost connection) or timed out | when the router or the connection ended it, the `InnerException` is the cause: the specific trap type, or `TikCommandFatalException`. A timeout has none |
| `TikCommandUnexpectedResponseException` | the response did not have the shape the command requires; `ExecuteScalar()` / `ExecuteScalarOrDefault()` with no field named, on a row with more than one value field | name the field: `ExecuteScalar("name")` |
| `TikAddIdNotReadException` | an add ran, but its `.id` did not come back | **do not retry** — see [below](#an-add-whose-id-was-lost) |
| `TikCommandEmptyResponseException` | `ExecuteScalar()` on a command that succeeded with no value | see [below](#empty-response-vs-no-such-item) |
| `TikCommandAmbiguousResultException` | `LoadSingle`, `ExecuteSingleRow`, … matched several rows | |
| `TikUnknownFieldException` | a filter, or a write with `ValidateWrites`, named a field the menu does not have, or cleared one it cannot (`Use`, `Fields`). **Nothing was sent** | see [RouterOS versions](RouterOS-versions#renamed-fields) |

### An add whose id was lost

`TikAddIdNotReadException` is the one exception that means **the router probably did it**: the row exists, only its
`.id` did not reach you. Retrying makes a second row — look it up by something the add set:

```cs
using tik4net.Objects;
using tik4net.Objects.Interface;

try
{
    connection.Save(eoip);                           // eoip.Name is "t4n-tunnel-1"
}
catch (TikAddIdNotReadException)
{
    var created = connection.LoadList<InterfaceEoip>().SingleOrDefault(i => i.Name == eoip.Name);
}
```

### Empty response vs. "no such item"

An empty answer means two different things, and only the verb tells them apart — identically on every transport:

| Command | An empty answer means | Thrown |
|---|---|---|
| `print`, `get`, `getall` | nothing matched | `TikNoSuchItemException` |
| anything else (`set`, `remove`, `enable`, actions, …) | **success**, with no value | `TikCommandEmptyResponseException` — only if you asked for a value |

Run writes with `ExecuteNonQuery()`, or use `ExecuteScalarOrDefault()` when output is optional.
`TikCommandEmptyResponseException` is not a `TikNoSuchItemException`, so a not-found handler cannot mistake a
successful write for a missing row.

## Notes

* The exceptions are not `[Serializable]`; log them with `ToString()`.
* **A command exception carries the command's parameters**, in its `Message` and in `ToString()`: a failed
  `/ppp/secret/add` shows its `password=…`. Treat a logged exception like a [wire trace](Communication-debugging) —
  review it before you paste it. Only the login password is kept out (`***`).
* Cancelling a `CancellationToken` throws `OperationCanceledException`, never wrapped — see
  [Async and cancellation](Async-and-cancellation).

## See also

* [Communication debugging](Communication-debugging) — what was actually sent and received
* [Connection types & capabilities](Connection-types-and-capabilities)
