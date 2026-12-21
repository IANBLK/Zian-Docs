# Zian RCT permissions

## How the mod decides

Every time someone uses a command or an action in the NPC manager, the mod checks the node `zianrct.<name>` in this order:

1. **LuckPerms first.** If the node is `true` for the player, it is allowed. If it is `false`, it is **denied**, even for an operator.
2. **If LuckPerms says nothing** (node unset, or LuckPerms not installed), the default is used:
    - **admin** nodes (`zianrct.admin.*`): **OP level 2** is required;
    - **player** nodes (`zianrct.medals`, `zianrct.rewards.claim`): **everyone** can.
3. **If LuckPerms returns an error**, it is denied.
4. **The console** and command blocks do not go through LuckPerms: they need level 2 or higher.

!!! note "Two nodes that are not checked"
    `zianrct.battle` and `zianrct.legendary.claim` are registered, but the mod always treats them as allowed without asking LuckPerms. Setting them to `false` has no effect.

!!! note "`/zianstorage` is separate"
    From RCT 0.3.1, the `rct` branch of `/zianstorage` only looks at `zianrct.admin.storage`: with LuckPerms the node is enough, and without LuckPerms OP 3 is needed. It used to ask for OP 3 and the node.

## Permissions on Youer

On startup, the mod registers the nodes `minecraft.command.zianrct`, `minecraft.command.medals`, `minecraft.command.medallas` and `minecraft.command.zianrctbattle` in Bukkit, all with a default of **allowed**. They only let the command through; the real permission is still decided by the `zianrct.*` nodes in the tables.

If you denied `minecraft.command.*` globally on your server, grant these four again to the relevant groups.

!!! note "`/zianstorage` on Youer"
    From RCT 0.3.1, the mod also opens the `/zianstorage` root on Youer and the `rct` branch checks its permission. You no longer need to give `minecraft.command.zianstorage` by hand.

## Player nodes

!!! note "Nodes that exist but are not checked"
    `zianrct.battle` and `zianrct.legendary.claim` are registered, but the mod always treats them as allowed: this is deliberate. Setting them to `false` in LuckPerms blocks neither battles nor legendary trials.

| Node | Default | What it allows |
|---|---|---|
| `zianrct.medals` | Everyone | `/medals` and `/medallas` (open the Medal Case). |
| `zianrct.rewards.claim` | Everyone | `/zianrct reward next`, `pending` and `claim`. |
| `zianrct.legendary.claim` | Everyone (not checked) | `/zianrct legendary status` and `claim`. |
| `zianrct.battle` | Everyone (not checked) | Battling the NPC trainers. |

## Admin nodes

By default, all of them require **OP 2**.

| Node | Default | What it allows |
|---|---|---|
| `zianrct.admin.medal.give` | OP 2 | `/zianrct medal give`. |
| `zianrct.admin.medal.revoke` | OP 2 | `/zianrct medal revoke`. |
| `zianrct.admin.medal.list` | OP 2 | `/zianrct medal list`. |
| `zianrct.admin.cap.get` | OP 2 | `/zianrct cap get`. |
| `zianrct.admin.cap.set` | OP 2 | `/zianrct cap set`. |
| `zianrct.admin.cap.add` | OP 2 | `/zianrct cap add`. |
| `zianrct.admin.cap.remove` | OP 2 | `/zianrct cap remove`. |
| `zianrct.admin.progress` | OP 2 | `/zianrct progress`. |
| `zianrct.admin.reload` | OP 2 | `/zianrct reload`. |
| `zianrct.admin.rewards.configure` | OP 2 | Editing prizes by command (`reward list`, `set-money`, `add-item`, `clear-items`, `remove`, `policy`, `enabled`, `reload`) and from the NPC manager (coins, items, prize type, remove prize and undo). |
| `zianrct.admin.rewards.review` | OP 2 | `/zianrct reward status` and `review`. |
| `zianrct.admin.rewards.resolve` | OP 2 | `/zianrct reward confirm-delivered` and `confirm-compensated`. |
| `zianrct.admin.legendary.resolve` | OP 2 | `/zianrct legendary confirm-delivered`. |
| `zianrct.admin.legendary.configure` | OP 2 | Changing or creating a legendary trial from the custom trainer editor. |
| `zianrct.admin.npc.edit` | OP 2 | Opening the NPC manager (`/zianrct npc`). It is the base requirement for all its actions. |
| `zianrct.admin.trainer.create` | OP 2 | Opening and saving the custom trainer editor. |
| `zianrct.admin.npc.spawn` | OP 2 | Placing an NPC in the world. |
| `zianrct.admin.npc.move` | OP 2 | Moving an NPC to your block. |
| `zianrct.admin.npc.configure` | OP 2 | Changing a trainer's battle format (singles or doubles). |
| `zianrct.admin.npc.delete` | OP 2 | Deleting an NPC. |
| `zianrct.admin.storage` | OP 3 | The `rct` branch of `/zianstorage`. |

!!! tip "The NPC manager needs two nodes"
    To use an action in the manager you need `zianrct.admin.npc.edit` **and** that action's node. For example, to place an NPC: `zianrct.admin.npc.edit` and `zianrct.admin.npc.spawn`.

## Example for a typical server

Replace `default`, `moderator` and `admin` with the names of your groups.

=== "Player (default)"

    You do not need to do anything: player nodes are already allowed by default. If you want to write it down:

    ```text
    lp group default permission set zianrct.medals true
    lp group default permission set zianrct.rewards.claim true
    ```

=== "Moderator"

    Can check players' state and resolve prizes in review, but cannot change anything.

    ```text
    lp group moderator permission set zianrct.admin.medal.list true
    lp group moderator permission set zianrct.admin.cap.get true
    lp group moderator permission set zianrct.admin.progress true
    lp group moderator permission set zianrct.admin.rewards.review true
    lp group moderator permission set zianrct.admin.rewards.resolve true
    lp group moderator permission set zianrct.admin.legendary.resolve true
    ```

=== "Admin"

    ```text
    lp group admin permission set zianrct.admin.medal.give true
    lp group admin permission set zianrct.admin.medal.revoke true
    lp group admin permission set zianrct.admin.medal.list true
    lp group admin permission set zianrct.admin.cap.get true
    lp group admin permission set zianrct.admin.cap.set true
    lp group admin permission set zianrct.admin.cap.add true
    lp group admin permission set zianrct.admin.cap.remove true
    lp group admin permission set zianrct.admin.progress true
    lp group admin permission set zianrct.admin.reload true
    lp group admin permission set zianrct.admin.rewards.configure true
    lp group admin permission set zianrct.admin.rewards.review true
    lp group admin permission set zianrct.admin.rewards.resolve true
    lp group admin permission set zianrct.admin.legendary.resolve true
    lp group admin permission set zianrct.admin.legendary.configure true
    lp group admin permission set zianrct.admin.npc.edit true
    lp group admin permission set zianrct.admin.trainer.create true
    lp group admin permission set zianrct.admin.npc.spawn true
    lp group admin permission set zianrct.admin.npc.move true
    lp group admin permission set zianrct.admin.npc.configure true
    lp group admin permission set zianrct.admin.npc.delete true
    ```

!!! tip "Taking a permission away from an operator"
    To stop an OP from using something, set the node to `false` on their group or user, for example `lp user Pepe permission set zianrct.admin.cap.set false`.
