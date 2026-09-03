# Installation

## Requirements

- **Paper 1.19.3 or newer**, or a Paper fork such as Purpur. KoyaAttribute
  relies on Paper's runtime library loader (the `libraries:` entry in
  its plugin.yml) to pull in its database drivers at startup instead of
  bundling them, which keeps the jar under a few megabytes. Vanilla
  Spigot/CraftBukkit does not support this loader, so the plugin will
  fail to enable there. If you must run vanilla Spigot, see
  [FAQ and Troubleshooting](FAQ-and-Troubleshooting#running-on-vanilla-spigot).
- **Java 21** (whatever your Paper build already requires).
- **Vault** plus an economy plugin (EssentialsX, CMI, etc.) if you want
  to charge real in-game money. KoyaAttribute will run without Vault,
  but every tier priced in the `VAULT` economy will show as unavailable
  for purchase until one is installed.

Optional, only needed for specific features:

- **PlayerPoints** — enables the `PLAYERPOINTS` economy.
- **PlaceholderAPI** — enables the `PLACEHOLDER` requirement type.

## Version compatibility

KoyaAttribute resolves vanilla attributes (`SCALE`, `MAX_HEALTH`, and so
on) through the server's own attribute registry when it's available
(Paper/Spigot 1.20.5+), and falls back to the older enum-based lookup
automatically on earlier versions — you don't need to configure
anything for this.

A handful of the example attributes shipped with the plugin use
attributes that only exist on newer Minecraft versions (`SCALE`,
`STEP_HEIGHT`, `ENTITY_INTERACTION_RANGE`, `FALL_DAMAGE_MULTIPLIER`). On
an older server, those specific files simply won't load — the console
prints one warning naming the exact attribute and file, and every other
attribute keeps working normally. Nothing about the plugin itself
requires them.

## First run

1. Drop `KoyaAttribute-<version>.jar` into your server's `plugins` folder
   and restart (or use a plugin manager that supports hot-loading).
2. Start the server once. On this first run the plugin creates:
   ```
   plugins/KoyaAttribute/
   ├── config.yml
   ├── gui.yml
   ├── attributes/
   │   ├── scale.yml
   │   ├── max_health.yml
   │   └── ... (ten more example attributes)
   └── langs/
       ├── en.yml
       └── fa.yml
   ```
3. Open the shop in-game with `/shop` or `/koyaattribute` to confirm the
   default catalogue loads. If something in `attributes/` failed to
   parse, the console will print a warning naming the exact file and
   field — the shop will still open with everything else that loaded
   correctly.
4. Edit the files under `attributes/` to build your own catalogue (see
   [Attributes](Attributes)), adjust `config.yml` for storage and
   economy behavior, and `gui.yml` for how the menus look.
5. After editing any file, run `/koyaattribute reload` instead of
   restarting. The only exception is `Storage.Type` and the MySQL
   connection settings in `config.yml`, which require a restart because
   the connection pool is only built once, at startup.

## Upgrading

Back up your `plugins/KoyaAttribute` folder before replacing the jar.
`config.yml` and `gui.yml` carry a `ConfigVersion` field; if a new
release changes their structure, the plugin backs up your existing file
(e.g. `config-old-4.yml`) next to it and writes the new defaults, rather
than trying to merge the two automatically. Re-apply any custom values
from the backup afterward. Files under `attributes/` and `langs/` are
never touched once they exist — a plugin update will not overwrite your
customized shop entries or translations.

## Database setup (optional)

SQLite requires no setup and is fine for most single servers. For a
network sharing one shop's data across several servers, switch to
MySQL:

```yaml
Storage:
  Type: MYSQL
  MySQL:
    Host: "127.0.0.1"
    Port: 3306
    Database: "koya_attribute"
    Username: "koya"
    Password: "change-me"
```

The plugin creates its own table (`koya_player_attributes`) on first
connect — no manual schema setup is required, just a database and a
user with permission to create tables in it.
