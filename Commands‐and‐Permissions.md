# Commands and Permissions

## Commands

`/koyaattribute` (aliases `/ka`, `/kas`) is the main command. `/shop`,
`/purchases`, and `/profile` are separate, independently-registered
commands rather than aliases of it, so none of them force-claim a
command name another plugin already owns — if e.g. `/shop` is taken on
your server, Bukkit simply doesn't bind ours to that bare name, and
`/koyaattribute shop` still works as a guaranteed fallback.

| Command | Permission | Description |
|---|---|---|
| `/koyaattribute`, `/shop` | `koyaattribute.use` | Opens the attribute shop |
| `/koyaattribute purchases`, `/purchases` | `koyaattribute.use` | Opens your purchases menu |
| `/koyaattribute profile [player]`, `/profile [player]` | `koyaattribute.use` (self) / `koyaattribute.profile.others` (others) | Opens a read-only profile card |
| `/koyaattribute reload` | `koyaattribute.admin` | Reloads config.yml, gui.yml, every attribute file, and the active language file |
| `/koyaattribute open <player>` | `koyaattribute.admin` | Opens the shop for another player |
| `/koyaattribute give <player> <attribute> <tier>` | `koyaattribute.admin` | Grants and activates a specific tier, bypassing price and requirements |
| `/koyaattribute version` | none | Shows the running version and whether an update is available |
| `/koyaattribute help` | none | Lists the sub-commands |

## Permissions

| Node | Default | Description |
|---|---|---|
| `koyaattribute.use` | `true` | Opens the shop, purchases menu, and your own profile |
| `koyaattribute.admin` | `op` | `reload`, `open`, and `give` |
| `koyaattribute.bypass.requirements` | `op` | Skips every requirement check (permission, XP, previous-attribute, and so on) on any purchase. Price is never bypassed. |
| `koyaattribute.profile.others` | `true` | View another player's `/profile`. Also gated by `Profile.AllowViewingOthers` in config.yml. |
| `koyaattribute.notify.update` | `op` | Receive the "a new version is available" message on join |

`koyaattribute.use` and `koyaattribute.profile.others` default to
`true` (every player) rather than `op`, since browsing the shop and
viewing profiles are meant to be available to everyone out of the box.
Restrict them through your permissions plugin if you'd rather gate
access behind a rank.
