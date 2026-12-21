# Zian Mobs configuration

Zian Mobs **has no general configuration file** in the server's `config` folder. Mobs, loot, zones and settings live inside the world and are edited **in the game** with `/zianmobs`. This page explains which files exist, in case you need to copy, review or recover them, and then how the editors work.

!!! tip "Normally you should not touch the files"
    Use the in-game editors: they validate everything before saving. Edit files by hand only with the server stopped and a backup made.

## Where the files are

`<world>` is the server's world folder (`world` by default).

| File | What for | When it is read |
|---|---|---|
| `<world>/data/zianmobs/config.json` | Mobs, loot and zones. | On start and with `/zianmobs reload`. |
| `<world>/data/zianmobs/tuning.json` | Boss attacks, combat NPCs and world settings. | On start. |
| `<world>/data/zianmobs/companions.json` | Each companion's settings, plus each player's access, upgrades and state. | On start. |
| `config/zianmobs/messages.json` | Message prefix. | Every few seconds (see below). |

All of them are saved atomically: the mod writes a temporary file and swaps it in, so a power cut does not leave a half-written file.

!!! warning "If a file cannot be read"
    The mod **does not overwrite it**. It disables the affected feature (zones or companions), records it in the log and warns operators when they join. Fix the file (or restore a backup) and restart.

## `config.json`: mobs, loot and zones

Limits: 256 mobs, 256 loot tables and 128 zones. If you edit it by hand, `/zianmobs reload` checks the whole file and, if anything fails, keeps the previous configuration. It will not reload while there are active or waiting encounters.

Top-level keys:

| Key | Type | Default | What it does |
|---|---|---|---|
| `schema` | number | `7` | Format version. Do not change it. |
| `mobs` | object | See below | Creature, boss and NPC templates, by identifier. |
| `loot` | object | `{}` | Personal reward tables. None by default. |
| `zones` | object | `{}` | Combat zones. None by default. |

### Each mob (`mobs`)

| Key | Type | Default when created | What it does |
|---|---|---|---|
| `id` | text | — | Same as its key. 1 to 32: lowercase letters, numbers and `_`. |
| `name` | text | the id | Display name, up to 80 characters. |
| `entity` | text | — | Mob type, for example `minecraft:zombie` or `zianmobs:oni_brute`. It must be a mob. |
| `health` | number | 25 (with the command) | Health, from 1 to 1024. |
| `damage` | number | 3 | Damage, from 0 to 128. |
| `armor` | number | 0 | Armor, from 0 to 30. |
| `toughness` | number | 0 | Armor toughness, from 0 to 20. |
| `knockback` | number | 0 | Knockback resistance, from 0 to 1. |
| `effects` | list | empty | Up to 8 effects: `id`, `amplifier` (0 to 10) and `seconds` (1 to 86400). |
| `equipment` | object | empty | Items by slot: `mainhand`, `offhand`, `head`, `chest`, `legs`, `feet`. |
| `loot` | text | empty | Identifier of its personal reward table. |
| `boss` | yes/no | `false` | Whether it counts as a boss. |
| `scale` | number | `1.0` | Size, from 0.5 to 8. Above 3 is not recommended for normal creatures. |

### Each loot table (`loot`)

| Key | Type | Default when created | What it does |
|---|---|---|---|
| `id` | text | — | Same as its key. |
| `category` | text | `MOB` | `MOB`, `BOSS` or `CHEST`. |
| `rolls` | number | `1` | How many items are drawn, from 1 to 32. |
| `entries` | list | — | Up to 64 items. Each has `item`, `weight`, `min` and `max`. |
| `table` | text | empty | Instead of items, a game loot table (for example `minecraft:chests/simple_dungeon`). |
| `independent` | yes/no | `false` | Switches the draw to independent percentages (see below). |

Each item in `entries`:

| Key | Type | What it does |
|---|---|---|
| `item` | text | The full item, as the game stores it. It is created with "Add held item". |
| `weight` | number | Weight, from 1 to 10000. |
| `min`, `max` | number | Minimum and maximum amount. `min` is at least 1 and `max` cannot exceed 64 or the item's stack size. |

**How the weight works.** An item with weight 30 comes up three times as often as one with weight 10. Each draw picks one item according to its weight and it is **not repeated** within the same delivery. If you ask for 2 rolls and there are 5 items, 2 different ones come out. The amount of each item is chosen at random between `min` and `max`.

**Independent percentages.** With `independent` set to `true`, each item is rolled separately and the weight becomes a **percentage from 1 to 100**. Zero, one or several can come out. Rules: normal mobs only (`MOB`), up to 32 items, no `table`, and it cannot be used as a zone or boss reward.

A table must have at least one item or a `table`. A table cannot be deleted or changed while an encounter that uses it is active.

### Each zone (`zones`)

Zones are created and edited in the panel. It is best not to touch them by hand: the bounds must match the center and radii exactly.

| Key | What it does |
|---|---|
| `id`, `name` | Identifier and display name (up to 64 characters). |
| `dimension` | Dimension, for example `minecraft:overworld`. |
| `center`, `radiusX`, `radiusZ`, `above`, `below` | Center and size. The maximum is 128 × 64 × 128 blocks. |
| `first`, `second` | Corners, calculated from the above. |
| `enabled` | Whether it is enabled. |
| `autoSpawn` | `true`: mobs appear on safe ground inside the zone. `false`: they use the saved points. |
| `points` | Up to 16 spawn points, each in a different block. |
| `waves`, `team`, `boss`, `waveTeams` | Old simple plan: waves (1 to 16), mobs (up to 8), final boss and each wave's mobs. |
| `stages` | Ordered stages (up to 17): each is a `WAVE` (1 to 8 creatures) or a `BOSS` (one creature). If present, it overrides the simple plan. |
| `pauseSeconds` | Pause between waves, from 1 to 3600 seconds. |
| `respawnSeconds` | Wait before starting again, from 10 to 2592000 seconds. |
| `completionLoot` | Table for the reward on completing the zone. |

### Default values

In a new world, `config.json` starts with `mobs` filled in and `loot` and `zones` empty. The mobs are: `cursed_one_forest`, `cursed_one_ice`, `cursed_one_crystal`, `oni_brute` (boss), `snowbone`, one `npc_<skin>` for each of the 34 NPC appearances, and, the first time, `succubus`, `dead_traveler_skeleton`, `frostmaw` and `zelvadia` (the last two are bosses). None has a reward assigned. If you already had 256 mobs, those templates are not added and the mod warns operators.

This is an excerpt (the missing mobs follow the same pattern):

```json
{
  "schema": 7,
  "mobs": {
    "cursed_one_forest": {
      "id": "cursed_one_forest", "name": "cursed_one_forest",
      "entity": "zianmobs:cursed_one_forest",
      "health": 25.0, "damage": 3.0, "armor": 0.0, "toughness": 0.0, "knockback": 0.7,
      "effects": [], "equipment": {}, "loot": "", "boss": false, "scale": 1.0
    },
    "oni_brute": {
      "id": "oni_brute", "name": "oni_brute",
      "entity": "zianmobs:oni_brute",
      "health": 50.0, "damage": 10.0, "armor": 0.0, "toughness": 0.0, "knockback": 0.7,
      "effects": [], "equipment": {}, "loot": "", "boss": true, "scale": 1.0
    },
    "snowbone": {
      "id": "snowbone", "name": "Snowbone · Vigía de la Escarcha",
      "entity": "zianmobs:snowbone",
      "health": 20.0, "damage": 3.0, "armor": 0.0, "toughness": 0.0, "knockback": 0.2,
      "effects": [], "equipment": {}, "loot": "", "boss": false, "scale": 1.0
    },
    "frostmaw": {
      "id": "frostmaw", "name": "Frostmaw, Yeti Alfa",
      "entity": "zianmobs:frostmaw",
      "health": 400.0, "damage": 12.0, "armor": 8.0, "toughness": 0.0, "knockback": 0.8,
      "effects": [], "equipment": {}, "loot": "", "boss": true, "scale": 1.0
    }
  },
  "loot": {},
  "zones": {}
}
```

Values of the others: `cursed_one_ice` and `cursed_one_crystal` like `cursed_one_forest`; `succubus` 40 health, 6 damage and 0.2 knockback resistance; `dead_traveler_skeleton` 45, 7, 4 armor and 0.2; `zelvadia` 450, 11, 6 and 0.8; each `npc_<skin>` 40, 6, no armor or knockback resistance and an iron sword in the main hand.

!!! note "Names stored in the file"
    The template names are saved in Spanish (for example "Frostmaw, Yeti Alfa"). You can change them in the editor.

## `tuning.json`: attacks, NPCs and settings

It is saved from the panel (Settings and tools). It is only read on start.

| Key | Type | Default | What it does |
|---|---|---|---|
| `schema` | number | `1` | Format. Do not change it. |
| `attacks` | object | `{}` | Attacks changed per creature. Anything not listed uses each creature's own values. |
| `gear` | object | `{}` | Reserved. Equipment has fixed values and is not configurable. |
| `settings.zones` | yes/no | `true` | Zone system enabled. With `false`, spawning is paused. |
| `settings.bossbars` | yes/no | `true` | Show boss health bars. |
| `settings.leash` | yes/no | `true` | Keep mobs inside their zone. |
| `npcs` | object | `{}` | Appearance and abilities of each combat NPC. |

Each attack (`attacks`) accepts: `enabled`, `cooldown` (wait in ticks, 20 to 1200), `windup` (preparation, 1 to 100), `radius` (1 to 8), `multiplier` (damage ×0 to 5), `poisonSeconds` (0 to 30), `leap` (0 to 1.5), `roarCooldown` (20 to 12000), `roarSeconds` (1 to 60) and `roarRadius` (1 to 24). Twenty ticks make one second. Bosses have their own defaults:

| Boss | `cooldown` | `windup` | `radius` | `roarCooldown` | `roarSeconds` | `roarRadius` |
|---|---|---|---|---|---|---|
| `frostmaw` | 30 | 21 (maximum 43) | 3.5 | 400 | 4 | 5 |
| `zelvadia` | 30 | 11 (maximum 18) | 4.5 | 600 | 3 | 8 |

Each NPC (`npcs`) accepts: `skin`, `slim` (slim arms), `hostile` (attack players on sight; yes by default), `attackCooldown` (default 30; 20 to 400), `skillCooldown` (160; 40 to 2400), `range` (20; 4 to 32), `skillDamage` (6; 0 to 64) and the four ability switches `sonic`, `dragon`, `wither` and `blaze` (all off by default).

```json
{
  "schema": 1,
  "attacks": {},
  "gear": {},
  "settings": { "zones": true, "bossbars": true, "leash": true },
  "npcs": {}
}
```

## `companions.json`: companions

For each of the 29 companions it holds their settings, and for each player their access, upgrades and current health. It is only read on start and it is rewritten while running: **do not edit it while the server is on**, your changes would be lost.

| Key (per companion, in `settings`) | Type | Default | What it does |
|---|---|---|---|
| `enabled` | yes/no | `true` | Whether the companion is available. When disabled, nobody can use it. |
| `reviveSeconds` | number | 600 | Seconds it takes to revive. From 10 to 86400. |
| `maxHealth` | number | 36 (`kit` 45, `ghost` 24) | Maximum health. From 1 to 4000. |
| `speed` | number | 0.23 (`otter` 0.28) | Speed. From 0.05 to 1. |
| `armor` | number | 6 | Base armor. From 0 to 75. |
| `support` | yes/no | `true` | Support ability (gives good effects to the owner). |
| `supportCooldown` | number | 90 | Seconds between supports. From 10 to 7200. |
| `supportDuration` | number | 15 | Seconds the effects last. From 1 to 30. |
| `ranged` | yes/no | `true` | Ranged attack. |
| `attackDamage` | number | 4 | Ranged damage. From 0 to 64. |
| `attackCooldown` | number | 4 | Seconds between attacks. From 1 to 300. |
| `permission` | text | `zianmobs.companions.<id>` | **Not used** (see [Permissions](permissions.md)). |

Players' upgrades (up to level 10 in health, damage, armor, support duration, support cooldown and resurrection) are applied on top of these base values.

## `messages.json`: message prefix

Path: `config/zianmobs/messages.json`. It is created with this content the first time it is needed. It is read again every few seconds if the file changes, without restarting.

```json
{
  "prefix": "Rassvet"
}
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `prefix` | text | `Rassvet` | Name shown in front of the mod's messages. Up to 32 characters and no line breaks. |

If the file is not valid (over 4096 bytes, an empty or too long prefix, or a symbolic link), the last good prefix is kept and a warning goes to the log.

## Other files in `<world>/data/zianmobs/`

The mod creates and maintains them. Do not edit them.

| File | What it stores |
|---|---|
| `encounters.json` | State of the encounters per zone. |
| `claims.json` | Each player's pending rewards (the delivery log). |
| `references.json` | Short delivery references, the ones you see in `review` and `resolve`. |
| `stats.json` | Statistics, seasons and ranking holograms. |
| `companion-names.json` | Names players give their companions. |
| `model-mobs-seeded.json` | Marker that the model templates were already added. If it is damaged, the mod warns and adds no templates until you fix or delete it. |
| `manager-combat-transfer.json` | Receipt of the import from Zian Manager. |

Backups the mod creates by itself before delicate operations: `config-before-*.json` (when migrating `config.json` from an old version and before importing from Manager), `tuning-before-beta4.json`, `tuning-before-beta6.json`, `companions.json.before-shadow-upgrades.json` and `stats-season-<n>.json` (when closing a season). If `stats.json` is damaged, it sets it aside as `stats-corrupt-<date>.json` and starts empty.

!!! note "Storage (`<world>/zian-storage/`)"
    From Mobs 0.4.1, `/zianstorage mobs retention` saves the periods in `<world>/zian-storage/storage.properties` (keys `mobs.history-days` and `mobs.inactive-days`). `retention` fails if SQLite is not configured. Player logins and logouts are recorded for the cleanup of inactive players.

!!! warning "Pending"
    I could not confirm the rest of the contents of `<world>/zian-storage/` (the files of the optional database storage). The mod only uses it if you enable it through its explicit maintenance.

## In-game editors

Type `/zianmobs` (you need `zianmobs.admin`). The panel opens with these cards.

![Zian Mobs administration panel](../assets/capturas/mobs-panel.png){ loading=lazy }

| Card | What you do |
|---|---|
| Combat NPCs | Create NPCs, choose their appearance, weapon and abilities. |
| Normal creatures | Create and equip mobs. |
| Bosses | The same for bosses. |
| Zones and encounters | Create zones, waves, stages and bosses. |
| Rewards | Edit loot tables and their weights. |
| Gear catalog | View the mod's equipment and ask for a test item. |
| Companions | Open the haven with the administration options. |
| Top | Open the ranking. |
| Settings and tools | Attacks, world settings, reviewing rewards, importing from Manager and holograms. |

### How they save

- Each form screen has a **Save** button that applies the whole form. The server checks every value and rejects anything invalid, with a message saying what to fix.
- An open form is valid for 5 minutes and only the last one you open counts. If the configuration changes while you have it open (for example another administrator saved first), you will see a message asking you to reopen the editor. Open it again.
- Data is written atomically. **There is no backup on every save and no undo.** Copy the `<world>/data/zianmobs/` folder before big changes.
- Changes to a creature apply to **future** spawns.
- If an encounter is active or waiting in an affected zone, the change is rejected: cancel the encounter first.

### Creatures, bosses and NPCs

They open from their list (the new button, or an existing one). The fields are in tabs:

| Tab | What is there |
|---|---|
| Basic | Name, entity (mob or model) and whether it is shown as a boss. |
| Combat | Health, damage and size. |
| Equipment | Choose a slot, hold an item and press "Assign held item", or "Remove gear from the slot". |
| Rewards | Choose the personal reward table (the one you created under Rewards). |
| Advanced | Armor, toughness, knockback resistance and effects with duration. "Delete creature", which only works if no zone uses it. |

Combat NPCs also have an appearance and abilities screen: skin, slim arms, attack on sight, waits, range, special damage and the four attacks (sonic, dragon, wither and blaze). They do not damage blocks.

### Rewards: loot and weights

A list of tables, with a button to create a new one. Inside each table:

![Loot table editor with items, weights and amounts](../assets/capturas/mobs-loot-editor.png){ loading=lazy }

1. Choose the **category**, the **rolls** and, if you want, a game **loot table**.
2. To add an item, **hold it in your main hand**, enter weight, minimum and maximum and press "Add held item".
3. Each line can be edited (weight and amounts) or removed.
4. Turn on **independent percentages** if you want each item to have its own probability from 1 to 100.
5. To delete the table there is a button with confirmation. It is not possible if an encounter that uses it is active.

Then assign the table to a creature (Rewards tab) or to a zone (the zone's Rewards tab, which only accepts weighted tables).

### Zones and encounters

Each zone is organized in tabs: **Basic** (name, activation, mob group and number of waves), **Size** (center and radii, with a 60-second preview of the bounds), **Encounter** (waves, pause, respawn, scaling by players and final boss), **Points** (automatic ground or saved points), **Rewards** and **Advanced** (ordered stages, cancel encounter, delete).

![Zone editor, Size tab](../assets/capturas/mobs-zona-tamano.png){ loading=lazy }

In simple mode you choose one mob group and repeat it for 1 to 16 waves. The amount adjusts itself: 1 to 3 enemies at the start, 2 more for each additional player and a maximum of 8. With ordered stages you can mix waves and bosses (up to 17 stages).

To enable a zone with saved points you need at least one point, and as many as the largest wave has fixed creatures. Each creature needs free space: if it does not fit because of its size, operators get a warning.

### Settings and tools

- **Cursed One and Oni attacks**: the attacks of `cursed_one_forest`, `cursed_one_ice`, `cursed_one_crystal`, `oni_brute`, `frostmaw` and `zelvadia`.
- **World settings**: enable the zone system, show boss bars and keep mobs inside their zone.
- **Review pending rewards**: choose an online player (or type a UUID), look at their deliveries, choose the part and write the evidence. "Confirm compensation done" only marks the part as resolved. It **does not hand out items**: do that yourself first.
- **Import old Manager combat**: shows a preview and copies mobs, loot and zones from Zian Manager 0.3.0 (it must be installed). Before that it saves `config-before-manager-combat-import.json`. It does not overwrite existing identifiers and imported zones are left **disabled**. Manager's pending rewards are not moved.
- **Ranking holograms** (only with `zianmobs.admin.stats`): create, move, adjust and delete holograms with their categories.

### Companions

`/companions` opens the haven for any player. If you are an administrator, you also see two buttons:

- **Companion settings**: the values in the `companions.json` table (available, armor, resurrection, health, speed, support, attack...). When you save, active companions of that type return to the haven.
- **Permissions and access**: give or remove a player's access, for a time in seconds (10 to 31536000) or permanently with 0.

![Companions shelter with the admin buttons](../assets/capturas/mobs-companeros-refugio.png){ loading=lazy }

Players can also name their companion (up to 32 characters, free, and the original can be restored) and upgrade it with materials.

!!! warning "Pending"
    The upgrade materials are items of the mod ("Shadow"). No recipe or default way to obtain them is recorded: they must be handed out through a loot table or item commands.
