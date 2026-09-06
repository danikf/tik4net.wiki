# SSL connection (API-SSL)

How to talk to the router over the **encrypted** binary API: what RouterOS needs configured, and how
tik4net decides whether to trust the certificate it is shown. Read it before pointing `ApiSsl` at a router
with a self-signed certificate — which is what a RouterOS device normally has.

API-SSL (`TikConnectionType.ApiSsl`) is the binary MikroTik API over TLS. By default, since 4.0, the
certificate chain **is** validated against the OS trust store — a self-signed certificate (which is what
a RouterOS device normally presents) is rejected unless you opt out. Set `AllowInvalidCertificate = true`
to accept any certificate (see [Certificate validation](#certificate-validation) below), or supply a
custom `CertificateValidationCallback` for pinning/custom CA trust.

## Why a certificate is required on MikroTik

MikroTik's API-SSL can technically operate in two modes:

1. **With a certificate** — standard TLS session
2. **Without a certificate** — anonymous Diffie-Hellman (ADH) cipher

However, **.NET's `SslStream` does not support anonymous DH cipher suites** — they are intentionally disabled for security reasons and cannot be enabled. This means that if no certificate is assigned to the api-ssl service on MikroTik, the TLS handshake will fail with an `AuthenticationException`. The certificate requirement is therefore a **.NET limitation, not a MikroTik API requirement**.

## MikroTik setup

You can create a self-signed certificate directly on the router (see below) or use your own certificate (not covered here).

* Create and sign a CA certificate (replace `192.168.88.1` with your MikroTik's IP)
```
/certificate add name=mikrotik-CA common-name=mikrotik-CA key-usage=key-cert-sign,crl-sign
/certificate sign mikrotik-CA ca-crl-host=192.168.88.1
```
* Create and sign a server certificate
```
/certificate add name=api-ssl-server common-name=192.168.88.1
/certificate sign api-ssl-server ca=mikrotik-CA
```
* Enable api-ssl and assign the certificate
```
/ip service set api-ssl disabled=no certificate=api-ssl-server
```

## The type you get: `ITikApiConnection`

`setup.CreateApiSslConnection()` returns **`ITikApiConnection`** — the same type as a plain `Api`
connection, and one of the [typed connection interfaces](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first), so what the transport can do is answered by the compiler.

```cs
using tik4net;
using tik4net.Api;

using ITikApiConnection connection =
    new TikConnectionSetup(host, user, pass).CreateApiSslConnection();
```

It is composed of `ITikConnection`, `ITikConnectionCapabilities`, `ITikRawSentenceConnection`,
`ITikSafeModeConnection`, `ITikTaggedConnection` and `ITikTlsConnection` — the widest of the transport
types, because the binary API is the only one that can do everything. `ITikTlsConnection` is where
`AllowInvalidCertificate` and the rest of the certificate policy live, which is what makes it the
relevant facet on this page.

## Code example

Use `TikConnectionType.ApiSsl` — everything else is identical to a plain API connection.

```cs
using tik4net;
using tik4net.Api;

var setup = new TikConnectionSetup(host, user, pass);
using (var connection = setup.Create(TikConnectionType.ApiSsl))
{
    // do something useful
}
```

That works when the router's certificate is trusted by the OS. For the usual self-signed one, say so —
see [Certificate validation](#certificate-validation) just below.

## Certificate validation

`TikConnectionSetup` exposes two properties that control how the server certificate is validated,
shared with the [REST](REST-connection) `RestSsl` transport:

* **`AllowInvalidCertificate`** (`bool`, default `false` since 4.0) — the default applies standard OS
  chain and hostname validation, so the connection fails unless the certificate is trusted. Set it to
  `true` to accept any server certificate instead.
* **`CertificateValidationCallback`** (`RemoteCertificateValidationCallback`) — an optional custom
  validation delegate. When set, it takes full control of the decision and `AllowInvalidCertificate`
  is ignored. Use this for certificate pinning or trusting a private CA without installing it into
  the OS store.

```cs
var setup = new TikConnectionSetup(host, user, pass)
{
    AllowInvalidCertificate = true, // accept a self-signed/invalid cert (opt-in since 4.0)
    // or, for cert pinning / custom CA trust, leave AllowInvalidCertificate at its default and:
    CertificateValidationCallback = (sender, cert, chain, errors) =>
        cert.GetCertHashString() == expectedPinnedThumbprint,
};
using var connection = setup.CreateApiSslConnection(); // or CreateApiSslConnectionAsync()
```

> **Note:** these properties are reachable only through a `TikConnectionSetup` — `ApiConnection` is
> `internal`, and the setup applies them through
> [`ITikTlsConnection`](Connection-types-and-capabilities#configuring-a-connection-tikconnectionsetup).
> `ConnectionFactory.OpenConnection(TikConnectionType.ApiSsl, host, user, password)` has no parameter to
> say it and therefore carries the transport default, which since 4.0 means the certificate is validated —
> a self-signed router certificate fails there. Either build the setup and call
> `setup.CreateApiSslConnection()`, or hand the setup to
> `ConnectionFactory.OpenConnection(TikConnectionType.ApiSsl, setup)`, which applies it in full. This is
> different from `ConnectTimeout`, which lives directly on `ITikConnection` and is honored by every
> transport whether it is set through `TikConnectionSetup` or on the connection object directly. The
> certificate options (and `RouterMac`, `CancellationMode`) live on the small interfaces instead, so
> reaching them on a connection you already hold means casting it — `if (conn is ITikTlsConnection tls)`
> — which is exactly what `TikConnectionSetup.ApplyTo` does for you.

Code carried over from 3.x, where the default was accept-all, needs `AllowInvalidCertificate = true`
added explicitly to keep talking to a router with a self-signed certificate — see
[Upgrading from 3.x to 4.0](Upgrading-from-3.x-to-4.0).

## Wrong port, wrong transport

`Api` and `ApiSsl` fail the same way on the wire when they are pointed at each other's port: the handshake
simply never completes, and for a long time both produced an unattributable I/O error. Since 4.0 they are
told apart and named.

| What you did | What you get |
|---|---|
| `ApiSsl` on port **8728** | `TikConnectionProtocolMismatchException` — *"…closed the connection during the TLS handshake, so it is not serving API-SSL. Port 8728 is the PLAIN API port — use TikConnectionType.Api for it…"* |
| `Api` on port **8729** | `TikConnectionProtocolMismatchException` — *"…closed the connection during the API login handshake… Port 8729 is the API-SSL port — use TikConnectionType.ApiSsl for it…"* |
| `ApiSsl` on a port where api-ssl is enabled but **no certificate is assigned** | the same exception, pointing at the certificate — RouterOS accepts the connection and drops it exactly like a wrong port |
| Wrong user or password | `TikConnectionLoginException` — the exchange worked, the router said no |
| Nothing listening there | `SocketException` — the connection never opened |

`Port` and `TlsAttempted` on the exception carry the same facts for code. Note that this is **not** a
`TikConnectionSSLErrorException`: that one means TLS was negotiated and then went wrong (an untrusted
certificate, no common protocol version), which is the opposite problem and needs the opposite fix.

An unanswered handshake is bounded by `ConnectTimeout` (15 s by default) rather than waiting forever — a
peer that is not speaking TLS may never answer the ClientHello at all instead of hanging up.

## Thread safety and connection reuse

**Reuse the connection** — the login exchange and the TLS handshake are both paid per connection, so
opening one per command is pure overhead.

It is also safe to use **from several threads**, and commands genuinely overlap. TLS changes nothing
here: the correlation is the `.tag` word the router echoes back, and `SendTagWithSyncCommand` defaults
to `true` since 4.0, so nothing has to be set up. See
[Threading and concurrency](Threading-and-concurrency).

## Notes

* api-ssl is available since RouterOS 6.1
* A certificate **must** be assigned to the api-ssl service on MikroTik — anonymous DH mode is not supported by .NET
* Since 4.0, the certificate chain **is** verified by tik4net by default — see [Certificate validation](#certificate-validation) to opt out or to pin instead
* tik4net uses `SslProtocols.None`, which lets the OS negotiate the best available TLS version (TLS 1.2 or 1.3); TLS 1.0 is not used

## See also

* [Connection types and capabilities](Connection-types-and-capabilities) — `ApiSsl` alongside the other transports
* [REST connection](REST-connection) — `RestSsl` shares these two certificate options
* [WinBox CLI connection](WinBox-CLI-connection) — encryption with **no certificate to manage** (EC-SRP5 + AES)
