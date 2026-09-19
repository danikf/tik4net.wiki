# REST Connection

> 🆕 **New in 4.0** — this transport did not exist in 3.x. It shares the whole `ITikConnection` surface and the O/R mapper with the binary API, so switching to it is one `TikConnectionType` value. See [Connection types & capabilities](Connection-types-and-capabilities) for what it can and cannot do.

REST (`TikConnectionType.Rest` / `TikConnectionType.RestSsl`) talks to the RouterOS **HTTP REST API**
(`http://<host>/rest` on port 80, or `https://<host>/rest` on port 443). It is handy when only the web
service is reachable, or when you already front the router with an HTTPS reverse proxy.

Each call is an **independent, stateless HTTP request** (HTTP Basic auth, JSON bodies/replies). The library
maps the normal CRUD operations — `LoadAll` / `LoadList` / `Save` / `Delete` — onto `GET` / `PUT` / `PATCH`
/ `DELETE` against `/rest/<path>`, so the O/R mapper and the [ADO.NET-like API](ADO.NET-like-API) work
unchanged.

> Saving a **singleton** (`IsSingleton` entity — `/system/identity`, `/ip/dns`, `/snmp`, …) is the one
> exception to that mapping: it goes out as `POST /rest/<path>/set`, because `PATCH` addresses a record by
> `.id` and a singleton has none. RouterOS answers `PATCH /rest/system/identity` with
> *400 missing or invalid resource identifier*.

> ℹ️ **Requires RouterOS 7.1+.** The REST API does not exist on RouterOS 6.x — use the binary
> [API](SSL-connection) there.

## Router prerequisites

Enable the `www` (HTTP) or `www-ssl` (HTTPS) service:

```
# plain HTTP (port 80) — Rest
/ip/service set www disabled=no

# HTTPS (port 443) — RestSsl; needs a certificate assigned
/ip/service set www-ssl disabled=no certificate=<your-cert>
```

For `RestSsl`, see [SSL connection](SSL-connection#mikrotik-setup) for creating a self-signed certificate on
the router (the same certificate plumbing applies to `www-ssl`).

## The type you get: `ITikRestConnection`

`setup.CreateRestConnection()` returns **`ITikRestConnection`**, one of the [typed connection interfaces](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first) — so what
this transport can do is answered by the compiler rather than by a runtime check.

```cs
using tik4net;
using tik4net.Rest;

using ITikRestConnection connection = new TikConnectionSetup(HOST, USER, PASS).CreateRestConnection();
```

It is composed of `ITikConnection`, `ITikConnectionCapabilities` and `ITikTlsConnection`. **The thinness is the information:** REST is stateless, so there is no session to bind Safe Mode to, and it has a request shape rather than a command language — so `ITikSafeModeConnection` and `ITikRawSentenceConnection` are absent here rather than present and throwing.

## Basic usage

```cs
using tik4net;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

// plain HTTP (port 80)
using (var conn = setup.Create(TikConnectionType.Rest))
{
    var ifaces = conn.LoadAll<tik4net.Objects.Interface.Interface>().ToList();
    Console.WriteLine($"Found {ifaces.Count} interfaces");
}

// HTTPS (port 443)
using (var conn = setup.Create(TikConnectionType.RestSsl))
{
    // ...
}
```

REST is built in — no `Register()` call is needed for it (unlike the satellite
[SSH](SSH-connection) package), and the same is true through `ConnectionFactory`.

## The REST-typed factories

```cs
using (var conn = setup.CreateRestConnection())        // HTTP
{
    var identity = conn.CreateCommand("/system/identity/print").ExecuteScalar();
    Console.WriteLine(identity);
}

// HTTPS; AllowInvalidCertificate controls whether self-signed certs are accepted
var sslSetup = new TikConnectionSetup("192.168.88.1", "admin", "") { AllowInvalidCertificate = true };
using (var conn = sslSetup.CreateRestSslConnection())
{
    // ...
}

// async
using (var conn = await setup.CreateRestConnectionAsync())
{
    // ...
}
```

> By default, since 4.0, the HTTPS connection **does** verify the certificate chain against the OS trust
> store — a self-signed certificate (the RouterOS norm) is rejected unless you opt out. Set
> `AllowInvalidCertificate = true`, as above, to accept any server certificate instead; that trades the
> man-in-the-middle protection away in exchange for not needing a trusted certificate.

### Certificate validation

`AllowInvalidCertificate` and its sibling `CertificateValidationCallback` work the same way for
`RestSsl` as they do for the binary API's `ApiSsl` transport — see
[SSL connection: Certificate validation](SSL-connection#certificate-validation) for the full
precedence rules (callback wins if set, else `AllowInvalidCertificate`, else strict OS validation)
and a pinning example. Both properties are read by `CreateRestSslConnection()` /
`CreateRestSslConnectionAsync()`.

`RestConnection` is only constructible through `TikConnectionSetup` (or `ConnectionFactory`) — set the
two knobs on the setup instance before calling `CreateRestSslConnection()`:

```cs
using tik4net;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "")
{
    AllowInvalidCertificate = false,
    CertificateValidationCallback = (sender, cert, chain, errors) =>
        cert.GetCertHashString() == expectedPinnedThumbprint,
};
using var conn = setup.CreateRestSslConnection();
```

### Timeouts

`TikConnectionSetup.ConnectTimeout` (default 15 s) bounds the **open** — the
`GET /rest/system/resource` probe that verifies connectivity and credentials. Without it an unreachable
or black-holed router held `Create*RestConnection()` for the OS connect default.

```cs
var setup = new TikConnectionSetup("192.168.88.1", "admin", "")
{
    ConnectTimeout = TimeSpan.FromSeconds(5),
};
using var conn = setup.CreateRestConnection();   // fails within ~5 s if the router does not answer
```

Every request **after** the open is bounded by `SendTimeout`/`ReceiveTimeout` (30 s each by default), not
by `ConnectTimeout`. Both bounds surface as `TikConnectionReceiveTimeoutException`; on the open it is
wrapped in the usual `IOException` reporting a failed REST connection, and that message names
`ConnectTimeout` so the two are told apart. A value of 0 or less means "no bound".

> Unlike the binary API, REST does not bound the TCP handshake separately from the rest of the request:
> `SocketsHttpHandler.ConnectTimeout` — the only knob that separates them — does not exist on
> `netstandard2.0`, and the transport deliberately behaves the same on both target frameworks rather than
> being tighter on one of them. `ConnectTimeout` therefore bounds the whole probe request. Since that
> probe is one small `GET`, the practical guarantee is the same.

> As with the certificate knobs above, this is set on a `TikConnectionSetup`. The short
> `ConnectionFactory.OpenConnection(type, host, user, password)` overloads have nowhere to say it and keep
> the 15 s default; `ConnectionFactory.OpenConnection(type, setup)` applies whatever the setup carries.

## Thread safety and connection reuse

**Reuse the connection**, and it may be used from several threads at once — several commands can be in
flight and each caller gets its own reply. Every command is an independent HTTP request, so there is no
channel to serialize and no correlation to get wrong; nothing has to be set up for it. Up to eight
requests are on the wire at once, and a further one waits for a slot within its own timeout.

The cap is there because RouterOS answers only the first of several requests queued on one HTTP
connection. On .NET Framework, `HttpClient` queues a request on a busy connection once the per-host
connection limit (2 by default) is reached, so the connection raises that limit for the router's address
when it opens. Nothing needs configuring for it on either framework.

**The limit here is the router, not the client.** RouterOS buffers a REST response until the command
completes and keeps that REST session busy meanwhile, so a long-running command blocks the requests
behind it — measured on 7.23.2, requests issued after a `count=30` ping had been abandoned at 5 s timed
out for the remaining ~23 s the router took to finish it, and aborting the socket does not free the
session. Ordinary commands are short and overlap fine; keep long monitors off a connection that also
carries them (see [Listen and async monitors](#listen-and-async-monitors) below).

Full contract: [Threading and concurrency](Threading-and-concurrency).

## Capability

**`Crud`, `Listen`, `AsyncCommands` and `CancelInFlight`.** There is **no `Streaming`**
(`ExecuteListWithDuration` needs one command exchange held open for a blocking multi-row read) and **no Safe
Mode** (every call is a separate HTTP request, so RouterOS cannot bind rollback-on-disconnect to "the
connection"). The `SafeMode*` methods **throw
[`TikConnectionCapabilityNotSupportedException`](Connection-types-and-capabilities#checking-capabilities-at-runtime)**.

```cs
bool hasCrud     = conn.Supports(TikConnectionCapability.Crud);           // true
bool hasListen   = conn.Supports(TikConnectionCapability.Listen);         // true  (polled — see below)
bool hasAsync    = conn.Supports(TikConnectionCapability.AsyncCommands);  // true  (native — see below)
bool hasCancel   = conn.Supports(TikConnectionCapability.CancelInFlight); // true
bool hasSafeMode = conn.Supports(TikConnectionCapability.SafeMode);       // false
```

> REST is the first transport to report `AsyncCommands` and `CancelInFlight`.

## Listen and async monitors

`LoadListenWithCallback`, `LoadWithCallback` and `ExecuteWithCallback` work over REST, emulated by polling on a background
worker — the same engine the Telnet/SSH/WinBox transports use, which needs nothing but a repeatable "read the
table". A `/listen` reads the table once before the call returns, then re-reads it once a second and reports
what changed by `.id`; a continuous monitor re-issues a bounded snapshot on the same cadence; `ping`/`traceroute` run once and complete.

```csharp
var cmd = connection.LoadListenWithCallback<IpAddress>(
    onChangeCallback:  a  => Console.WriteLine("added or changed " + a.Address),
    onDeletedCallback: id => Console.WriteLine("deleted " + id));
// ... later
cmd.Cancel();
```

**Two things REST does differently, and both can surprise you:**

**1. Rows arrive when the command ends, not as the router produces them.** RouterOS buffers the whole HTTP
response, so an async `/ping count=20` delivers nothing for twenty seconds and then all twenty replies at
once. Every other transport streams. If your code reacts to readings as they happen, use the binary
[API](SSL-connection).

**2. Closing the connection does not stop a command already running on the router**, and until it finishes,
the router's REST session refuses everything else — including opening a *new* connection, because RouterOS
reuses one session per (user, source address). Measured on 7.23.2: a `count=30` ping abandoned by the client
after 5 s left REST unusable for the remaining ~23 s. So keep REST monitors short, and prefer an explicit
`count`/`duration`.

This is not tik4net choosing to poll where something better exists — RouterOS *does* expose
`POST /rest/<path>/listen`, it is accepted, and it never emits a byte (measured: 0 bytes over three windows of
20–30 s while an add, a set and 60 log lines happened inside them). MikroTik's
[REST API manual](https://manual.mikrotik.com/docs/developer-guides/rest-api/) says the same thing from the
other side:

> The REST API does not support continuous commands such as `monitor`. Use the `monitor once` parameter
> to print a single result.

A synchronous single-shot read works over REST the same way it does everywhere else:

```csharp
var reply    = ToolPing.Execute(connection, "8.8.8.8", 4);              // POST /rest/ping
var hops     = ToolTraceroute.Execute(connection, "8.8.8.8");           // POST /rest/tool/traceroute
var snapshot = connection.GetInterfaceMonitorTrafficSnapshot("ether1"); // POST /rest/interface/monitor-traffic
```

> **`once` is not optional if you build the command yourself.** `POST /rest/interface/monitor-traffic`
> with only `{"interface":"ether1"}` never answers — the monitor keeps running and the HTTP request hangs
> until the router's 60 s timeout. The shipped entity helpers above always send it. (The *async* path adds
> the bound for you: `once`, or `count=1`/`duration=…` for the verbs that reject `once`.)

*(The path of a monitor command is the endpoint itself — there is no `print` under it, and
`POST /rest/ping/print` is answered `400 no such command`.)*

The same page also documents a hard **60-second server-side timeout** that applies to *any* request:

> If a command runs indefinitely, it will eventually time out and connection will be closed with an
> error. The current timeout interval is 60 seconds.
>
> For commands that accept a duration parameter, the REST timeout still applies. Even if a command is
> asked to run for an hour, it will terminate early and return an error.

That bound is the router's and cannot be raised from the client, so a long `duration=` on REST fails no
matter what `ReceiveTimeout` is set to — use the binary API for anything that must run longer than a
minute.

## Task-based commands (`Execute*Async`)

REST is the first transport with a **native** [Task-based command surface](ADO.NET-like-API#task-based-commands-executeasync):
`HttpClient` is asynchronous all the way down, so `ExecuteListAsync` and friends really await the socket — the
synchronous methods are the ones implemented on top, not the other way round.

```cs
var rows = await conn.CreateCommand("/ip/address/print").ExecuteListAsync(cancellationToken);
```

It also has the cleanest cancellation of any transport, and reports `CancelInFlight` for it: a cancelled token
aborts the HTTP request, and because nothing is shared between requests, nothing that follows can be
desynchronized by it — the connection is immediately usable again.

> ⚠️ **Cancelling frees you, not the router.** RouterOS keeps executing the command after the request is
> aborted, and its REST session stays busy until that command finishes. A cancelled `/ping count=100` therefore
> stops *your* wait instantly, while further REST requests — including ones on a **new** connection, because
> RouterOS reuses one session per (user, source address) — can block until the ping runs out. Bound long
> commands with `count`/`duration` instead of relying on cancel to end them.

Two smaller notes:

* A cancelled token surfaces as `OperationCanceledException`. An expired `SendTimeout`/`ReceiveTimeout`
  surfaces as `TikConnectionReceiveTimeoutException` — `HttpClient` reports its own timeout as a cancellation
  too, and the two are deliberately told apart so a misconfigured timeout cannot look like a caller's cancel.
* `Execute*Async` is *not* the same thing as `ExecuteWithCallback`/`LoadListenWithCallback`; those are the callback monitors
  described in the previous section, and they are gated on `Listen`.

## Known RouterOS defect: REST logins are never released

Using REST at all can leave rows in the router's `/user/active` table that never go away. **This is a
RouterOS bug, not a tik4net one, and no client can avoid it or clean it up.**

It is reported against RouterOS **7.16 through 7.24rc1** (several open MikroTik support tickets, and one
claimed fix in 7.16 that did not hold) — see the
[MikroTik forum thread](https://forum.mikrotik.com/t/users-logged-in-via-rest-api-shown-in-active-users-do-not-disappear/269432).
The REST session lives *above* TCP, so none of the usual remedies do anything (all measured on 7.23.2):

| Suggested remedy | Effect |
|---|---|
| `conn.Close()` / `Dispose()` | none |
| HTTP `Connection: close` header | none — 20 such requests released nothing |
| Client process exiting, socket torn down | none — rows outlived the process, with no socket left on the host |
| Waiting for an idle timeout | none — RouterOS applies none; rows were still listed after ~24 hours |
| `/user/active/remove` | refused (`action failed (6)`) |

Only a reboot clears them.

**It is not per request.** RouterOS normally reuses one session per (user, source address), so dozens of
calls usually add nothing; occasionally it opens a new one anyway and orphans the old row. That is why
the table fills up over days rather than per call, and why the row count says nothing about whether your
application closes its connections.

**To spot them afterwards**, ask the router — it logs the login and never the matching logout:

```
/log print where message~"rest-api"
    user admin logged in from 192.168.88.10 via rest-api
```

Comparing login vs. logout counts per `via` in the `account` log topic (caught by the default `info`
rule, so nothing needs enabling) is the only ex-post signal. There is **no session id, cookie or header**
returned to the client to correlate with, and `/user/active` exposes only `.id, when, name, address, via,
group, radius` — so a row can be attributed to a *host*, never to a process or a connection.

## Notes

* Authentication is **HTTP Basic** (`user:password`, Base64) over the chosen scheme — prefer `RestSsl` so the
  credentials are not sent in clear text.
* The open call probes `GET /rest/system/resource` to verify connectivity and credentials; a 401 surfaces as
  `TikConnectionLoginException`.
* Router-reported errors are mapped to the usual exception tree (`TikNoSuchItemException`,
  `TikAlreadyHaveSuchItemException`, …) with `TikCommandTrapException` as the generic fallback — see
  [Exception handling](Exception-handling).
* **Action commands run with `ExecuteNonQuery()` are POSTed to the path as given.** REST has no way to tell
  an action verb from a menu name by looking at the path — `/log/error` and `/ip/address` are the same shape
  — so the request builder takes it from the method you called: a call that expects no rows back is an
  action. That is what makes `connection.LogError(…)` work over REST; sent as `GET /rest/log/error` the
  router answers `400 no such command`. Reads are unaffected: a path with no recognised verb is listed
  with an implicit `print`.

## See also

* [Connection types & capabilities](Connection-types-and-capabilities) — full capability matrix
* [SSL-connection](SSL-connection) — encrypted binary API (and `www-ssl` certificate setup)
* [Command translation on non-API transports](Command-translation-on-non-API-transports) — how `ExecuteXxx` maps to HTTP
