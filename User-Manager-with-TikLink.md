# User Manager with TikLink

User Manager is RouterOS's own RADIUS server: users with passwords, the plans they are on, and the limits of each plan,
for hotspot, PPP, wireless and router logins. On RouterOS 7 it is User Manager 5, in the `user-manager` package. Its
menus are all under `connection.Link.UserManager`. This page first builds a small setup from start to end — turn the
server on, let a router ask it, sell a plan, give it to a user, watch the sessions — and then shows the everyday tasks
of running one: a batch of hotspot vouchers, a renewal, blocking a user, what a user has used, and which plans run out.

The menus and the classes behind them:

| Menu | TikLink | Class |
|---|---|---|
| `/user-manager` | `Link.UserManager` (settings) | `UserManagerSettings` |
| `/user-manager/router` | `Link.UserManager.Router` | `UserManagerRouter` |
| `/user-manager/limitation` | `Link.UserManager.Limitation` | `UserManagerLimitation` |
| `/user-manager/profile` | `Link.UserManager.Profile` | `UserManagerProfile` |
| `/user-manager/profile-limitation` | `Link.UserManager.ProfileLimitation` | `UserManagerProfileLimitation` |
| `/user-manager/user` | `Link.UserManager.User` | `UserManagerUser` |
| `/user-manager/user/group` | `Link.UserManager.User.Group` | `UserManagerUserGroup` |
| `/user-manager/user/monitor` | `Link.UserManager.User.Monitor` (command) | `UserManagerUserMonitor` |
| `/user-manager/user-profile` | `Link.UserManager.UserProfile` | `UserManagerUserProfile` |
| `/user-manager/session` | `Link.UserManager.Session` | `UserManagerSession` |
| `/user-manager/attribute` | `Link.UserManager.Attribute` | `UserManagerAttribute` |

## Turn it on and let a router ask

The server runs once `enabled` is on. Every router that sends RADIUS requests to it is a row of `/user-manager/router`
with its address and shared secret. On that router, a `/radius` entry points back with the same secret, and the
services that should ask it are switched to RADIUS: `/ppp/aaa` for PPP, the hotspot server profile for hotspot. When
User Manager runs on the same router that serves the clients, both ends are on one connection and the address is
`127.0.0.1`:

```cs
using tik4net;
using tik4net.Link;
using tik4net.Objects;
using tik4net.Objects.Radius;
using tik4net.Objects.UserManager;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    // The server.
    var settings = connection.Link.UserManager.LoadSingle();
    settings.Enabled = true;
    connection.Link.UserManager.Save(settings);

    connection.Link.UserManager.Router.Save(new UserManagerRouter
    {
        Name = "local",
        Address = "127.0.0.1",
        SharedSecret = "a-long-shared-secret",
    });

    // The client: ask User Manager for PPP and hotspot logins.
    connection.Link.Radius.Save(new Radius
    {
        Service = new TikValueList<RadiusService>(RadiusService.Ppp, RadiusService.Hotspot),
        Address = "127.0.0.1",
        Secret = "a-long-shared-secret",
    });

    var aaa = connection.Link.Ppp.Aaa.LoadSingle();
    aaa.UseRadius = true;
    connection.Link.Ppp.Aaa.Save(aaa);

    foreach (var profile in connection.Link.Ip.Hotspot.Profile.LoadAll())
    {
        profile.UseRadius = true;
        connection.Link.Ip.Hotspot.Profile.Save(profile);
    }
}
```

A remote router — a branch office, an access point — gets the same `/radius` entry with User Manager's address, and
User Manager gets a `/user-manager/router` row with the remote router's address.

## A plan: a profile and its limits

A **profile** is what a user buys: its name, how long it is valid and when that time starts. What the user may do with
it is a **limitation** — rates, transfer and uptime quotas — and the two are joined by a **profile-limitation** row,
which can also restrict the limitation to some days and hours. One profile can carry several limitations.

```cs
using tik4net;
using tik4net.Link;
using tik4net.Objects;
using tik4net.Objects.UserManager;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    connection.Link.UserManager.Limitation.Save(new UserManagerLimitation
    {
        Name = "10M-50GB",
        RateLimitRx = TikDataRate.Parse("10M"),      // the user's upload
        RateLimitTx = TikDataRate.Parse("10M"),      // the user's download
        TransferLimit = 50L * 1000 * 1000 * 1000,    // bytes, upload and download together
    });

    connection.Link.UserManager.Profile.Save(new UserManagerProfile
    {
        Name = "monthly",
        Validity = TikDuration.Parse("30d"),         // the router requires it on add; "unlimited" is its own word
        StartsWhen = UserManagerProfile.StartsWhenType.FirstAuth,
    });

    connection.Link.UserManager.ProfileLimitation.Save(new UserManagerProfileLimitation
    {
        Profile = "monthly",
        Limitation = "10M-50GB",
    });
}
```

A limitation that applies only part of the week — a faster rate at night, say — is a second profile-limitation row
with `FromTime`, `TillTime` and `Weekdays`.

## Users and their plans

A user is a name and a password; the profile comes separately, as a `/user-manager/user-profile` row, so that a user
can buy the next plan while the current one runs out. The row's `state` tells which plan is in use.

```cs
using System;
using tik4net;
using tik4net.Link;
using tik4net.Objects.UserManager;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    connection.Link.UserManager.User.Save(new UserManagerUser
    {
        Name = "alice",
        Password = "alice-secret",
        SharedUsers = "1",                           // one session at a time
    });

    connection.Link.UserManager.UserProfile.Save(new UserManagerUserProfile { User = "alice", Profile = "monthly" });

    foreach (var plan in connection.Link.UserManager.UserProfile.LoadList(p => p.User == "alice"))
        Console.WriteLine($"{plan.Profile}: {plan.State}, ends {plan.EndTime}");
}
```

With `use-profiles` off in the settings (`UserManagerSettings.UseProfiles`), a user authenticates with no profile at
all, and only what its group allows applies.

## Watch the sessions

Every session the routers account is a row of `/user-manager/session`, open ones with `active`. The traffic of a
finished session stays there until it is removed.

```cs
using System;
using tik4net;
using tik4net.Link;
using tik4net.Objects.UserManager;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    foreach (var session in connection.Link.UserManager.Session.LoadList(s => s.Active == true))
        Console.WriteLine($"{session.User} from {session.UserAddress} on {session.NasIpAddress}: " +
                          $"{session.Download} B down, {session.Upload} B up, {session.Uptime}");

    // The finished sessions of one user, and then away with them.
    foreach (var old in connection.Link.UserManager.Session.LoadList(s => s.User == "alice" && s.Active == false))
        connection.Link.UserManager.Session.Delete(old);
}
```

## Everyday tasks

### A batch of hotspot vouchers

A voucher is a user with a short random name and password and one plan. Give the whole batch the same comment, and the
batch can be listed, printed or removed later as one.

```cs
using System;
using System.Security.Cryptography;
using tik4net;
using tik4net.Link;
using tik4net.Objects.UserManager;

var setup = new TikConnectionSetup(HOST, USER, PASS);

static string RandomCode(int length)
{
    const string alphabet = "abcdefghjkmnpqrstuvwxyz23456789";   // no 0/o or 1/l/i to misread
    var bytes = new byte[length];
    using (var rng = RandomNumberGenerator.Create())
        rng.GetBytes(bytes);
    var chars = new char[length];
    for (int i = 0; i < length; i++)
        chars[i] = alphabet[bytes[i] % alphabet.Length];
    return new string(chars);
}

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    string batch = "vouchers-" + DateTime.Now.ToString("yyyy-MM-dd");

    for (int i = 0; i < 20; i++)
    {
        string code = RandomCode(6);
        connection.Link.UserManager.User.Save(new UserManagerUser
        {
            Name = code,
            Password = RandomCode(6),
            SharedUsers = "1",
            Comment = batch,
        });
        connection.Link.UserManager.UserProfile.Save(new UserManagerUserProfile { User = code, Profile = "monthly" });
    }

    // To print them, now or later.
    foreach (var voucher in connection.Link.UserManager.User.LoadList(u => u.Comment == batch))
        Console.WriteLine($"{voucher.Name}  {voucher.Password}");
}
```

The router reads the passwords back to the admin account, so a batch can be printed again later. A random name can
collide with a user that exists already; the router then refuses the add, and the loop throws.

### Renew or top up a plan

A renewal is one more user-profile row. With `starts-when=first-auth` the new row reads `waiting`, with `end-time`
`not-yet-running`, until it starts; with `assigned` it runs from the moment it is added, beside the plan that runs
already.

```cs
using System;
using tik4net;
using tik4net.Link;
using tik4net.Objects.UserManager;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    connection.Link.UserManager.UserProfile.Save(new UserManagerUserProfile { User = "alice", Profile = "monthly" });

    foreach (var plan in connection.Link.UserManager.UserProfile.LoadList(p => p.User == "alice"))
        Console.WriteLine($"{plan.Profile}: {plan.State}, ends {plan.EndTime}");
}
```

A user-profile row is never changed, only added or removed: to take a plan back, delete its row.

### Block a user, change a password, send them away

A disabled user cannot log in again. To end the sessions open now, remove them on the router that serves them: for
PPP a row of `/ppp/active`, for hotspot a row of `/ip/hotspot/active`.

```cs
using System.Linq;
using tik4net;
using tik4net.Link;
using tik4net.Objects.UserManager;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    var alice = connection.Link.UserManager.User.LoadList(u => u.Name == "alice").Single();
    alice.Disabled = true;                      // or only a new Password, to make her log in again with it
    connection.Link.UserManager.User.Save(alice);

    // End the sessions she has open now.
    foreach (var ppp in connection.Link.Ppp.Active.LoadList(a => a.Name == "alice"))
        connection.Link.Ppp.Active.Delete(ppp);
    foreach (var hotspot in connection.Link.Ip.Hotspot.Active.LoadList(a => a.UserName == "alice"))
        connection.Link.Ip.Hotspot.Active.Delete(hotspot);
}
```

Unblocking is `Disabled = false` and a save.

### What a user has used

`/user-manager/user/monitor` sums a user's uptime and traffic and counts the sessions open now — what WinBox shows on
the user's Status tab. The router names the user by its row here, not by its name, so the command takes a user loaded
from the router:

```cs
using System;
using tik4net;
using tik4net.Link;
using tik4net.Objects.UserManager;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    foreach (var user in connection.Link.UserManager.User.LoadAll())
    {
        var used = connection.Link.UserManager.User.Monitor.Execute(user);
        Console.WriteLine($"{user.Name}: {used.TotalDownload} B down, {used.TotalUpload} B up, " +
                          $"{used.TotalUptime} online, {used.ActiveSessions} session(s) now");
    }
}
```

`ExecuteAsync` is the same read, awaited. A user that no longer exists throws `TikCommandTrapException`.

### Plans that run out soon

A running plan's `end-time` is the router's clock, `yyyy-MM-dd HH:mm:ss`; a plan that has not started reads
`not-yet-running` instead.

```cs
using System;
using System.Globalization;
using tik4net;
using tik4net.Link;
using tik4net.Objects.UserManager;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    DateTime soon = DateTime.Now.AddDays(3);   // assumes this machine and the router keep the same time zone
    foreach (var plan in connection.Link.UserManager.UserProfile.LoadList(p => p.State == "running"))
    {
        if (DateTime.TryParseExact(plan.EndTime.Value, "yyyy-MM-dd HH:mm:ss", CultureInfo.InvariantCulture,
                DateTimeStyles.None, out DateTime end) && end < soon)
            Console.WriteLine($"{plan.User}: {plan.Profile} ends {end:g}");
    }
}
```

### Give a group of users RADIUS attributes

What the serving router does with a user comes from RADIUS attributes. A group carries attributes for all its users,
`Name:value` each — here every paying user lands in the `paid` address list, which the firewall can then let through.
A new group's `outer-auths` is empty, so set the methods its users log in with.

```cs
using tik4net;
using tik4net.Link;
using tik4net.Objects;
using tik4net.Objects.UserManager;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    connection.Link.UserManager.User.Group.Save(new UserManagerUserGroup
    {
        Name = "paying",
        Attributes = new TikValueList<string>("Mikrotik-Address-List:paid"),
        OuterAuths = new TikValueList<UserManagerUserGroup.OuterAuthsType>(
            UserManagerUserGroup.OuterAuthsType.Pap, UserManagerUserGroup.OuterAuthsType.Chap,
            UserManagerUserGroup.OuterAuthsType.Mschap1, UserManagerUserGroup.OuterAuthsType.Mschap2),
    });

    foreach (var user in connection.Link.UserManager.User.LoadList(u => u.Comment == "customer"))
    {
        user.Group = "paying";
        connection.Link.UserManager.User.Save(user);
    }
}
```

`/user-manager/attribute` lists the attribute names the server knows; another vendor's attribute is added there first.

## Notes

* **The menus need the package.** Without `user-manager`, every call answers that the menu does not exist. RouterOS 6
  had a different User Manager with another menu tree; these classes are RouterOS 7 only (`MinRouterOs = "7"`).
* **Names, not ids.** Profiles, limitations, users and groups refer to each other by name, as on the console. The one
  exception is the monitor, which takes the user's row.
* **Any transport.** The samples use the binary API; the same code runs over the other transports.

## See also

* [TikLink](TikLink) — the menu tree.
* [Entity reference](Entity-reference) — the `/user-manager` section lists every class.
* [Reading data](High-level-API-reading-data#filters) — the `LoadList(x => …)` filters.
