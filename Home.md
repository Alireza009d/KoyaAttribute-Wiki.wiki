# KoyaAttribute

KoyaAttribute is a Paper plugin that turns vanilla Minecraft attributes
(Scale, Max Health, Movement Speed, Attack Damage, and more) into a
purchasable shop. Players spend in-game currency to unlock tiers of an
attribute, either picking one option among several (cosmetic-style
choices like player size) or climbing a fixed ladder of upgrades
(progressive boosts like extra hearts).

Every part of the plugin is file-based and hot-reloadable: the shop
catalogue, the menu appearance, and the player-facing text each live in
their own place, so a server owner can hand off translation or menu
styling work without touching plugin behavior.

## Pages

- [Installation](Installation.md) — requirements, first run, folder layout
- [Configuration](Configuration.md) — `config.yml` reference
- [Attributes](Attributes.md) — writing shop entries under `attributes/`
- [Requirements](Requirements.md) — the nine requirement types tiers can be gated behind
- [Economy](Economy.md) — pricing, multi-economy purchases, adding a provider
- [GUI Customization](GUI-Customization.md) — `gui.yml`, layouts, sounds, custom patterns
- [Commands and Permissions](Commands-and-Permissions.md)
- [Localization](Localization.md) — translating the plugin, adding a language
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting.md)

## At a glance

| Feature      | Details |
|--------------|---|
| Storage      | SQLite by default, MySQL supported, pooled with HikariCP |
| Economy      | Vault, PlayerPoints, or both at once per tier |
| Requirements | Permission, XP, previous attribute owned, money held, item held, playtime, game mode, world, PlaceholderAPI expression |
| Menus        | Shop, My Purchases, per-attribute view, read-only profile card |
| Version      | 1.19.3+ — see [Installation](Installation.md) |
