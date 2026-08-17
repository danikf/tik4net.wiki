API-SSL (`TikConnectionType.ApiSsl`) is the binary MikroTik API over TLS. By default, since 5.0, the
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

## Code example

Use `TikConnectionType.ApiSsl` — everything else is identical to a plain API connection.

```cs
using (var connection = ConnectionFactory.OpenConnection(TikConnectionType.ApiSsl, host, user, pass))
{
    // do something useful
}
```

## Certificate validation

`TikConnectionSetup` exposes two properties that control how the server certificate is validated,
shared with the [REST](REST-connection) `RestSsl` transport:

* **`AllowInvalidCertificate`** (`bool`, default `false` since 5.0) — the default applies standard OS
  chain and hostname validation, so the connection fails unless the certificate is trusted. Set it to
  `true` to accept any server certificate instead (matches tik4net's pre-5.0 default behavior).
* **`CertificateValidationCallback`** (`RemoteCertificateValidationCallback`) — an optional custom
  validation delegate. When set, it takes full control of the decision and `AllowInvalidCertificate`
  is ignored. Use this for certificate pinning or trusting a private CA without installing it into
  the OS store.

```cs
var setup = new TikConnectionSetup(host, user, pass)
{
    AllowInvalidCertificate = true, // accept a self-signed/invalid cert (opt-in since 5.0)
    // or, for cert pinning / custom CA trust, leave AllowInvalidCertificate at its default and:
    CertificateValidationCallback = (sender, cert, chain, errors) =>
        cert.GetCertHashString() == expectedPinnedThumbprint,
};
using var connection = setup.CreateApiSslConnection(); // or CreateApiSslConnectionAsync()
```

> **Note:** `ConnectionFactory` (the compatibility shim) has no way to configure this — `ApiConnection`
> is `internal`, so only `TikConnectionSetup` can reach these properties (through
> [`ITikTlsConnection`](Connection-types-and-capabilities#configuring-a-connection-tikconnectionsetup)).
> A connection from `ConnectionFactory` therefore carries the transport default, which since 5.0 means
> the certificate is validated — a self-signed router certificate fails there with no way to say
> otherwise, so a lab router needs `TikConnectionSetup`. This is
> different from `ConnectTimeout`, which lives directly on `ITikConnection` and is honored by every
> transport whether it is set through `TikConnectionSetup` or on the connection object directly. The
> certificate options (and `RouterMac`, `CancellationMode`) live on the small interfaces instead, so
> reaching them on a connection you already hold means casting it — `if (conn is ITikTlsConnection tls)`
> — which is exactly what `TikConnectionSetup.ApplyTo` does for you.

The default flipped in 5.0: through 4.x, `AllowInvalidCertificate` defaulted to `true` (accept-all); since
5.0 it defaults to `false` (standard OS validation). Code that relied on the old accept-all default and
talks to a router with a self-signed certificate needs `AllowInvalidCertificate = true` added explicitly
— see the [5.0 migration guide](https://github.com/danikf/tik4net/blob/master/MIGRATION-5.0.md).

## Notes

* api-ssl is available since RouterOS 6.1
* A certificate **must** be assigned to the api-ssl service on MikroTik — anonymous DH mode is not supported by .NET
* Since 5.0, the certificate chain **is** verified by tik4net by default — see [Certificate validation](#certificate-validation) to opt out or to pin instead
* tik4net uses `SslProtocols.None`, which lets the OS negotiate the best available TLS version (TLS 1.2 or 1.3); TLS 1.0 is not used
