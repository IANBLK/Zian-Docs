# Permissions on Youer

This page explains the general idea. Each mod has its own **Permissions** page with the full node list.

## LuckPerms versus OP

The Zian mods work with **LuckPerms** (as a NeoForge mod or as a Bukkit plugin on Youer) and also without it, with **OP** only. If LuckPerms is installed, it is always asked first.

### The common pattern

For each action, the mod asks LuckPerms about a node. There are three possible answers:

| LuckPerms says | Result |
|---|---|
| `false` | **Denied.** An explicit `false` always wins. |
| `true` | **Allowed.** |
| Nothing (undefined node) | The node's **default value** is used: "everyone" for player actions or the indicated OP level for administration ones (normally OP 2). |

If LuckPerms is installed but **fails** (for example, the player is not loaded yet), the mods **deny** instead of letting the action through.

!!! warning "The exceptions matter"
    Some sensitive nodes are **not granted by a plain `true`**. Zian GUI (`zian.gui.edit` and `zian.gui.reload`) requires OP level 4; Utilities has "OP 2 only" editors and tools that `zianutilities.admin` does not grant; Manager and Mobs ignore a `true` that comes from a wildcard (`zianmanager.*`, `zianmobs.*` or `*`) in their administration nodes, and require the exact node. To be safe, **always grant exact nodes**, never wildcards, for administration permissions.

### The console

The console (and command blocks) **can always** run administration commands, as if it were an OP. Commands that only make sense in game (opening a screen) answer that they must be used in game.

### OP levels

| Level | Used in the Zian mods for |
|---|---|
| OP 2 | Almost all administration: reloading configuration, opening editors, recovery. |
| OP 3 | Fallback without LuckPerms for the `/zianstorage` branches of GTS, Mobs, RCT and Utilities (Manager: OP 2) and, in Utilities, the quest test commands. |
| OP 4 | Zian GUI (editor and reload), commands that run other commands as OP (Manager's NPC and quest commands) and Utilities' `pase admin premium dar` and `quitar` (Tebex). |

With `op AdminName`, the level they receive is set by `op-permission-level` in `server.properties` (in vanilla, 4 by default).

## Youer: `minecraft.command.*` nodes

Youer gives each root command a Bukkit permission of the form `minecraft.command.<command>`. If nobody registers it, it is **OP-only**, and a player without OP cannot even type the command. That is why, once the server has finished starting, the Zian mods register these nodes with a default of "everyone":

| Mod | Nodes it registers | If they already existed |
|---|---|---|
| Zian GTS | `minecraft.command.ziangts`, `minecraft.command.gts` | Leaves them as they were |
| Zian GUI | `minecraft.command.ZianGui`, `minecraft.command.zgui` | Sets them to "everyone" |
| Zian Manager | `minecraft.command.zianmanager`, `minecraft.command.tiempos` | Sets them to "everyone" |
| Zian Mobs | `minecraft.command.companions`, `minecraft.command.ziancompanions`, `minecraft.command.companeros`, `minecraft.command.zianmobs` | Sets them to "everyone" |
| Zian RCT | `minecraft.command.zianrct`, `minecraft.command.medals`, `minecraft.command.medallas`, `minecraft.command.zianrctbattle` | Leaves them as they were |
| Zian Utilities | `minecraft.command.ZianUtilities`, `minecraft.command.crianza` | Sets them to "everyone" |

This only opens the **root command**. Administration subcommands remain protected by each mod's nodes. An explicit `false` in LuckPerms on one of these nodes still works to close a command to a group.

!!! note "Other root commands"
    A root command that is **not** in the table is still OP-only on Youer. `/zianstorage` is a special case: from GTS 1.1.1, Manager 0.4.1, Mobs 0.4.1, RCT 0.3.1 and Utilities 0.2.2, all five mods open the root (`minecraft.command.zianstorage`) and each branch checks its own permission, so you no longer need to give that node by hand. See the [GTS permissions page](gts/permissions.md).

## Summary: each mod's administration

| Mod | Root command | Administration node | Without LuckPerms | Page |
|---|---|---|---|---|
| Zian GTS | `/ZianGTS` (`/gts`) | No parent. Separate nodes: `ziangts.admin.recovery`, `ziangts.admin.recovery.resolve`, `ziangts.admin.reload`, `ziangts.admin.editor`, `ziangts.admin.storage` | OP 2 (`storage`: OP 3) | [GTS permissions](gts/permissions.md) |
| Zian GUI | `/ZianGui` (`/zgui`) | `zian.gui.edit`, `zian.gui.reload` | OP 4, and LuckPerms can only take them away | [GUI permissions](gui/permissions.md) |
| Zian Manager | `/zianmanager` (`/tiempos`) | `zianmanager.admin` (and `zianmanager.admin.npc-commands`, `zianmanager.admin.quest-commands`) | OP 2 (the last two: OP 4) | [Manager permissions](manager/permissions.md) |
| Zian Mobs | `/zianmobs` | `zianmobs.admin` (and `zianmobs.admin.*` nodes) | OP 2 (`/zianstorage`: OP 3) | [Mobs permissions](mobs/permissions.md) |
| Zian RCT | `/zianrct` | No parent. Separate `zianrct.admin.*` nodes (for example `zianrct.admin.reload`) | OP 2 (`/zianstorage`: OP 3) | [RCT permissions](rct/permissions.md) |
| Zian Utilities | `/ZianUtilities` | `zianutilities.admin` (and `zianutilities.admin.*` nodes) | OP 2 (`/zianstorage`: OP 3) | [Utilities permissions](utilities/permissions.md) |

[Zian Core](core/index.md) has no commands or permissions.

## Group template for a typical server

Three groups: `default` (players), `moderator` and `admin`. Players can already use almost everything without extra permissions; the template focuses on administration.

=== "LuckPerms"

    ```text
    # --- Players: already allowed by default; this just makes it explicit ---
    lp group default permission set ziangts.use true
    lp group default permission set zian.gui.open true
    lp group default permission set zian.gui.menu.principal true

    # --- Moderators: look at the GTS market status and its pending operations ---
    lp group moderator permission set ziangts.admin.recovery true

    # --- Administrators: full GTS, with exact nodes ---
    lp group admin permission set ziangts.admin.recovery true
    lp group admin permission set ziangts.admin.recovery.resolve true
    lp group admin permission set ziangts.admin.reload true
    lp group admin permission set ziangts.admin.editor true
    lp group admin permission set ziangts.admin.storage true

    # --- Administrators: parent nodes of the other mods ---
    lp group admin permission set zianmanager.admin true
    lp group admin permission set zianmobs.admin true
    lp group admin permission set zianutilities.admin true
    # RCT has no parent: grant the zianrct.admin.* nodes you need. Example:
    lp group admin permission set zianrct.admin.reload true

    # Zian GUI (editor and reload): LuckPerms is NOT enough, OP level 4 is required.
    ```

    To take a feature away from a group, set the node to `false`. For example, so newbies cannot use the GTS:

    ```text
    lp group newbie permission set ziangts.use false
    ```

=== "OP only"

    ```text
    op AdminName
    ```

    With OP level 2 the administrator can use almost all administration. For Zian GUI's editor and reload you need level 4, and for `/zianstorage`, level 3 (in Manager, level 2).

!!! tip "Administrators also need `ziangts.use`"
    An administrator you set `ziangts.use false` for also loses the GTS administration commands. Leave it undefined or `true`.

## How to check a permission

```text
lp user PlayerName permission check ziangts.admin.reload
lp user PlayerName permission info
```

LuckPerms changes normally apply immediately, without a restart. If a permission "has no effect", first look at the exceptions above and the [FAQ](faq.md).
