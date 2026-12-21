# Zian GTS

Zian GTS is a Pokémon market (GTS) for servers with Cobblemon. Players list Pokémon from their party, browse offers, buy with a confirmation step, withdraw their own listings and collect their sales from a native interface. Payments are made with AVECOINS coins and tickets.

Every purchase goes through an operations journal: if the server crashes in the middle of an operation, the market locks and the administrator reviews what happened before reopening it. The market limits (offers per player, expiry, prices) are changed in game.

## Next version 1.1.1

!!! note "In preparation"
    This version is not published yet. The following arrives with it.

- Only `/zianstorage gts` changes: the root no longer requires OP 3 by itself, the `gts` branch checks `ziangts.admin.storage` (without LuckPerms, OP 3), a wildcard does not grant that node and on Youer the mod opens the root. See [Commands](commands.md#storage) and [Permissions](permissions.md).

## What's new in 1.1.0

- Market operations are written to a **journal** (append-only, with checksums and checkpoints) on SQLite. If the journal is damaged, the market switches to **read-only** instead of carrying on.
- Pokémon bought back by their seller are reconciled by UUID when the player logs in.
- In-game editor and hot reload for `market.json`.
- Expired listings are returned to their owner automatically.
- History pages have a maximum size.
- Every `/ZianGTS` subcommand requires an explicit permission.
- AVECOINS failures are reported as failures.
- Fully translated texts and interface fixes.
- **Requires [Zian Core](../core/index.md)** on the server and clients: it provides the SQLite driver, which is why the file is much smaller.

## Requirements

| Requirement | Version | Required |
|---|---|---|
| Minecraft | 1.21.1 | Yes |
| NeoForge | 21.1.228 or higher | Yes |
| Java | 21 | Yes |
| Cobblemon | 1.8.2 up to 1.8.x (not 1.9) | Yes |
| Kotlin for Forge | 5.10 up to 5.x | Yes |
| [Zian Core](../core/index.md) | 1.0.0 or higher | Yes |
| AVECOINS | 2.5 and 3.0 checked; other versions work if their wallet classes match | See warning |
| LuckPerms | any (mod or plugin) | Optional, server only |

This guide covers **Zian GTS 1.1.0** (tested with NeoForge 21.1.268, Cobblemon 1.8.4 and Kotlin for Forge 5.13).

!!! warning "AVECOINS is optional on paper only"
    The mod declares AVECOINS as optional, but at startup it checks its wallet and, if it is missing or does not match, **the market stays closed** (the server keeps running). Install AVECOINS if you want the market to open.

## Installation

1. On the server, put these files in the `mods` folder: Zian GTS, Zian Core, Cobblemon, Kotlin for Forge and AVECOINS. LuckPerms is optional.
2. Put **the same mod files** (Zian GTS, Zian Core, Cobblemon, Kotlin for Forge and AVECOINS) in the `mods` folder of every client. Both sides must have the same Zian GTS version.
3. Start the server and check the log. When the market is ready, a line similar to "Zian GTS V2 runtime ready" appears.
4. Join the game and type `/gts` (or `/ZianGTS`). The "GTS Market" screen should open.

!!! tip "Before updating"
    Stop the server and back up the world and `config/`. Then replace the old file with the new one (do not keep both). See [Backups](../backups.md).

## Where the files are created

| What | Where | When |
|---|---|---|
| Market limits | `config/ziangts/market.json` | At server start, if it does not exist |
| Message prefix | `config/ziangts/messages.json` | The first time the mod sends a message |
| Market data, operations journal, history and recovery | `<world>/ziangts-v2/` | At server start |

Inside `<world>/ziangts-v2/` you will find, among others, `market-v2.state` (offers and proceeds), `transactions-v2.wal` (operations journal), `history-v2.wal` (history), `reconciliation-v1.log` and the `recovery/` folder. **Do not delete or edit** these files to "fix" an error: use the recovery commands on the [Commands](commands.md) page.

## What the player sees

When opening `/gts` the player sees the tabs **Market**, **My listings**, **Publish**, **Earnings** and **History**. They can search by species or seller, filter (Shiny, Alpha, Legendaries…), sort (newest, price, level…), view each Pokémon's details and confirm every purchase or withdrawal. Expired listings stop showing in the public market, but their owner can still withdraw them.

![GTS market showing the list of Pokémon offers](../assets/capturas/gts-mercado.png){ loading=lazy }
![Publish Pokémon screen with currency and sale price](../assets/capturas/gts-publicar.png){ loading=lazy }

## Next pages

- [Commands](commands.md): player and administration commands.
- [Permissions](permissions.md): LuckPerms nodes and defaults.
- [Configuration](config.md): `market.json`, messages and the in-game editor.
