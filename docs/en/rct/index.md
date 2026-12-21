# Zian RCT

Zian RCT adds a full **Rassvet League** to your server: ten leaders and one master that players defeat in order. Each win raises their **level cap**, awards a **medal** for the **Medal Case**, and can pay out a **prize** (AveCoins coins and items).

It also includes two in-game tools for administrators:

- the **NPC manager**, to place, move and delete trainers and adjust their prizes;
- the **custom trainer editor**, to create your own trainers with their team, dialogues and, if you want, a legendary trial.

Everything is set up with JSON files and in-game screens. No code is needed.

## Requirements

| Requirement | Version | Required |
|---|---|---|
| Minecraft | 1.21.1 | Yes |
| NeoForge | 21.1 or higher (tested with 21.1.268) | Yes |
| Cobblemon | 1.8.2 up to 1.8.x (below 1.9.0); tested with 1.8.4 | Yes |
| RCTAPI (`rctapi`) | 0.16.2-beta up to 0.16.x (below 0.17.0) | Yes |
| Architectury | 13.0.11 up to 13.x (below 14.0.0); tested with 13.0.12 | Yes |
| Kotlin for Forge | 5.12.0 up to 5.x (below 6.0.0); tested with 5.13.0 | Yes |
| Zian Core (`ziancore`) | 1.0.0 or higher (required on client and server) | Yes |
| AveCoins | any (the adapter supports versions 3.0 and 4.1 or later) | No (only needed to pay prizes in coins) |
| LuckPerms | any | No (recommended to hand out permissions) |

!!! warning "Incompatible with the original RCT mod"
    Zian RCT **does not work together with `rctmod`** (the original RCT). If you have it installed, remove it: Zian RCT creates its own trainers.

!!! note "Server and client"
    Every dependency is marked as "both sides". Players need Zian RCT and its required dependencies installed to join and to see the Medal Case and the editors.

## Next version 0.3.1

!!! note "In preparation"
    This version is not published yet. The following arrives with it.

- When custom trainers (`zianrct-custom-trainers.json`) and trainer options (`zianrct-trainer-options.json`) are saved, a copy is first made in `config/zianrct/config-backups` (the last 10 are kept), just like with rewards.
- `messages.capUnlocked` is now sent: when you win a battle that raises your level cap, you get that message with `{cap}` = the new cap.
- `/zianstorage rct` only asks for `zianrct.admin.storage` (before, OP 3 as well). On Youer, the mod opens the `/zianstorage` root. The error messages are translated.

## What's new in 0.3.0

- The reward journal moves to a per-player format. OPs get a warning when it reaches 50% and 80% of its limit.
- If the reward journal cannot start, combats are blocked safely instead of risking prizes.
- The minimum wait of a repeatable (`REPEAT`) prize is 10 minutes when set by command or from the NPC manager.
- New **Rassvet League** section in `/zianrct npc` to tune prizes without a loaded NPC, with backups, undo and a change log.
- A corrupt player file only blocks trial editing.
- `/zianrct reload` is all-or-nothing: if anything fails, nothing is applied.
- All texts are translatable.
- The AveCoins adapter tolerates versions 3.0 and 4.1 or later.
- Zian Core is required on client and server (it provides the SQLite driver, which is why the jar is lighter).

!!! tip "Tested environment"
    NeoForge 21.1.268 (Youer 1050), Cobblemon 1.8.4, Kotlin for Forge 5.13 and Architectury 13.0.12. Back up the world before upgrading and replace the old JAR.

## Installation

1. For the server, copy the Zian RCT file and the required dependencies from the table (Cobblemon, RCTAPI, Architectury, Kotlin for Forge and Zian Core) into the `mods` folder.
2. If you want prizes in coins, add AveCoins too.
3. Do the same in each player's `mods` folder (modpack or manual install).
4. Start the server once. The configuration files are created (see below).
5. Check the server log: there must be no Zian RCT errors. If `zianrct.json` is invalid, the dedicated server **will not start** and the error says which key fails.
6. Hand out permissions with LuckPerms: see [Permissions](permissions.md).

!!! warning "Example prizes without AveCoins"
    On first start, example prizes are created for the ten leaders, paid in the `avecoins:coppercoin` currency. Without AveCoins (or without that currency) those prizes stay **in review** until you change them. A warning is written to the server log.

## Files that get created

All names are relative to the server folder.

| File | When it is created |
|---|---|
| `config/zianrct.json` | When the mod loads (also on a player's client). |
| `config/zianrct-rewards.json` | When a server or world starts, with the example prizes. |
| `config/zianrct/messages.json` | The first time the mod needs to show a prefixed message. |
| `config/zianrct-trainer-options.json` | The first time you change a trainer's battle format in the NPC manager. |
| `config/zianrct-custom-trainers.json` | When you save your first custom trainer. |
| `config/zianrct/config-backups/` and `config/zianrct/config-changes.jsonl` | When prizes change: backups and change log. |
| World `data/` folder (`zianrct-*` files) | Players' medals, claimed prizes and legendary trials. |

Details for each file are in [Configuration](config.md).

## Next steps

- [Commands](commands.md): every command and who can use it.
- [Permissions](permissions.md): how the mod decides, with LuckPerms examples.
- [Configuration](config.md): files, keys and in-game editors.
