# Zian Utilities permissions

Zian Utilities works **with or without LuckPerms**. Without LuckPerms it uses only the OP level. With LuckPerms, your rules rule and OP is plan B.

## How the mod decides

For every command or button of a player, the mod asks these questions in order:

1. **Is it the console?** Then it counts as OP level 2 (and level 4 for Tebex).
2. **Is LuckPerms there?** The mod looks for it as a NeoForge mod or as a Bukkit plugin (on Youer). If LuckPerms is installed but **cannot answer** for some reason, the mod **denies** for safety.
3. **Does LuckPerms say `false` for the node?** It is denied, even if the player is OP. For administration nodes, a `false` on `zianutilities.admin` also denies everything.
4. **Does LuckPerms say `true`?** It is allowed, except for the nodes marked "OP 2 only".
5. **Does LuckPerms say nothing?** Public nodes are allowed to everyone. Administration ones are allowed to whoever is OP level 2.

There are three kinds of node:

| Kind | With `true` in LuckPerms | With `false` | With nothing |
|---|---|---|---|
| **Everyone** (player nodes) | Allowed | Denied | Allowed |
| **OP 2 or LuckPerms** (administration) | Allowed | Denied | Only OP level 2 |
| **OP 2 only** (editors and delicate tools) | **Grants nothing** | Denied | Only OP level 2 |

!!! tip "One node for all administration"
    `zianutilities.admin` is the parent node of every `zianutilities.admin.*` of the "OP 2 or LuckPerms" kind. With `true` it grants all of them; with `false` it denies all of them. It does **not** grant the "OP 2 only" ones: for those the player has to be a real OP.

!!! warning "Two commands LuckPerms cannot give"
    `pase admin premium dar` and `pase admin premium quitar` (Tebex) require **OP level 4**. LuckPerms never grants them. The console can.

## Node table

| Node | Default | What it allows |
|---|---|---|
| `zianutilities.admin` | Does nothing by itself | Parent of the `zianutilities.admin.*` of the "OP 2 or LuckPerms" kind |
| `zianutilities.pase.use` | Everyone | See the pass, open it and claim rewards |
| `zianutilities.admin.pase` | OP 2 or LuckPerms. **OP 2 only** for the editor, `activar` and `desactivar` | Give XP and levels, seasons, dimensions, player rewards, missions, reload and Tebex notices. The pass editor (with the Journal) and switching the pass on or off |
| `zianutilities.calendario.use` | Everyone | Open the Trainer's Journal |
| `zianutilities.admin.calendario` | OP 2 only | `calendario ver`, `poner` and `reiniciar` |
| `zianutilities.raid.use` | Everyone | `raid estado`, `raid cooldown` (raid administrators too), `raid semanal ver` and `salir-cola`, and entering duels |
| `zianutilities.admin.raid` | OP 2 or LuckPerms. **OP 2 only** for the editor and `raid semanal deshacer` | Administer raids and the weekly raid |
| `zianutilities.gacha.use` | Everyone | Open gachas and roll |
| `zianutilities.admin.gacha` | OP 2 only | Review and resolve rolls, and edit gachas from the screen |
| `zianutilities.tragaperras.use` | Everyone | Play the slot machine |
| `zianutilities.admin.tragaperras` | OP 2 only | Slot machine commands, open its editor and break the block |
| `zianutilities.breeding.use` | Everyone | `crianza` (and `/crianza`) and accelerating |
| `zianutilities.breeding.admin` | OP 2 or LuckPerms | `breeding-admin` and the breeding editor |
| `zianutilities.admin.breeding` | OP 2 or LuckPerms | Fallback of the previous one: if `breeding.admin` is not defined, the mod looks at this one and at `zianutilities.admin` |
| `zianutilities.breeding.slots.vip` | OP 2 or LuckPerms (OPs have it). `zianutilities.admin` does not grant it | Gives the number of VIP slots (`vipSlots`) |
| `zianutilities.breeding.slots.<N>` (1 to 8) | Nobody | Gives N simultaneous breeding slots. It only counts if it is **explicitly** `true` |
| `zianutilities.admin.generations` | OP 2 or LuckPerms | `generation enable` and `disable` |
| `zianutilities.admin.quests` | OP 2 or LuckPerms | `quest plan` and the pending-reward notices |
| `zianutilities.admin.rewards` | OP 2 or LuckPerms | `reward status`, `balance` and `inspect` |
| `zianutilities.admin.riding` | OP 2 or LuckPerms | `vuelo` and `movimiento` |
| `zianutilities.admin.storage` | OP 3 (without LuckPerms). From Utilities 0.2.2 | `/zianstorage utilities status` and `retention`. The parent `zianutilities.admin` grants it, but a wildcard (`*`, `zianutilities.*`) does not |

The generation commands `generation active` and `generation status`, and `/ZianUtilities quest`, ask for no node: anyone can use them.

### Fixed OP levels

| What | Level |
|---|---|
| `pase admin premium dar` and `quitar` (Tebex) | OP 4 |
| `reward testcredit` and the quest test commands `cycle`, `capture accept/assign` and `trial` | OP 3 (besides the Java option that enables them) |
| `/zianstorage utilities ...` (only without LuckPerms; with LuckPerms the node is enough) | OP 3 |

### Notices to administrators

The mod notifies online administrators in chat of problems that need review (pending rewards, incomplete Tebex transactions, blocked raids). The notice goes to whoever has the administration node of the module.

## Youer (Bukkit) nodes

On Youer, the root of each command is checked with a Bukkit node `minecraft.command.<root>`. So that players can use the menu and breeding, Zian Utilities registers these two nodes in Bukkit **with a default value of `true` for everyone**:

| Node | Default | What for |
|---|---|---|
| `minecraft.command.ZianUtilities` | Everyone | So any player can type `/ZianUtilities`. Each subcommand is then protected by itself |
| `minecraft.command.crianza` | Everyone | So any player can type `/crianza` |

They are only created if the server has Bukkit. If a player has one of them set to `false` in LuckPerms, it is respected. Administration commands are **never** opened: each one carries its own check.

!!! note "`/zianstorage` on Youer"
    From Utilities 0.2.2, the mod also opens the `/zianstorage` root on Youer and the `utilities` branch checks its permission. You no longer need to give `minecraft.command.zianstorage` by hand.

!!! note "If you use a command whitelist plugin"
    Let the `ZianUtilities` and `crianza` roots through for players, and keep the administration commands closed.

## Example for a typical server

Three groups: `default` (players), `moderador` and `admin`. Change the names to those of your server.

```text
# Players (default group)
# Nothing is needed: pass, journal, raids, gachas, slot machines and breeding are already allowed.
# One extra breeding slot for everyone (2 in total):
lp group default permission set zianutilities.breeding.slots.2 true

# A vip group with the VIP breeding slots:
lp group vip permission set zianutilities.breeding.slots.vip true

# If you do not want players to use gachas:
lp group default permission set zianutilities.gacha.use false
```

```text
# Moderators
lp group moderador permission set zianutilities.admin.pase true
lp group moderador permission set zianutilities.admin.raid true
lp group moderador permission set zianutilities.breeding.admin true
```

```text
# Administrators: all the "OP 2 or LuckPerms" ones at once
lp group admin permission set zianutilities.admin true
```

!!! warning "OP 2 only nodes cannot be given with LuckPerms"
    The pass and raid editors, gacha administration, the slot machine and the administration of the Journal require the player to be OP level 2. LuckPerms can only take it away with `false`.

![Zian menu as seen by an admin](../assets/capturas/utilities-hub-admin.png){ loading=lazy }
