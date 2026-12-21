# Zian GUI commands

The main command is `/ZianGui`. Zian GUI also registers the `/zgui` shortcut, as long as no other mod already has a command with that name.

In the "Who can" column, "Everyone" means any player can use it without extra permissions. The nodes and the way decisions are made are explained in [Permissions](permissions.md).

## Players

| Command | What it does | Who can |
|---|---|---|
| `/ZianGui` | Opens the `principal` menu. | Everyone (needs `zian.gui.open` and the menu's permission, which everyone has by default) |
| `/zgui` | Shortcut for `/ZianGui`. Accepts the same subcommands. | Same as above |
| `/ZianGui open` | Same as `/ZianGui`. | Same as above |
| `/ZianGui open <menu>` | Opens the menu with that identifier (for example `viajes`). Autocomplete only suggests the menus the player can open. | `zian.gui.open` and that menu's permission |

It also opens with the **Z** key (configurable in Controls).

These commands only work in game: from the console they answer "Open Zian GUI in game.".

### Messages a player may see

| Message | What it means |
|---|---|
| "Menu not found or invalid configuration." | The menu does not exist or the menus did not load correctly. Tell an administrator. |
| "You do not have permission to open this menu." | They lack `zian.gui.open` or the menu's permission. |
| "Install the same Zian GUI version on the client." | The client lacks the mod or has a different version. |
| "Wait a moment before the next action." | There is a wait of about 150 milliseconds between actions. |
| "You do not have permission to use this button." | They lack one of the button's permissions. |
| "This destination is not available. Tell an administrator." | The button's command does not exist on the server. |
| "You do not have access to this feature. Check your rank requirements." | The button's command exists, but the player has no permission to use it. |
| "We could not confirm the action…" | It could not be confirmed that the command ran. The player must not repeat it if it may have used items or coins. |

## Administration

| Command | What it does | Who can |
|---|---|---|
| `/ZianGui edit` | Opens the editor for the `principal` menu (players only). | `zian.gui.edit`. OP 4 only |
| `/ZianGui edit <menu>` | Opens the editor for that menu. | `zian.gui.edit`. OP 4 only |
| `/ZianGui reload` | Re-reads all menus from `config/zian_gui/menus/`. If any file fails, **nothing is applied** and the previous menus are kept. On reload, open screens are closed. | `zian.gui.reload`. OP 4 only (the console can) |

!!! warning "LuckPerms is not enough here"
    `zian.gui.edit` and `zian.gui.reload` require the player to be **OP level 4**. LuckPerms can only take them away with `false`. A `true` (or a wildcard such as `zian.gui.*`) **does not grant them**. See [Permissions](permissions.md).

Examples:

```text
/ZianGui
/ZianGui open viajes
/ZianGui edit principal
/ZianGui reload
```

## Which commands buttons can run

A button's command is written **without the leading slash** and runs as the player who presses it. Rules:

- Up to 256 characters; no leading `/`, no line breaks and no semicolon (`;`).
- On Youer, Zian GUI looks the command up in Bukkit, checks that the player has permission to use it and runs it as them. If Bukkit does not know it, or the server is plain NeoForge, it uses the game's own commands, also with the player's permissions. If it does not exist, it says the destination is not available.
- A button can open another menu with the command `ZianGui open <menu>`.

## On Youer

Once startup finishes, Zian GUI registers `minecraft.command.ZianGui` and `minecraft.command.zgui` with a value of "everyone" so any player can run `/ZianGui` and `/zgui`. If those nodes already existed, it **changes their default to "everyone"**. The `edit` and `reload` subcommands remain protected by their own nodes.
