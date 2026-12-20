# Connection string builder

> 🆕 **New in 5.1.**

A desktop app that composes a tik4net [connection string](Connecting-to-a-router#from-a-connection-string) by
clicking: choose the transport, find the router on the network, fill in the login, test it, and copy the result into
your configuration. It runs on Windows, Linux and macOS and needs no .NET installed.

Everything it knows about keys and value forms comes from
[`TikConnectionStringBuilder`](Connecting-to-a-router#composing-one-in-code) in the library, so the string it writes
is the string `TikConnectionSetup.FromConnectionString` reads.

## Download

Each [release](https://github.com/danikf/tik4net/releases) from 5.1 on carries one archive per platform, holding a
single self-contained executable:

| Platform | Asset |
|---|---|
| Windows x64 | `tik4net-connectionbuilder-<version>-win-x64.zip` |
| Linux x64 | `tik4net-connectionbuilder-<version>-linux-x64.tar.gz` |
| macOS, Apple silicon | `tik4net-connectionbuilder-<version>-osx-arm64.tar.gz` |
| macOS, Intel | `tik4net-connectionbuilder-<version>-osx-x64.tar.gz` |

* **Windows:** unzip and run `tik4net.connectionbuilder.exe`. The binary is not signed, so SmartScreen may ask once:
  *More info* → *Run anyway*.
* **Linux:** `tar -xzf …` and run `./tik4net.connectionbuilder` from a desktop session (X11, or Wayland through
  XWayland).
* **macOS:** `tar -xzf …`, then run it from Terminal. The binary is not signed or notarized, so Gatekeeper refuses a
  downloaded copy until its quarantine flag is removed:

  ```bash
  xattr -d com.apple.quarantine tik4net.connectionbuilder
  ./tik4net.connectionbuilder
  ```

From a clone of the repository, on any platform with the .NET 10 SDK:

```bash
dotnet run --project Tools/tik4net.connectionbuilder
```

## The form

The string at the bottom is rewritten as the form changes, and a string pasted there fills the form, so the app also
reads and checks a string you already have. A problem — no user, a MAC that is not one, a RoMON key without the
agent — is shown under it in the words `FromConnectionString` would throw.

* **Transport** decides what the form shows: only the keys the transport uses are offered and written
  (`TikConnectionStringBuilder.AppliesTo`). `routerMac` appears for the MAC-layer transports, the certificate pin for
  `ApiSsl` and `RestSsl`, the SSH host key for `Ssh`. *(named in code)* leaves `transport` out of the string, for code
  that calls `setup.Create(TikConnectionType.X)` itself.
* **Router** is the host, or the MAC for a MAC-layer transport, and the port when it is not the default.
* **Through a RoMON agent** reaches the router through a neighbouring one — see [RoMON](RoMON-connection). The router is then
  named by its RoMON id and the host is the agent. It is greyed out, with the reason, on a transport RoMON cannot
  relay (`Api`, `ApiSsl`, `Rest`, `RestSsl`).
* **Advanced** holds the timeouts, the encoding, cancellation, the CLI paging and field separator, the WinBox catalog
  cache, write validation and the debug trace. Each has a hint saying what it changes and what happens when it is left
  empty: the library's default applies, and the key is not written.
* **Clear** starts again from an empty form.

The output can be copied as the bare string, an `appsettings.json` entry, an `App.config` `<connectionStrings>` entry,
or a C# literal.

## Passwords

*Password from* says where the password comes from, and warns about what each source means:

| Source | Written as | The app warns |
|---|---|---|
| Text | the password itself | it is readable by anyone who reads the configuration |
| Environment | `env:NAME` | when the variable is not set on this machine; **…** lists the variables that are |
| File | `file:PATH` | when the file does not exist here; **…** picks one |
| Dpapi (Windows only) | `dpapi:BASE64` | always: encrypt it on the machine and under the account the application will run as |

The value is checked where the app runs, which need not be where your application will run: a variable that is set
only on the server is a warning here and correct there.

* **DPAPI** encrypts as you type, for this Windows account, or for every account on this machine with *Any account on this machine can decrypt it*.
  A service running as another account cannot decrypt a blob you made as yourself — run the app as that account, or
  use that option and accept that every account on the machine can read it. See
  [Keeping the password out of the configuration](Connecting-to-a-router#keeping-the-password-out-of-the-configuration).
* **The eye** shows the password. On a `dpapi:` value loaded from a string it decrypts the blob, on this machine and
  account, without making a new one; a blob made elsewhere says it does not decrypt here.
* A password that itself begins with `env:`, `file:`, `dpapi:` or `plain:` is written as `plain:…`, so it is not read
  as a reference.

## Find routers on this network

**Find routers on this network (MNDP)** listens for [MNDP](MNDP) announcements for 6 seconds and lists the routers that answered, with their
identity, address, MAC, board and version. Picking one fills the host and the MAC; the transport decides which of them
the string carries. MNDP stays on the local segment, so a router behind another router is not listed — that is what
RoMON is for.

## Test connection

**Test connection** opens the string as your application would, reads `/system/identity` and `/system/resource`, and
closes the connection:

```
Connected over Api to MikroTik: RouterOS 7.25.3, CHR (0.1 s).
```

`env:`, `file:` and `dpapi:` passwords are read on this machine for the test. A failure shows the exception's message —
the login refused, the port closed, the certificate not trusted — and **Cancel** stops a test that waits for a timeout.

## See also

* [Connecting to a router](Connecting-to-a-router) — the connection string and every option
* [Transports & capabilities](Connection-types-and-capabilities) — which transport to choose
* The app's source: [`Tools/tik4net.connectionbuilder`](https://github.com/danikf/tik4net/tree/master/Tools/tik4net.connectionbuilder)
