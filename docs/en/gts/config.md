# Zian GTS configuration

Zian GTS has two configuration files, both in `config/ziangts/` on the server. The market limits can also be changed without touching files, using the in-game editor.

## `market.json`: market limits

- **Path:** `config/ziangts/market.json`
- **Created:** at server start, with the default values, if it does not exist.
- **When it is read:** at server start, with `/ZianGTS admin reload` and when saving from the in-game editor. Changes are applied live, without a restart.

| Key | Type | Default | What it does |
|---|---|---|---|
| `formatVersion` | number | `1` | Format version. Written by the mod. If it is higher than your version understands, the file is rejected and left untouched. |
| `maxOffersPerPlayer` | integer (1 to 1000) | `20` | Offers each player can have listed at once. |
| `offerLifetimeHours` | integer (1 to 8760) | `48` | Hours a new offer lasts before it is returned to its owner. |
| `minPrice` | integer (1 or more) | `1` | Lowest price that can be asked. |
| `maxPrice` | integer (equal to or greater than `minPrice`) | `9223372036854775807` | Highest price that can be asked. The default is the largest possible value, i.e. no practical limit. |
| `maxTotalOffers` | integer (1 to 1000000) | `20000` | Total offers in the whole market at once. |

If a key is missing, its default is used. Prices are asked in the AVECOINS coins and tickets that the player picks when publishing.

```json
{
  "formatVersion": 1,
  "maxOffersPerPlayer": 20,
  "offerLifetimeHours": 48,
  "minPrice": 1,
  "maxPrice": 9223372036854775807,
  "maxTotalOffers": 20000
}
```

!!! warning "An invalid `market.json`"
    - **At startup:** if the file has an out-of-range value or is not valid JSON, **the market does not open** (the server does). The reason appears in the log and in `/ZianGTS status`. Fix the file or delete it to go back to the defaults, and restart.
    - **With `/ZianGTS admin reload`:** if the file is not valid, **nothing is changed** and the command tells you why.

!!! note "What happens to existing offers"
    If you lower a limit below what already exists, nothing is deleted: it only prevents listing more. Offers already published keep their expiry; the new period only counts for new ones.

## `messages.json`: message prefix

- **Path:** `config/ziangts/messages.json`
- **Created:** the first time the mod sends a message with a prefix.
- **When it is read:** whenever the mod needs the prefix, at most every 5 seconds, and only if the file has changed. No restart needed.

| Key | Type | Default | What it does |
|---|---|---|---|
| `prefix` | text (up to 32 characters, no control characters) | `Rassvet` | Name shown in front of GTS messages: `✦ Rassvet » message`. |

```json
{
  "prefix": "Rassvet"
}
```

Change `Rassvet` to your server's name. If the file is not valid (empty, too long or over 4096 bytes), the mod warns in the log and keeps the last prefix that worked.

## In-game editor: market limits

The same five limits can be edited in an in-game screen, without opening the file.

**How to open it:** type `/ZianGTS admin editor` (or `/gts admin editor`) in game. It only works from a player, not from the console.

**Who can:** anyone with `ziangts.admin.editor` (by default, OP 2). The server checks it again when saving.

![GTS market settings editor](../assets/capturas/gts-editor.png){ loading=lazy }

**What can be edited** ("GTS market settings" screen):

| Screen field | `market.json` key |
|---|---|
| Max offers per player | `maxOffersPerPlayer` |
| Offer lifetime (hours) | `offerLifetimeHours` |
| Minimum price | `minPrice` |
| Maximum price | `maxPrice` |
| Max offers in the whole market | `maxTotalOffers` |

**How to use it:**

1. Type the numbers (only digits are accepted). Hover over the field **name** (on the left) to see a help text with its range and default value.
2. If a value is not valid, the field is marked red with the reason and the Save button does not activate.
3. Press **Save**. The button changes to **Confirm** and warns that it "Applies instantly to the whole server".
4. Press **Confirm**. The limits are applied at once. If you change a number before confirming, you must press Save again.
5. The **Default values** button fills the fields with the values from the table above (it does not save until you confirm). **Cancel** closes without changing anything.

**Backup and undo:** every time you save, the mod keeps the previous version in `config/ziangts/market.json.bak`. To go back, type `/ZianGTS admin editor deshacer` ("deshacer" is Spanish for "undo"): it restores that copy and applies it immediately. Only one copy is kept (from the last save). If you run it twice in a row, you go back to the version from before the undo.

Saving is atomic (it writes a temporary file and replaces the original at the end), so a power cut does not leave a half-written `market.json`. Changes are recorded in the server log with the `[ZIAN-AUDIT]` tag, the player who made them and the values before and after.

!!! tip "Editing by hand"
    If you edit `market.json` with a text editor, the change **does not create** a `.bak`. Apply the changes with `/ZianGTS admin reload`.

## SQLite storage (optional)

By default, Zian GTS saves its data in normal files inside `<world>/ziangts-v2/`. There is an optional mode that moves them to an SQLite database at `<world>/zian-storage/gts.db`, marked in `<world>/zian-storage/storage.properties` with the line `gts=sqlite-v1`. That mode uses the SQLite driver from [Zian Core](../core/index.md).

With SQLite mode already active, `storage.properties` accepts these keys for GTS:

| Key | Default | What it does |
|---|---|---|
| `gts.history-days` | `90` | Days the history detail is kept (7 to 3650). |
| `gts.inactive-days` | `30` | Days without logging in to consider a player inactive (1 to 3650). |

They are changed with `/zianstorage gts retention <historyDays> <inactiveDays>` (see [Commands](commands.md)). Cleanup runs with the server stopped and does not touch unresolved operations or unclaimed earnings.

!!! warning "Pending"
    The procedure to enable SQLite mode on an existing server is not documented yet. It is done with a tool that runs with the server stopped, but its exact usage is not confirmed for administrators. Do not enable it without asking first and without a full world backup.
