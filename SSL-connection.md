API-SSL (`TikConnectionType.ApiSsl`) is the binary MikroTik API over TLS. Certificate chain validation is not implemented — your communication will be encrypted, but security strength ultimately depends on your password.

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

## Notes

* api-ssl is available since RouterOS 6.1
* A certificate **must** be assigned to the api-ssl service on MikroTik — anonymous DH mode is not supported by .NET
* Certificate chain is not verified by tik4net — the certificate is used solely to establish the TLS session
* tik4net uses `SslProtocols.None`, which lets the OS negotiate the best available TLS version (TLS 1.2 or 1.3); TLS 1.0 is not used
