# API login versions (legacy vs. v6.43+)

RouterOS has used two different API login handshakes over the years. **You normally don't need to care** —
`TikConnectionType.Api` (and `ApiSsl`) auto-detect and handle both. This page explains the background and why
the old `Api_v2` constants are gone.

## The two handshakes

| | Legacy (pre-6.43) | New (RouterOS 6.43+) |
|---|---|---|
| Flow | challenge–response: server sends a `ret` challenge, client replies with an `MD5(0x00 + password + challenge)` hash | password is sent directly in the `/login` request (still only over the API/SSL channel) |
| RouterOS | up to 6.42.x | 6.43 and newer |

The MikroTik manual describes both: <https://help.mikrotik.com/docs/display/ROS/API#API-Initiallogin>.

## What tik4net does

`TikConnectionType.Api` performs the **new** 6.43+ login and **automatically falls back** to the legacy
challenge–response when it talks to an older router. So a single connection type works against any RouterOS
version — there is nothing to configure.

```cs
// Works against both old and new RouterOS:
using (var connection = ConnectionFactory.CreateConnection(TikConnectionType.Api))
{
    connection.Open(HOST, USER, PASS);
    // ...
}
```

## There is no `Api_v2` / `ApiSsl_v2`

`Api` / `ApiSsl` negotiate both login forms themselves, so there is one constant per transport and no
separate 6.43+ variant. Code carrying `Api_v2` / `ApiSsl_v2` should use `Api` / `ApiSsl` instead.

## See also

* [SSL connection](SSL-connection) — encrypted binary API (port 8729)
* [How to use tik4net](How-to-use-tik4net-library)
* [History](History) — when the login process was unified
