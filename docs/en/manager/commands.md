# Zian Manager commands

Zian Manager uses three roots: `/zianmanager` (almost everything), `/tiempos` (a shortcut to see your time) and `/zianstorage manager` (storage).

How to read the "Who can" column: the LuckPerms node comes first, then what happens **without LuckPerms**.

- **Everyone**: any player.
- **OP 2**: operator level 2 or higher, unless LuckPerms says otherwise.
- **OP 4**: operator level 4 and LuckPerms does not deny it. A LuckPerms permission is **not enough** to grant these.
- The **console** and command blocks pass admin commands if they are level 2 or higher. Commands that open screens or use what you hold in your hand only work for players.

Details in [Permissions](permissions.md).

## Players

| Command | What it does | Who can |
|---|---|---|
| `/zianmanager` | If you are an admin, opens the admin panel. If not, shows the time you have left today in each time profile. Players only. | Everyone to see time; opening the panel needs `zianmanager.admin` · OP 2 |
| `/zianmanager time [profile]` | Shows the time you have left today. Profiles: `dungeon`, `nether`, `end`, `farmeo`. Without a profile, shows all of them. | Everyone |
| `/tiempos` | Same as `/zianmanager time` without a profile. Only created if no other mod already uses the `tiempos` root. | Everyone |
| `/zianmanager rewards` | Opens "Mis recompensas" (My rewards): your pending and under-review rewards. | `zianmanager.loot` · Everyone |
| `/zianmanager pending` | Lists your pending rewards in chat; each line can be clicked to claim it. | `zianmanager.loot` · Everyone |
| `/zianmanager claim <reference>` | Delivers a pending reward. The reference is the one `pending` shows. | `zianmanager.loot` · Everyone |
| `/zianmanager misiones` | Shows your quests in progress, the step you are on and which NPC to talk to. | Everyone |

```text
/zianmanager time
/zianmanager time nether
/tiempos
```

## Streamer (players and creators)

These commands only exist if you are a player with `zianmanager.streamer` or have an admin streamer permission. Streamer mode must be switched on for them to work.

| Command | What it does | Who can |
|---|---|---|
| `/zianmanager streamer vincular` | Gives you a 6-character code valid for 10 minutes. Type it in the channel's Twitch chat like this: `!zian CODE`. | `zianmanager.streamer` · Everyone |
| `/zianmanager streamer desvincular` | Unlinks your Twitch account. | `zianmanager.streamer` · Everyone |
| `/zianmanager streamer estado` | Says whether the mode is on, who is live and the state of your account (time towards the next reward and rewards queued). Admins also see the Twitch connection. | `zianmanager.streamer` · Everyone |
| `/zianmanager streamer drops` | Lists your pending rewards (shows up to 20). | `zianmanager.streamer` · Everyone |
| `/zianmanager streamer canal registrar` | Registers your Twitch channel so the server watches your stream and chat. Your account must be linked. | `zianmanager.streamer.creador` · OP 2 |
| `/zianmanager streamer canal quitar` | Removes your channel from monitoring. | `zianmanager.streamer.creador` · OP 2 |

```text
/zianmanager streamer vincular
```

## Dungeon and other-world time (admin)

All of these need `zianmanager.admin` · OP 2. The player must be online. Minutes go from 1 to 1440. A bonus lasts until the daily reset of the time.

| Command | What it does |
|---|---|
| `/zianmanager removetime <player> <minutes>` | Takes minutes off today's time in the `dungeon` profile. Fails if limits are disabled or the player has unlimited time. |
| `/zianmanager bonustime all <minutes>` | Gives a minutes bonus to everyone in the `dungeon` profile. |
| `/zianmanager bonustime player <player> <minutes>` | Gives a minutes bonus to one player in the `dungeon` profile. |
| `/zianmanager worldtime <profile> remove <player> <minutes>` | Same as `removetime`, for any profile (`dungeon`, `nether`, `end`, `farmeo`). |
| `/zianmanager worldtime <profile> bonus all <minutes>` | Bonus for everyone in that profile. |
| `/zianmanager worldtime <profile> bonus <player> <minutes>` | Bonus for one player in that profile. |

```text
/zianmanager removetime Steve 15
/zianmanager bonustime all 30
/zianmanager worldtime nether bonus Steve 60
```

## Chests and rewards (admin)

| Command | What it does | Who can |
|---|---|---|
| `/zianmanager givechest` | Gives you a "Wayfarers' Chest" (common reward chest) to place and configure. | `zianmanager.admin` · OP 2 |
| `/zianmanager resolvekey <player> <reference> <evidence...>` | Closes a player's key review, recording the evidence that you checked it. | `zianmanager.admin` · OP 2 |
| `/zianmanager resolve <player> <reference> <part> <evidence...>` | Closes the review of one part of a reward (1 to 32), with the evidence. | `zianmanager.admin` · OP 2 |
| `/zianmanager applyzone <zone>` | Stops an old encounter in a legacy zone. Delivers no rewards. New combat configuration lives in Zian Mobs. | `zianmanager.admin` · OP 2 |

!!! warning "Use `resolve` and `resolvekey` with care"
    A delivery under review is one the mod cannot be sure was made. Check the player's inventory first. Confirming a review does **not** generate a second reward.

```text
/zianmanager resolve Steve REFERENCE 1 Inventory checked, the item was received
```

## Vaults (admin)

All need `zianmanager.admin` · OP 2. The commands marked "look at the vault" use the vault you are pointing at, 6 blocks away at most.

| Command | What it does |
|---|---|
| `/zianmanager vaults` or `vaults help` | Shows the help. |
| `/zianmanager vaults status` | Vault state (enabled, vanilla mode or blocked by error) and the normal and ominous minutes. |
| `/zianmanager vaults times <minutes>` | Sets the same wait time for normal and ominous vaults. |
| `/zianmanager vaults times <normal> <ominous>` | Sets one time for each type. |
| `/zianmanager vaults times normal <minutes>` | Changes only the time for normal vaults. |
| `/zianmanager vaults times ominous <minutes>` | Changes only the time for ominous vaults. |
| `/zianmanager vaults times both <minutes>` | Changes both. |
| `/zianmanager vaults enabled <true\|false>` | Turns the wait on or off. When off, vaults go back to vanilla behaviour. It does not erase history. |
| `/zianmanager vaults reset` | Removes **your** wait on the vault you look at (no reward is generated). |
| `/zianmanager vaults cooldown <minutes>` | Sets **your** wait on the vault you look at (0 removes it). Useful for testing. |
| `/zianmanager vaults reload` | Reads `vault-cooldowns-settings.json` again. |

Minutes go from 1 to 43200 (30 days); for `cooldown`, from 0 to 43200. Changing times only affects the next openings: waits already started keep their date.

```text
/zianmanager vaults times 30 60
/zianmanager vaults cooldown 1
/zianmanager vaults status
```

## Nicknames (admin)

Need `zianmanager.admin.nick` · OP 2. The player can be offline if they have joined before. A nickname is 3 to 16 characters: letters without accents, numbers and `_`.

| Command | What it does |
|---|---|
| `/zianmanager apodo poner <player> <nickname>` | Sets a nickname. It shows in chat, in the player list (Tab) and above the head. |
| `/zianmanager apodo quitar <player>` | Removes the nickname. |
| `/zianmanager apodo ver <player>` | Shows the nickname and the date it was set. |
| `/zianmanager apodo deshacer` | Undoes the last change to nicknames or the word filter. Repeat the command within 30 seconds to confirm. |

```text
/zianmanager apodo poner Steve Rey_Leon
/zianmanager apodo deshacer
```

## Quests (admin)

Need `zianmanager.admin.quests` · OP 2, except the whitelist (last block). Quests are created and edited in the panel, not by command.

| Command | What it does |
|---|---|
| `/zianmanager mision lista` | Lists up to 50 quests and how many commands are on the whitelist. |
| `/zianmanager mision borrar <id>` | Deletes a quest. Repeat the command within 30 seconds to confirm. |
| `/zianmanager mision deshacer` | Undoes the last change to quests or the whitelist (same confirmation). |
| `/zianmanager mision reiniciar <player>` | Resets the progress of all quests for an online player. |
| `/zianmanager mision reiniciar <player> <id>` | Resets a single quest. |
| `/zianmanager mision comandos` | Lists up to 100 whitelisted commands. |

The **whitelist** decides which commands quests and streamer mode may run as a reward. Changing it is stricter:

| Command | What it does | Who can |
|---|---|---|
| `/zianmanager mision comandos anadir <command>` | Adds a command (no leading slash; use `{player}` for the player). Asks for confirmation. | `zianmanager.admin.quests` and OP 4 |
| `/zianmanager mision comandos quitar <command>` | Removes a command. It cannot be removed while a quest or reward uses it. | `zianmanager.admin.quests` and OP 4 |

```text
/zianmanager mision lista
/zianmanager mision reiniciar Steve guardian_1
/zianmanager mision comandos anadir avecoins add {player} 100
```

## Custom skins (admin)

Need `zianmanager.admin.skins` · OP 2. File uploads are done from the panel (see [Configuration](config.md)).

| Command | What it does |
|---|---|
| `/zianmanager skin lista` | Lists up to 60 skins with their state (approved or pending) and model. |
| `/zianmanager skin link <name> <url> [slim\|normal]` | Downloads a skin from an `https` link and leaves it **pending**. The result arrives in chat. The name is a single word (up to 32 characters); the skin id will be `custom_` plus that name in lowercase. Without a model at the end, `normal` is used. |
| `/zianmanager skin aprobar <id>` | Approves a pending skin. From then on it can be assigned to an NPC. The `custom_` prefix is optional when typing the id. |
| `/zianmanager skin rechazar <id>` | Rejects a skin: its PNG is deleted and cannot be recovered. Not possible if an NPC uses it. Asks for confirmation (repeat the command within 30 seconds). |
| `/zianmanager skin deshacer` | Undoes the last skin action (repeat the command within 30 seconds to confirm). A rejection cannot be undone. |

```text
/zianmanager skin link heroe https://example.com/skin.png slim
/zianmanager skin aprobar heroe
```

## Streamer mode (admin)

Need `zianmanager.admin.streamer` · OP 2. Rewards, fixed rewards and redemptions are edited in the panel.

| Command | What it does |
|---|---|
| `/zianmanager streamer activar` | Turns streamer mode and the Twitch connection on. |
| `/zianmanager streamer desactivar` | Turns it off. Nothing saved is lost. |
| `/zianmanager streamer intervalo <minutes>` | Minutes of stream a viewer must watch to earn rewards (1 to 1440). |
| `/zianmanager streamer probabilidad <percent>` | Chance of the drawn reward on each interval (1 to 100). |
| `/zianmanager streamer aviso <true\|false>` | Announces in chat when a channel goes live. |
| `/zianmanager streamer vision <true\|false>` | Gives night vision to each streamer while their channel is live. |
| `/zianmanager streamer sorteo [channel]` | Runs a reward draw among the channel's viewers (default: the main channel). |
| `/zianmanager streamer canal registrar <player>` | Registers another player's linked Twitch channel. |
| `/zianmanager streamer canal quitar <player>` | Removes another player's channel. |
| `/zianmanager streamer desvincular <player>` | Unlinks another player's Twitch account. |
| `/zianmanager streamer deshacer` | Undoes the last streamer mode configuration change. |

```text
/zianmanager streamer intervalo 30
/zianmanager streamer sorteo zianblk
```

## SQLite storage (admin)

This command belongs to the `/zianstorage` root, which several Zian mods share. From Manager 0.4.1 it needs `zianmanager.admin` and, without LuckPerms, **OP level 2** (OP 3 is no longer needed). A LuckPerms wildcard does not grant that node: set the exact node. A `false` still removes it.

| Command | What it does |
|---|---|
| `/zianstorage manager status` | Shows the state of this world's SQLite storage. |
| `/zianstorage manager retention <historyDays> <inactiveDays>` | Saves how long history is kept (7 to 3650 days) and how many days without joining count as inactive (1 to 3650). Only works if SQLite is enabled. Cleanup is done with the server stopped. |

See how to enable SQLite in [Configuration](config.md#sqlite-storage-optional).
