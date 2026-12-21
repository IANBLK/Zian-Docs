# Zian GUI permissions

Zian GUI has two kinds of permissions with different rules:

- **Use** (opening menus and pressing buttons): LuckPerms decides first; if it says nothing, a default value is used.
- **Administration** (`zian.gui.edit` and `zian.gui.reload`): they require OP level 4. LuckPerms can only take them away.

## Use permissions

To open a menu, the player needs **`zian.gui.open`** and the **menu's own permission** (the `permission` field in the menu file). To press a button they also need **all** the permissions in its `permissions` list.

The mod decides each node like this:

1. If LuckPerms says `false`, access is **denied**.
2. If LuckPerms says `true`, access is **allowed**.
3. If LuckPerms says nothing:
    - `zian.gui.*` nodes and the "public" nodes in the list below are resolved with the default in the table.
    - Any other node (for example, a plugin's) is asked of Bukkit on Youer, so whatever default that plugin registered applies. On plain NeoForge, only OPs of level 2 or higher pass.
4. If LuckPerms is installed but fails (for example, the player is not loaded yet), access is **denied**.

!!! note "Difference from other mods"
    A LuckPerms `false` always wins, and a `true` grants the use permissions (wildcards too, such as `zian.gui.menu.*`). For the two administration permissions, `true` is not enough.

### Node table

| Node | Default | What it allows |
|---|---|---|
| `zian.gui.open` | Everyone | Open any menu (with the Z key or with `/ZianGui`). A `false` blocks all menus. |
| `zian.gui.menu.principal` | Everyone | Open the `principal` menu (it is the permission the sample menu carries). |
| `zian.gui.menu.viajes`, `zian.gui.menu.pokemon`, `zian.gui.menu.actividades`, `zian.gui.menu.utilidades` | Everyone | Open menus that carry that permission in their file. |
| `zian.gui.menu.<other>` | OP 2 | Any other menu permission you write yourself (for example `zian.gui.menu.vip`): only OPs or whoever receives it through LuckPerms. |
| `zian.gui.button.gacha` | Everyone | Gachas button of the sample menu. |
| `zian.gui.button.quests` | Everyone | Quests button of the sample menu. |
| `zian.gui.edit` | OP 4 only | Open and use the editor (`/ZianGui edit` and the Edit button). |
| `zian.gui.reload` | OP 4 only | `/ZianGui reload` and receiving the alert on join when the menus failed to load. |

### Nodes from other mods used by buttons

The sample buttons ask for nodes from other mods or plugins. These are treated as "public" (allowed for everyone if nobody says otherwise):

`ziangts.use`, `ziangts.open`, `zianrct.medals`, `zianutilities.breeding.use`, `minecraft.command.ZianUtilities`, `minecraft.command.ZianGTS`, `minecraft.command.medals` and `minecraft.command.companions`.

The rest of the sample buttons' nodes (`eternalcore.spawn`, `eternalcore.enderchest`, `eternalcore.fly`, `cobblemon.command.healpokemon.self`, `minecraft.command.healpokemon`, `cobblemon.command.pc` and `minecraft.command.pc`) are resolved by LuckPerms or Bukkit; on plain NeoForge only OPs pass.

!!! note "The `eternalcore.*` nodes belong to another mod"
    The sample menu's `spawn`, `enderchest` and `fly` buttons use **EternalCore** commands and permissions, which do not come with Zian. Without EternalCore those buttons show locked or do not work: remove them with the editor. The sample menu's GTS button asks for `ziangts.use` (the node Zian GTS checks).

!!! note "The `eternalcore.*` nodes belong to another mod"
    The sample menu's `spawn`, `enderchest` and `fly` buttons use **EternalCore** commands and permissions, which do not come with Zian. Without EternalCore those buttons show locked or do not work: remove them with the editor. The sample menu's GTS button asks for `ziangts.use` (the node Zian GTS checks).

!!! note "A button is only as permissive as the command it runs"
    A button's permissions only decide whether it **shows unlocked**. When pressed, the command runs as the player and must pass its own permissions. If the button is allowed but the command is not, the player sees "You do not have access to this feature. Check your rank requirements.".

## Administration permissions

`zian.gui.edit` and `zian.gui.reload` are granted only if **both** conditions are met:

1. The player is **OP level 4**.
2. LuckPerms does **not** say `false` for that node.

A LuckPerms `true`, `zian.gui.*` or `*` does **not** give these permissions to someone who is not OP 4. If LuckPerms is installed but fails, they are denied.

The **console** can run `/ZianGui reload`. `/ZianGui edit` is for players only.

!!! tip "For an administrator without OP"
    It is not possible with this mod: the editor and the reload need OP 4. If you do not want to give OP 4, make the changes yourself from the console with `/ZianGui reload` after editing the files by hand.

## Youer: `minecraft.command.*` nodes

Once startup finishes, the mod registers these nodes with a default of "everyone" and, if they already existed, **changes their default to "everyone"**:

| Node | Default | What for |
|---|---|---|
| `minecraft.command.ZianGui` | Everyone | So any player can run `/ZianGui`. |
| `minecraft.command.zgui` | Everyone | The same for `/zgui`. |

This does not open `edit` or `reload`, which still require OP 4. An explicit `false` in LuckPerms is still respected.

## Example for a typical server

=== "LuckPerms"

    ```text
    # Players: open the main menu (already allowed by default;
    # only needed if you want to make it explicit).
    lp group default permission set zian.gui.open true
    lp group default permission set zian.gui.menu.principal true

    # Moderators: an extra menu you created with the permission zian.gui.menu.mod
    lp group moderator permission set zian.gui.menu.mod true

    # Administrators: see all use menus. The editor and the reload
    # are NOT given through LuckPerms: the administrator must be OP level 4.
    lp group admin permission set zian.gui.menu.mod true
    ```

    To stop a group from opening the menus:

    ```text
    lp group newbie permission set zian.gui.open false
    ```

=== "OP only"

    ```text
    # For the editor and the reload: OP level 4.
    op AdminName
    ```

    The level a new OP receives is set by `op-permission-level` in `server.properties` (in vanilla, 4 by default). Check the real level in `ops.json`.
