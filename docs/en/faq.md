# Frequently asked questions

## I cannot see a mod's command, or it says it does not exist

Try in order:

1. **Is the mod on the server?** Check the startup log. If a dependency is missing, the mod does not load. Dependencies in [Installation](install.md).
2. **Is it an administrator without OP?** On Youer, a root command without a Bukkit permission is OP-only. The Zian mods open it to everyone (`minecraft.command.ziangts`, `minecraft.command.ZianGui`…). `/zianstorage` too, but only from GTS 1.1.1, Manager 0.4.1, Mobs 0.4.1, RCT 0.3.1 and Utilities 0.2.2. See [Permissions on Youer](permissions.md).
3. **Did someone set a `false`?** A `false` in LuckPerms on the command's node or on a `minecraft.command.<command>` hides it. For GTS, `ziangts.use false` does too.
4. **Is it a shortcut?** `/gts` only exists if no other mod has that command, and the same goes for `/zgui`. Use `/ZianGTS` and `/ZianGui`.
5. **Is a plugin blocking commands?** A command whitelist plugin can hide the public commands. Allow their roots and keep administration restricted.

## I set a permission in LuckPerms and it has no effect

- **Zian GUI:** `zian.gui.edit` and `zian.gui.reload` **are not given by LuckPerms**: you must be OP level 4. LuckPerms can only take them away.
- **Manager and Mobs:** in their administration nodes, a `true` that comes from a wildcard (`*`, `zianmanager.*`, `zianmobs.*`) does not count. Set the exact node (`zianmanager.admin`, `zianmobs.admin`).
- **GTS:** if the group has `ziangts.use false`, everything is denied, administration too.
- **`/zianstorage`:** from GTS 1.1.1, Manager 0.4.1, Mobs 0.4.1, RCT 0.3.1 and Utilities 0.2.2, the mod opens the root on Youer and each branch checks its own permission: you no longer need to give `minecraft.command.zianstorage` by hand. A LuckPerms wildcard does not grant the `/zianstorage` administration nodes (GTS, Mobs, Utilities and Manager): set the exact node. A `false` still removes it.
- **LuckPerms does not respond:** if it is installed but cannot give an answer, the mods deny. Check the log.
- **Wrong group:** check with `lp user <player> permission check <node>` that the node reaches them and which group gives it.

## Zian Utilities raids do not work, or Raid Dens fails to load

Zian Utilities **requires Cobblemon Raid Dens 0.14.10 or later** and **Cloth Config**. Versions 0.14.8 and 0.14.9 are broken. Raid Dens also needs **Cloth Config**; without it, Raid Dens does not work. See [Installation](install.md).

## How do I reload the configuration without restarting?

| Mod | How |
|---|---|
| Zian GTS | `/ZianGTS admin reload` (re-reads `market.json`). If the file is not valid, nothing changes and it tells you why. |
| Zian GUI | `/ZianGui reload` (re-reads all menus). If a file fails, the previous menus are kept. |
| Zian Manager | No general reload: it is read at startup. Only `/zianmanager vaults reload` (vaults); `messages.json` is re-read on its own. |
| Zian Mobs | `/zianmobs reload` (re-reads `config.json`; refused while encounters are active). |
| Zian RCT | `/zianrct reload` (`zianrct.json`) and `/zianrct reward reload` (`zianrct-rewards.json`). |
| Zian Utilities | One command per module: `/ZianUtilities pase admin recargar`, `raid reload`, `raid semanal recargar`, `breeding-admin reload` and `vuelo recargar`. |

Details under "When it is read" on each mod's **Configuration** page.

The in-game editors apply changes when saving, with no reload.

## Where do I edit loot and rewards?

Not by hand in the world files. The mods with loot or rewards (Manager, Mobs, RCT and Utilities) have **in-game editors**, for administrators only. Manager, RCT and Utilities keep a backup on every change; **Mobs does not** (copy `<world>/data/zianmobs/` before big changes). The editors section of each mod's **Configuration** page ("In-game editors", or "... editor (in game)" in Utilities) explains how to open them, who can and what is edited:

- [Manager](manager/config.md)
- [Mobs](mobs/config.md)
- [RCT](rct/config.md)
- [Utilities](utilities/config.md)

## The GTS market is locked or says "unavailable"

1. Type `/ZianGTS status`. It says whether it is ready and the reason if it is not.
2. If there are unreviewed operations, `/ZianGTS recovery` lists them. Check each one (payment, the buyer's party and PC, offer in the market) and, only then, `/ZianGTS recovery resolve <operation> confirm`. Then **restart the server**.
3. If the reason mentions AVECOINS, check that it is installed and that its version is compatible.
4. If it mentions `market.json`, read the next question.

Details in [GTS commands](gts/commands.md).

## I edited `market.json` and the market does not open

With an out-of-range value (or broken JSON) **at startup**, the market does not open. Fix the file or delete it to go back to the defaults, and restart. If you edit it while the server is running, use `/ZianGTS admin reload`: if it is invalid, nothing changes and it explains the error. Ranges in [GTS configuration](gts/config.md).

## Zian GUI menus do not load, or a button shows locked

- **"Menu not found or invalid configuration.":** some file in `config/zian_gui/menus/` fails (a single broken file disables all of them at startup), or there is no menu with `id` `principal`. Administrators with OP 4 see the reason when they join. Fix the file and run `/ZianGui reload`.
- **Locked button:** the player lacks one of the button's permissions. Hovering shows the requirement. All permissions in the list must be met.
- **"This destination is not available":** the button's command does not exist on the server. The sample menu links to commands from other mods or plugins (`spawn`, `enderchest`, `fly`…). Remove or change those buttons with `/ZianGui edit`.
- **"Install the same Zian GUI version on the client.":** the client lacks the mod or has a different version.

## How do I change the name "Rassvet" shown in front of messages?

Each mod has its own `messages.json` file with a `prefix` key (up to 32 characters), for example `config/ziangts/messages.json` or `config/ziangui/messages.json`. Change it to your server's name in each mod. It is re-read on its own, at most every 5 seconds, without a restart. Paths on each **Configuration** page.

## What is `/zianstorage` and SQLite mode?

It is an **optional** feature that stores the data of GTS, Manager, RCT, Utilities and Mobs in SQLite databases instead of loose files. It is not active by default: `/zianstorage <mod> status` answers `mode=legacy`. The driver is provided by [Zian Core](core/index.md). Do not enable or touch any of this without a full backup ([Backups](backups.md)).

## What do I copy before updating?

The whole world and `config/`, with the server stopped. Full list in [Backups](backups.md).
