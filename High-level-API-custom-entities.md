Sometimes you want to use custom entity instead of using prepared one. The typical reasons are:
* Original entity is large - you want to use just subset of fields.
* There is not provided entity in core library (finaly you can share your entity with others :-) )

For basic ideas about entities see [this wiki page](High-level-API-entities). On this tutorial I will try to explain details about O/R mapper logic. If you want to test pure API commands to be sure about protocol, see [notice about console project](https://github.com/danikf/tik4net/wiki/Communication-debugging-&-testing)

# Main logic
Mapper scans entity for its attributes and then performs operations. The only two things that are important are:
* **attributes**
* **property types**

## Attributes
### TikEntity
Attribute that is used to decorate tik entity class. Every entity class have to be decorated by this attribute to enable O/R mapper logic.
* **EntityPath**: The entity path in API notation (/ip/firewall/mangle).
* **IsReadOnly**:  If the whole entity is R/O.
* **IsOrdered**: If entity list is ordered (move operation does make sense)
* **IncludeDetails**: If entity should be loaded with **=detail=** option.
* **IncludeProplist**: If entity fields should be listed explicitly via **.proplist** option.
* **IsSingleton**:  If entity exists in single instance. (for example /system/resource) Read it with
  `LoadSingle`; a `Save` sends `/path/set` **without** an `.id`, so a singleton entity needs no `Id`
  property. Set this whenever the menu holds one object — without it `Save` demands an `.id` and throws.

```cs
[TikEntity("/log", IsReadOnly = true)]
public class Log
```

### TikProperty
Attribute to mark object property as readable/writable from/to mikrotik router. Every entity property have to be decorated by this attribute to enable O/R mapper logic. 
* **FieldName**: Gets the name of the property (on mikrotik).
* **IsMandatory**: Gets a value indicating whether this property is mandatory - should be always present in loaded resultset.
* **IsReadOnly**: If the property is R/O (should not be updated during save modified entity).
* **DefaultValue**: The property's default, written **the way the router spells it** — `"no"`/`"yes"` for a
  `bool`, the `[TikEnum]` value for an enum, never a C# literal like `"False"`. The mapper compares the
  serialized property against it to decide whether the field is worth sending on `/add`: equal means "leave
  it out and let the router choose", so a value the serializer can never produce means the field is sent on
  every create and every set. On a **nullable** property this is the *router's* default — an unassigned
  property is `null` and is never sent, so the default only decides whether an explicitly assigned value is
  worth repeating.

> **Declare a writable flag as `bool?`, a read-only one as `bool`.** A flag has three states on the router
> (`yes`, `no`, "you did not say") and only `bool?` can hold all three; a plain `bool` makes an unassigned
> property indistinguishable from an explicit `false`, and there is no `DefaultValue` that repairs it.
> A unit test enforces this over every entity.
>
> **The same goes for a number or an enum that carries the router's default.** An unassigned `int` is `0`
> and an unassigned enum is its *zero member*, neither of which is "you did not say" — so the field is sent
> on every create, with `0` (which the router usually rejects: `value out of range`) or with whatever the
> enum happens to list first. Make the property `int?` / `MyEnum?` and leave the router's default declared.
> Do **not** instead set `DefaultValue` to the CLR default: that silently drops an explicitly assigned value,
> and `0` is meaningful on plenty of fields (`max-sessions=0` is *unlimited*). A property whose constructor
> already assigns the router's default is fine as it is. Unit tests enforce both rules.
* **UnsetOnDefault**: If unset command should be called when saving modified object and marked property contains DefaultValue or null (set to default value will be used when false).
* **IsFreeText**: The field holds free-form text that may contain `;`, `=` or newlines — a file body, a script source. Those are exactly the separators of the CLI's unescaped `as-value` output, which cannot represent such a value at all, so marking the property makes the O/R mapper read the whole entity through `:serialize to=json` on CLI transports (`Telnet`/`Ssh`/`MacTelnet`/`WinboxCli`/`WinboxCliMac`). Other transports frame their values themselves and are unaffected. Needs RouterOS 7.13+; see [Command translation on non-API transports](Command-translation-on-non-API-transports) for the fallback and for why a binary file body is lossy on every transport.

```cs
    [TikEntity("/log", IsReadOnly = true)]
    public class Log
    {
        [TikProperty(".id", IsReadOnly = true, IsMandatory = true)]
        public string Id { get; private set; }

        [TikProperty("message", IsReadOnly = true, IsMandatory = true)]
        public string Message { get; private set; }

        [TikProperty("time", IsReadOnly = true, IsMandatory = true)]
        public string Time { get; private set; }
       
        // ...
```

## Property types
Handled properties should be of some specific supported types or enums. Property setter could be private - reflection is used to set property value.

NOTE: For details about implementation see TikEntityPropertyAccessor methods.

NOTE2: Many mikrotik fields seams to be typed (time, MAC, ...) but finally supports exotic values like **none** (and these values are different for different mikrotik versions). This is the main reason for many of these properties are left as untyped strings.

### Regular types
* **string**
* **int**
* **long**
* **bool**: supported variants: yes/no (R/O: true/false)

### Enums
Engine supports custom enum types; enum items should be decorated with the **TikEnum** attribute to allow the O/R mapper to work.
```cs
public enum ActionType
{
    [TikEnum("accept")]
    Accept,

    [TikEnum("add-dst-to-address-list")]
    AddDstToAddressList,
```
# Creating custom entity
## Conventions
* **Class names** correspond to the API path.
```
/ip/firewall/filter is tik4net.Objects.Ip.Firewall.FirewallFilter (class name is taken from last two parts of API path)
```
For nested classes both sub-namespace and three part names are allowed.

**Subnamespace** - used when there will be more than two classes in this sub-namespace:
```
ip/dns - tik4net.Objects.Ip.IpDns
ip/dns/cache - tik4net.Objects.Ip.Dns.DnsCache
```

**Three part names** - used when there will be only one class in hypothetical subnamespace:
```
ip/hotspot/user - tik4net.Objects.Ip.Hotspot.HotspotUser
ip/hotspot/user/profile - tik4net.Objects.Ip.Hotspot.HotspotUserProfile
```

* **Property names** correspond to MikroTik field names.
```
add-mac-cookie - AddMacCookie
```

* **Enum names** correspond to MikroTik value names
```
accept - Accept
```
## Where to look up the properties

MikroTik's **[CLI reference](https://manual.mikrotik.com/docs/cli-reference/)** mirrors the RouterOS menu
tree 1:1, so the URL follows straight from your `[TikEntity]` path — `/tool/ip-scan` becomes
<https://manual.mikrotik.com/docs/cli-reference/tool/ip-scan/>. It is usually the fastest source for a
new entity because it already splits the properties the way the attributes do:

* **Arguments** → writable properties, each with its type (`iface_enum`, `ipRange`, `num`, `macAddr`, …).
* **Read-only Arguments** → the ones that need `IsReadOnly = true`.
* **Flags** → single-letter status flags (`D` / *dhcp*), normally read-only bools.
* **Package:** / **Conditions:** in the header — a missing package (e.g. `advanced-tools`) is the usual
  reason a path is absent on a live router.

It does **not** list default values; for those use the per-feature pages on
[help.mikrotik.com](https://help.mikrotik.com/docs/) or read them off the router.

## Tools
You can create entity class manually, but if you want some help, see [this wiki page](High-level-API-tools).
