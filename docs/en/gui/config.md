# Zian GUI configuration

Zian GUI is configured with **one JSON file per menu** and a messages file. There is no general configuration file.

## Menus: `config/zian_gui/menus/*.json`

- **Path:** `config/zian_gui/menus/` (each menu is a `.json` file; the file name does not matter, what counts is the `id` field).
- **When it is read:** at server start and with `/ZianGui reload`. Saving from the in-game editor also applies it at once.
- **Limits:** up to **16 menus**, up to **24 buttons** per menu and up to **64 KiB** per file. A menu with `id` `principal` must exist.
- **All or nothing:** if **a single** file is not valid, none is applied. With `/ZianGui reload` the previous menus are kept and the command says which file fails. At **startup**, menus are disabled and players see "Menu not found or invalid configuration.". Administrators with OP 4 get the alert "Zian GUI menus failed to load and are disabled" when they join.

!!! tip "`.bak` files do not count"
    Only files ending in `.json` are read. Copies such as `principal.json.bak` are ignored.

### Menu fields

| Key | Type | Default | What it does |
|---|---|---|---|
| `formatVersion` | number | `1` | Optional. Format version; if it is higher than your version understands, the file is rejected. |
| `id` | text (`a-z`, `0-9`, `_`; 1 to 32) | required | Menu identifier. It is what you type in `/ZianGui open <menu>`. Unique among menus. |
| `title` | text (up to 64) | required | Title the player sees. It cannot be empty. |
| `permission` | text (`a-z A-Z 0-9 _ . -`; up to 128) | required | Permission needed to open this menu. |
| `buttons` | list (up to 24) | required | The buttons, in reading order: left to right and top to bottom. |

### Button fields

| Key | Type | Default | What it does |
|---|---|---|---|
| `id` | text (`a-z`, `0-9`, `_`; 1 to 32) | required | Button identifier. Unique within the menu. |
| `name` | text (up to 64) | required | Name the player sees. |
| `icon` | text `namespace:name` (up to 128) | required | Item drawn as the icon, for example `minecraft:compass` or `cobblemon:pc`. |
| `permissions` | list of text (up to 8) | required (can be `[]`) | Permissions needed. You must have **all** of them. With `[]` none is required. |
| `command` | text (up to 256) | required | Command run as the player, **without** a leading `/`, no line breaks and no `;`. |
| `requirement` | text (up to 160) | empty | Hint the player sees when hovering a locked button (rank, cost, condition). |

Any field that is not in these tables is rejected ("Unsupported field"), and repeated fields are rejected too. The JSON cannot be deeper than 8 levels.

### Example: the sample menu (`principal.json`)

This is the menu created if the folder is empty:

```json
{
  "id": "principal",
  "title": "Menú principal",
  "permission": "zian.gui.menu.principal",
  "buttons": [
    {
      "id": "spawn", "name": "Spawn", "icon": "minecraft:compass",
      "permissions": ["eternalcore.spawn"], "command": "spawn"
    },
    {
      "id": "heal", "name": "Curar Pokémon", "icon": "minecraft:golden_apple",
      "permissions": ["cobblemon.command.healpokemon.self", "minecraft.command.healpokemon"],
      "command": "healpokemon"
    },
    {
      "id": "pc", "name": "PC", "icon": "cobblemon:pc",
      "permissions": ["cobblemon.command.pc", "minecraft.command.pc"], "command": "pc"
    },
    {
      "id": "enderchest", "name": "Ender Chest", "icon": "minecraft:ender_chest",
      "permissions": ["eternalcore.enderchest"], "command": "enderchest"
    },
    {
      "id": "fly", "name": "Fly", "icon": "minecraft:feather",
      "permissions": ["eternalcore.fly"], "command": "fly"
    },
    {
      "id": "gacha", "name": "Gachas", "icon": "minecraft:gold_ingot",
      "permissions": ["zian.gui.button.gacha", "minecraft.command.ZianUtilities"],
      "command": "ZianUtilities gacha"
    },
    {
      "id": "quests", "name": "Misiones", "icon": "minecraft:book",
      "permissions": ["zian.gui.button.quests", "minecraft.command.ZianUtilities"],
      "command": "ZianUtilities quest"
    },
    {
      "id": "gts", "name": "GTS", "icon": "minecraft:emerald",
      "permissions": ["ziangts.open", "minecraft.command.ZianGTS"], "command": "ZianGTS"
    },
    {
      "id": "medals", "name": "Medallas", "icon": "minecraft:gold_nugget",
      "permissions": ["zianrct.medals", "minecraft.command.medals"], "command": "medals"
    }
  ]
}
```

(The sample's title and button names are in Spanish: "Menú principal", "Curar Pokémon", "Misiones", "Medallas".)

!!! note "For a new menu"
    The in-game editor **does not create new menus**. To have another menu (for example `viajes`), create a `.json` file in that folder with its own `id`, `title`, `permission` and `buttons`, and run `/ZianGui reload`. You can open it from a button with the command `ZianGui open viajes`.

## Messages: `config/ziangui/messages.json`

- **Path:** `config/ziangui/messages.json`
- **Created:** the first time the mod sends a message with a prefix.
- **When it is read:** at most every 5 seconds, and only if the file has changed. No restart needed.

| Key | Type | Default | What it does |
|---|---|---|---|
| `prefix` | text (up to 32 characters, no control characters) | `Rassvet` | Name shown in front of messages: `✦ Rassvet » message`. |

```json
{
  "prefix": "Rassvet"
}
```

If the file is not valid (empty, too long or over 4096 bytes), the mod warns in the log and keeps the last prefix that worked.

## In-game button editor

**How to open it:**

- Type `/ZianGui edit` (edits the `principal` menu) or `/ZianGui edit <menu>`.
- Or press the **Edit** button that appears on the menu screen, only for whoever can edit.

**Who can:** anyone with `zian.gui.edit`, that is, **OP level 4** without a `false` in LuckPerms. The server checks it again when saving. See [Permissions](permissions.md).

![Zian GUI editor editing a button](../assets/capturas/gui-editor-boton.png){ loading=lazy }

**What can be edited:** the buttons of a menu. The menu's title and permission are not changed (that is done by hand, in the file).

| Editor field | What it is |
|---|---|
| ID | Button identifier. If left empty, it is generated from the name. |
| Name | Button text. |
| Command | Command run as the player. The leading slash is removed if you type it. |
| Permissions | Comma-separated permissions. Empty if you need no extra requirements. |
| Position | Reading order: left, right, next row. Starts at 1 and goes up to the number of buttons plus one (maximum 24). |
| Requirement | Hint for the player when the button is locked. Example: "Available from Guardian". |
| Icon | Taken from the item you hold in your **main hand** when saving ("Icon: item in hand") or the current one is kept ("Icon: keep current"). To add a new button you must hold an item. |

**Screen buttons:** **Add** (new button), **Save**, **Delete** (asks for confirmation with "Delete?") and the "n/24 buttons" counter.

**How it saves:**

1. It validates the menu with the same rules as a hand-written file.
2. It keeps a copy of the previous file in `<menu>.json.bak` (only one copy: the one from the previous save).
3. It writes the new file and applies it at once. Other players' open menu screens are closed and the editor reopens with the result.
4. If someone changed the menu (another administrator or a hand-edited file) since you opened the editor, it **does not save** and asks you to close and reopen the editor.

The editor session expires after 5 minutes and there is a wait of about 150 milliseconds between saves. Every save is recorded in the log with the administrator's identifier, the menu and the button.
