# Zian GUI

Zian GUI gathers the commands your players use most in an in-game menu. Each button has a name, an icon, a command and the permissions needed to use it. When a button is pressed, the server runs the command **as if the player had typed it**, so each command's own permissions are respected.

Menus are stored in JSON files and are edited in game (`/ZianGui edit`) or by hand. Buttons without permission appear locked and explain which requirement is missing. Zian GUI does not ship the features it links to: buttons can point to other Zian mods, to plugins or to vanilla commands.

## What's new in 0.2.0

- Menus carry a `formatVersion` field. A file from a future version is rejected and **never overwritten**.
- `zian.gui.edit` and `zian.gui.reload` require **OP level 4**: LuckPerms wildcards no longer grant them.
- Holders of `zian.gui.reload` get a warning on login if any menu failed to load.
- The GTS button in the sample menu asks for `ziangts.use`, and the public-permission warning names the real roots.
- All client, server and network texts are translatable; editor fixes.
- Network protocol 5: **update the server and the clients together**.

## Requirements

| Requirement | Version | Required |
|---|---|---|
| Minecraft | 1.21.1 | Yes |
| NeoForge | 21.1.228 up to 21.1.x (not 21.2) | Yes |
| Java | 21 | Yes |
| LuckPerms | any (mod or plugin) | Optional |
| Other Zian mods and plugins | the ones you use in your buttons | Optional |

This guide covers **Zian GUI 0.2.0** (tested with NeoForge 21.1.268). Zian GUI does **not** need Zian Core.

## Installation

1. Copy the Zian GUI file into the server's `mods` folder.
2. Copy **the same file** into the `mods` folder of **every client**. Zian GUI uses network messages that require the same version on both sides. If a player does not have it, the server warns them with "Install the same Zian GUI version on the client.".
3. Start the server. The log shows "[ZianGUI] cargado" (Spanish for "loaded").
4. Join the game and press the **Z** key (or type `/ZianGui`). The main menu should open.

!!! tip "The Z key"
    Zian GUI adds the "Open Zian GUI" key, in the "Zian GUI" group of Controls. It defaults to **Z** and each player can change it. It only works in game, with no other screen open, and it always opens the `principal` menu.

## Where the files are created

| What | Where | When |
|---|---|---|
| Menus | `config/zian_gui/menus/*.json` | At server start. If the folder has no `.json`, a sample `principal.json` menu is copied. An existing menu is never overwritten. |
| Edit backup | `config/zian_gui/menus/<menu>.json.bak` | Every time you save from the in-game editor. |
| Message prefix | `config/ziangui/messages.json` | The first time the mod sends a message. |

!!! warning "The sample menu links to other things"
    The sample `principal.json` includes buttons that call commands from other mods or plugins (`spawn`, `enderchest` and `fly`, which are **EternalCore** commands and **do not come with Zian**; `healpokemon` and `pc`, from Cobblemon; Zian Utilities, GTS and RCT). If you do not have those commands, the button does not work and says the destination is not available. Remove or change those buttons with the editor. The GTS button asks for `ziangts.use`.

## What the player sees

The player sees the menu title and a grid of buttons with icons, paginated and adapted to the interface scale. Buttons they cannot use appear locked; hovering shows the requirement. Administrators also see an **Edit** button.

![Zian GUI main menu with active and locked buttons](../assets/capturas/gui-principal.png){ loading=lazy }
![Button list in the Zian GUI editor](../assets/capturas/gui-editor-lista.png){ loading=lazy }

## Next pages

- [Commands](commands.md): `/ZianGui`, `/zgui`, `edit` and `reload`.
- [Permissions](permissions.md): how the mod decides (the administration rules are stricter than in other mods).
- [Configuration](config.md): menu format, limits and in-game editor.
