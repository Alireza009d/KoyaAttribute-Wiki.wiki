# Localization

Every player-facing message lives under `plugins/KoyaAttribute/langs/`,
one file per language. The plugin ships with `en.yml` (English) and
`fa.yml` (Farsi, written in Latin script). Both are copied to disk on
first run regardless of which one is active, so you can compare them or
switch at any time without needing to redownload anything.

## Switching language

```yaml
# config.yml
Language: "en"
```

Set this to the file name (without `.yml`) you want active, then run
`/koyaattribute reload`.

## Adding a new language

1. Copy `langs/en.yml` to `langs/<code>.yml` — for example `langs/de.yml`
   for German.
2. Translate every value. Leave the keys (the text before each `:`) and
   every `{placeholder}` exactly as they are — only the text around them
   should change.
3. Set `Language: "de"` in `config.yml` and run `/koyaattribute reload`.

## Format

Every string is parsed with [MiniMessage](https://docs.advntr.dev/minimessage/format.html),
Adventure's tag-based text format. Colors, gradients, and formatting all
use tags:

```yaml
title: "<gradient:#8e2de2:#4a00e0><bold>Attribute Shop</bold></gradient>"
```

Common tags: `<red>`, `<green>`, `<gold>`, `<gray>`, `<bold>`,
`<italic>`, `<gradient:#hex:#hex>`. Anything MiniMessage supports works
here.

## Placeholders

Placeholders use `{name}` rather than MiniMessage's own tag syntax, so a
placeholder's value can itself contain color tags (useful for tier
names, which are already styled in the attribute file) without being
double-escaped. Each message's comment in `en.yml` lists which
placeholders it receives — for example:

```yaml
# {tier} = tier display name, {attribute} = attribute display name
purchase-success: "{prefix}<green>You purchased <white>{tier}</white> for <gold>{attribute}</gold>!"
```

Don't remove a placeholder a message expects — the plugin substitutes it
whether or not the translated text still references it, so a missing
`{price}` just means the price silently doesn't appear anywhere in that
particular message.

## Structure

The file is organized into a few top-level sections:

- `prefix` — prepended to every chat message via the `{prefix}`
  placeholder.
- `gui.*` — everything shown inside menus: titles, button labels, item
  lore templates.
- `requirements.*` — the lore line shown for each requirement type when
  a tier is locked (see [Requirements](Requirements)).
- `messages.*` — chat messages for commands and purchase/selection
  outcomes.
- `help` — the lines printed by `/koyaattribute help`.

## Keeping a translation in sync after an update

If a future release adds a new message, it will already exist in
`en.yml`; your translated file simply won't have that key yet, and the
plugin falls back to printing the raw key path (e.g.
`<red>Missing lang key: messages.new-thing`) until you add it. This is
intentional — it makes a missing translation obvious in-game rather than
silently falling back to English, so it doesn't go unnoticed.
