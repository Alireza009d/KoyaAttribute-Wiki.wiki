# Configuration (config.yml)

This page covers `plugins/KoyaAttribute/config.yml` — plugin behavior.
Menu appearance lives in [gui.yml](GUI-Customization.md) instead, and
shop items live under [attributes/](Attributes.md).

## Language

```yaml
Language: "en"
```

Selects which file under `langs/` is active, by name without the `.yml`
extension. See [Localization](Localization.md) for adding your own.

## Profile

```yaml
Profile:
  Enabled: true
  AllowViewingOthers: true
```

- `Enabled` — turns the entire `/profile` feature off. When false, the
  command replies that the feature is disabled instead of opening
  anything.
- `AllowViewingOthers` — when false, `/profile <name>` only works for a
  player's own name; the `koyaattribute.profile.others` permission is
  ignored. Viewing your own profile only ever needs `koyaattribute.use`.

## Storage

```yaml
Storage:
  Type: SQLITE
  SQLite:
    FileName: "data.db"
    Pool:
      MaximumPoolSize: 4
  MySQL:
    Host: "localhost"
    Port: 3306
    Database: "koya_attribute_shop"
    Username: "root"
    Password: ""
    UseSSL: false
    Parameters: "?autoReconnect=true&characterEncoding=utf8"
    Pool:
      MaximumPoolSize: 10
      MinimumIdle: 2
      ConnectionTimeoutMs: 30000
      IdleTimeoutMs: 600000
      MaxLifetimeMs: 1800000
  AutoSaveIntervalMinutes: 5
```

- `Type` — `SQLITE` or `MYSQL`. Changing this requires a restart, not
  just `/koyaattribute reload`, since the connection pool is built once
  at startup.
- The `Pool` blocks tune HikariCP. SQLite only really supports one
  writer at a time, so its pool is kept small on purpose; the MySQL
  defaults are reasonable for a dedicated database server handling
  several hundred concurrent players.
- `AutoSaveIntervalMinutes` — a background safety-net save for online
  players, on top of the save that already happens immediately after
  every purchase or reselection.

## Attributes (behavior)

```yaml
Attributes:
  ApplyOnJoin: true
  AllowReselect: true
  ActivateSelectableOnPurchase: true
  AutoGrantDefaultTier: true
  HideDefaultOnlyInLists: true
```

- `ApplyOnJoin` — re-applies every owned/active tier's value to the
  player when their data finishes loading after joining. Turn this off
  only if you're applying attribute values through some other means.
- `AllowReselect` — for `SELECTABLE` attributes, whether a player can
  switch which owned tier is active from My Purchases without paying
  again. If false, switching still works by buying a different tier
  outright (which re-charges them).
- `ActivateSelectableOnPurchase` — whether buying a new `SELECTABLE`
  tier activates it immediately. `UPGRADE` tiers always activate
  immediately regardless of this setting, since the highest owned tier
  is by definition always the active one.
- `AutoGrantDefaultTier` — the global default for whether a brand-new
  player is automatically given each attribute's `Default:` tier (or its
  first declared tier, if `Default:` isn't set) for free. Any individual
  attribute file can override this with its own `AutoGrantDefault:`
  field — see [Attributes](Attributes.md#default-tier).
- `HideDefaultOnlyInLists` — if a player owns nothing but the free
  auto-granted default tier of an attribute, hide that attribute from
  My Purchases and Profile entirely. It isn't really a purchase yet,
  just the baseline everyone starts with.

## Economy

```yaml
Economy:
  Default: VAULT
  DecimalFormat: "#,##0.##"
```

- `Default` — which economy a tier's price uses when it doesn't specify
  one explicitly. See [Economy](Economy.md) for the full pricing format,
  including requiring several economies on one tier.
- `DecimalFormat` — a `java.text.DecimalFormat` pattern used wherever a
  raw number needs formatting (mostly as a fallback if an economy
  provider doesn't supply its own formatting).

## Update checker

```yaml
UpdateChecker:
  Enabled: true
  NotifyOnJoin: true
```

- `Enabled` — whether the plugin checks SpigotMC for a newer version at
  startup at all.
- `NotifyOnJoin` — whether players with `koyaattribute.notify.update`
  (op by default) get a chat message on join when a newer version was
  found.

Which SpigotMC resource id to poll is a constant in the plugin's main
class rather than a config option, since it's meant to be set once by
whoever builds the jar, not changed per-server.

## Debug

```yaml
Debug: false
```

Reserved for more verbose console logging in future versions.
