# API connection (`Api` / `ApiSsl`)

The binary MikroTik API — tik4net's default transport and the one with the full feature set: concurrent
commands on one connection, streaming reads, raw sentences, Safe Mode, real in-flight cancellation.
`ApiSsl` is the same protocol over TLS. Use these whenever the router's `api` or `api-ssl` service is on.

```cs
using tik4net;
using tik4net.Api;

var setup = new TikConnectionSetup("192.168.88.1", "admin", "");

using (ITikApiConnection connection = setup.CreateApiConnection())        // or setup.Create(TikConnectionType.Api)
{
    Console.WriteLine(connection.CreateCommand("/system/identity/print").ExecuteScalar());
}
```

## Router prerequisites

| Transport | Service | Port | Notes |
|---|---|---|---|
| `Api` | `api` | TCP 8728 | enabled by default on most RouterOS installs |
| `ApiSsl` | `api-ssl` | TCP 8729 | needs a certificate assigned to the service — see [below](#setting-up-api-ssl) |

```
/ip service print where name~"api"
/ip service set api disabled=no
```

The user's group needs the `api` policy. Without it the router refuses the login with `std failure: not allowed (9)`,
which `Create` throws as a `TikConnectionLoginRefusedException` (a `TikConnectionLoginException`) with the router's text in `RouterMessage`.

## What you get: `ITikApiConnection`

`CreateApiConnection()` and `CreateApiSslConnection()` return `ITikApiConnection`, the widest of the
[typed connection interfaces](Connection-types-and-capabilities#the-typed-connection-interfaces--ask-the-compiler-first).
On top of `ITikConnection` it has:

* `CallCommandSync` / `CallCommandAsync` — [raw API sentences](Low-level-API);
* `SafeModeTake` / `SafeModeRelease` / `SafeModeUnroll` — [Safe Mode](Safe-Mode);
* `SendTagWithSyncCommand` — tagging, see [below](#several-threads-on-one-connection);
* `AllowInvalidCertificate` / `CertificateFingerprint` / `CertificateValidationCallback` — [certificate validation](#certificate-validation).

Capabilities: every flag except the two WinBox-native ones — see the
[capability matrix](Connection-types-and-capabilities#capability-matrix).

## Login

* RouterOS has two API login handshakes: the challenge–response of RouterOS before 6.43, and the plain login
  of 6.43 and newer. **`Api` and `ApiSsl` handle both** — tik4net tries the new form and falls back to the old
  one. There is nothing to configure, and there are no separate `_v2` connection types.
* A login the router resets mid-handshake (RouterOS does this occasionally under load) is retried on a new
  socket, up to three attempts in all. The connection retries it itself, so a direct `Open` / `OpenAsync` rides it
  out as `TikConnectionSetup.Create` does.
* A wrong user or password throws `TikConnectionLoginException`.

## Setting up API-SSL

RouterOS can only serve API-SSL with a certificate assigned: its certificate-less mode uses anonymous
Diffie-Hellman cipher suites, which .NET does not support. To create a self-signed one on the router:

```
/certificate add name=mikrotik-CA common-name=mikrotik-CA key-usage=key-cert-sign,crl-sign
/certificate sign mikrotik-CA ca-crl-host=192.168.88.1
/certificate add name=api-ssl-server common-name=192.168.88.1 subject-alt-name=IP:192.168.88.1
/certificate sign api-ssl-server ca=mikrotik-CA
/ip service set api-ssl disabled=no certificate=api-ssl-server
```

TLS 1.2 or 1.3 is negotiated by the operating system.

## Certificate validation

By default the certificate is validated against the operating system's trust store, so **a self-signed
router certificate is rejected**. Three options decide otherwise (they apply to `RestSsl` too):

```cs
var pinned = new TikConnectionSetup(HOST, USER, PASS)
{
    // this certificate and no other: the router's /certificate print 'fingerprint'
    CertificateFingerprint = "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
};

var anyCertificate = new TikConnectionSetup(HOST, USER, PASS)
{
    AllowInvalidCertificate = true,     // accept any certificate: encrypted, but the router is not authenticated
};

var yourRule = new TikConnectionSetup(HOST, USER, PASS)
{
    // decide yourself — a private CA, a rule a fingerprint cannot state; the other two are then ignored
    CertificateValidationCallback = (sender, cert, chain, errors) => errors == System.Net.Security.SslPolicyErrors.None,
};

using ITikApiConnection connection = pinned.CreateApiSslConnection();
```

> 🆕 **New in 5.0:** `CertificateFingerprint`.

* **`CertificateFingerprint`** is the SHA-256 of the router's certificate: 64 hex digits, colons optional, any case —
  what `/certificate print` shows as `fingerprint` for the certificate on `/ip service` `api-ssl` (or `www-ssl` for
  REST). With it, chain and name errors are ignored and the certificate must be exactly this one, so a self-signed
  certificate is trusted without accepting every other. It overrides `AllowInvalidCertificate`; a
  `CertificateValidationCallback` still wins over it. Read the fingerprint once over a path you trust; renewing the
  certificate changes it. Connection-string key: `certificateFingerprint=`.
* **A router addressed by IP** passes the name check only if its certificate names that IP as a subject alternative
  name (`subject-alt-name=IP:192.168.88.1` when it is created, as above); `common-name=` alone does not, and the
  certificate is then rejected even when its CA is trusted. Add the SAN, or pin the certificate with
  `CertificateFingerprint`, which ignores the name. `AllowInvalidCertificate` makes it open too, but accepts any
  certificate, so the router is no longer authenticated.
* Set them on the `TikConnectionSetup`. The obsolete `ConnectionFactory.OpenConnection(ApiSsl, host, user, password)`
  has no way to pass them, so it always validates.
* An untrusted certificate throws `TikConnectionSSLErrorException`; a certificate that does not match the pin throws
  `TikConnectionHostKeyMismatchException` (with `ExpectedFingerprint` and `ActualFingerprint`), and nothing is sent; a
  fingerprint not in the form above throws `ArgumentException` when it is set.

## Several threads on one connection

Commands from several threads run **concurrently** on one API connection: each command carries a `.tag` word
and the router's replies are routed back to the caller that sent it. `SendTagWithSyncCommand` is `true` by
default, so nothing needs setting up.

```cs
((ITikTaggedConnection)connection).SendTagWithSyncCommand = false;   // only for a strictly single-threaded connection
```

Without the tag, concurrent commands receive each other's rows. Callback and `…Async` commands are always
tagged. More in [Threading and concurrency](Threading-and-concurrency).

## Troubleshooting

| Symptom | Cause |
|---|---|
| `TikConnectionProtocolMismatchException` naming port 8728 | `ApiSsl` pointed at the plain API port — use `Api` there |
| `TikConnectionProtocolMismatchException` naming port 8729 | `Api` pointed at the API-SSL port — use `ApiSsl` |
| The same exception pointing at the certificate | `api-ssl` is on but has no certificate assigned |
| `TikConnectionSSLErrorException` | TLS was negotiated but the certificate is not trusted — see [Certificate validation](#certificate-validation) |
| `TikConnectionHostKeyMismatchException` | the certificate is not the one `CertificateFingerprint` pins: it was renewed, or something else answers in the router's place |
| `TikConnectionLoginException` | the router refused the login — wrong user or password |
| `TikConnectionLoginRefusedException` `not allowed (9)` from `Create` | the user's group lacks the `api` policy |
| `SocketException` | nothing is listening there — service disabled or filtered |

An unanswered handshake ends after `ConnectTimeout` (15 s by default).

## See also

* [Connecting to a router](Connecting-to-a-router) — the setup and its options
* [Low-level API](Low-level-API) — writing raw API sentences
* [REST connection](REST-connection) — the other transport with `RestSsl` certificate options
* [WinBox CLI connection](WinBox-CLI-connection) — encryption with no certificate to manage
