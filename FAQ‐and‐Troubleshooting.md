# FAQ and Troubleshooting

## An item in the shop shows a red "⚠ Config Error" barrier

This is intentional — it replaces what would otherwise be an unlabeled,
confusing blank item. The console will have a matching warning naming
the exact attribute file and field that failed to load, most commonly:

- **Missing `Display:` section** on a tier — add one.
- **Unknown material** in `Item:` — check the spelling against the
  current `Material` enum for your server version; names occasionally
  change between Minecraft versions.

Fix the file and run `/koyaattribute reload`; you don't need to restart.

## An attribute doesn't appear in the shop at all

Check the console around startup for a line like:

```
[example] Unknown Bukkit Attribute 'FOO' (tried registry key 'foo') - skipping this attribute entirely.
```

This means the `Attribute:` value in that file doesn't match any
attribute your server version knows about. Attribute names occasionally
change between Minecraft versions (some had a `GENERIC_` prefix in
older APIs) — check the `Attribute` registry for your exact server
version.

## Running on vanilla Spigot

KoyaAttribute pulls in its database drivers at runtime through Paper's
library loader instead of bundling them in the jar, which keeps it
small. Vanilla Spigot/CraftBukkit doesn't have that loader, so the
plugin cannot enable there — Paper or a Paper fork (Purpur, etc.) is
required.

## Can I run this alongside another plugin that also uses `/shop`?

Yes. `/shop`, `/purchases`, and `/profile` are ordinary Bukkit commands,
not forced overrides — if another plugin already registered one of
those names first, Bukkit simply doesn't bind KoyaAttribute to the bare
name, and it remains reachable through `/koyaattribute shop`,
`/koyaattribute purchases`, or `/koyaattribute profile` regardless.

## Does this store player data across a network?

Only if you configure MySQL and point every server in the network at
the same database (see [Installation](Installation#database-setup-optional)).
SQLite is per-server storage.

## Why does a `SELECTABLE` attribute's tier stay grayed out even though I have the money?

`SELECTABLE` and `UPGRADE` tiers both check `Requirements` in addition
to price — hover the tier to see which specific requirement is unmet.
For `UPGRADE` attributes specifically, tiers must also be bought in
order: the tier immediately before it must already be owned.

## I changed `gui.yml` but the menu didn't update

Run `/koyaattribute reload`. If a specific value still doesn't seem to
apply, double-check indentation — a misplaced key under the wrong
section is the most common cause, and YAML doesn't warn about a value
sitting one level too deep or too shallow.

## Where is player data stored?

In a single table, `koya_player_attributes`, in either the local SQLite
file (`plugins/KoyaAttribute/data.db`) or your configured MySQL
database. Each row is one owned tier for one player, with a flag for
whether it's currently active.
