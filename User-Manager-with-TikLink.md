# User Manager with TikLink

User Manager is RouterOS's own RADIUS server: users with passwords, the plans they are on, and the limits of each plan,
for hotspot, PPP, wireless and router logins. On RouterOS 7 it is User Manager 5, in the `user-manager` package. Its
menus are all under `connection.Link.UserManager`, and this page builds a small setup with them from start to end:
turn the server on, let a router ask it, sell a plan, give it to a user, and watch the sessions.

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
| `/user-manager/user-profile` | `Link.UserManager.UserProfile` | `UserManagerUserProfile` |
| `/user-manager/session` | `Link.UserManager.Session` | `UserManagerSession` |
| `/user-manager/attribute` | `Link.UserManager.Attribute` | `UserManagerAttribute` |

## Turn it on and let a router ask

The server runs once `enabled` is on. Every router that sends RADIUS requests to it — the router itself included — is
a row of `/user-manager/router` with its address and shared secret; on that router, a `/radius` entry for the `ppp`
or `hotspot` service points back with the same secret.

```cs
using tik4net;
using tik4net.Link;
using tik4net.Objects.UserManager;

var setup = new TikConnectionSetup(HOST, USER, PASS);

using (ITikConnection connection = setup.Create(TikConnectionType.Api))
{
    var settings = connection.Link.UserManager.LoadSingle();
    settings.Enabled = true;
    connection.Link.UserManager.Save(settings);

    connection.Link.UserManager.Router.Save(new UserManagerRouter
    {
        Name = "branch-office",
        Address = "192.168.4.1",
        SharedSecret = "a-long-shared-secret",
    });
}
```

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

    // Finished sessions of one user, oldest first, and then away with them.
    foreach (var old in connection.Link.UserManager.Session.LoadList(s => s.User == "alice" && s.Active == false))
        connection.Link.UserManager.Session.Delete(old);
}
```

## Notes

* **The menus need the package.** Without `user-manager`, every call answers that the menu does not exist. RouterOS 6
  had a different User Manager with another menu tree; these classes are RouterOS 7 only (`MinRouterOs = "7"`).
* **Names, not ids.** Profiles, limitations, users and groups refer to each other by name, as on the console.

## See also

* [TikLink](TikLink) — the menu tree.
* [Entity reference](Entity-reference) — the `/user-manager` section lists every class.
* [Reading data](High-level-API-reading-data#filters) — the `LoadList(x => …)` filters.
