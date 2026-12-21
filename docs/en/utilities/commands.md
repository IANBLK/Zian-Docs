# Zian Utilities commands

Almost everything hangs from the `/ZianUtilities` root. The exceptions are `/crianza` (breeding shortcut) and `/zianstorage utilities` (storage). If you press the Tab key, the game suggests the subcommands you can use.

## How to read the "Who can" column

| Text | Meaning |
|---|---|
| **Everyone** | Any player, unless LuckPerms denies the node (`false`). |
| **OP 2 or LuckPerms** | OP level 2, or having the node (or `zianutilities.admin`) set to `true`. A `false` blocks it. The console can. |
| **OP 2 only** | Requires OP level 2. A LuckPerms `true` is **not** enough; a `false` does block it. The console can. |
| **OP 3** / **OP 4** | Fixed OP level. LuckPerms does not grant it. |
| **Players only** | Cannot be typed from the console. |

The full explanation is in [Permissions](permissions.md).

!!! note "The same commands under other names"
    `/crianza` is the same as `/ZianUtilities crianza`. `/ZianUtilities diario` is the same as `/ZianUtilities calendario`. `/ZianUtilities movimiento` is the same as `/ZianUtilities vuelo`.

## Zian menu

| Command | What it does | Who can |
|---|---|---|
| `/ZianUtilities` | Opens the Zian menu with the cards for quests, gachas, breeding, pass, journal and the editors you can access. | Everyone · players with the mod on the client only |
| `/ZianUtilities menu` | Same as the previous one. | Everyone |

![Zian menu with the section cards](../assets/capturas/utilities-hub.png){ loading=lazy }

The menu hides what you cannot use: the pass and raid editors only show with OP level 2, the journal editor is part of the pass editor and the breeding editor shows with the breeding administration permission.

## Battle pass and Tebex

Players use these commands and, above all, the pass screen (button in the Zian menu). The pass is **off by default**: switch it on with `/ZianUtilities pase admin activar`.

### For players

| Command | What it does | Who can |
|---|---|---|
| `/ZianUtilities pase ver` | Shows your level, XP and missions in chat. | `zianutilities.pase.use` · Everyone · players only |
| `/ZianUtilities pase menu` | Opens the pass screen. | `zianutilities.pase.use` · Everyone · players only |
| `/ZianUtilities pase reclamar` | Delivers your pending rewards. | `zianutilities.pase.use` · Everyone · players only |

### For administrators

Everything hangs from `/ZianUtilities pase admin` and needs `zianutilities.admin.pase` (OP 2 or LuckPerms), except where noted.

| Command | What it does | Who can |
|---|---|---|
| `/ZianUtilities pase misiones` | Summarises the pass settings and today's and this week's missions. | OP 2 or LuckPerms |
| `/ZianUtilities pase admin xp dar <player> <amount>` | Gives XP to an online player (1 to 10,000,000). | OP 2 or LuckPerms |
| `/ZianUtilities pase admin xp quitar <player> <amount>` | Removes XP (same range). | OP 2 or LuckPerms |
| `/ZianUtilities pase admin nivel dar <player> <levels>` | Raises levels (1 to 10,000). | OP 2 or LuckPerms |
| `/ZianUtilities pase admin temporada ver` | Shows the current and the previous season. | OP 2 or LuckPerms |
| `/ZianUtilities pase admin temporada nueva` | Starts the next season (`temporada-2`, etc.). | OP 2 or LuckPerms |
| `/ZianUtilities pase admin editor` | Opens the pass editor. | OP 2 only · players only |
| `/ZianUtilities pase admin activar` | Switches the pass on. | OP 2 only |
| `/ZianUtilities pase admin desactivar` | Does not switch anything off: warns that players will stop earning XP and asks you to repeat with `confirmar`. | OP 2 only |
| `/ZianUtilities pase admin desactivar confirmar` | Switches the pass off. Player data is kept. | OP 2 only |
| `/ZianUtilities pase admin recargar` | Reads `zianutilities-pase.json` and the season rewards again. If there is an error, the previous configuration stays. **It does not reload the calendar** (the Journal is read again on start and when saved from its editor). | OP 2 or LuckPerms |
| `/ZianUtilities pase admin dimension lista` | Lists the dimensions open to missions. | OP 2 or LuckPerms |
| `/ZianUtilities pase admin dimension abrir <dimension>` | Opens a dimension (for example `minecraft:the_nether`) to missions. Saves a backup and reloads. | OP 2 or LuckPerms |
| `/ZianUtilities pase admin dimension cerrar <dimension>` | Closes it. | OP 2 or LuckPerms |
| `/ZianUtilities pase admin jugador reiniciar <player>` | Resets the player's counters for today (caps, missions and season exploration). | OP 2 or LuckPerms |
| `/ZianUtilities pase admin premios ver <player>` | Counts a player's pending, delivered and under-review rewards and shows up to 8. | OP 2 or LuckPerms |
| `/ZianUtilities pase admin premios reentregar <player>` | Reopens the rewards that were left undelivered and tries to deliver them. | OP 2 or LuckPerms |

### Premium and Tebex

These two commands are the ones Tebex must run from the console when it sells or refunds the premium pass.

| Command | What it does | Who can |
|---|---|---|
| `/ZianUtilities pase admin premium dar <player> <season> [transaction]` | Gives the premium pass of a season. `<player>` is a UUID or the name of an online player. `<season>` is the current or the previous one (for example `temporada-1`). `[transaction]` is the purchase identifier (letters, numbers, `-`, `_` and `.`, 64 at most). If you repeat the same transaction, it is ignored and not given twice. Without a transaction, the mod makes up a manual one. | **OP 4** and `zianutilities.admin.pase`. The console works |
| `/ZianUtilities pase admin premium quitar <player> <season>` | Withdraws the premium (refund) and cancels the undelivered premium rewards. | **OP 4** and `zianutilities.admin.pase`. The console works |

```text
/ZianUtilities pase admin premium dar 069a79f4-44e9-4726-a5be-fca90e38aaf5 temporada-1 tbx-12345
/ZianUtilities pase admin premium quitar 069a79f4-44e9-4726-a5be-fca90e38aaf5 temporada-1
```

!!! warning "Tebex and LuckPerms"
    Giving or removing premium is never granted with LuckPerms: it needs OP level 4 (the console has it). If something fails, the online OPs get a `[Tebex]` notice and you can **repeat the same command** safely.

Administration examples:

```text
/ZianUtilities pase admin activar
/ZianUtilities pase admin xp dar Steve 800
/ZianUtilities pase admin dimension abrir minecraft:the_nether
/ZianUtilities pase admin temporada ver
```

## Trainer's Journal (calendar)

The Journal is a calendar of daily rewards that works even when the pass is off. It is **off by default**. The commands can be typed with `calendario` or with `diario`.

| Command | What it does | Who can |
|---|---|---|
| `/ZianUtilities calendario` | Opens the Trainer's Journal. If you have no permission, it tells you. | `zianutilities.calendario.use` · Everyone · players only |
| `/ZianUtilities calendario ver <player>` | Shows a player's cycle, claimed days and pending items (online or not). | `zianutilities.admin.calendario` · OP 2 only |
| `/ZianUtilities calendario poner <player> <day>` | Puts the player on the given day (1 to 28, and no more than the cycle length). | OP 2 only |
| `/ZianUtilities calendario reiniciar <player>` | Does nothing: warns that it resets to day 1 and asks you to add `confirmar`. | OP 2 only |
| `/ZianUtilities calendario reiniciar <player> confirmar` | Sends the player back to day 1 (pending rewards are kept). | OP 2 only |

```text
/ZianUtilities diario poner Steve 14
/ZianUtilities diario reiniciar Steve confirmar
```

## Rewards

Diagnostic commands to check missions and AveCoins payments.

| Command | What it does | Who can |
|---|---|---|
| `/ZianUtilities reward status` | Says whether missions and their payments are on and whether AveCoins is compatible, with the currencies it manages. | `zianutilities.admin.rewards` · OP 2 or LuckPerms |
| `/ZianUtilities reward balance` | Shows your balance of `avecoins:coppercoin`. It is always that currency: you cannot pick another. | OP 2 or LuckPerms · players only |
| `/ZianUtilities reward inspect <claimId>` | Shows a reward claim by its identifier. | OP 2 or LuckPerms |
| `/ZianUtilities reward testcredit` | Credit test with a copper coin. It only exists if the server is started with `-Dzianutilities.rewardTestCreditEnabled=true`. | **OP 3** and that option · players only |

## Raids and weekly raid

!!! note "Duels and tiers"
    Duels start from the configured tier (5 by default); lower tiers use the normal Raid Dens battle.

### For players

| Command | What it does | Who can |
|---|---|---|
| `/ZianUtilities raid estado` | Says whether duels are on and from which tier, whether you are in a duel and your cooldowns. | `zianutilities.raid.use` · Everyone · players only |
| `/ZianUtilities raid cooldown` | Your cooldowns per tier. | Everyone and raid administrators · players only |
| `/ZianUtilities raid semanal ver` | Weekly raid status. | Everyone (players) · OP 2 or LuckPerms (administrators) |
| `/ZianUtilities raid semanal salir-cola` | Leaves the weekly raid queue. | Everyone · players only |

### For administrators

They need `zianutilities.admin.raid` (OP 2 or LuckPerms), except where noted.

| Command | What it does | Who can |
|---|---|---|
| `/ZianUtilities raid cooldown ver <player>` | Another player's cooldowns. It must be typed as a player. | OP 2 or LuckPerms |
| `/ZianUtilities raid cooldown reset <player> [tier]` | Resets the player's cooldowns. Without a tier, all of them. With a tier (1 to 7), only that one. `<player>` is an online player. It also works from the console. | OP 2 or LuckPerms |
| `/ZianUtilities raid reload` | Reloads `zianutilities-raids.json`. If it fails, it keeps the previous one. | OP 2 or LuckPerms |
| `/ZianUtilities raid duelo cancelar <player>` | Cancels the player's duel. The attempt is not spent. | OP 2 or LuckPerms |
| `/ZianUtilities raid config ver` | Shows the active configuration. | OP 2 or LuckPerms |
| `/ZianUtilities raid config deshacer` | Restores the previous copy of `zianutilities-raids.json`. | OP 2 or LuckPerms |
| `/ZianUtilities raid premios revisar` | Lists the raid rewards pending review. | OP 2 or LuckPerms |
| `/ZianUtilities raid premios confirmar-entregado <id>` | Marks a reward as delivered. | OP 2 or LuckPerms |
| `/ZianUtilities raid admin editor` | Opens the raid editor. | OP 2 only · players only |
| `/ZianUtilities raid semanal rotar` | Moves to the next weekly raid. | OP 2 or LuckPerms |
| `/ZianUtilities raid semanal fijar <id>` | Sets the weekly raid with that id (the game suggests those in the configuration). | OP 2 or LuckPerms |
| `/ZianUtilities raid semanal deshacer` | Restores the previous copy of `zianutilities-weekly-raids.json`. The active raid keeps its copy until the next rotation. | OP 2 only |
| `/ZianUtilities raid semanal recargar` | Reloads `zianutilities-weekly-raids.json`. If it fails, it keeps the previous one. | OP 2 or LuckPerms |
| `/ZianUtilities raid semanal jugador reiniciar <player>` | Resets a player's weekly attempts and rewards. | OP 2 or LuckPerms |
| `/ZianUtilities raid semanal reaparecer` | Respawns the weekly boss in a few seconds. | OP 2 or LuckPerms |
| `/ZianUtilities raid semanal cola ver` | Lists who is playing, who is called and who is waiting. | OP 2 or LuckPerms |
| `/ZianUtilities raid semanal cola limpiar` | Empties the queue. Whoever is playing keeps their turn. | OP 2 or LuckPerms |

```text
/ZianUtilities raid cooldown reset Steve 5
/ZianUtilities raid semanal fijar semana-charizard
```

## Slot machine

The **Slot Machine** block (`zianutilities:slot_machine`) is given and broken only by an administrator. All commands need `zianutilities.admin.tragaperras` and **OP 2 only**.

| Command | What it does | Who can |
|---|---|---|
| `/ZianUtilities tragaperras editor` | Opens the editor of the machine you look at (within 6 blocks). It also opens with Shift + right click on it. | OP 2 only · players only |
| `/ZianUtilities tragaperras dar [player]` | Gives you a slot machine, or gives it to another player. It is logged. | OP 2 only |
| `/ZianUtilities tragaperras asignar <profile>` | Assigns a profile to the machine you look at. | OP 2 only · players only |
| `/ZianUtilities tragaperras revisar <player>` | Lists the player's open (unresolved) spins. | OP 2 only |
| `/ZianUtilities tragaperras resolver <player> <spin> cobrado <evidence>` | Marks a spin as charged. The evidence is free text. | OP 2 only |
| `/ZianUtilities tragaperras resolver <player> <spin> no_cobrado <evidence>` | Marks a spin as not charged. | OP 2 only |

Players play with right click on the machine (permission `zianutilities.tragaperras.use`, **Everyone**).

## Gacha

It opens from the Zian menu or with a command. It needs `gachas.enabled=true` in [`zianutilities-features.properties`](config.md#quests-and-gachas-switches) and, to pay, AveCoins.

| Command | What it does | Who can |
|---|---|---|
| `/ZianUtilities gacha` | Opens the gacha screen. | `zianutilities.gacha.use` · Everyone · players only |
| `/ZianUtilities gacha review <player>` | Lists a player's pending rolls, with phase and reason. | `zianutilities.admin.gacha` · OP 2 only |
| `/ZianUtilities gacha confirm-delivered <player> <operationId>` | Confirms a delivery you checked by hand and closes the roll. | OP 2 only |
| `/ZianUtilities gacha resolve-debit <player> <operationId> charged <evidence>` | You say the charge did happen: the prize becomes ready to claim. | OP 2 only |
| `/ZianUtilities gacha resolve-debit <player> <operationId> not-charged <evidence>` | You say the charge did not happen: the roll is discarded. | OP 2 only |
| `/ZianUtilities gacha confirm-compensated <player> <operationId> <evidence>` | Confirms you compensated the player and closes the roll. | OP 2 only |

!!! warning "Use them only for doubtful rolls"
    These commands do not create new prizes: they only record what you checked in the player's inventory, PC or wallet. The evidence is a verification reference of up to 160 characters.

## Breeding

Breeding is **off by default** (`enabled` in `zianutilities-breeding.json`). Players also use it from their screen.

### For players

| Command | What it does | Who can |
|---|---|---|
| `/ZianUtilities crianza` (or `/crianza`) | Opens the breeding screen. | `zianutilities.breeding.use` · Everyone · players only |
| `/ZianUtilities crianza status` | Lists your breedings with their state and the time left. | Everyone · players only |
| `/ZianUtilities crianza start <first> <second>` | Starts a breeding with two Pokémon of your party. The numbers are the party slot (1 to 6). | Everyone · players only |
| `/ZianUtilities crianza claim <id>` | Collects a finished breeding (the offspring goes to your PC). | Everyone · players only |
| `/ZianUtilities crianza cancel <id>` | Cancels an active breeding. | Everyone · players only |
| `/ZianUtilities crianza accelerate <id> <currency> <units>` | Accelerates with an AveCoins currency or ticket (at least 1 unit). | Everyone · players only |

### For administrators

They need `zianutilities.breeding.admin` (OP 2 or LuckPerms).

| Command | What it does | Who can |
|---|---|---|
| `/ZianUtilities breeding-admin editor` | Opens the breeding editor. | OP 2 or LuckPerms · players only |
| `/ZianUtilities breeding-admin reload` | Reloads `zianutilities-breeding.json`. | OP 2 or LuckPerms |
| `/ZianUtilities breeding-admin inspect <id>` | Shows a breeding's owner, state, reason and purchases. | OP 2 or LuckPerms |
| `/ZianUtilities breeding-admin complete <id>` | Brings a breeding forward for tests. Delivery still checks the PC and the generations. | OP 2 or LuckPerms |
| `/ZianUtilities breeding-admin resolve-debit <id> <true\|false> <evidence>` | Resolves an uncertain charge: `true` takes the charge as made, `false` as rejected. It does not repeat or refund the charge. The evidence is 8 to 256 characters long. | OP 2 or LuckPerms |
| `/ZianUtilities breeding-admin resolve-delivery <id> <true\|false> <evidence>` | Resolves an uncertain delivery: `true` takes it as delivered. `false` sets it back to active, but only if the owner is online and that offspring is not in their party, PC or saved storage. | OP 2 or LuckPerms |

```text
/crianza start 1 2
/crianza accelerate 4f3a avecoins:goldcoin 3
/ZianUtilities breeding-admin resolve-debit 4f3a true "Charge seen in the wallet, 12/10"
```

## Quests

`/ZianUtilities quest` opens the global capture quest (also from the Quests card of the menu). It works with `quests.enabled=true` in [`zianutilities-features.properties`](config.md#quests-and-gachas-switches). Quest payments also depend on `quests.rewards.enabled`.

| Command | What it does | Who can |
|---|---|---|
| `/ZianUtilities quest` | Opens the global quest. | Everyone · players only |
| `/ZianUtilities quest plan` | Shows the capture plan. | `zianutilities.admin.quests` · OP 2 or LuckPerms |

### Test commands

They exist to test the mod and are **not available** unless the server is started with the Java option shown (`-D...=true`). A normal server does not need them.

| Command | Java option | Who can |
|---|---|---|
| `/ZianUtilities quest test rotate` · `pool` · `weekly rotate` | `zianutilities.globalQuestTestEnabled` | OP 2 |
| `/ZianUtilities quest cycle start` · `assign <player>` · `status` | `zianutilities.captureCycleTestEnabled` | OP 3 (`status`, no level) |
| `/ZianUtilities quest capture accept` · `assign <player>` · `status` | `zianutilities.captureMissionTestEnabled` | OP 3 (`status`, no level) |
| `/ZianUtilities quest trial start` · `status` | `zianutilities.questTrialEnabled` | OP 3 |
| `/ZianUtilities quest shared accept` · `status` | `zianutilities.sharedCaptureMissionTestEnabled` | No minimum level |

## Generation control

It decides which Pokémon generations (`gen1` to `gen9`) can appear on the server naturally, by fishing or with PokéSnack. Breeding, raids, pass rewards and Cobblenav also respect it.

| Command | What it does | Who can |
|---|---|---|
| `/ZianUtilities generation enable <gen>` | Switches a generation on. | `zianutilities.admin.generations` · OP 2 or LuckPerms |
| `/ZianUtilities generation disable <gen>` | Switches a generation off. | OP 2 or LuckPerms |
| `/ZianUtilities generation active` | Lists the active generations. | Everyone |
| `/ZianUtilities generation status` | How many of the nine generations are active. | Everyone |
| `/ZianUtilities generation status <gen>` | Whether one generation is enabled or disabled. | Everyone |

```text
/ZianUtilities generation enable gen1
/ZianUtilities generation enable gen2
/ZianUtilities generation active
```

!!! warning "New world"
    At the start no generation is active. Meanwhile, the mod cancels Cobblemon's natural, fishing and PokéSnack spawns. Switch on the ones you want before opening the server. If you start with none open, the log gets a `WARN` and every OP who logs in receives a notice with the `generation enable gen1` command.

## Flight and mount movement

It limits the speed and stamina of **all** Pokémon mounts (flying, running and swimming). It does not change the players' permission to fly. All subcommands need `zianutilities.admin.riding` (OP 2 or LuckPerms).

!!! note "Factory limits"
    On a new server the limits are already on: **65% speed and 60% stamina**. Change them with `vuelo velocidad` and `vuelo estamina`, or remove them with `vuelo desactivar`.

| Command | What it does |
|---|---|
| `/ZianUtilities vuelo` or `vuelo ver` | Shows the state: on or off, speed and maximum stamina. |
| `/ZianUtilities vuelo activar` | Switches the limits on. |
| `/ZianUtilities vuelo desactivar` | Switches them off: mounts go back to their normal pace. |
| `/ZianUtilities vuelo volar si` | Allows taking off. |
| `/ZianUtilities vuelo volar no` | Blocks taking off: mounts go over land and water and only glide. |
| `/ZianUtilities vuelo velocidad <25-100>` | Speed percentage. |
| `/ZianUtilities vuelo estamina <20-100>` | Maximum stamina percentage. |
| `/ZianUtilities vuelo recargar` | Reads `zianutilities-riding.json` again. |

```text
/ZianUtilities vuelo velocidad 80
/ZianUtilities movimiento desactivar
```

## Storage (SQLite)

It is a separate command with its own root, meant for servers that have moved the mod's data to SQLite.

| Command | What it does | Who can |
|---|---|---|
| `/zianstorage utilities status` | Shows the SQLite storage state. | `zianutilities.admin.storage` (or the parent `zianutilities.admin`). Without LuckPerms: OP 3 (the console too) |
| `/zianstorage utilities retention <historyDays> <inactiveDays>` | Saves how many days the history is kept (7 to 3650) and the data of inactive players (1 to 3650). Cleanup is done afterwards, with the server stopped and with a backup. | `zianutilities.admin.storage` (or the parent `zianutilities.admin`). Without LuckPerms: OP 3 (the console too) |

From Utilities 0.2.2, the node is `zianutilities.admin.storage` and `zianutilities.breeding.admin` is no longer used. A LuckPerms wildcard (`*`, `zianutilities.*`) does not grant it: give the exact node or the parent `zianutilities.admin`. A `false` still removes it. The `/zianstorage` root is only seen by someone who can use at least one branch. The error messages ("Storage not available", "SQLite is not configured" if you use `retention` without SQLite, "Could not save the storage configuration") are translated into Spanish and English.

!!! warning "Pending"
    Still to document: how the offline migration to SQLite is enabled and run (maintenance tool with the server stopped). The code includes it, but there is no in-game command to launch it.
