# Zian mods guide

The Zian mods are **seven NeoForge 1.21.1 mods** made for **Youer** servers (NeoForge + Bukkit) with **Cobblemon**. This guide is for whoever runs the server: it explains how to install them, which commands and permissions each one has and what can be configured without reading code.

## The seven mods

| Mod | What it does | Guide |
|---|---|---|
| **Zian Core** | Shared library: carries a single copy of the SQLite driver for all the others. It has no commands or permissions. | [Zian Core](core/index.md) |
| **Zian GTS** | Safe, persistent Pokémon market (GTS) with a native interface, AVECOINS payments, history and operation recovery. | [Zian GTS](gts/index.md) |
| **Zian GUI** | Configurable native menus with buttons, icons and permissions that run server commands. | [Zian GUI](gui/index.md) |
| **Zian Manager** | Personal loot chests, reusable vanilla vaults, dialogue NPCs with unlimited item trades, safe arrival points and configurable world time. | [Zian Manager](manager/index.md) |
| **Zian Mobs** | Animated companions with permanent upgrades, combat NPCs, wave encounters, durable personal rewards and fantasy equipment configured in game. | [Zian Mobs](mobs/index.md) |
| **Zian RCT** | Trainers, progression, medals and durable rewards, built on RCTAPI. | [Zian RCT](rct/index.md) |
| **Zian Utilities** | Cobblemon generation control, party breeding, quests, gachas, themed equipment, a command-only 3x3 mining enchantment, and more (battle pass, raids, slot machine). | [Zian Utilities](utilities/index.md) |

## Where to start

1. [Installation](install.md): in what order and on which side (server or client) each mod goes, and the warning about Raid Dens 0.14.10 and Cloth Config.
2. [Permissions on Youer](permissions.md): how each mod decides who can do what, with LuckPerms and with OP.
3. [Backups](backups.md): which folders to copy.
4. [FAQ](faq.md): the most common administration questions.

## Downloads and code

- The mods are downloaded from **CurseForge**. Search for the mod's name, for example "Zian GTS". Zian Core is at <https://www.curseforge.com/minecraft/mc-mods/zian-core>.
- Published versions covered by this guide: Zian Core 1.0.0, GTS 1.1.0, GUI 0.2.0, Manager 0.4.0, Mobs 0.4.0, RCT 0.3.0 and Utilities 0.2.1, tested with NeoForge 21.1.268, Cobblemon 1.8.4, Kotlin for Forge 5.13, GeckoLib 4.9.6 and Architectury 13.0.12. See [Installation](install.md).
- What is new in `/zianstorage` arrives with GTS 1.1.1, Manager 0.4.1, Mobs 0.4.1, RCT 0.3.1 and Utilities 0.2.2 (in preparation, not published yet). It is best to update the five mods at the same time.
- The code is **free (MIT license)** and is on GitHub, one repository per mod:
  [Zian-Core](https://github.com/IANBLK/Zian-Core) · [Zian-GTS](https://github.com/IANBLK/Zian-GTS) · [Zian-GUI](https://github.com/IANBLK/Zian-GUI) · [Zian-Manager](https://github.com/IANBLK/Zian-Manager) · [Zian-Mobs](https://github.com/IANBLK/Zian-Mobs) · [Zian-RCT](https://github.com/IANBLK/Zian-RCT) · [Zian-Utilities](https://github.com/IANBLK/Zian-Utilities).
- If you find a bug, open an issue in the mod's repository. Do not upload passwords, tokens, player databases or private world backups.

!!! note "Third-party artwork"
    The MIT license covers the code. Manager, Mobs, RCT and Utilities also carry artwork (skins, models) with their own permissions. Each mod includes a notice file with the details.

![Zian GUI main menu in game](assets/capturas/gui-principal.png){ loading=lazy }
