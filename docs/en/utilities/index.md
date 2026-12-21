# Zian Utilities

Zian Utilities is the biggest mod of the Zian family. It puts the progress and entertainment features of a Cobblemon server in a single file:

- **Battle pass** with seasons, daily and weekly missions, free and premium rewards (Tebex compatible) and a **Trainer's Journal** with daily rewards.
- **Raids** with duels against the boss and a rotating **weekly raid** (with Cobblemon Raid Dens, required).
- Pokémon **breeding** with a waiting time, slots and acceleration with AveCoins currencies.
- **Gachas**, **slot machines** and global capture **quests** with rewards.
- **Generation control** for spawns, a **speed and stamina limit** for Pokémon mounts and a 3×3 mining enchantment.

Everything is set up with JSON files and, above all, with **in-game editors** that check what you type and save with a backup.

!!! note "Language"
    The in-game texts exist in Spain Spanish (`es_es`), Mexican Spanish (`es_mx`) and English (`en_us`).

## Next version 0.2.2

!!! note "In preparation"
    This version is not published yet. The following arrives with it.

- Only `/zianstorage utilities` changes: it has its own node, `zianutilities.admin.storage` (it no longer uses `zianutilities.breeding.admin`), and its error messages are translated. See [Commands](commands.md#storage-sqlite) and [Permissions](permissions.md).
- On Youer, the mod opens the `/zianstorage` root and each branch checks its own permission.

## What's new in 0.2.1

- Text placement fixes: the gacha editor header no longer covers the Undo button, "Save text" fits its button, and the global quests card and the slot machine editor help display correctly.
- The supported Cobblemon Raid Dens range starts at 0.14.10.

## What's new in 0.2.0

- **Battle pass** with 200 levels, a daily XP cap, double XP in the final days, paid extra levels with an editable loot table and Tebex commands. Configured in game.
- **Daily rewards calendar** (the Trainer's Journal), also configurable in game.
- New **raids**: crystals with a per-crystal cooldown, weekly raids, alpha raids, a raid editor and Raid Dens phased adventures. It asks for Raid Dens 0.14.10 and Cloth Config.
- New **slot machine**: unbreakable block, profile editor, exact charging with a journal and safe prize delivery.
- **Zian Breeding** gets an in-game editor.
- The mount speed and stamina limits now also apply to flying, running and swimming, with a switch to allow or block flying with Pokémon.
- Cobblenav hides Pokémon from disabled generations, and OPs are warned when no generation is open.
- Shared editors with weighted lists and LuckPerms-aware permissions. Every text is in Spanish and English.
- `raid cooldown reset` and the other raid admin commands now work from the console.
- Requires **Zian Core** on client and server: it provides the SQLite driver, so the jar is much smaller.

## Requirements

| Piece | Version | Required? |
|---|---|---|
| Minecraft | 1.21.1 | Yes |
| NeoForge | 21.1 or higher (built with 21.1.267) | Yes |
| Java | 21 | Yes |
| Zian Core | 1.0.0 or higher | Yes |
| Cobblemon | from 1.8.2 to 1.8.x (the tested version is 1.8.4) | Yes |
| Kotlin for Forge | 5.10 or a later 5.x | Yes |
| Cobblemon Raid Dens | 0.14.10 or later (0.14 line) | **Required.** Raids are what make PvP possible. Needs Cloth Config |
| AveCoins | any version with a compatible wallet (checked with 2.5 and 3.0) | Optional. Needed for currencies and tickets (accelerated breeding, gachas, currency rewards) |
| LuckPerms | any | Optional. See [Permissions](permissions.md) |
| Zian RCT | any | Optional. If present, the pass prize Pokémon do not go above the player's level cap |
| Jade | 15.10 or higher | Optional. Shows data on the raid crystal |
| Cobblenav | any | Optional. Applies the generation filter to its lists |

!!! warning "Flying with Pokémon"
    The mount speed and stamina control is only tested with Cobblemon 1.8.4. With another version it may switch itself off and the mod warns in the server log.

!!! warning "Cobblemon Raid Dens 0.14.10"
    Use **0.14.10**. Versions 0.14.8 and 0.14.9 are broken and must not be used. 0.14.10 also needs **Cloth Config** installed on the server and the clients.

!!! note "Tested environment"
    Zian Utilities 0.2.1 was tested with NeoForge 21.1.268 (Youer 1050), Cobblemon 1.8.4, Kotlin for Forge 5.13, GeckoLib 4.9.6 and Architectury 13.0.12.

!!! note "Without AveCoins"
    If AveCoins is missing or its wallet is not compatible, only the features that use currencies are switched off and the reason is written to the log. The rest of the mod works.

## Installation

The same `.jar` file and the same dependency versions must be on the **server and on every client**. Editors and screens are drawn on the client.

1. Stop the server and back up the world, `config/` and `mods/`.
2. Copy the Zian Utilities `.jar`, the Zian Core one and the Kotlin for Forge one to the server's `mods/` folder. Cobblemon must already be installed.
3. Also copy Cobblemon Raid Dens 0.14.10 or later and Cloth Config (required). If you want currencies and tickets, copy AveCoins.
4. Do the same in each player's `mods/` folder (or in the modpack your server distributes).
5. Start the server and look at the log: you should see `Pase listo`, `Calendario listo` and `Tragaperras lista`.
6. Join the game and type `/ZianUtilities`. The Zian menu opens.

!!! tip "Updating"
    Stop the server, make a backup, **replace** the old `.jar` with the new one (do not keep both) and start again. Never delete the journals in `world/data/zianutilities/`.

!!! warning "Generation control in a new world"
    In a new world no generation is active, and the mod cancels natural, fishing and PokéSnack spawns of species whose generation is not active. Switch on the ones you want with `/ZianUtilities generation enable gen1` (up to `gen9`) and check with `/ZianUtilities generation active`. See [Commands](commands.md#generation-control).

    Since 0.2.0, if no generation is open when the server starts, it logs a `WARN` and sends a message to every OP who logs in while that stays true.

## What is created on first start

| Where | What |
|---|---|
| `config/zianutilities-pase.json` | Pass rules (off by default) |
| `config/zianutilities-pase-temporada-1.json` | Example rewards for the first season (created when the pass is switched on) |
| `config/zianutilities-pase-commands.json` | List of commands allowed in rewards (empty; created when the pass is used) |
| `config/zianutilities-calendario.json` | Trainer's Journal with example rewards (off by default) |
| `config/zianutilities-breeding.json` | Breeding (off by default) |
| `config/zianutilities-raids.json` and `config/zianutilities-weekly-raids.json` | Raids and weekly raid (off) |
| `config/zianutilities-tragaperras.json` | An example slot machine profile |
| `config/zianutilities-riding.json` | Mount limits (on by default) |
| `config/zianutilities-features.properties` | Quest and gacha switches |
| `config/zianutilities/messages.json` | Prefix of the mod's messages |
| `world/data/zianutilities/` | Player data and the journals of each module. **Never edited by hand** |

The details of each file are in [Configuration](config.md).

## Next pages

- [Commands](commands.md): everything you can type, grouped by module.
- [Permissions](permissions.md): how the mod decides who can do what, with LuckPerms examples.
- [Configuration](config.md): files, keys and in-game editors.
