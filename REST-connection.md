# REST Connection

> ⚠️ **Alpha** — ships in [`v4.0.0-alpha`](https://github.com/danikf/tik4net/releases/tag/v4.0.0-alpha): tested and functional, but the API may still change before the final 4.0 release. See [Connection types & capabilities](Connection-types-and-capabilities).

REST (`TikConnectionType.Rest` / `TikConnectionType.RestSsl`) talks to the RouterOS **HTTP REST API**
(`http://<host>/rest` on port 80, or `https://<host>/rest` on port 443). It is handy when only the web
service is reachable, or when you already front the router with an HTTPS reverse proxy.

Each call is an **independent, stateless HTTP request** (HTTP Basic auth, JSON bodies/replies). The library
maps the normal CRUD operations — `LoadAll` / `LoadList` / `Save` / `Delete` — onto `GET` / `PUT` / `PATCH`
/ `DELETE` against `/rest/<path>`, so the O/R mapper and the [ADO.NET-like API](ADO.NET-like-API) work
unchanged.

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

## Basic usage

```cs
using tik4net;

// plain HTTP (port 80)
using (var conn = ConnectionFactory.OpenConnection(
    TikConnectionType.Rest, "192.168.4.1", "admin", ""))
{
    var ifaces = conn.LoadAll<tik4net.Objects.Interface.Interface>().ToList();
    Console.WriteLine($"Found {ifaces.Count} interfaces");
}

// HTTPS (port 443)
using (var conn = ConnectionFactory.OpenConnection(
    TikConnectionType.RestSsl, "192.168.4.1", "admin", ""))
{
    // ...
}
```

`ConnectionFactory` knows REST out of the box — no `Register()` call is needed (unlike the satellite
[SSH](SSH-connection) package).

## Using `TikConnectionSetup`

```cs
var setup = new TikConnectionSetup("192.168.4.1", "admin", "");

using (var conn = setup.CreateRestConnection())        // HTTP
{
    var identity = conn.CreateCommand("/system/identity/print").ExecuteScalar();
    Console.WriteLine(identity);
}

// HTTPS; AllowInvalidCertificate controls whether self-signed certs are accepted
var sslSetup = new TikConnectionSetup("192.168.4.1", "admin", "") { AllowInvalidCertificate = true };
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

> The HTTPS connection does **not** verify the certificate chain when `AllowInvalidCertificate` is `true`
> (the default) — the traffic is encrypted, but you are not protected against a man-in-the-middle. Assign a
> trusted certificate and set `AllowInvalidCertificate = false` for stronger guarantees.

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

var setup = new TikConnectionSetup("192.168.4.1", "admin", "")
{
    AllowInvalidCertificate = false,
    CertificateValidationCallback = (sender, cert, chain, errors) =>
        cert.GetCertHashString() == expectedPinnedThumbprint,
};
using var conn = setup.CreateRestSslConnection();
```

## Capability

**CRUD only** — REST reports `Crud` and nothing else. Because every call is a separate stateless HTTP
request, there is **no `Listen`/`Streaming`** (no server push) and **no Safe Mode** (RouterOS cannot bind
rollback-on-disconnect to "the connection"). The `SafeMode*` methods and the async/listen APIs **throw
[`TikConnectionCapabilityNotSupportedException`](Connection-types-and-capabilities#checking-capabilities-at-runtime)**.

```cs
bool hasCrud     = conn.Supports(TikConnectionCapability.Crud);     // true
bool hasListen   = conn.Supports(TikConnectionCapability.Listen);   // false
bool hasSafeMode = conn.Supports(TikConnectionCapability.SafeMode); // false
```

Need live notifications, streaming monitors or Safe Mode? Use the binary [API](SSL-connection) transport.

## Notes

* Authentication is **HTTP Basic** (`user:password`, Base64) over the chosen scheme — prefer `RestSsl` so the
  credentials are not sent in clear text.
* The open call probes `GET /rest/system/resource` to verify connectivity and credentials; a 401 surfaces as
  `TikConnectionLoginException`.
* Router-reported errors are mapped to the usual exception tree (`TikNoSuchItemException`,
  `TikAlreadyHaveSuchItemException`, …) with `TikCommandTrapException` as the generic fallback — see
  [Exception handling](Exception-handling).

## See also

* [Connection types & capabilities](Connection-types-and-capabilities) — full capability matrix
* [SSL-connection](SSL-connection) — encrypted binary API (and `www-ssl` certificate setup)
* [Command translation on non-API transports](Command-translation-on-non-API-transports) — how `ExecuteXxx` maps to HTTP
* [Roadmap-4x](Roadmap-4x) — transport roadmap
