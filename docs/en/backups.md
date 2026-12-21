# Backups

The Zian mods store money, Pokémon, rewards and player progress. A good backup saves you from a disk failure, a bad update or a configuration mistake.

## Basic rules

1. **Stop the server** before copying or updating. Some mods keep journals and locks open while running (the GTS, for example), and a backup made while running can end up half done.
2. **Copy the world and `config/` together**, from the same date. Data and configuration go hand in hand. When restoring, put everything back together, with the same mods.
3. **Do not delete or edit** journals (`.wal`), receipts, files in the `recovery` folder or databases to "fix" an error. If there is a doubtful operation, use the mod's recovery commands (for example, [GTS's](gts/commands.md)).
4. **Keep a copy outside the server** and check from time to time that it can be restored.

## Which folders to copy

The simplest and safest is to copy **the whole world folder** and **the whole `config/` folder**. This table says where each mod keeps its things, in case you want smaller copies.

### Configuration (`config/`)

| Mod | What is there | Where |
|---|---|---|
| Zian GTS | Market limits and prefix | `config/ziangts/` (`market.json`, `market.json.bak`, `messages.json`) |
| Zian GUI | Menus and prefix | `config/zian_gui/menus/` (the `.json` files and their `.bak`) and `config/ziangui/` |
| Zian Manager | Configuration and prefix | `config/zianmanager/` |
| Zian Mobs | Message prefix | `config/zianmobs/` |
| Zian RCT | Configuration, rewards and prefix | `config/zianrct.json`, `config/zianrct-rewards.json` and `config/zianrct/` |
| Zian Utilities | Each feature's configuration and prefix | `config/zianutilities-*.json` (breeding, raids, pase, calendario, tragaperras, riding…) and `config/zianutilities/` |
| Zian Core | Nothing | It has no configuration |

!!! warning "Keep `config/zianmanager/` private"
    That folder has a `secrets` subfolder. Do not share it or upload it to a public repository.

### World data (`<world>/`)

The world folder is the one set by `level-name` in `server.properties` (by default, `world`).

| Mod | Where it keeps its data |
|---|---|
| Zian GTS | `<world>/ziangts-v2/` (offers, operations journal, history, reconciliation and `recovery/`) |
| Zian GUI | None (everything is in `config/`) |
| Zian Manager | `<world>/data/zianmanager/` |
| Zian Mobs | `<world>/data/zianmobs/` (its `config.json` is here too) |
| Zian RCT | `<world>/data/zianrct-*.json` (rewards, references and legendary trials) |
| Zian Utilities | `<world>/data/zianutilities/` and `<world>/data/zianutilities-references.json` |
| Zian Core and SQLite storage | `<world>/zian-storage/` (only if some mod uses SQLite mode) |

In addition, player data (Cobblemon party and PC, inventories) is inside the world folder, and AVECOINS keeps its wallet on its own (see AVECOINS's documentation). That is why **the copy of the whole world is what matters**.

## Zian Core databases (SQLite)

If some mod uses SQLite mode, there is a `<world>/zian-storage/` folder with:

- `storage.properties`: which mods use SQLite and their cleanup periods.
- One `<mod>.db` file per mod: `gts.db`, `manager.db`, `mobs.db`, `rct.db`, `utilities.db`.

To copy them:

1. Stop the server.
2. Copy the **whole `zian-storage` folder** (the `storage.properties` and all the `.db` together).
3. Do not copy partially or mix a `.db` from one date with the `storage.properties` from another.

If you see a `<mod>.maintenance` file, there was unfinished maintenance. Do not delete it; review it before starting.

With the server stopped nothing else needs closing. Never edit or delete a `.db` while the server is running.

## `.bak` copies are not a backup

The in-game editors keep **one** previous copy next to the file (`market.json.bak`, `principal.json.bak`…). They serve to undo the last change, not to recover a server. They are overwritten on each save.

## Before updating a mod

1. Stop the server and copy world + `config/` + `mods` folder.
2. Replace the mod file. Do not keep two versions.
3. Update the clients and start.
4. If something goes wrong, restore **everything** (world, configuration and mods) from the same copy. Do not edit the version numbers of data files by hand to force a migration.

More installation details in [Installation](install.md).
