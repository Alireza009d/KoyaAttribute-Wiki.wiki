# Requirements

A tier's `Requirements` list gates it behind extra conditions beyond
price. Every requirement must be met for the tier to become purchasable;
if any fails, the tier shows as locked with the specific unmet
conditions listed in its lore. Requirements never move money or items —
they only check state. Price is handled separately (see
[Economy](Economy)).

Players with `koyaattribute.bypass.requirements` skip every requirement
check. Price still applies.

```yaml
Requirements:
  - Type: PERMISSION
    Value: "koya.tier.giant"
  - Type: XP
    Value: 10
    XpType: LEVEL
```

## PERMISSION

```yaml
- Type: PERMISSION
  Value: "koya.tier.giant"
```

The player must have this permission node.

## XP

```yaml
- Type: XP
  Value: 10
  XpType: LEVEL
```

Minimum experience. `XpType` is `LEVEL` (experience levels, the default)
or `POINTS` (raw experience points). This is a pure check — it does not
consume the player's XP.

## PREVIOUS_ATTRIBUTE

```yaml
- Type: PREVIOUS_ATTRIBUTE
  Value: "scale:1.0"
```

The player must currently own the given tier of a different attribute.
The value is `"<attribute id>:<tier key>"`, matching another attribute
file's name and one of its tier `Key`s.

## MONEY

```yaml
- Type: MONEY
  Economy: VAULT
  Value: 50000
```

The player must currently hold at least this balance in the given
economy. Like XP, this is a pure check — the amount is not withdrawn.
Useful for gating a purchase behind "you're established enough to see
this offer" without actually charging extra.

## ITEM

```yaml
- Type: ITEM
  Value: "NETHERITE_INGOT:1"
```

The player must be carrying at least this many of the given material
anywhere in their inventory. The value is `"<MATERIAL>:<amount>"`;
amount defaults to 1 if omitted (`"NETHERITE_INGOT"` alone also works).

## PLAYTIME

```yaml
- Type: PLAYTIME
  Value: 5
```

Minimum hours played on this server, based on Bukkit's built-in
play-time statistic.

## GAMEMODE

```yaml
- Type: GAMEMODE
  Value: "SURVIVAL"
```

The player must currently be in this game mode (`SURVIVAL`, `CREATIVE`,
`ADVENTURE`, or `SPECTATOR`).

## WORLD

```yaml
- Type: WORLD
  Value: "world_nether"
```

The player must currently be standing in a world with this exact name.

## PLACEHOLDER

```yaml
- Type: PLACEHOLDER
  Placeholder: "%vault_eco_balance%"
  Operator: GREATER_EQUAL
  Value: "10000"
```

Evaluates any PlaceholderAPI expression and compares the result against
`Value`. Requires PlaceholderAPI to be installed; if it isn't, this
requirement is always treated as unmet.

`Operator` is one of:

| Operator | Meaning |
|---|---|
| `EQUALS` | Resolved text matches `Value` exactly (case-insensitive) |
| `CONTAINS` | Resolved text contains `Value` as a substring (case-insensitive) |
| `GREATER_EQUAL` | Resolved value, parsed as a number, is ≥ `Value` |
| `LESS_EQUAL` | Resolved value, parsed as a number, is ≤ `Value` |

Non-numeric results are treated as `0` for the numeric operators.
