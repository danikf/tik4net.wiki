# Scaffolding a custom entity

An entity is an ordinary C# class — see [custom entities](High-level-API-custom-entities) for the
attributes and the conventions. This page is about getting a first draft of one without typing out forty
properties by hand.

## The two sources, and why you need both

Whatever you scaffold with, the division of labour is the same:

* **The router is the source of truth for which fields exist** and for their live values (which is what
  tells you a field is a number, a duration, or an enum). Read a menu with `=detail=` and take the
  **union of field keys across all rows** — different rows expose different optional fields.
* **The documentation is the source of truth for types, defaults and the read-only split.** A `print`
  only shows fields that happen to have a value on some current row; it cannot tell you what the router
  would default to, and it cannot tell you which fields it will refuse to set.

Two things settle the read-only question faster than prose: the **CLI reference**
(<https://manual.mikrotik.com/docs/cli-reference/>) mirrors the menu tree 1:1 and splits *Arguments* from
*Read-only Arguments*; and on a live router, Tab-completing `/some/menu set ` lists exactly the fields
that menu accepts.

## Working in the tik4net repository

The repo ships an **`entity-generator` skill** for AI coding assistants (Claude Code). It runs the whole
workflow above against a live router through the [MCP server](MCP-server) — over *any* transport, so it
can also read the WinBox GUI names — and applies the conventions on this wiki, including a
[`TikField<T?>`](TikField) for every property except `.id`. Ask for an entity for a given path and it scaffolds the class, the extension methods
and the two integration tests.

## Writing one yourself

There is nothing magic in the generated code, and a hand-written entity is a normal thing to contribute.
Copy a neighbouring class in the same folder as a template — `Interface/InterfaceVlan.cs` (enums,
read-only fields, defaults), `Ip/Firewall/FirewallFilter.cs` (ordered menu, a large enum), `Log.cs`
(read-only) — and follow [custom entities](High-level-API-custom-entities). Two reflection tests in CI
check the conventions for you, so a mistake in the attributes fails the build rather than the first load.

---

> **Looking for `tik4net.entitygenerator.exe` / `tik4net.entityWikiImporter.exe`?** The two WinForms
> helpers are not part of tik4net — they emit plain properties, including a non-nullable `bool`/`int`
> carrying the router's default, where the library's convention is a [`TikField<T?>`](TikField). Write entities by hand against
> [custom entities](High-level-API-custom-entities), or use the repository's `entity-generator` skill,
> which scaffolds from a live router over any transport.
