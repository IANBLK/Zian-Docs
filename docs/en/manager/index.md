# Zian Manager

Zian Manager brings together the dungeon and server services a community needs: **personal reward chests** (each player gets their own roll and their own wait), **reusable vanilla vaults**, **NPCs with dialogue, buttons and unlimited trading**, **dungeon entrances** with safe arrival points and **daily time limits per world** with an on-screen timer.

It also includes **step-by-step quests between NPCs**, **nicknames** with a word filter, **custom NPC skins** and a **streamer mode** for Twitch (rewards for watching streams). Everything is managed from an in-game panel: `/zianmanager`.

!!! note "Combat is in Zian Mobs"
    Dungeon zones, mobs, bosses, waves and combat rewards are now configured in **Zian Mobs**. Zian Manager keeps its old definitions so you can import them from Zian Mobs (back up the world first). Pending delivery receipts are not moved.

## Requirements

| Requirement | Version | Required |
|---|---|---|
| Minecraft | 1.21.1 | Yes |
| Java | 21 | Yes |
| NeoForge | 21.1.252 or higher (tested with 21.1.268) | Yes |
| Zian Core (`ziancore`) | 1.0.0 or higher | Yes |
| Lootr (`lootr`) | any | No |
| LuckPerms | any (NeoForge mod or Youer plugin) | No (recommended for handing out permissions) |

- All dependencies are marked "both sides": install the same Zian Manager and Zian Core files **on the server and on every client**.
- Cobblemon is **not** needed for Zian Manager.
- If you install Lootr, Zian Manager chests are left out of its chest conversion.
- This guide matches version **0.4.0** (published on CurseForge), tested with NeoForge 21.1.268 (Youer 1050).

## Next version 0.4.1

!!! note "In preparation"
    This version is not published yet. The following arrives with it.

- `/zianstorage manager` needs `zianmanager.admin` and, without LuckPerms, OP 2 (OP 3 is no longer needed). A LuckPerms wildcard does not grant that node. On Youer, the mod opens the `/zianstorage` root.
- The loot editor says "1 item per delivery" in the singular.
- Administrator alerts reach OPs and also anyone with `zianmanager.admin` through LuckPerms.

## What's new in 0.4.0

- **Streamer mode** with Twitch: several channels, channel-point redemptions, prize weights shown as percentages (edit them with -/+), fixed prizes, giveaway, live announcement with a button to open the stream, and account linking by code.
- Per-player **quests**: progress, item delivery in one step, active-quest limit and a GUI editor.
- **NPC skins**: upload by file or link, validated PNGs, pending/approved flow and a bounded client cache.
- Free **nicknames** for players.
- The NPC loot editor gains rotating backups, a change log and undo.
- Fixed the doubled team prefix on nameplates, text-box borders at GUI scale 3-4 and plural forms.
- Every text is also available in English.
- Zian Core is now required on client and server: it provides the SQLite driver, so the Zian Manager file is much smaller.
- The protocol changes (manager21): update the server and all clients together.

## Installation

1. Copy the Zian Manager file and the Zian Core file into the server's `mods` folder.
2. Copy the same two files into each player's `mods` folder (modpack or manual install).
3. If you are updating from an older version: stop the server, back up the world and the `config` folder, **replace** the old file (do not keep both) and start again.
4. Start the server once. The log should show `Zian Manager ready` and, one by one, the "ready" notices for nicknames, quests, skins and streamer.
5. Join with an operator and type `/zianmanager`. The admin panel opens.
6. Hand out permissions with LuckPerms: see [Permissions](permissions.md).

!!! warning "If Zian Manager does not start"
    If a data file is damaged, the mod **does not delete or repair it**: it keeps it, switches that part off and says so in the log. Connected operators get a red notice in chat (for example "Zian Manager could not start and is disabled"). Check the log and fix or restore the file it names.

## Files that get created

Paths are relative to the server folder. `<world>` is the world folder.

| File or folder | When it is created |
|---|---|
| `config/zianmanager/nick-filter.json` | On server start, with the example list of blocked words. |
| `config/zianmanager/messages.json` | The first time the mod shows a message with a prefix. |
| `config/zianmanager/quests.json`, `quest-commands.json`, `quest-settings.json`, `streamer.json` | When the first change to quests, the whitelist, the quest maximum or streamer mode is saved. |
| `config/zianmanager/secrets/` | You create it by hand if you use streamer mode. |
| `config/zianmanager/config-backups/` and `config-changes.jsonl` | When loot, nicknames, quests, skins or streamer mode change: backups and a change log. |
| `<world>/data/zianmanager/vault-cooldowns-settings.json` | On server start. |
| `<world>/data/zianmanager/definitions.json`, `npc_trades.json`, `dungeon_entrances.json`, `dungeon-time.json` and others | When the first chest, character, offer, entrance or time limit is saved. |
| `<world>/data/zianmanager/` (the rest) | Player data: rewards, keys, nicknames, quest progress, vault waits, time used. |

Details for each file are in [Configuration](config.md).

## What players get

- **Nine reward chests** ("crates") and **four keys**, in the "Zian Manager" creative tab.
- Weapons, hammers and tools with their own abilities, in the same tab.
- The dialogue NPC (a named character with buttons and, if set up, trading and quests).

## Next steps

- [Commands](commands.md): every command and who can use it.
- [Permissions](permissions.md): how the mod decides, with LuckPerms examples.
- [Configuration](config.md): files and in-game editors.
