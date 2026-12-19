# Installation

This page is for setting up a server with several Zian mods. Each mod also has its own "Installation" section with its details.

## What goes on the server and what on the client

- **All seven Zian mods go on the server and on every client**, with **the same version** on both sides. Each mod's README says so. With different versions the network fails (for example, Zian GUI warns "Install the same Zian GUI version on the client.").
- **LuckPerms** goes **on the server only** (as a NeoForge mod or as a Bukkit plugin on Youer). It is optional.
- The required libraries (Cobblemon, Kotlin for Forge, Architectury, GeckoLib and RCTAPI, depending on the mod) go **on both sides**.

!!! tip "One shared `mods` folder"
    The easiest way is to keep a single mod pack and copy it the same to the server and the clients, removing only LuckPerms from the client.

## Recommended order

The game loads mods according to their dependencies, so the copy order does not matter. This order is so you do not forget anything:

1. **Base server:** Youer with Minecraft 1.21.1 and NeoForge 21.1.267 or higher, with Java 21.
2. **Common libraries:** Cobblemon (1.8.2 or higher, below 1.9) and Kotlin for Forge (required by GTS, RCT and Utilities).
3. **Each mod's libraries** (only for the mods you install): AVECOINS, Architectury, GeckoLib and RCTAPI. See the table below.
4. **[Zian Core](core/index.md)**, needed by GTS, Manager, Mobs, RCT and Utilities.
5. **The Zian mods** you want.
6. **LuckPerms** (optional) on the server.
7. Start the server and check the log: there must be no dependency errors.
8. Join with a client that has the same mods and try each mod's command.

## Each mod's dependencies

These versions come from each mod's dependencies file (`neoforge.mods.toml`). Minecraft 1.21.1 is always required.

| Mod (version in this guide) | NeoForge | Required | Optional |
|---|---|---|---|
| [Zian Core](core/index.md) 1.0.0 | 21.1.267 or higher (not 21.2) | None | None |
| [Zian GTS](gts/index.md) 1.0.3 | 21.1.228 or higher | Zian Core 1.0.0+, Cobblemon [1.8.2, 1.9), Kotlin for Forge [5.10, 6) | AVECOINS (**needed in practice**: without it the market does not open), LuckPerms (server) |
| [Zian GUI](gui/index.md) 0.1.1 | 21.1.228 or higher (not 21.2) | None | The mods or plugins your buttons link to |
| [Zian Manager](manager/index.md) 0.3.0 | 21.1.252 or higher | Zian Core 1.0.0+ | Lootr |
| [Zian Mobs](mobs/index.md) 0.3.2 | 21.1.259 or higher | Zian Core 1.0.0+, GeckoLib [4.9.3, 5) | None |
| [Zian RCT](rct/index.md) 0.2.4 | 21.1 or higher | Zian Core 1.0.0+, Cobblemon [1.8.2, 1.9), RCTAPI [0.16.2-beta, 0.17), Architectury [13.0.11, 14), Kotlin for Forge [5.12, 6) | AVECOINS |
| [Zian Utilities](utilities/index.md) 0.1.2 | 21.1 or higher | Zian Core 1.0.0+, Cobblemon [1.8.2, 1.9), Kotlin for Forge 5.10 or higher in branch 5 (its README asks for it; its dependencies file does not declare it) | Cobblemon Raid Dens [0.14.5, 0.15), Jade 15.10 or higher |

Square brackets mean versions **included** and parentheses mean **excluded**: "[1.8.2, 1.9)" accepts 1.8.2 up to 1.8.x, but not 1.9.

!!! warning "Zian RCT does not coexist with the original trainers mod"
    Zian RCT declares the mod with identifier `rctmod` (Radical Cobblemon Trainers) as **incompatible**. Do not install both.

!!! tip "A single Kotlin for Forge version"
    GTS asks for Kotlin for Forge 5.10 or higher and RCT asks for 5.12 or higher. A 5.12.x or higher version of branch 5 satisfies both.

## After installing

Each mod creates its files the first time it starts. Where, on each mod's **Installation** section. In general:

| Mod | Configuration files | Data in the world |
|---|---|---|
| Zian GTS | `config/ziangts/` | `<world>/ziangts-v2/` |
| Zian GUI | `config/zian_gui/menus/`, `config/ziangui/` | None |
| Zian Manager | `config/zianmanager/` | `<world>/data/zianmanager/` |
| Zian Mobs | `config/zianmobs/messages.json` | `<world>/data/zianmobs/` (includes its configuration) |
| Zian RCT | `config/zianrct.json`, `config/zianrct-rewards.json`, `config/zianrct/` | `<world>/data/zianrct-*` |
| Zian Utilities | `config/zianutilities-*`, `config/zianutilities/` | `<world>/data/zianutilities/` |

To know what to copy in a backup, see [Backups](backups.md). To set up permissions, [Permissions on Youer](permissions.md).

## Updating

1. Stop the server and back up the world and `config/` ([backups](backups.md)).
2. Replace the mod file with the new one. **Do not keep two versions of the same mod.**
3. Update all clients too.
4. Start up and check the log. Update Zian Core at the same time as the other mods.
5. To go back, restore **everything** from the copy (world, configuration and mods from the same date). Never edit the version numbers of data files by hand to force a migration.
