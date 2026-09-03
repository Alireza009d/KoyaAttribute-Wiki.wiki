# Attributes

Every shop entry is one file under `plugins/KoyaAttribute/attributes/`.
The file name, without `.yml`, becomes the attribute's id — used in
`/koyaattribute give`, in `PREVIOUS_ATTRIBUTE` requirements, and so on.
Add a file to add an entry to the shop; delete or rename one to remove
or rename it. Nothing outside `attributes/` needs to change.

## Minimal example

```yaml
Icon:
  Item: PLAYER_HEAD
  Name: "<gradient:#55efc4:#00b894>Player Scale</gradient>"
  Lore:
    - "<gray>Change how big or small"
    - "<gray>your character looks."

Attribute: SCALE
Type: SELECTABLE

Upgrades:
  - Key: "1.0"
    Value: 1.0
    Display:
      Item: FEATHER
      Name: "<white>Normal (x1.0)</white>"
      Lore:
        - "<gray>Your regular, default size."
    Price: []
    Requirements: []
```

## Top-level fields

| Field | Required | Description |
|---|---|---|
| `Attribute` | yes | A vanilla Bukkit attribute name (`SCALE`, `MAX_HEALTH`, `MOVEMENT_SPEED`, `ATTACK_DAMAGE`, `ARMOR`, `LUCK`, ...). Matched case-insensitively against the server's attribute registry. |
| `Type` | yes | `SELECTABLE` or `UPGRADE` — see below. |
| `Icon` | no | The item shown for this attribute in the Shop list. If omitted, the first tier's `Display` is reused. |
| `Upgrades` | yes | A list of tiers — see below. |
| `Default` | no | The tier `Key` auto-granted to new players. Defaults to the first declared tier if omitted. |
| `AutoGrantDefault` | no | Per-attribute override of `Attributes.AutoGrantDefaultTier` in config.yml. |
| `CountDefaultInProgress` | no | Set to `false` to exclude the default tier from progress bars, e.g. showing `0/2` instead of `1/2` for a player who has only ever received the free default. |

## SELECTABLE vs UPGRADE

**`SELECTABLE`** attributes let a player own several tiers at once, but
only one is active at a time. Tiers can be bought in any order, subject
to their own requirements. Good fit for anything closer to a cosmetic
choice than a linear power increase — Scale, Movement Speed, Luck.

**`UPGRADE`** attributes must be bought strictly in the order they're
declared in the file. The highest tier owned is always the active one.
Good fit for a progression ladder — Max Health, Attack Damage, Armor.

## Tiers (the `Upgrades` list)

Each entry is one purchasable tier:

```yaml
Upgrades:
  - Key: "2"
    Value: 26.0
    Display:
      Item: GOLDEN_APPLE
      Name: "<white>Tier 2 (13 hearts)</white>"
      CustomModelData: 21
      Lore:
        - "<gray>A modest boost to your health pool."
    Price:
      - Economy: VAULT
        Price: 15000
    Requirements:
      - Type: XP
        Value: 10
        XpType: LEVEL
```

| Field | Description |
|---|---|
| `Key` | The tier's unique id within this attribute, as a plain string. Used in `/koyaattribute give`, `PREVIOUS_ATTRIBUTE` requirements, and stored as-is in the database. |
| `Value` | The number applied to the vanilla attribute's base value when this tier is active. |
| `Display` | The item shown for this tier: `Item`, `Name`, `Amount` (optional, default 1), `CustomModelData` (optional), `Lore` (optional list). Supports the `{attribute}`, `{tier}`, and `{value}` placeholders, in addition to whatever the surrounding menu adds. |
| `Price` | A list of costs — see [Economy](Economy.md). An empty list (`[]`) means the tier is free. |
| `Requirements` | A list of gates the player must satisfy before buying — see [Requirements](Requirements.md). An empty list means no extra requirements beyond price and (for UPGRADE) owning the previous tier. |

### Why `Key` is a field, not a map key

Earlier drafts of this format used the tier id as a YAML map key
directly (`"0.8": { ... }`). That breaks in a specific, easy-to-miss
way: Bukkit's configuration system treats a literal `.` as a path
separator, so a section effectively named `"0.8"` gets silently split
into a nested `0` → `8` structure and becomes unreachable under its
intended key. Using a `Key:` field sidesteps that entirely, since it's
just a string value, not a section name. Any tier id — including ones
that look like decimals — is safe to use.

## Default tier

```yaml
Attribute: ARMOR
Type: UPGRADE
Default: "1"
AutoGrantDefault: true
```

If `Attributes.AutoGrantDefaultTier` is enabled (the default), a
brand-new player is given this tier for free and it's activated
immediately — no purchase needed. This is meant to represent the
vanilla baseline everyone starts with, so players only pay to go beyond
it. `AutoGrantDefault` on the attribute itself overrides the global
setting for that one attribute; see the `luck.yml` example shipped with
the plugin, which opts out so players must manually claim even the free
tier.

## Cross-attribute requirements

A tier can require owning a tier of a *different* attribute:

```yaml
Requirements:
  - Type: PREVIOUS_ATTRIBUTE
    Value: "max_health:2"
```

The value is `"<attribute id>:<tier key>"`, matching another file's name
and one of its tier `Key`s exactly.

## Full reference

The plugin ships twelve example attributes covering both types and every
requirement type — Scale, Max Health, Movement Speed, Attack Damage,
Knockback Resistance, Jump Strength, Armor, Armor Toughness, Luck, Step
Height, Reach, and Fall Damage Reduction. Reading through a few of them
alongside this page is the fastest way to see the format in context.
