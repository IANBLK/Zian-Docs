# Zian GTS permissions

Zian GTS asks LuckPerms first (if installed, as a mod or as a plugin) and only then uses the operator (OP) level. All nodes start with `ziangts.`.

## How the mod decides

For each action, the mod looks at two nodes: `ziangts.use` and the action's node.

1. If **either of them** is `false` in LuckPerms, access is **denied**. A `false` always wins.
2. If the node is `true`, access is allowed.
3. If LuckPerms says nothing (the node is undefined):
    - Player actions (`use`, `list`, `mine`, `sell`, `buy`, `cancel`, `claim`): **allowed for everyone**.
    - Administration actions (`admin.*`): allowed **only for OP level 2** or higher (`/zianstorage`: level 3).
4. The **console** (and command blocks) can always use them.
5. Without LuckPerms, only OP counts for administration actions. Player actions are for everyone.

!!! warning "If LuckPerms fails, access is denied"
    If LuckPerms is installed but does not respond (for example, the player has not been loaded yet), the mod **denies** instead of letting the action through. You notice it because nobody, not even an OP, can use the GTS. Check the server log.

!!! note "An undefined `ziangts.use` blocks nothing"
    `ziangts.use` only denies when it is `false`. Leaving it undefined is the same as allowing it. So, to take the GTS away from a group, you must explicitly set `ziangts.use false`.

## Node table

| Node | Default | What it allows |
|---|---|---|
| `ziangts.use` | Everyone | Open the market with `/ZianGTS`, `/ZianGTS open` or `/gts`. A `false` here also blocks the rest of the player actions and the administration ones. |
| `ziangts.list` | Everyone | See other players' offers (Market tab). |
| `ziangts.mine` | Everyone | See My listings, Earnings and History. |
| `ziangts.sell` | Everyone | Publish a Pokémon (Publish tab). |
| `ziangts.buy` | Everyone | Buy an offer. |
| `ziangts.cancel` | Everyone | Withdraw your own listing. |
| `ziangts.claim` | Everyone | Collect sale earnings. |
| `ziangts.admin.recovery` | OP 2 | `/ZianGTS status` and `/ZianGTS recovery` (view only). Receive the alert when you join if the market got locked. |
| `ziangts.admin.recovery.resolve` | OP 2 | `/ZianGTS recovery resolve ... confirm` and `/ZianGTS reconcile` (list and close). `ziangts.admin.recovery` does not include it. |
| `ziangts.admin.reload` | OP 2 | `/ZianGTS admin reload`. |
| `ziangts.admin.editor` | OP 2 | `/ZianGTS admin editor`, its `deshacer` command and saving changes from the editor screen. |
| `ziangts.admin.storage` | OP 3 | `/zianstorage gts status` and `/zianstorage gts retention`. |

!!! note "The `admin.*` nodes are independent"
    Each administration node is checked separately: there is no `ziangts.admin` parent node that includes them. To give them all you must grant them one by one or use the wildcard `ziangts.admin.*`. In this mod the wildcard does grant (unlike Zian GUI). Even so, we recommend exact nodes.

!!! note "The `ziangts.open` node"
    Zian GTS does **not** check `ziangts.open`. That name is only used by the GTS button in the [Zian GUI](../gui/index.md) menu, where it counts as "public". To stop a player from using the GTS, use `ziangts.use`.

## Lock alert

Players with `ziangts.admin.recovery` (or OP 2 if LuckPerms says nothing) get a red alert when the market locks, both at that moment and when they join later. They also see in chat the automatic reconciliation actions (duplicate removed, Pokémon returned, etc.).

## Youer: `minecraft.command.*` nodes

On Youer, Bukkit gives each root command a permission of the form `minecraft.command.<command>`, and by default it is OP-only if nobody registers it. That is why Zian GTS, once the server has finished starting, registers these two with a default of "everyone":

| Node | Default | What for |
|---|---|---|
| `minecraft.command.ziangts` | Everyone | So any player can run `/ZianGTS`. |
| `minecraft.command.gts` | Everyone | The same for the `/gts` shortcut. |

If either of them already exists (for example, because another plugin defined it), the mod **does not touch it** and leaves it with whatever value it had. The administration subcommands are **not** opened by this: they still require the `ziangts.admin.*` nodes.

If you set `minecraft.command.ziangts false` for a group in LuckPerms, that group will not be able to run the command.

!!! warning "Pending"
    `/zianstorage` is a different root command and the mod does not register its `minecraft.command.zianstorage`. Based on how it works as described above, an administrator without OP would also need that node on Youer. It has not been tested on a real server.

## Example for a typical server

=== "LuckPerms"

    ```text
    # Players: the whole GTS is already allowed by default.
    # You only need to write this if you want to make it explicit:
    lp group default permission set ziangts.use true

    # To take the GTS away from a specific group (for example, "newbie"):
    lp group newbie permission set ziangts.use false

    # Moderators: they can look at the status and the pending operations,
    # but not confirm reviews or change limits.
    lp group moderator permission set ziangts.admin.recovery true

    # Administrators: everything in GTS, with exact nodes.
    lp group admin permission set ziangts.admin.recovery true
    lp group admin permission set ziangts.admin.recovery.resolve true
    lp group admin permission set ziangts.admin.reload true
    lp group admin permission set ziangts.admin.editor true
    lp group admin permission set ziangts.admin.storage true
    lp group admin permission set minecraft.command.zianstorage true
    ```

=== "OP only"

    ```text
    # Without LuckPerms, the administrators are the OPs.
    op AdminName
    ```

    With level 2 the administrator can use everything in GTS except `/zianstorage`, which needs level 3.

Administrators using LuckPerms need `ziangts.use` not to be `false`, or everything is denied for them.
