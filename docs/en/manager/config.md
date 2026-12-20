# Zian Manager configuration

Zian Manager has no single configuration file: it uses several JSON files and almost everything is changed **from the in-game panel** (see [In-game editors](#in-game-editors)). This page explains the files in case you need to review, copy or edit them by hand.

## Common rules

- **When they are read.** All files are read **when the server starts**. There is no general reload command; the only exception is `/zianmanager vaults reload` for vaults. If you edit a file by hand, stop the server, edit it and start again. Better still: use the in-game editor, which applies the change immediately.
- **`messages.json`** is the exception: it is re-read every 5 seconds.
- **What happens if a file is damaged.** The mod **does not replace or repair it**. It switches that part off (quests, nicknames, time…), writes the reason in the log and, if it is serious, warns operators in red. Fix the JSON or restore a copy and restart.
- **Files from a newer version.** If a file says it has a format version higher than the mod's, the mod does not touch it. Do not change version numbers by hand.
- **Safe saving.** Every save is written to a temporary file and then renamed, so a power cut never leaves a half-written file.
- **Backups and undo.** Changes to **chest loot, nicknames and their filter, quests and their whitelist, skins and streamer mode** first save a copy of the previous state in `config/zianmanager/config-backups/` (up to 10 per type, named `<number>_<file>.bak`) and add a line to `config/zianmanager/config-changes.jsonl`. Those copies are what the **Deshacer** (Undo) button uses (press it twice within 30 seconds). Chests, NPCs, entrances, vaults and time do not keep a copy: back up the world yourself.
- **Size limit.** No file can exceed 16 MiB.

## Files in `config/zianmanager/`

### `messages.json`

The prefix placed in front of the mod's messages. It is created on its own the first time it is needed.

| Key | Type | Default | What it does |
|---|---|---|---|
| `prefix` | text | `Rassvet` | Name shown in front of the mod's messages. 1 to 32 characters, no line breaks. |

```json
{
  "prefix": "Rassvet"
}
```

If the file is not valid, the mod keeps using the last prefix that worked and says so in the log. Change `Rassvet` to your server's name.

### `nick-filter.json`

Words no nickname may contain. Created on start. It also blocks versions with numbers (`0 1 3 4 5 7`) and underscores.

| Key | Type | Default | What it does |
|---|---|---|---|
| `version` | number | `1` | Format version. Do not change it. |
| `words` | list of texts | the 12 below | Blocked words: up to 300; each 3 to 32 characters, lowercase, only letters without accents, numbers or `_`. |

```json
{
  "version": 1,
  "words": ["puta", "mierda", "pendejo", "cabron", "nigger", "nigga", "fuck", "shit", "bitch", "faggot", "cunt", "hitler"]
}
```

Edited in game: **Apodos → Filtro…** (Nicknames → Filter…).

### `quests.json`

The quests. It **does not exist** until you save the first quest. It is created and edited from the panel; this is the format in case you need to review it.

| Key | Type | What it does |
|---|---|---|
| `version` | number | Format version (`1`). |
| `quests` | list | The quests. |
| `quests[].id` | text | Internal identifier: 1 to 32 lowercase letters without accents, numbers or `_`. It cannot be changed. |
| `quests[].name` | text | Name players see (up to 48 characters). |
| `quests[].startNpc` | text | UUID of the NPC the quest starts with. |
| `quests[].repeatable` | yes/no | Whether it can be repeated. |
| `quests[].cooldownSeconds` | number | Seconds to wait before repeating it (0 to 2,592,000, that is, 30 days). |
| `quests[].steps` | list | 1 to 16 steps. Each step: `npc` (UUID of the NPC to talk to), `text` (up to 400 characters) and `deliveries` (up to 8 deliveries: `item` and `count` from 1 to 2304). |
| `quests[].rewards` | list | Up to 12 rewards: an item (`item` and `count` from 1 to 2304) **or** a command (`command`), never both. |

```json
{
  "version": 1,
  "quests": [
    {
      "id": "guardian_1",
      "name": "The bridge guardian",
      "startNpc": "00000000-0000-0000-0000-000000000000",
      "repeatable": false,
      "cooldownSeconds": 0,
      "steps": [
        {
          "npc": "00000000-0000-0000-0000-000000000000",
          "text": "Bring me ten iron ingots.",
          "deliveries": [ { "item": "minecraft:iron_ingot", "count": 10 } ]
        }
      ],
      "rewards": [
        { "item": "minecraft:diamond", "count": 2 },
        { "command": "avecoins add {player} 100" }
      ]
    }
  ]
}
```

The example UUIDs are not real: in game you pick the NPCs from a list. Deliveries only count "plain" items (no custom name, no enchantments and no damage). A reward command must be on the whitelist (next file).

### `quest-commands.json`

The **whitelist** of commands that quests and streamer mode may run as a reward. It is shared by both. It does not exist until the first command is added.

| Key | Type | Default | What it does |
|---|---|---|---|
| `version` | number | `1` | Format version. |
| `commands` | list of texts | empty | Up to 200 commands of 1 to 256 characters, **with no leading slash** and no spaces at the start or end. `{player}` is replaced with the player's name. |

```json
{
  "version": 1,
  "commands": ["avecoins add {player} 100"]
}
```

If the file is damaged, the list is **empty** and no command-type reward runs until it is fixed. Changing it requires OP 4 (see [Permissions](permissions.md)).

!!! note "Bukkit plugin commands on Youer"
    The reward commands of quests, streamer mode and NPC buttons are run directly through NeoForge's command dispatcher, never through Bukkit's, with full permissions. A command that only exists as a Bukkit plugin command may not work on Youer: use NeoForge or mod commands, or test it first. If the command has no effect, it is logged as failed and not retried. Only the dungeon time exit command tries the Bukkit system (console) first.

### `quest-settings.json`

| Key | Type | Default | What it does |
|---|---|---|---|
| `version` | number | `1` | Format version. |
| `maxActive` | number | `10` | Maximum quests in progress per player (1 to 50). |

```json
{
  "version": 1,
  "maxActive": 10
}
```

It does not exist until you change the maximum. Change it in game: **Misiones → Máx. activas** (Quests → Max. active).

### `streamer.json`

Streamer mode (Twitch) configuration. It **does not exist** until you save the first change (for example, with `/zianmanager streamer intervalo 30` or from the panel).

| Key | Type | Default | What it does |
|---|---|---|---|
| `version` | number | `1` | Format version. |
| `enabled` | yes/no | `false` | Turns streamer mode and the Twitch connection on. |
| `channel` | text | `zianblk` | The **main** Twitch channel that is always watched. 3 to 25 characters: lowercase, numbers and `_`. |
| `intervalMinutes` | number | `30` | Minutes of stream a viewer must watch to earn rewards (1 to 1440). |
| `dropChance` | number | `100` | Chance (%) that the drawn reward drops on each interval (1 to 100). Fixed rewards always drop. |
| `announce` | yes/no | `true` | Announces in chat when a channel goes live. |
| `nightVision` | yes/no | `true` | Gives night vision to each streamer while their channel is live. |
| `drops` | list | empty | Rewards **drawn by weight** each interval (up to 100). |
| `fixedEntries` | list | empty | Rewards given **always** on every interval (up to 20). |
| `redemptions` | list | empty | Channel point redemptions (up to 50): `title` (the exact title of the redemption on Twitch, up to 60 characters) and `reward` (the prize). |

!!! warning "Change the channel to yours"
    The factory value of `channel` is `zianblk`. **There is no command or screen to change it**: edit `streamer.json` with the server stopped. For the file to exist, first make any change (for example `/zianmanager streamer intervalo 30`).

```json
{
  "version": 1,
  "enabled": false,
  "channel": "zianblk",
  "intervalMinutes": 30,
  "dropChance": 100,
  "announce": true,
  "nightVision": true,
  "drops": [],
  "fixedEntries": [],
  "redemptions": []
}
```

Each reward (`drops`, `fixedEntries` or the `reward` of a redemption) has an `id` (1 to 24 characters: lowercase, numbers or `_`) and **either** an item (`item` and `count`, 1 to 2304) **or** a whitelisted command (`command`). `drops` also carry `weight` (weight from 1 to 1000: the higher it is, the more often it comes up).

```json
{
  "drops": [
    { "id": "d1", "weight": 10, "item": "minecraft:diamond", "count": 1 },
    { "id": "d2", "weight": 2, "command": "avecoins add {player} 100" }
  ]
}
```

How it works:

- The server asks Twitch **every 60 seconds**.
- It counts the time of anyone in the channel's chat even if they do not type (only if the player has a linked account).
- Rewards are delivered immediately if the player is online; otherwise they **wait in a queue** (up to 200 per player) and are delivered when the player connects.
- To link, the player types `!zian CODE` in the channel's chat.

### `secrets/twitch-bot.json` and `secrets/twitch-broadcaster.json`

The Twitch credentials. **You create them by hand**; the mod never shows them or writes them to the log. Neither the panel nor the commands display them.

| File | Required | What it is for |
|---|---|---|
| `twitch-bot.json` | Yes, to use streamer mode | The "bot" account: reads the chat and the viewer list. Twitch scopes: `moderator:read:chatters` and `user:read:chat`. Creators must make that account a **moderator** in their channel (`/mod BotName`). |
| `twitch-broadcaster.json` | No | The main channel's account: only for channel point redemptions. Scope: `channel:read:redemptions`. If it is missing, redemptions are switched off and everything else keeps working. |

Both files have the same fields:

```json
{
  "client_id": "…",
  "client_secret": "…",
  "refresh_token": "…"
}
```

In `twitch-broadcaster.json` you can leave out `client_id` and `client_secret`: they are taken from the bot. The mod only rewrites `refresh_token` when Twitch changes it. The broadcaster token must belong to the channel you set in `channel`.

## World files: `<world>/data/zianmanager/`

### `vault-cooldowns-settings.json`

Vanilla vault waits. Created on start. Read on start and with `/zianmanager vaults reload`.

| Key | Type | Default | What it does |
|---|---|---|---|
| `enabled` | yes/no | `true` | Turns the wait on. When off, vaults work as in vanilla. |
| `normalMinutes` | number | `30` | Minutes of wait per player on a normal vault (1 to 43200). |
| `ominousMinutes` | number | `60` | Minutes of wait per player on an ominous vault (1 to 43200). |

```json
{
  "enabled": true,
  "normalMinutes": 30,
  "ominousMinutes": 60,
  "formatVersion": 1
}
```

The wait is per player and per block. The vault's native key is required. Not even an operator skips the wait. If the policy fails, openings stop until you fix it (and operators are warned).

### `dungeon-time.json`, `nether-time.json`, `end-time.json` and `farmeo-time.json`

The daily time limits. Each **profile** has its own file, its own balance and its own worlds. They are created when you save for the first time from the "Tiempos por mundo" editor. Next to them, `<profile>-time-usage.json` (minutes used today) and `<profile>-time-warnings.json` (warnings already sent) are created: do not touch them.

| Key | Type | Default (`dungeon`) | What it does |
|---|---|---|---|
| `enabled` | yes/no | `false` | Turns the limit on. At least one world is required to enable it. |
| `worlds` | list of texts | empty | The profile's worlds. A world can only be in one profile. Up to 64. |
| `timezone` | text | `America/Guayaquil` | Time zone of the daily reset (at 00:00). |
| `defaultWeekday` | number | `30` | Minutes per day, Monday to Friday, for everyone (1 to 1440). |
| `defaultWeekend` | number | `90` | Minutes per day on Saturday and Sunday. |
| `vipWeekday` | number | `120` | Same as `defaultWeekday` for those with the VIP permission. |
| `vipWeekend` | number | `180` | Same as `defaultWeekend` for VIP. |
| `vipPermission` | text | `zianmanager.dungeon.vip` | LuckPerms node that gives the VIP limit. |
| `bypassPermission` | text | `zianmanager.dungeon.bypass` | Node that gives unlimited time. |
| `exitCommand` | text | `bed` | How the player is removed when their time runs out. |
| `tiers` | list | empty | Extra ranks (up to 16), see below. |
| `resetMessage` | text | `¡El tiempo diario de las dungeons se ha regenerado!` | Announcement at 00:01 in the time zone (up to 512 characters). |
| `exhaustedMessage` | text | `Se te acabó el tiempo por el día de hoy. Tu tiempo se renovará a las 00:00 UTC -5.` | Notice when time runs out. |
| `hudX` | number | `2` | Horizontal position of the on-screen timer, 0 to 100 %. |
| `hudY` | number | `12` | Vertical position, 0 to 100 %. |
| `hudEnabled` | yes/no | `true` | Shows the timer. |
| `warningMessage` | text | `[Dungeon] Te quedan {time} de tiempo para hoy.` | Early warning; must include `{time}`. Sent when 5 minutes, 1 minute and 30 seconds are left. |
| `hudTitle` | text | `TIEMPO DE DUNGEON` | Timer title (up to 64 characters). |
| `worldTitles` | object | `{}` | A different title per world: `"world": "title"` (up to 64). |

The default texts are in Spanish, as written in the mod. Translate them if your players use another language.

```json
{
  "enabled": false,
  "worlds": [],
  "timezone": "America/Guayaquil",
  "defaultWeekday": 30,
  "defaultWeekend": 90,
  "vipWeekday": 120,
  "vipWeekend": 180,
  "vipPermission": "zianmanager.dungeon.vip",
  "bypassPermission": "zianmanager.dungeon.bypass",
  "exitCommand": "bed",
  "tiers": [],
  "resetMessage": "¡El tiempo diario de las dungeons se ha regenerado!",
  "exhaustedMessage": "Se te acabó el tiempo por el día de hoy. Tu tiempo se renovará a las 00:00 UTC -5.",
  "hudX": 2,
  "hudY": 12,
  "hudEnabled": true,
  "warningMessage": "[Dungeon] Te quedan {time} de tiempo para hoy.",
  "hudTitle": "TIEMPO DE DUNGEON",
  "worldTitles": {},
  "formatVersion": 1
}
```

Things worth knowing:

- **Worlds.** Write the dimension identifier (for example `minecraft:the_nether`) or, on Youer, the **Bukkit world name** (for example `farmeo`). In the editor, the **Añadir mundo actual** (Add current world) button writes the right one.
- **Exit.** `bed` takes you to your bed (or to spawn if you have none); `worldspawn` to the world spawn. Any other value is a command that must include `{player}` and runs as the console; changing it requires OP 4 and `zianmanager.admin.npc-commands`.
- **Exhausted message.** The factory text says "UTC -5": if you change `timezone`, change the message too.
- **Ranks (`tiers`).** Each rank is `{"name": "VIP2", "permission": "rank.vip2", "weekday": 150, "weekend": 200}`: a name of up to 64 characters, a LuckPerms node (lowercase, numbers, `.`, `_`, `-`) and minutes from 1 to 1440. Permissions cannot repeat. The highest value among all the ones the player has is used.
- **Who has no limit.** Any operator (level 2 or higher) and anyone with `bypassPermission` granted explicitly.
- **If the file fails.** The profile is blocked: nobody enters its worlds (except operators) until you save valid limits.

The other three profiles (`nether`, `end`, `farmeo`) have these factory differences:

| Key | `nether` | `end` | `farmeo` |
|---|---|---|---|
| `worlds` | `["minecraft:the_nether"]` | `["minecraft:the_end"]` | `["farmeo"]` |
| `defaultWeekday` / `defaultWeekend` | `180` / `180` | `180` / `180` | `180` / `180` |
| `vipWeekday` / `vipWeekend` | `240` / `240` | `240` / `240` | `240` / `240` |
| `vipPermission` | `zianmanager.farming.rank` | `zianmanager.farming.rank` | `zianmanager.farming.rank` |
| `bypassPermission` | `zianmanager.farming.bypass` | `zianmanager.farming.bypass` | `zianmanager.farming.bypass` |
| `exitCommand` | `worldspawn` | `worldspawn` | `worldspawn` |
| `hudX` / `hudY` | `100` / `100` | `100` / `100` | `100` / `100` |
| `hudTitle` | `TIEMPO DE NETHER` | `TIEMPO DE END` | `TIEMPO DE FARMEO` |
| `warningMessage` | `[nether] Te quedan {time} para hoy.` | `[end] Te quedan {time} para hoy.` | `[farmeo] Te quedan {time} para hoy.` |

The remaining keys (`enabled`, `timezone`, `tiers`, `hudEnabled`, `worldTitles`) have the same values as `dungeon`. The `resetMessage` and `exhaustedMessage` texts include the profile name (for example "¡El tiempo diario de nether se ha regenerado!").

### Other world files

The mod creates and maintains these. **Do not edit them by hand** while the server is running.

| File or folder | What it stores |
|---|---|
| `definitions.json` | Placed chests, NPCs and chest reward tables (up to 512 chests, 256 NPCs and 128 tables). It also keeps the old mob and zone definitions so they can be imported into Zian Mobs. |
| `npc_trades.json` | Each NPC's trade offers (up to 64 per NPC). |
| `npc_commands.json` | Journal of uses and waits of NPC buttons that run a command. If it fills up (50,000 entries), NPCs with commands stop responding and operators are warned. |
| `dungeon_entrances.json` | Dungeon entrances and their arrival points (up to 64 dungeons and 32 points each). |
| `claims.json`, `keys.json` and `claims.json.players-*` folders | Players' rewards, deliveries under review and spent keys. **Do not delete them**: they hold the proof of what was delivered. |
| `nicks.json`, `known-names.json` | Nicknames and real names already seen. |
| `quest_progress/<uuid>.json` | Each player's quest progress. |
| `skins/` | `index.json` and one PNG per custom skin (`custom_<name>.png`). |
| `streamer/links.json` and `streamer/pending/<uuid>.json` | Linked Twitch accounts, accumulated time and the reward queue. |
| `vault-cooldowns/<uuid>.json` | Each player's waits on each vault. |

## SQLite storage (optional)

By default Zian Manager keeps its data in the JSON files under `data/zianmanager/`. There is an **optional** mode that keeps them inside a SQLite database in the world. It does not switch on by itself when you update.

| File | What it is |
|---|---|
| `<world>/zian-storage/storage.properties` | Enables and configures the mode. The line `manager=sqlite-v1` enables it. |
| `<world>/zian-storage/manager.db` | The database. |
| `<world>/zian-storage/manager.maintenance` | Maintenance marker: if it exists, the server refuses to use the data so as not to damage it. |

| `storage.properties` key | Default | What it does |
|---|---|---|
| `manager` | (absent) | `sqlite-v1` enables SQLite for Zian Manager. |
| `manager.history-days` | `90` | Days that the history of completed rewards is kept (7 to 3650). |
| `manager.inactive-days` | `30` | Days without joining after which a player counts as inactive (1 to 3650). |

With SQLite enabled, `/zianstorage manager status` shows its state and `/zianstorage manager retention <historyDays> <inactiveDays>` changes the last two keys. Cleanup is **always done with the server stopped**. If `manager.db` is missing while the mode is enabled, the server refuses to fall back to the old files.

!!! warning "Pending"
    The tool that converts the files to SQLite (`migrate-offline`, with `inspect-offline`, `cleanup-preview` and `cleanup-offline`) exists, but the exact command to launch it on a real server still needs to be documented. Do not enable SQLite by hand.

## In-game editors

Type `/zianmanager` with an admin permission (`zianmanager.admin`). The panel opens with nine sections. **The screen texts follow the client language (en_us, es_es and es_mx).** Below, each button is given with its Spanish name and a translation in brackets.

| Panel section | What it is for |
|---|---|
| Cofres de dungeon (Dungeon chests) | Reward chests and their tables. |
| Bóvedas vanilla (Vanilla vaults) | Vault waits. |
| Personajes y diálogos (Characters and dialogues) | NPCs, buttons, trading and assigned skins. |
| Entradas de dungeon (Dungeon entrances) | Safe arrival points. |
| Tiempos por mundo (Time per world) | Daily time limits. |
| Apodos (Nicknames) | Nicknames and the word filter. |
| Misiones (Quests) | Quests, steps, rewards and the whitelist. |
| Streamer | Twitch streamer mode. |
| Skins | Custom NPC skins. |

![Zian Manager main panel (first page of sections)](../assets/capturas/manager-panel-raiz.png){ loading=lazy }

!!! tip "Save before you leave"
    Each open screen is valid for **5 minutes**. If you take longer to press Save, the server ignores the action: reopen the screen. Help texts appear when you hover.

### Dungeon chests and rewards

**Who can:** `zianmanager.admin`.

1. Get a chest (`/zianmanager givechest` or the "Zian Manager" creative tab) and place it.
2. **Shift + right-click** it. "Configurar cofre" (Configure chest) opens.
3. Choose the **reward** (loot table) and the **renewal minutes** (1 to 43,200 minutes). Chests with a key (the "sealed" ones) can have renewal 0, that is, **no wait**: it only costs one key each time.
4. Save. To remove a registered chest: **Eliminar…** (Delete…) on that screen, or break it in creative mode as an admin.

A normal player who right-clicks gets **their own** roll, with their own wait. Rewards that do not fit are kept as pending and are not rolled again.

The nine chests are:

| Chest | Name in game (English) | Key |
|---|---|---|
| `loot_common_crate` | Wayfarers' Chest | No |
| `loot_rare_crate` | Aurora Chest | No |
| `loot_legendary_crate` | Sovereigns' Chest | No |
| `loot_cosmetic_crate` | Reliquary of Mirages | No |
| `loot_vote_crate` | Daily loot chest | No |
| `locked_common_crate` | Sealed Pilgrim's Chest | `common_key` (Pilgrim's Key) |
| `locked_rare_crate` | Sealed Aurora Chest | `rare_key` (Aurora Key) |
| `locked_epic_crate` | Sealed Eclipse Chest | `epic_key` (Eclipse Key) |
| `locked_legendary_crate` | Sealed Sovereigns' Chest | `legendary_key` (Sovereigns' Key) |

**Reward tables.** Inside "Cofres de dungeon" press **Recompensas de cofres** (Chest rewards). Each table has:

- a **name** (id: 1 to 32 lowercase letters, numbers or `_`);
- how many **items per delivery** are rolled (1 to 32; 2 if you change nothing);
- the list of **items**: up to 64 per table. To add one, **hold the item in your hand** and press "Añadir objeto que tengo en la mano" (Add the item I hold); it is saved with all its data (name, enchantments, components from other mods);
- for each item, its **weight** (1 to 10,000; the higher it is, the more it comes up: the chance is its weight divided by the sum of all) and its **minimum and maximum quantity** (1 to 64, not above the item's stack size);
- under "Opciones…" (Options…), an optional **external table** (for example `minecraft:chests/simple_dungeon`) that replaces your items.

There is a **Deshacer** (Undo) button (two presses within 30 seconds) that reverts the last saved change, and **Eliminar tabla** (Delete table), which will not let you delete a table that a chest uses. Every save leaves a previous copy and a line in the change log.

![Reward table editor with items and weights](../assets/capturas/manager-loot-editor.png){ loading=lazy }

### Vanilla vaults

**Who can:** `zianmanager.admin`. Two tabs:

- **Ajustes** (Settings): turn the wait on and set the minutes for normal and ominous vaults. Saved with **Guardar cambios** (Save changes); **Recargar ajustes** (Reload settings) reads the file again.
- **Mi espera** (My wait): adjust or remove **your** wait on the vault you are looking at (6 blocks away or less). Useful for testing. It does not touch other players' waits.

Changing the minutes only affects the next openings.

### Characters and dialogues (NPCs)

**Who can:** `zianmanager.admin`. Up to 256 NPCs.

1. Press **Crear nuevo** (Create new). The character appears **at your position**.
2. **Apariencia** (Appearance): name (up to 80 characters) and skin. Custom skins can only be chosen if they are approved. **Mover a mi posición** (Move to my position) relocates it.
3. **Diálogo** (Dialogue): what it says (up to 1024 characters, several lines).
4. **Acción** (Action): the button text, the **command** it runs (`{player}` is the player; up to 2048 characters), the wait in seconds (0 to 2,592,000) and, instead of a command, a **random arrival dungeon** (see "Dungeon entrances"). **Más botones…** (More buttons…) adds up to 7 extra buttons with their own command and wait. **Restablecer usos** (Reset uses) clears that NPC's waits and reviews.
5. **Guardar cambios**. To remove it: **Eliminar…**.

!!! danger "NPC commands run as the console"
    Saving or changing an NPC's command requires **OP 4** and the node `zianmanager.admin.npc-commands`. The command runs with full permissions. If the command does not return success, the action is left "pending review" and **is not repeated on its own**.

**Trading.** In the Acción tab, **Comercio…** (Trading…) opens the offer editor (only for already saved NPCs):

1. Put the **payment** items in your hotbar **slots 1 to 4** and the **result** items in **slots 6 to 9**. Slot 5 is ignored. Each stack's amount is the offer's amount.
2. Press **Preparar desde inventario** (Prepare from inventory): it takes nothing from you. Review the offer.
3. Press **Guardar oferta preparada** (Save prepared offer). Up to 64 offers per NPC.

Each offer swaps 1 to 4 payments for 1 to 4 results, with **unlimited** stock, keeping the data of modded items. The player needs `zianmanager.npc` and `zianmanager.trade`, must be within 6 blocks and must have room for the full result.

**Quests.** If an NPC takes part in a quest, its dialogue also offers the quest's buttons. Create the NPCs **before** the quests.

![Character editor, Action tab](../assets/capturas/manager-npc-accion.png){ loading=lazy }

### Dungeon entrances

**Who can:** `zianmanager.admin`. An **entrance** is a group of arrival points; the NPC takes the player to one of them **at random**.

1. On the **Dungeon** tab set the name (up to 64 characters). The reference (id) is created automatically and cannot be changed afterwards.
2. On **Puntos** (Points), stand on the floor of the entrance and press **Añadir punto aquí** (Add point here). The point must be safe: solid ground, no obstacles, and no lava, fire, cactus, magma blocks, campfires, sweet berry bushes or powder snow. Up to 32 points per entrance.
3. **Mover punto aquí** (Move point here) replaces the chosen point and **Quitar punto…** (Remove point…) deletes it.
4. On the NPC, Acción tab, choose that entrance in "Dungeon de llegada aleatoria" (Random arrival dungeon).

If no point is safe at the moment of entering, the player does not move. A mounted player cannot enter. An entrance linked to an NPC cannot be deleted until it is unlinked. Time limits are respected.

### Time per world

**Who can:** `zianmanager.admin`. Choose a profile (**Dungeon**, **Nether**, **End** or **Farmeo**). Tabs:

| Tab | What is configured |
|---|---|
| Mundos (Worlds) | Enable, worlds (**Añadir mundo actual**) and time zone. |
| DEFAULT | Minutes Monday to Friday and at the weekend for everyone. |
| VIP | VIP minutes and their permission. |
| Salida (Exit) | "No limit" permission and the destination when time runs out (**Cama → spawn** (Bed → spawn), **Spawn del mundo** (World spawn) or a command). |
| Rangos (Ranks) | **Configurar rangos adicionales** (Configure extra ranks): permission and minutes for each rank. |
| Mensajes (Messages) | Renewal announcement, time-out notice and early warning. |
| Pantalla (Screen) | Show the timer, **Mover temporizador** (Move timer, drag it into place), title and **Nombres por mundo** (Names per world). |

The keys on each tab are the ones in the table above (`dungeon-time.json`). They apply when you press **Guardar cambios**.

![Time editor, Screen tab](../assets/capturas/manager-tiempos-pantalla.png){ loading=lazy }

### Nicknames

**Who can:** `zianmanager.admin` and `zianmanager.admin.nick`. A list of nicknames with a search box (by nickname or real name). You can **set** a nickname for a player (online or who has joined before), **remove** it, **Deshacer último** (Undo last) and open the blocked words **Filtro…** (Filter…) (**Añadir palabra** / **Quitar palabra**: Add word / Remove word). The nickname shows in chat, the player list and above the head. When a player joins with a real name that matches another player's nickname, admins get a warning.

### Quests

**Who can:** `zianmanager.admin` and `zianmanager.admin.quests`.

- **Nueva misión** (New quest): id, name, start NPC, whether it is repeatable and its wait, **Pasos** (Steps: which NPC to talk to, what to say and what to hand over) and **Recompensas** (Rewards: items or commands).
- **Máx. activas** (Max. active): maximum quests in progress per player.
- **Lista blanca…** (Whitelist…): the commands that can be a reward. Adding or removing requires OP 4; without it, the screen is read-only.
- **Deshacer último** (Undo last): reverts the last change to quests or the whitelist.

When saving, the quest is validated and, if something fails, the notice says how to fix it without losing what you wrote. If you delete a quest in progress, players lose it **with no reward** and are told.

### Streamer

**Who can:** `zianmanager.admin` and `zianmanager.admin.streamer`. Shows the Twitch state (off, connecting, connected, error), the channels that are live and the linked accounts. It lets you turn the mode, the live announcement and night vision on or off, change the interval and the chance, and edit three lists: **Drops** (with weight), **Premios fijos** (Fixed rewards) and **Canjes de puntos** (Point redemptions). For a reward you can **add the item in your hand** or **a command** from the whitelist (the latter requires OP 4). Weights go up and down with buttons (with Shift, by 10).

### Skins

**Who can:** `zianmanager.admin` and `zianmanager.admin.skins`. Custom skins are for NPCs.

- **Subir archivo o enlace…** (Upload file or link…): choose a PNG from the `zianmanager-skins` folder of **your game** (the uploading admin's, inside the game folder) or paste an `https` link. Give it a name and choose the model: **Slim** (3-pixel arms) or **Normal** (4-pixel arms).
- The skin is left **pending**: only admins see it until you press **Aprobar** (Approve). Then it can be assigned to an NPC and all players see it.
- **Rechazar** (Reject) deletes the PNG for good. A skin that an NPC uses cannot be rejected.
- There are also the Slim/Normal switch, **Actualizar** (Refresh) and **Deshacer último** (a rejection is not undone).

PNG requirements: **64×64 or 64×32 pixels** and **64 KB at most**. Up to **200 skins** in total and **40 pending** at once. Links must be `https`, with no username, no port other than 443 and pointing to a public address; up to 3 redirects are allowed and the download takes about 10 seconds.

![Skins screen with a pending skin and the Approve and Reject buttons](../assets/capturas/manager-skins.png){ loading=lazy }

### Player screens

| Screen | How it opens |
|---|---|
| Mis recompensas (My rewards) | `/zianmanager rewards`. Shows your pending rewards and those under review. |
| An NPC's dialogue and trading | Right-click the NPC, 6 blocks away or less. |
| Reward chest | Right-click (without Shift) the chest. |
| Timer | Shows up on its own, in a world with a time limit. |
| Skin catalogue | Players only see approved skins in it. |
