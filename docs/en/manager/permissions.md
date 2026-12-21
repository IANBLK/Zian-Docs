# Zian Manager permissions

## How the mod decides

Every time someone uses a command or a screen, the mod checks the node `zianmanager.<name>` in this order:

1. **The console and command blocks** do not go through LuckPerms: they need operator level 2 or higher.
2. **LuckPerms first.** If the node is `true` for the player, it is allowed. If it is `false`, it is **denied**, even for an operator.
3. **If LuckPerms says nothing** (node undefined, or LuckPerms not installed), the default value is used:
    - **player** nodes (`loot`, `npc`, `trade`, `streamer`): **everyone** can;
    - **admin** nodes (`admin`, `admin.*`, `streamer.creador`): **OP 2** is required.
4. **If LuckPerms returns an error** (for example, it has not loaded the player yet), it is denied.

LuckPerms is detected automatically, whether it is installed as a NeoForge mod or as a Youer plugin.

!!! warning "Wildcards do not grant admin permissions"
    On admin nodes, a `true` that comes **only from a wildcard** (`*` or `zianmanager.*`) is treated as "undefined" and OP 2 is required again. To give an admin permission to someone who is not an operator, grant the **exact** node (`zianmanager.admin`, `zianmanager.admin.nick`…). On player nodes, wildcards do work.

!!! note "Commands and screens ask for different things"
    The `apodo`, `mision`, `skin` and `streamer` commands only ask for their own node (`admin.nick`, `admin.quests`, `admin.skins`, `admin.streamer`). The **panel screens** also ask for `zianmanager.admin`. For a moderator to use the nickname panel, both nodes are needed.

!!! warning "Three checks that LuckPerms cannot grant"
    - `zianmanager.admin.quest-commands` and `zianmanager.admin.npc-commands` require **operator level 4**. A LuckPerms `true` (not even `*`) is not enough; a `false` does remove it.
    - `/zianstorage` requires **operator level 3** and LuckPerms cannot skip that requirement.

## Player nodes

| Node | Default | What it allows |
|---|---|---|
| `zianmanager.loot` | Everyone | Open reward chests, receive loot, `rewards`, `pending` and `claim`. |
| `zianmanager.npc` | Everyone | Talk to dialogue NPCs (within 6 blocks) and press their buttons. |
| `zianmanager.trade` | Everyone | Trade with an NPC. `zianmanager.npc` is also needed. |
| `zianmanager.streamer` | Everyone | Link and unlink your Twitch account, see the status and your streamer mode rewards. |

## Admin nodes

| Node | Default | What it allows |
|---|---|---|
| `zianmanager.admin` | OP 2 | Open the `/zianmanager` panel, all editors, `worldtime`, `removetime`, `bonustime`, `givechest`, `resolve`, `resolvekey`, `applyzone`, `vaults` and `/zianstorage manager`. It is also a requirement of the other modules' screens. |
| `zianmanager.admin.nick` | OP 2 | `apodo` commands and the nickname and filter editor. |
| `zianmanager.admin.quests` | OP 2 | `mision` commands (except the whitelist) and the quest editor. |
| `zianmanager.admin.skins` | OP 2 | `skin` commands and the skin editor (upload, approve, reject). |
| `zianmanager.admin.streamer` | OP 2 | Admin commands of streamer mode and its editor. |
| `zianmanager.streamer.creador` | OP 2 | Register and remove **your own** Twitch channel. |
| `zianmanager.admin.quest-commands` | OP 4 | Change the command whitelist and set command-type rewards in quests and streamer mode. |
| `zianmanager.admin.npc-commands` | OP 4 | Save or change the commands of an NPC's buttons and the exit command of the time limits. |

!!! note "NPC commands run with full permission"
    An NPC button, a quest reward and a streamer reward run their command **as the console** (level 4). That is why they require OP 4 to be saved. Editing an NPC without changing its commands does not ask for the node.

## Dungeon and farming time nodes

These nodes only count if they are **granted explicitly** in LuckPerms: neither wildcards nor the default value give them. The names are the factory ones; you can change them in the tabs of the "Tiempos por mundo" (Time per world) editor.

| Node | Default | What it allows |
|---|---|---|
| `zianmanager.dungeon.bypass` | Explicit only (operators already have unlimited time) | No time limit in the `dungeon` profile. |
| `zianmanager.dungeon.vip` | Explicit only | VIP minutes limit in `dungeon`. |
| `zianmanager.farming.bypass` | Explicit only | No limit in the `nether`, `end` and `farmeo` profiles. |
| `zianmanager.farming.rank` | Explicit only | VIP limit in `nether`, `end` and `farmeo`. |
| "Rangos" (ranks) nodes | Explicit only | The ones you add yourself (for example `rank.vip2`): each gives its own minutes. The highest value the player has is used. |

!!! tip "Who has unlimited time"
    Every operator (level 2 or higher) and anyone with the profile's `bypass` node granted explicitly.

## Permissions on Youer

When it finishes starting, if it detects Bukkit, the mod registers the nodes `minecraft.command.zianmanager` and `minecraft.command.tiempos` with a default value of **allowed**. They only let the two public roots through; the real permission is still decided by the `zianmanager.*` nodes above. They never give access to admin commands.

If you denied `minecraft.command.*` across the board on your server, grant those two nodes to everyone again.

!!! warning "Pending"
    `/zianstorage` is not among the Youer nodes the mod registers. It still needs to be checked on a real server whether Youer blocks it for operators.

## Example for a typical server

Change the group names to yours. Players already have the player permissions by default: there is no need to write them, except to deny something.

```text
# Players (default group): nothing to grant. To take something away:
lp group default permission set zianmanager.trade false

# VIP: more dungeon minutes
lp group vip permission set zianmanager.dungeon.vip true

# Streamers (can register their own Twitch channel)
lp group streamer permission set zianmanager.streamer.creador true

# Moderator: nicknames and quest commands
lp group moderador permission set zianmanager.admin.nick true
lp group moderador permission set zianmanager.admin.quests true

# Admin: full panel and all modules
lp group admin permission set zianmanager.admin true
lp group admin permission set zianmanager.admin.nick true
lp group admin permission set zianmanager.admin.quests true
lp group admin permission set zianmanager.admin.skins true
lp group admin permission set zianmanager.admin.streamer true
lp group admin permission set zianmanager.dungeon.bypass true
lp group admin permission set zianmanager.farming.bypass true
```

The nodes `zianmanager.admin.quest-commands` and `zianmanager.admin.npc-commands` are not handed out with LuckPerms: operator level 4 grants them. To take them away from a specific operator, set the node to `false`.
