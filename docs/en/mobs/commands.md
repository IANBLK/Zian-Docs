# Zian Mobs commands

Most things are done from the `/zianmobs` panel, but every important step also has a command. This page groups them.

**How to read the "Who can" column**: it gives the permission node and what happens if you do not use LuckPerms. "Everyone" means any player can use it unless LuckPerms forbids it. "OP 2" means you must be an operator of level 2 or higher (or have the node in LuckPerms). Details in [Permissions](permissions.md).

!!! note "Console"
    The console can use the administration commands that do not need a player (for example `reload`, `mob`, `review`, `resolve`, `stats reset-temporada`, `companion`). Those that use your position or your hand (`loot create`, `zone create`, `holograma`...) only work as a player.

## Players

| Command | What it does | Who can |
|---|---|---|
| `/zianmobs` | If you are an administrator, opens the administration panel. Otherwise, shows one line of help. | Everyone (the panel: `zianmobs.admin` · OP 2) |
| `/zianmobs rewards` | Opens your personal rewards. | `zianmobs.loot` · Everyone |
| `/zianmobs pending` | Delivers the pending rewards that are not yet complete. If they do not fit, free some space and repeat. | `zianmobs.loot` · Everyone |
| `/zianmobs top [category] [scope]` | Opens the ranking. With no arguments: mobs killed in the current season. | `zianmobs.top` · Everyone |
| `/zianmobs companions` | Opens your companion haven. | `zianmobs.companions.open` · Everyone |
| `/companions` | Alias of `/zianmobs companions`. | `zianmobs.companions.open` · Everyone |
| `/ziancompanions` | Alias of `/zianmobs companions`. | `zianmobs.companions.open` · Everyone |
| `/companeros` | Alias of `/zianmobs companions`. | `zianmobs.companions.open` · Everyone |

Ranking categories (type them as written): `kills` (mobs killed), `jefes` (bosses killed), `dano` (damage dealt), `tiempo` (time in dungeon) and `muertes` (deaths). Scope: `temporada` (season, the default) or `total`.

```text
/zianmobs top
/zianmobs top jefes total
/companeros
```

The companion commands can only be used by a player, not by the console.

## General administration

| Command | What it does | Who can |
|---|---|---|
| `/zianmobs reload` | Reads `config.json` again (mobs, loot and zones). It refuses while there are active or waiting encounters: cancel them first. If the file is not valid, the previous configuration stays. | `zianmobs.admin` · OP 2 |
| `/zianmobs mob list` | Lists the mob identifiers. | `zianmobs.admin` · OP 2 |
| `/zianmobs mob create <id> <entity>` | Creates a mob with 25 health, 3 damage and no armor. The entity is a mob-type identifier, for example `minecraft:zombie`. | `zianmobs.admin` · OP 2 |
| `/zianmobs mob attributes <id> <health> <damage> <armor>` | Changes health (1 to 1024), damage (0 to 128) and armor (0 to 30). | `zianmobs.admin` · OP 2 |
| `/zianmobs mob loot <mob> <loot>` | Assigns a personal reward table to a mob. | `zianmobs.admin` · OP 2 |
| `/zianmobs loot create <id>` | Creates a table with the item in your main hand, with weight 100. | `zianmobs.admin` · OP 2 |
| `/zianmobs loot add <id> <weight>` | Adds the item in your hand to the table with a weight from 1 to 10000. | `zianmobs.admin` · OP 2 |
| `/zianmobs review <player>` | Lists a player's deliveries pending review. Informational only. | `zianmobs.admin` · OP 2 |
| `/zianmobs resolve <player> <delivery> <part> <evidence>` | Marks a part of a delivery as compensated by hand. **It does not hand out items.** The part goes from 1 to 32 and the evidence is free text. | `zianmobs.admin` · OP 2 |

```text
/zianmobs mob create goblin minecraft:zombie
/zianmobs mob attributes goblin 40 5 2
/zianmobs loot create goblin_loot
/zianmobs loot add goblin_loot 30
/zianmobs mob loot goblin goblin_loot
```

!!! tip "Identifiers"
    Mob, loot and zone identifiers are 1 to 32 characters long: lowercase letters, numbers and underscore.

!!! warning "Offline players"
    In `review` and `resolve`, and in the companion commands, a name only works if the player is online. For an offline player, type their UUID.

## Zones and encounters

All these commands need `zianmobs.admin` (OP 2). While an encounter is active or waiting, changes are rejected: use `zone cancel` first.

| Command | What it does |
|---|---|
| `/zianmobs zone create <id> <mob> <radius>` | Creates a disabled zone centered on you. Radius from 2 to 64. Height 4 above and 2 below. 1 wave, 5 s pause and 60 s respawn. |
| `/zianmobs zone point <id>` | Adds a spawn point where you stand. You must be inside the zone. |
| `/zianmobs zone enable <id>` | Enables the zone. It needs at least one point, unless it uses automatic ground (chosen in the editor). |
| `/zianmobs zone disable <id>` | Disables the zone. |
| `/zianmobs zone loot <id> <loot>` | Reward for completing the zone. It must be a weighted selection table, not an independent-percentage one. |
| `/zianmobs zone times <id> <waves> <pause> <respawn>` | Waves (1 to 16), pause between waves in seconds (1 to 3600) and respawn in seconds (10 to 2592000). |
| `/zianmobs zone boss <id> <boss|none>` | Final boss (a mob marked as boss) or `none` to remove it. |
| `/zianmobs zone wave <id> <wave> <mobs|default>` | Sets the mobs of one wave (up to 8, separated by comma or space) or `default` to use the zone's team. |
| `/zianmobs zone team <id> <mobs>` | Sets the zone's team. Not valid in zones with ordered stages: edit them in the panel, under Zones and encounters. |
| `/zianmobs zone status <id>` | Shows whether it is enabled and which phase the encounter is in. |
| `/zianmobs zone cancel <id>` | Cancels the encounter, removes its mobs and disables the zone. |

```text
/zianmobs zone create north_forest goblin 20
/zianmobs zone point north_forest
/zianmobs zone times north_forest 3 10 300
/zianmobs zone enable north_forest
```

## Statistics and ranking holograms

They need `zianmobs.admin.stats` (OP 2). The hologram ones can only be used by a player, because they use your position.

| Command | What it does |
|---|---|
| `/zianmobs stats reset-temporada` | Asks for confirmation. You have 60 seconds. |
| `/zianmobs stats reset-temporada confirmar` | Closes the season, saves a copy and starts a new one from zero. Totals do not change. |
| `/zianmobs stats ver <player>` | Shows a player's statistics. |
| `/zianmobs stats holograma poner <category> [name]` | Places a ranking hologram where you stand. |
| `/zianmobs stats holograma quitar` | Asks for confirmation to remove the nearest hologram. |
| `/zianmobs stats holograma quitar <hologram>` | Asks for confirmation to remove the given hologram: a confirm button appears in chat. |
| `/zianmobs stats holograma quitar <hologram> confirmar` | Removes it. |
| `/zianmobs stats holograma mover [hologram]` | Moves it to your position. |
| `/zianmobs stats holograma ajustar <dx> <dy> <dz> [hologram]` | Shifts it between -64 and 64 blocks per axis. |
| `/zianmobs stats holograma ir <hologram>` | Takes you to it. |
| `/zianmobs stats holograma categoria <hologram> <category>` | Changes what it shows. |
| `/zianmobs stats holograma lista` | Lists the holograms. |

You can have up to 16 holograms.

## Storage (admin)

From Mobs 0.4.1, Mobs has the `mobs` branch of `/zianstorage`, the root shared by GTS, Manager, Mobs, RCT and Utilities. It needs `zianmobs.admin.storage`; without LuckPerms, OP 3. A LuckPerms wildcard does not grant that node: set the exact node.

| Command | What it does |
|---|---|
| `/zianstorage mobs status` | Shows the state of Mobs' storage. |
| `/zianstorage mobs retention <historyDays> <inactiveDays>` | Saves how long history is kept (7 to 3650 days) and how many days without logging in make a player inactive (1 to 3650). Only works if SQLite is configured. |

The error messages ("Storage not available", "SQLite is not configured" if you use `retention` without SQLite, "Could not save the storage configuration") are translated into Spanish and English.

## Companion access

They need `zianmobs.admin.companions` (OP 2). Companions are not obtained on their own: an administrator unlocks them.

| Command | What it does |
|---|---|
| `/zianmobs companion grant <player> <companion> [seconds]` | Grants access. Without seconds, or with `0`, it is permanent. If you give a time, the minimum is 10 seconds and the maximum 31536000. |
| `/zianmobs companion revoke <player> <companion>` | Removes access and returns the companion to the haven if it was out. Its upgrades are kept. |
| `/zianmobs companion status <player> <companion>` | Shows the access, the upgrade levels and the resurrection wait. |

```text
/zianmobs companion grant Steve cubee_fire 3600
/zianmobs companion grant Steve kit
/zianmobs companion revoke Steve cubee_fire
```

### Companion identifiers

| Id | In-game name |
|---|---|
| `otter` | Sleepy · Tide Otter |
| `kit` | Kit · Bond Guardian |
| `clank` | Clank · Heart of Steel |
| `ghost` | Starlit Spirit |
| `gift` | Winter's Gift |
| `cubee_baby_ghast` | Cubee · Little Ghast |
| `cubee_bombardier_creeper` | Cubee · Bomber |
| `cubee_cannon` | Cubee · Cannon |
| `cubee_desert` | Cubee · Desert |
| `cubee_evil` | Cubee · Shadow |
| `cubee_fire` | Cubee · Ember |
| `cubee_good` | Cubee · Light |
| `cubee_grass` | Cubee · Sprout |
| `cubee_hoody_fox` | Cubee · Archer Fox |
| `cubee_jungle` | Cubee · Jungle |
| `cubee_llama` | Cubee · Llama |
| `cubee_lush` | Cubee · Lush Cave |
| `cubee_mushroom` | Cubee · Mushroom |
| `cubee_plains` | Cubee · Meadow |
| `cubee_savanna` | Cubee · Savanna |
| `cubee_skeleton` | Cubee · Bonesy |
| `cubee_slingshot` | Cubee · Slingshot |
| `cubee_snow` | Cubee · Snow |
| `cubee_stone` | Cubee · Rock |
| `cubee_swag_pillager` | Cubee · Pillager |
| `cubee_swamp` | Cubee · Swamp |
| `cubee_tnt` | Cubee · Dynamite |
| `cubee_twinkle_witch` | Cubee · Little Witch |
| `cubee_water` | Cubee · Tide |
