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
| NeoForge | 21.1.259 or higher (tested with 21.1.268) | Yes | Client and server |
| Java | 21 | Yes | Client and server |
| GeckoLib | 4.9.3 or higher in the 4 series (not 5); tested with 4.9.6 | Yes | Client and server |
| Zian Core (`ziancore`) | 1.0.0 or higher | Yes | Client and server |
| LuckPerms | Any version that works on your server | No | Server |
| Zian Manager | 0.3.0 | No, only to import the old combat setup | Server |

!!! warning "Pending"
    The code does not state a minimum version of LuckPerms or Youer. The mod detects LuckPerms both as a mod and as a Bukkit plugin.

This guide describes version **0.4.0**. Cobblemon, MythicMobs and ModelEngine are not needed.

## Next version 0.4.1

!!! note "In preparation"
    This version is not published yet. The following arrives with it.

- Mobs has `/zianstorage mobs status` and `/zianstorage mobs retention`, with the node `zianmobs.admin.storage` (without LuckPerms, OP 3). See [Commands](commands.md#storage-admin).
- On Youer, the mod opens the `/zianstorage` root and each branch checks its own permission.
- On the companions screen, the text on the right no longer covers the buttons: lines that do not fit are left out.

## What's new in 0.4.0

- Two new bosses, **Frostmaw** (Alpha Yeti) and **Zelvadia** (a dragon with sleep, flight, knockdown and vulnerability). They are added to existing worlds without overwriting any ids you already have, and their attacks are editable in game.
- New dungeon mobs (Succubus and Dead Traveler Skeleton) and the Nightfall weapon set.
- Ranking holograms with names, commands to move and adjust them, and a confirmation before removing the nearest one.
- A clearer creature and zone editor. OPs get a warning when a creature does not fit its zone.
- No boss hit exceeds 80% of the target's max health, and area attacks need line of sight.
- A damaged seeding marker no longer disables zones.
- Mob size and ranking statistics are configurable.
- Every text is also available in English.
- Zian Core is required on client and server: it provides the SQLite driver, which is why the jar is much smaller. Built for NeoForge 21.1.268 and GeckoLib 4.9.6.

!!! tip "Tested environment"
    NeoForge 21.1.268 (Youer 1050), GeckoLib 4.9.6 and Zian Core 1.0.0. Back up the world before upgrading and replace the old JAR instead of keeping both.

## Installation

1. Stop the server. Back up the world, the configuration and the mod list.
2. Copy `zianmobs-0.4.0.jar` into the server's `mods` folder and, if you do not have them yet, GeckoLib and Zian Core.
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
