# Zian Core

Zian Core is a **shared library** for the Zian mods. It adds no blocks, items, commands or permissions: there is nothing to configure. Its job is to carry **a single copy of the SQLite driver** (`sqlite-jdbc`, by Xerial) so each mod does not repeat it. This makes every Zian mod smaller and the server loads just one driver.

## What's new in 1.0.0

- First published release. One SQLite driver (`sqlite-jdbc` 3.53.4.0) shared by the Zian mods.
- Only the native libraries for Windows, Linux, Linux-Musl and macOS are bundled: about 5 MB instead of 11.7 MB.
- It is a private resource, not a Java module, so it coexists with the SQLite driver Bukkit ships on Youer.

## Which mods need it

These five mods declare Zian Core as **required** (version 1.0.0 or higher):

| Mod | Required |
|---|---|
| [Zian GTS](../gts/index.md) | Yes |
| [Zian Manager](../manager/index.md) | Yes |
| [Zian Mobs](../mobs/index.md) | Yes |
| [Zian RCT](../rct/index.md) | Yes |
| [Zian Utilities](../utilities/index.md) | Yes |

[Zian GUI](../gui/index.md) does **not** need it.

If Zian Core is missing, the server does not start the mod that asks for it (NeoForge shows the dependency error). If it goes missing once SQLite mode is already enabled, storage locks with the message "Zian Core (ziancore) is missing; SQLite storage unavailable, writes blocked" instead of writing somewhere else.

## Requirements

| Requirement | Version |
|---|---|
| Minecraft | 1.21.1 |
| NeoForge | 21.1.267 or higher (up to 21.1.x, not 21.2) |
| Java | 21 |
| Zian Core version in this guide | 1.0.0 (tested with NeoForge 21.1.268) |

It works on plain NeoForge and on Youer. It does not depend on any plugin. It coexists with the SQLite driver that Bukkit already ships on Youer.

## Installation

1. Copy Zian Core into the **server's** `mods` folder.
2. Copy the **same file** into the `mods` folder of **every client** (the mod is meant to go on both sides). In a single-player world, the local server also uses the database.
3. Update Zian Core at the same time as the other Zian mods. Each mod states which Zian Core versions it accepts.
4. Start up and check the log: "[ZianCore] loaded, version 1.0.0" should appear.

## Where it stores databases

Zian Core **does not create files by itself** and has no configuration. SQLite storage is an optional feature of each mod (GTS, Manager, RCT, Utilities and Mobs) that uses Zian Core's driver. As long as you do not enable it, each mod keeps its data in normal files, as always.

When a mod uses SQLite, this is what appears inside the world folder:

| File | What it is |
|---|---|
| `<world>/zian-storage/storage.properties` | Marks which mods use SQLite. One line per mod, for example `gts=sqlite-v1`, plus the cleanup periods (`history-days`, `inactive-days`, `compress-cold-data`; for a specific mod they are written with its name in front, such as `gts.history-days`). |
| `<world>/zian-storage/gts.db` | GTS database. |
| `<world>/zian-storage/manager.db` | Manager database. |
| `<world>/zian-storage/mobs.db` | Mobs database. |
| `<world>/zian-storage/rct.db` | RCT database. |
| `<world>/zian-storage/utilities.db` | Utilities database. |

**Databases are not merged:** each mod has its own file and its own data. That way a failure or lock in one mod does not touch the money, Pokémon or rewards of the others. `<mod>.maintenance` files indicate unfinished maintenance: do not delete them by hand.

!!! warning "Never edit a database while the server is running"
    For backups, stop the server and copy the whole `zian-storage` folder. See [Backups](../backups.md).

!!! warning "Pending"
    The procedure to enable SQLite mode on an existing server (the migration is done with the server stopped) is not documented yet. Do not enable it without asking first and without a full world backup.

## The `/zianstorage` command

Zian Core registers no commands. The `/zianstorage` command is registered by **GTS, Manager, Mobs, RCT and Utilities** (Mobs, from 0.4.1). Each mod is used with its own name after it:

```text
/zianstorage gts status
/zianstorage manager status
/zianstorage mobs status
/zianstorage rct status
/zianstorage utilities status
```

`status` says whether that mod uses normal files (`mode=legacy`) or SQLite (`mode=sqlite`). With SQLite active, `retention <historyDays> <inactiveDays>` saves the cleanup periods. Each mod's permissions are on its Permissions page; in GTS, for example, it is [`ziangts.admin.storage`](../gts/permissions.md).

From GTS 1.1.1, Manager 0.4.1, Mobs 0.4.1, RCT 0.3.1 and Utilities 0.2.2, the `/zianstorage` root no longer requires OP 3 by itself: only someone who can use at least one branch sees it. A player without permission does not see the command. Each branch checks its own permission.

!!! note "The other mods"
    The `/zianstorage` permission for Manager, Mobs, RCT and Utilities depends on each mod. See their Permissions page.
