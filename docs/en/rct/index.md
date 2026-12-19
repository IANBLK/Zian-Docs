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
| NeoForge | 21.1 or higher | Yes |
| Cobblemon | 1.8.2 up to 1.8.x (below 1.9.0) | Yes |
| RCTAPI (`rctapi`) | 0.16.2-beta up to 0.16.x (below 0.17.0) | Yes |
| Architectury | 13.0.11 up to 13.x (below 14.0.0) | Yes |
| Kotlin for Forge | 5.12.0 up to 5.x (below 6.0.0) | Yes |
| Zian Core (`ziancore`) | 1.0.0 or higher | Yes |
| AveCoins | any | No (only needed to pay prizes in coins) |
| LuckPerms | any | No (recommended to hand out permissions) |

!!! warning "Incompatible with the original RCT mod"
    Zian RCT **does not work together with `rctmod`** (the original RCT). If you have it installed, remove it: Zian RCT creates its own trainers.

!!! note "Server and client"
    Every dependency is marked as "both sides". Players need Zian RCT and its required dependencies installed to join and to see the Medal Case and the editors.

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
