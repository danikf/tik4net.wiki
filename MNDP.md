# Mikrotik Network Discovery Protocol
Supported by tik4net (no open connection needed).

```cs
var items = MndpHelper.Discover();
foreach(var item in items)
{
  Console.WriteLine(item.IPV4 + " : " + item.Identity);
}
```