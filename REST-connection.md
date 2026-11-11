# REST connection

`TikConnectionType.Rest` / `RestSsl` talk to the RouterOS **HTTP REST API** (`/rest` on port 80 or 443). Each call
is an independent, stateless HTTP request; the O/R mapper and the [ADO.NET-like API](ADO.NET-like-API) work
unchanged. Use it when only the web service is reachable, or when you front the router with an HTTPS proxy.
**Requires RouterOS 7.1+** — RouterOS 6 has no REST API; use the [API](API-connection) there.

```cs
using tik4net;
using tik4net.Rest;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "") { AllowInvalidCertificate = true };

using (ITikRestConnection connection = setup.CreateRestSslConnection())   // or CreateRestConnection() for HTTP
{
    Console.WriteLine(connection.CreateCommand("/system/identity/print").ExecuteScalar());
}
```

## Router prerequisites

```
/ip service set www disabled=no                                   # Rest, port 80
/ip service set www-ssl disabled=no certificate=<your-cert>       # RestSsl, port 443
```

A self-signed certificate is created as for API-SSL — see [Setting up API-SSL](API-connection#setting-up-api-ssl).
The user's group needs the `rest-api` policy; without it the router answers `401`, like a wrong password.

## What you get: `ITikRestConnection`

`ITikConnection` plus the TLS options — and nothing else. REST has no session, so there is no Safe Mode, and no
command language, so there is no low level. Those members are absent, so using them does not compile.

## TLS and timeouts

* **Certificate validation** works as on API-SSL: a self-signed certificate is rejected unless you pin it with
  `CertificateFingerprint` (the `/certificate print` fingerprint of the `www-ssl` certificate), set
  `AllowInvalidCertificate = true`, or set a `CertificateValidationCallback` — see
  [Certificate validation](API-connection#certificate-validation).
* **`ConnectTimeout`** (15 s) bounds the open, a `GET /rest/system/resource` that checks connectivity and
  credentials. A 401 there is a `TikConnectionLoginException`; an answer that is not JSON, such as RouterOS 6's HTML
  page, is a `TikConnectionProtocolMismatchException`; no answer within the bound is a
  `TikConnectionLoginNoAnswerException`, and a port that refuses the connection is the `SocketException` itself, as on
  every transport (see [Exception handling](Exception-handling#hierarchy)).
* **`ReceiveTimeout` / `SendTimeout`** (30 s) bound every later request; an expired one throws
  `TikConnectionReceiveTimeoutException`, a cancelled token `OperationCanceledException`.
* **The router ends any request after 60 s**, whatever the client's timeout — a longer `duration=` fails on REST.
  Use the API for anything that runs longer.

## Limits compared with the API

* **No Safe Mode, no `Streaming`, no raw commands** — see the [capability matrix](Connection-types-and-capabilities#capability-matrix).
* **Monitor rows arrive all at once, when the command ends.** RouterOS buffers the whole HTTP response, so an async
  `/ping count=20` delivers nothing for 20 s, then 20 rows. Listen is emulated by re-reading the table once a
  second. See [Monitors and streaming](Monitors-and-streaming#per-transport).
* **A cancel frees you, not the router.** The router finishes the command, and until then its REST session for that
  user and address refuses other requests — **new connections included**. Bound long commands with `count` /
  `duration` rather than relying on a cancel.
* **A monitor command you build yourself needs `once`** (or `count` / `duration`); without it the request hangs
  until the router's 60 s limit. The snapshot helpers (`Ping`, `GetInterfaceMonitorTrafficSnapshot`) send it for
  you.
* Several threads can use one connection: up to eight requests run at once — see
  [Threading and concurrency](Threading-and-concurrency).
* Credentials go as HTTP Basic auth — prefer `RestSsl` so they are not sent in clear text.

## Troubleshooting

* **`TikConnectionProtocolMismatchException` from the open** — the router is older than 7.1 (its web server answers
  HTML), or something other than RouterOS answers on that port.
* **`TikCommandUnexpectedResponseException` on a read** — a 200 whose body is not rows, usually a proxy's page.
* **Requests time out after a long monitor** — the router is still finishing it; see the limits above.
* **`/user active` fills with `rest-api` rows that never disappear** — a RouterOS defect (7.16 – 7.24rc1): REST
  sessions are sometimes not released, nothing a client does removes them, and only a reboot clears them. See the
  [MikroTik forum thread](https://forum.mikrotik.com/t/users-logged-in-via-rest-api-shown-in-active-users-do-not-disappear/269432).

## See also

* [API connection](API-connection) — the faster binary API, with every capability
* [Connecting to a router](Connecting-to-a-router) — the setup and its options
* [Command translation on non-API transports](Command-translation-on-non-API-transports#on-rest) — how calls map to HTTP
