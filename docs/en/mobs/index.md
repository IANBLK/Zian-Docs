# Zian Mobs

Zian Mobs adds animated creatures and bosses, combat zones with waves, personal rewards that never get lost, and a collection of companions that follow each player. Everything is configured inside the game, with no need to edit files.

- **Mobs, bosses and combat NPCs**: you create templates with health, damage, armor, size, effects and equipment.
- **Zones and encounters**: you define a region, the mob group, the number of waves (1 to 16) and an optional final boss.
- **Personal rewards**: weighted loot tables delivered to each player, with a log of pending deliveries.
- **Companions**: 29 companions that an administrator unlocks and that the player summons, upgrades and renames.
- **Ranking (Top)** with holograms, seasons and per-player statistics.

!!! note "Nothing starts by itself"
    The mod does not generate encounters or natural spawns on its own. Until you create and enable a zone, nothing happens.

## Requirements

| Requirement | Version | Required | Where |
|---|---|---|---|
| Minecraft | 1.21.1 | Yes | Client and server |
| NeoForge | 21.1.259 or higher | Yes | Client and server |
| Java | 21 | Yes | Client and server |
| GeckoLib | 4.9.3 or higher in the 4 series (not 5) | Yes | Client and server |
| Zian Core (`ziancore`) | 1.0.0 or higher | Yes | Client and server |
| LuckPerms | Any version that works on your server | No | Server |
| Zian Manager | 0.3.0 | No, only to import the old combat setup | Server |

!!! warning "Pending"
    The code does not state a minimum version of LuckPerms or Youer. The mod detects LuckPerms both as a mod and as a Bukkit plugin.

This guide describes version **0.3.2**. Cobblemon, MythicMobs and ModelEngine are not needed.

## Installation

1. Stop the server. Back up the world, the configuration and the mod list.
2. Copy `zianmobs-0.3.2.jar` into the server's `mods` folder and, if you do not have them yet, GeckoLib and Zian Core.
3. If you are updating, delete the old Zian Mobs file. Do not keep two versions at once.
4. Put **the same file** of Zian Mobs, and the same dependencies, in every player's `mods` folder. The mod adds creatures, items and screens, so the client needs it too.
5. Start the server and check the log: there must be no Zian Mobs errors.
6. Join with an account that has administrator permission and type `/zianmobs`. The administration panel opens.

!!! tip "Players with the wrong version"
    If a player has a different version of the mod, the server may refuse them when they join. Share the same file with everyone.

## Where its files are created

On the first start with the world loaded, the mod creates:

| Folder | What for |
|---|---|
| `<world>/data/zianmobs/` | Mobs, loot, zones, settings, companions, statistics and deliveries. Almost everything is here. |
| `config/zianmobs/messages.json` | The prefix shown in front of the mod's messages. It is created the first time the mod shows a message with a prefix. |

`<world>` is the server's world folder (`world` by default). Each file is described in [Configuration](config.md).

## Next pages

- [Commands](commands.md): every command and who can use it.
- [Permissions](permissions.md): LuckPerms nodes and examples for player, moderator and administrator.
- [Configuration](config.md): files, default values and the in-game editors.
