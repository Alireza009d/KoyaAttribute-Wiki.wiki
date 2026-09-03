# Economy

## Pricing a tier

A tier's `Price` is a list of costs, each naming an economy and an
amount:

```yaml
Price:
  - Economy: VAULT
    Price: 1000
```

An empty list means the tier is free:

```yaml
Price: []
```

## Requiring more than one economy

A tier can require several economies at once — for example, real
in-game money *and* a secondary points currency:

```yaml
Price:
  - Economy: VAULT
    Price: 1000
  - Economy: PLAYERPOINTS
    Price: 10
```

Every listed economy is checked for a sufficient balance *before* any of
them are charged. If all checks pass, the plugin withdraws from each in
turn; if a withdrawal unexpectedly fails partway through (for example, a
balance changed concurrently), everything already withdrawn during that
attempt is deposited back automatically, so a player is never left
charged for a tier they didn't end up receiving.

## Built-in economy providers

| Id | Backed by | Notes |
|---|---|---|
| `VAULT` | Whatever economy plugin is registered with Vault (EssentialsX, CMI, etc.) | The default if a tier's price entry doesn't specify `Economy` |
| `PLAYERPOINTS` | The PlayerPoints plugin | Amounts are treated as whole points |

If the economy a tier is priced in isn't installed or available, that
tier shows as unavailable rather than throwing an error, with a message
telling the player to contact an administrator.

## Setting the default economy

```yaml
# config.yml
Economy:
  Default: VAULT
```

Used when a price entry's `Economy` field is omitted entirely (as
opposed to an empty `Price: []`, which still means "free").
