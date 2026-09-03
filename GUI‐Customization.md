# GUI Customization (gui.yml)

`plugins/KoyaAttribute/gui.yml` controls how every menu looks: sizes,
slots, colors, sounds, and layout. Plugin behavior lives in
[config.yml](Configuration) instead; text lives under
[langs/](Localization).

## Sounds

```yaml
Sounds:
  Click: "UI_BUTTON_CLICK"
  Purchase: "ENTITY_PLAYER_LEVELUP"
  Select: "ENTITY_EXPERIENCE_ORB_PICKUP"
  Error: "ENTITY_VILLAGER_NO"
```

Any valid Bukkit `Sound` name. `Click` plays on ordinary navigation,
`Purchase` on a successful buy, `Select` on switching a `SELECTABLE`
attribute's active tier, `Error` on anything that fails (insufficient
funds, unmet requirements, and so on).

## Progress bar

```yaml
ProgressBar:
  Enabled: true
  Length: 10
```

The `[■■■░░░░░░░]` bar shown for both `SELECTABLE` and `UPGRADE`
attributes (tiers owned out of the total), independent of attribute
type. `Enabled` turns it off everywhere at once; `Length` is the number
of characters in the bar. The fill/empty characters and their colors are
defined in the active language file
(`gui.common.progress-bar-filled` / `-empty`), not here.

## Pagination

```yaml
Pagination:
  ShowPageNumberInTitle: true
```

Appends `[page/total]` to a menu's title once it has more than one page
— for example "Attribute Shop [1/2]".

## Per-menu layout

Each menu (`Shop`, `AttributeView`, `Purchases`, `Profile`) has its own
section with a `Size` (a multiple of 9), navigation slot numbers, and
colors:

```yaml
Shop:
  Size: 45
  PreviousPageSlot: 39
  NextPageSlot: 41
  PurchasesSlot: 44
  BorderItem:
    Material: PURPLE_STAINED_GLASS_PANE
    Name: " "
  FillerItem:
    Material: BLACK_STAINED_GLASS_PANE
    Name: " "
```

- `BackSlot` / `PreviousPageSlot` / `NextPageSlot` — where the
  navigation buttons sit in the bottom row. Omit a slot number to hide
  that button (Previous/Next still only appear when there's actually a
  previous/next page to go to).
- `PurchasesSlot` (Shop, AttributeView) / `ShopSlot` (Purchases) — the
  shortcut button between the Shop and My Purchases.
- `InfoSlot` (AttributeView only) — where the summary item (active tier
  + progress bar) sits above the tier list.
- `HeadSlot` / `HeaderAccent` (Profile only) — where the target player's
  head sits in the decorated top row, and the accent color around it.
- `BorderItem` — the accent color framing the content area on the
  left/right of every row (the default "framed card" look).
- `FillerItem` — the plain filler for the leftover bottom-row slots
  around the navigation buttons.

## Fully custom layouts

By default, every menu computes its own border automatically: the
leftmost and rightmost column of every content row become the border,
leaving a 7-wide content area in the middle. To take full manual control
instead, list exact slot numbers yourself:

```yaml
Shop:
  Size: 45
  ContentSlots: [10,11,12,13,14,15,16, 19,20,21,22,23,24,25, 28,29,30,31,32,33,34]
  BorderSlots: [9,17, 18,26, 27,35]
```

When `ContentSlots` and/or `BorderSlots` are present, they completely
replace the automatic layout for that menu — slots are counted
left-to-right, top-to-bottom, starting at 0. This lets you build any
pattern: a single column, an L-shape, no border at all, or a layout with
more or fewer usable slots than the default.

## Item lore placeholders

Every tier's `Display` `Name`/`Lore` in an attribute file supports
`{attribute}`, `{tier}`, and `{value}`, in addition to whatever the
surrounding lang file template adds (like `{price}` or `{progress}`).
This means the shop item's own text — not just the extra state lines the
plugin appends — can reference the tier's numbers directly.
