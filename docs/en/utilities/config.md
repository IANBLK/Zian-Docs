# Zian Utilities configuration

This page explains each file of the mod, each key and the **editors inside the game**. There is one section per module.

## General rules

- The files in `config/` are in the server's `config/` folder. Player data lives in `world/data/zianutilities/` and is **never edited by hand**.
- Almost all JSON files are created on their own with default values the first time the server starts.
- **A broken file does not fix itself.** If there is an unknown key, a value out of range, badly written JSON or a `formatVersion` from a newer version, the module stays off and **touches nothing** (the reason appears in the server log).
- The in-game editors check everything before saving, make a **backup (up to 10)** of the previous file and note the change in a log (`changes.jsonl`). Almost all of them have an **Undo** button.
- If you edit a file by hand with the server on while an editor was open, when you save, the editor notices, reads the file again and discards what you had changed on screen.
- A `true`/`false` goes without quotes. A probability percentage is usually a fraction (`0.05` = 5 %).

| File | Module | Exists without doing anything? | Read |
|---|---|---|---|
| `zianutilities-pase.json` | Pass | Yes (off) | On start and with `pase admin recargar` |
| `zianutilities-pase-temporada-N.json` | Pass | The `temporada-1` one is created | When used and with `pase admin recargar` |
| `zianutilities-pase-commands.json` | Pass | Created empty | When used and with `pase admin recargar` |
| `zianutilities-calendario.json` | Journal | Yes (off) | On start and when saving from the editor |
| `zianutilities-breeding.json` | Breeding | Yes (off) | On start and with `breeding-admin reload` |
| `zianutilities-raids.json` | Raids | Yes (off) | On start and with `raid reload` |
| `zianutilities-weekly-raids.json` | Weekly raid | Yes (off) | On start and with `raid semanal recargar` |
| `zianutilities-tragaperras.json` | Slot machine | Yes | On start and when saving from the editor |
| `zianutilities-riding.json` | Mounts | Yes | On start and with `vuelo recargar` |
| `zianutilities-features.properties` | Quests and gachas | Yes | **Only on start** |
| `zianutilities/messages.json` | Messages | Yes | Every 5 seconds |

## Battle pass and Tebex

The pass has **200 levels** by default, a **2-month** season and XP earned from daily and weekly missions, bosses and raids. There is a free track and a premium track (the one Tebex sells). Past level 200 there are extra levels with a prize roll.

### `config/zianutilities-pase.json`

It is read when the server starts and with `/ZianUtilities pase admin recargar`. The pass is **off by default**: switch it on with `/ZianUtilities pase admin activar` or from the editor.

| Key | Type | Default | What it does |
|---|---|---|---|
| `formatVersion` | number | `3` | Format version. An old file (1 or 2) is updated on its own and the copy stays in a `.bak` |
| `enabled` | yes/no | `false` | Switches the pass on |
| `xp.levels` | number | `200` | Pass levels (1 to 10000) |
| `xp.xpPerLevel` | number | `800` | XP each level costs |
| `xp.dailyCap` | number | `4000` | Maximum XP per day (before the boost) |
| `xp.boostCap` | number | `8000` | XP cap of a boosted day. It cannot be lower than `dailyCap` |
| `xp.boostFactor` | number | `2` | Multiplier in the last days of the season (1 to 10) |
| `xp.boostDays` | number | `10` | How many final days of the season carry the boost (0 to 365; 0 removes it) |
| `xp.extraLevelXp` | number | `1500` | XP of each extra level |
| `xp.maxExtraLevels` | number | `100` | Maximum extra levels |
| `season.months` | number | `2` | Length of a season, in months (1 to 24) |
| `season.firstStart` | text | `""` | Start of the first season, like `2026-12-01T00:00:00Z`. Empty = aligned with the daily reset time when the first season is created |
| `daily.resetTime` | text | `"04:00"` | Time (HH:mm) when the mission day starts |
| `daily.zone` | text | `""` | Time zone, like `Europe/Madrid`. Empty = the system's |
| `streak.enabled` | yes/no | `false` | Streak of days in a row |
| `afk.seconds` | number | `150` | Seconds standing still to count as AFK (5 to 3600) |
| `missions.dailyCap` | number | `1400` | Maximum XP per day from missions (no more than 35 % of `xp.dailyCap`) |
| `missions.perDay` | number | `4` | Daily missions per player (0 to 8) |
| `missions.unlockedDimensions` | list | `["minecraft:overworld"]` | Dimensions whose missions can come up |
| `missions.pool` | list | 33 missions + `travel` off | All possible missions (see below) |
| `weekly.perWeek` | number | `3` | Weekly challenges per player (0 to 8) |
| `weekly.weeklyCap` | number | `3000` | Maximum XP per week from challenges |
| `weekly.resetDay` | text | `"MONDAY"` | Weekly reset day, in English (`MONDAY` to `SUNDAY`) |
| `weekly.pool` | list | 16 challenges + `w-travel` off | All possible weekly challenges |
| `ui.rouletteEnabled` | yes/no | `true` | Shows the roulette when claiming an extra level prize |
| `boss`, `raid`, `weeklyRaid` | object | see below | XP given by bosses, raids and the weekly raid |

Each of the three sources (`boss`, `raid`, `weeklyRaid`) carries `enabled` (yes/no, default `true`), `xp` and `dailyCap`:

| Source | Default `xp` | Default `dailyCap` |
|---|---|---|
| `boss` | `400` | `1600` |
| `raid` | `500` | `1500` |
| `weeklyRaid` | `1500` | `1500` |

Each mission of the `pool` (daily or weekly) carries:

| Key | What it does |
|---|---|
| `id` | Unique technical name, 1 to 48 characters. It cannot be repeated, not even between daily and weekly ones |
| `type` | `breakBlocks`, `harvestCrops`, `killMobs`, `breedAnimals`, `trade`, `explore`, `fish`, `deliverItems` or `travel` |
| `filter` | List of blocks, items or entities (ids or `#tags`). Empty = anything. The types `trade`, `explore`, `fish` and `travel` do not accept a filter |
| `target` | How many times or units must be done (1 or more) |
| `xp` | XP it gives when completed |
| `weight` | Weight in the draw (0 to 100,000; 0 = never comes up) |
| `enabled` | `false` leaves it in the file but it does not come up |
| `requiresDimension` | Dimension where it counts (default `minecraft:overworld`) |
| `name` | Optional name players will see (up to 64 characters) |

The default list has 24 Overworld missions, 6 Nether and 3 End ones (those of other dimensions only come up if you open that dimension) and 16 weekly challenges (10, 4 and 2). They are raw materials, never ingots or blocks, so other mods cannot duplicate them. A file with a "deliver" entry of ingots, blocks or nuggets works, but leaves a warning in the log.

File with the default values (the real `pool` is longer; two entries of each list are shown here):

```json
{
  "formatVersion": 3,
  "enabled": false,
  "xp": {
    "levels": 200,
    "xpPerLevel": 800,
    "dailyCap": 4000,
    "boostCap": 8000,
    "boostFactor": 2,
    "boostDays": 10,
    "extraLevelXp": 1500,
    "maxExtraLevels": 100
  },
  "season": { "months": 2, "firstStart": "" },
  "daily": { "resetTime": "04:00", "zone": "" },
  "streak": { "enabled": false },
  "afk": { "seconds": 150 },
  "missions": {
    "dailyCap": 1400,
    "perDay": 4,
    "unlockedDimensions": ["minecraft:overworld"],
    "pool": [
      { "id": "mine-iron", "type": "breakBlocks", "filter": ["#minecraft:iron_ores"], "target": 32, "xp": 350, "weight": 10, "enabled": true, "requiresDimension": "minecraft:overworld" },
      { "id": "travel", "type": "travel", "filter": [], "target": 800, "xp": 350, "weight": 10, "enabled": false, "requiresDimension": "minecraft:overworld" }
    ]
  },
  "weekly": {
    "perWeek": 3,
    "weeklyCap": 3000,
    "resetDay": "MONDAY",
    "pool": [
      { "id": "w-mine-iron", "type": "breakBlocks", "filter": ["#minecraft:iron_ores"], "target": 96, "xp": 1000, "weight": 10, "enabled": true, "requiresDimension": "minecraft:overworld" }
    ]
  },
  "ui": { "rouletteEnabled": true },
  "boss": { "enabled": true, "xp": 400, "dailyCap": 1600 },
  "raid": { "enabled": true, "xp": 500, "dailyCap": 1500 },
  "weeklyRaid": { "enabled": true, "xp": 1500, "dailyCap": 1500 }
}
```

### `config/zianutilities-pase-temporada-N.json`

One file per season with the rewards of each level. The first one is `zianutilities-pase-temporada-1.json` and it is created with an example the first time the pass is active. When another season starts (`temporada nueva` or when the period ends), its file is needed (`zianutilities-pase-temporada-2.json`, etc.): **if it is missing, nothing from that season is delivered** until you create it (rewards stay pending). Copying the previous one is the easiest way.

| Key | Type | Default | What it does |
|---|---|---|---|
| `formatVersion` | number | `1` | Format version |
| `levelCap` | number | `100` (the example has `50`) | Maximum level of the prize Pokémon (1 to 100). It never goes above the player's cap in Zian RCT, if installed |
| `levels` | object | – | One section per level (`"1"`, `"2"`…) with two lists: `free` (free track) and `premium` |
| `extra.every` | number | `5` | Every how many extra levels a prize of the roll comes up |
| `extra.loot` | list | – | Prizes of the extra levels roll. Each one carries `weight`, `reward` and `enabled` |

Trimmed example of the file the mod creates (levels 1 and 25 and part of the roll):

```json
{
  "formatVersion": 1,
  "levelCap": 50,
  "levels": {
    "1": {
      "free": [ { "type": "item", "id": "base", "item": "minecraft:bread", "count": 16 } ],
      "premium": [ { "type": "item", "id": "base", "item": "minecraft:diamond", "count": 2 } ]
    },
    "25": {
      "free": [
        { "type": "item", "id": "base", "item": "minecraft:coal", "count": 24 },
        { "type": "item", "id": "diamond", "item": "minecraft:diamond", "count": 2 },
        { "type": "pokemon", "id": "pokemon", "legendary": "none", "level": 10, "alpha": false, "shiny": false, "ignore_generation": false, "ignore_level_cap": false }
      ],
      "premium": [
        { "type": "item", "id": "base", "item": "minecraft:emerald", "count": 8 },
        { "type": "item", "id": "scrap", "item": "minecraft:netherite_scrap", "count": 2 }
      ]
    }
  },
  "extra": {
    "every": 5,
    "loot": [
      { "weight": 30, "reward": { "type": "item", "item": "minecraft:diamond", "count": 4 } },
      { "weight": 25, "reward": { "type": "coins", "currency": "avecoins:goldcoin", "amount": 8 } }
    ]
  }
}
```

The format of each reward is shared across the whole mod: see [Rewards (shared format)](#rewards-shared-format).

### `config/zianutilities-pase-commands.json`

Whitelist of commands a reward may run. By default it is empty, so **no command reward works** until you add one.

```json
{
  "formatVersion": 1,
  "allowed": []
}
```

- Each command goes without the leading slash, on one line and with a maximum of 256 characters (up to 200 commands).
- In the command you can use `{player}` (the name of the player receiving the reward) and `{uuid}`.
- Only an **OP level 4** can change the list from the editor. A command that any reward still uses cannot be removed.

Example: `"allowed": ["give {player} minecraft:diamond 5", "lp user {player} permission set zian.vip true"]`

### Pass editor (in game)

- **How to open it:** `/ZianUtilities pase admin editor`, or the "Pass editor" card of the Zian menu.
- **Who can:** OP level 2 only (LuckPerms does not grant it; a `false` blocks it).
- **What is edited:**
    - *Free* and *Premium*: the rewards of each level (items, AveCoins currencies, commands, Pokémon and random prizes). You can add the item you hold in your hand with all its data.
    - *Extra (roll)*: the prize table of the extra levels, with weights and the real probability next to it.
    - *Missions* and *Weekly*: add, edit, switch on or remove missions and challenges of the pool, with their type, filter, target, XP and weight.
    - *Settings*: pass on, missions per day, challenges per week, XP caps for missions and challenges, reset hour and day, roulette and open dimensions.
    - *Allowed commands*: the whitelist (OP level 4 only).
- **How it saves:** it checks everything on the server, makes a copy of the previous file (up to 10, in `world/data/zianutilities/pase_v1/config-backups`) and notes it in `changes.jsonl`. There is an **Undo** button. What is already earned or planned does not change; neither do today's and this week's missions, until the next reset.
- **What is not edited there:** `xp.levels`, `xp.xpPerLevel`, the daily XP caps, the boost, the season length and the `boss`, `raid` and `weeklyRaid` sources. Those are changed by hand in the file and then `pase admin recargar`.

![Pass editor, Free tab](../assets/capturas/utilities-pase-gratis.png){ loading=lazy }
![Pass editor, Settings tab](../assets/capturas/utilities-pase-ajustes.png){ loading=lazy }

!!! tip "Tebex"
    Tebex only has to run the command `pase admin premium dar <player> <season> <transaction>` from the console when it sells, and `premium quitar` when it refunds. See [Commands](commands.md#premium-and-tebex). The mod records each transaction so premium is not given twice and leaves half-done purchases marked so you can repeat the same command.

## Trainer's Journal (calendar)

It is a calendar of **7 or 28 days** with one reward per day. It is claimed once each game day and works even if the pass is off.

### `config/zianutilities-calendario.json`

It is created with example rewards on the first start. It is **off by default**. It is read on start and read again when saving from the editor. **`pase admin recargar` does not reload it.** The game day changes at the pass's `daily.resetTime` (04:00 by default).

| Key | Type | Default | What it does |
|---|---|---|---|
| `formatVersion` | number | `1` | Format version |
| `enabled` | yes/no | `false` | Switches the Journal on |
| `cycleDays` | number | `28` | Length of the cycle: only `7` or `28` |
| `bigDays` | list | `[7, 14, 21, 28]` | "Big" days, highlighted with a golden border (1 to 28) |
| `minOnlineMinutes` | number | `0` | Minutes you must be online that day before claiming (0 to 1440; 0 = no minimum) |
| `streak` | yes/no | `true` | If you let a whole game day pass, you go back to day 1. What was already delivered is not lost |
| `onFinish` | text | `"restart"` | `restart`: a new cycle starts the next day. `hold`: no more rewards until an administrator resets the Journal |
| `rewards` | object | example | Rewards of each day, in the format of a season. Only the `free` list of each "level" counts (which is the day, from 1 to 28) |

The example has useful vanilla items every day, copper and iron AveCoins coins on some days, gold coins on days 7 and 14, a random prize on day 21 and a random level 20 Pokémon (no legendaries) on day 28. Without AveCoins, everything is vanilla.

```json
{
  "formatVersion": 1,
  "enabled": false,
  "cycleDays": 28,
  "bigDays": [7, 14, 21, 28],
  "minOnlineMinutes": 0,
  "streak": true,
  "onFinish": "restart",
  "rewards": {
    "formatVersion": 1,
    "levelCap": 100,
    "levels": {
      "1": { "free": [ { "type": "item", "id": "base", "item": "minecraft:bread", "count": 16 } ], "premium": [] },
      "28": { "free": [ { "type": "item", "id": "base", "item": "minecraft:diamond", "count": 2 }, { "type": "pokemon", "id": "pokemon", "legendary": "none", "level": 20, "alpha": false, "shiny": false, "ignore_generation": false, "ignore_level_cap": false } ], "premium": [] }
    },
    "extra": { "every": 5, "loot": [] }
  }
}
```

### Journal editor (in game)

- **How to open it:** from the pass editor (`/ZianUtilities pase admin editor`), in the **Journal** tab.
- **Who can:** OP level 2 only.
- **What is edited:** the switch, the 7 or 28 day cycle, big days, the streak, what happens at the end (Hold or Restart) and the minimum minutes online, and the rewards of each day (the same types as in the pass).
- **How it saves:** with a copy (up to 10, in `world/data/zianutilities/calendario_v1/config-backups`) and a change log. What players have already claimed does not change.

![Pass editor, Journal tab](../assets/capturas/utilities-pase-diario.png){ loading=lazy }

## Rewards (shared format)

The pass, the Journal and the extra rewards of raids describe each reward the same way. Normally you create them with the in-game editors, but this is the format if you write them by hand. Each reward carries a `type`:

| `type` | Keys | What it delivers |
|---|---|---|
| `item` | `item`, `count`, `components` (optional) | An item, with its amount and its data |
| `coins` | `currency` (like `avecoins:goldcoin`), `amount` | AveCoins currencies or tickets |
| `command` | `command` | A command from the pass whitelist |
| `pokemon` | `species` or `pool`, `legendary` (`any`, `only` or `none`), `level`, `ivs`, `iv_min`, `iv_max`, `min_perfect_ivs`, `alpha`, `shiny`, `ignore_generation`, `ignore_level_cap` | A Pokémon |
| `random` | `table`: list of `{ weight, reward, enabled }` | A random prize from a table. It cannot be nested inside another `random` nor used in `extra.loot` |

- In pass and Journal levels, each reward needs its own `id` (letters, numbers, `-`, `_` and `.`, 40 at most) that is not repeated within its level and track. The mod uses that `id` so it does not repeat or lose rewards when you edit the file later.
- If an item no longer exists (for example, you removed a mod), that reward **stays pending** until it comes back or you change it. An invalid species or command does close the season rewards.
- A prize Pokémon never goes above the lower of `levelCap` and the player's level cap (Zian RCT), except with `ignore_level_cap`.
- `weight`: the higher, the more likely. The editors show the real percentage.

## Rewards and notices

Mission currency rewards are paid through AveCoins and are recorded in `world/data/zianutilities/reward_claims/`. There is no configuration file of its own: they are governed by `quests.rewards.enabled` (see below) and checked with `/ZianUtilities reward status`.

## Raids and weekly raid

!!! warning "They need Cobblemon Raid Dens"
    Without Raid Dens these files are not created and there are no raid commands or editor.

### `config/zianutilities-raids.json`

Boss duels in real time, for the high Raid Dens tiers. It is **off by default** and is read on start and with `/ZianUtilities raid reload`. In the default file only tiers 5, 6 and 7 appear; tiers 1 to 4 use the same factory numbers even if they are not written.

| Key | Type | Default | What it does |
|---|---|---|---|
| `formatVersion` | number | `5` | Format version (1 to 5) |
| `enabled` | yes/no | `false` | Switches duels on |
| `duelFromTier` | number | `5` | From this tier (1 to 7) the raid is a duel. Lower ones use the normal Raid Dens battle |
| `respectGenerationFilter` | yes/no | `true` | Respects [generation control](#generation-control) |
| `rewardDelivery` | text | `"safe"` | `safe`: safe delivery with a journal. `raiddens`: Raid Dens' own delivery |
| `tiers` | object | tiers 5 to 7 | One section per tier, `"1"` to `"7"` |

Each tier carries these keys (all optional; if one is missing, its factory value is used):

| Key | Default (tier 5 / 6 / 7) | Range | What it does |
|---|---|---|---|
| `timeLimitSeconds` | 240 / 300 / 360 | 10 to 3600 | Time limit of the duel |
| `bossHealth` | 200 / 300 / 400 | 1 to 1,000,000 | Boss health |
| `bossDamage` | 6 / 8 / 10 | 0.5 to 1000 | Boss damage |
| `attackIntervalTicks` | 50 | 10 to 1200 | Ticks between attacks (20 ticks = 1 s) |
| `telegraphTicks` | 20 | 5 to 200 | Warning ticks before each attack |
| `maxDamagePerHitFraction` | 0.15 | above 0 up to 1 | Cap of a player's hit, as a fraction of the boss's health |
| `cooldownMinutes` | 60 | 0 to 525,600 | Wait between attempts of the same player |
| `minPlayerLevel` | 0 | 0 to 1000 | Minimum XP level to enter (0 = no minimum) |
| `minArmor` | 0 | 0 to 40 | Minimum armor to enter (0 = no minimum) |
| `attackAnimations` | `true` | yes/no | Attack animations |
| `bossArmor` | 0 | 0 to 30 | Boss armor |
| `rewardChance` | 0.70 / 0.60 / 0.45 | 0 to 1 | Probability of winning the prize Pokémon |
| `rewardIvMin` | 18 / 22 / 25 | 0 to 31 | Minimum IV of each stat |
| `rewardIvMax` | 31 | up to 31 | Maximum IV |
| `rewardPerfectIvs` | 0 | 0 to 6 | How many stats come out at 31 for sure |
| `rewardLevel` | (Raid Dens decides) | 1 to 100 | Level of the prize Pokémon |
| `phases` | 3 phases | 1 to 8 | Boss phases (see below) |
| `extraRewards` | `[]` | up to 100 | Extra prizes: one is drawn per win. Format of [rewards](#rewards-shared-format), with `weight` from 1 to 1,000,000 |

Each phase carries `hpBelow` (the phase starts when health drops below that fraction), `damageMult`, `intervalMult` and `radius`. The first phase must start at `1`. The factory ones are `1 / 1 / 1 / 3.5`, `0.66 / 1.15 / 0.8 / 4` and `0.33 / 1.3 / 0.6 / 4.5`.

```json
{
  "formatVersion": 5,
  "enabled": false,
  "duelFromTier": 5,
  "respectGenerationFilter": true,
  "rewardDelivery": "safe",
  "tiers": {
    "5": {
      "timeLimitSeconds": 240,
      "bossHealth": 200,
      "bossDamage": 6,
      "attackIntervalTicks": 50,
      "telegraphTicks": 20,
      "maxDamagePerHitFraction": 0.15,
      "cooldownMinutes": 60,
      "minPlayerLevel": 0,
      "minArmor": 0,
      "attackAnimations": true,
      "bossArmor": 0,
      "rewardChance": 0.7,
      "rewardIvMin": 18,
      "rewardIvMax": 31,
      "rewardPerfectIvs": 0,
      "phases": [
        { "hpBelow": 1, "damageMult": 1, "intervalMult": 1, "radius": 3.5 },
        { "hpBelow": 0.66, "damageMult": 1.15, "intervalMult": 0.8, "radius": 4 },
        { "hpBelow": 0.33, "damageMult": 1.3, "intervalMult": 0.6, "radius": 4.5 }
      ],
      "extraRewards": []
    }
  }
}
```

Tiers 6 and 7 are the same except for the numbers in the table above.

### `config/zianutilities-weekly-raids.json`

A raid that rotates every week, with a player queue. It is **off** and is read on start and with `/ZianUtilities raid semanal recargar`. The active raid works with a frozen copy until the next rotation. If you switch the weekly raid on (`enabled: true`) the `raids` list cannot be empty.

| Key | Type | Default | What it does |
|---|---|---|---|
| `formatVersion` | number | `4` | Format version |
| `enabled` | yes/no | `false` | Switches the weekly raid on |
| `rotation.dayOfWeek` | text | `"MONDAY"` | Day of the rotation, in English |
| `rotation.time` | text | `"04:00"` | Time of the rotation |
| `rotation.zone` | text | `""` | Time zone. Empty = the system's |
| `rotation.pickOrder` | text | `"SEQUENTIAL"` | `SEQUENTIAL` (in order) or `RANDOM_NO_REPEAT` (random without repeating) |
| `rotation.announce` | yes/no | `true` | Announce the new raid |
| `entrance.dimension` | text | `"minecraft:overworld"` | Dimension of the entrance |
| `entrance.x`, `y`, `z`, `yaw` | number | `0.5`, `80`, `0.5`, `180` | Position and rotation of the entrance |
| `limits.attemptsPerWeek` | number | `3` | Attempts per player per week (0 = no limit, up to 10000) |
| `limits.rewardsPerWeek` | number | `1` | Rewards per player per week (0 = no limit) |
| `queue.turnSeconds` | number | `30` | Seconds to enter when you are called (30 to 600) |
| `queue.maxTurnMinutes` | number | `15` | Maximum minutes per turn (1 to 120) |
| `raids` | list | one example | The raids of the rotation |

Each raid of the list carries:

| Key | What it does |
|---|---|
| `id` | Technical name (`a-z`, `0-9`, `_`, `-`, up to 40). Unique |
| `displayName` | Visible name (1 to 80 characters) |
| `mode` | `DUEL` (default) or `BATTLE` (normal Raid Dens battle) |
| `boss` | The boss, with Raid Dens' keys: `pokemon` (with `species`, `level` from 1 to 100, `moves`…), `raid_tier` (`TIER_ONE` to `TIER_SEVEN`), `raid_type` (for example `FIRE`), `health_multi`, `lives`, `required_damage` (0 to 1), `scale`, `loot_table`… |
| `duel` | Duel numbers (as in a tier of `zianutilities-raids.json`, without the cooldown). Only with `mode` `DUEL` |
| `limits` | This raid's own `attemptsPerWeek` and `rewardsPerWeek` |
| `extraRewards` | Extra rewards of this raid |
| `alphaBoss`, `shinyBoss` | The boss is alpha or shiny |
| `alphaRewardChance`, `shinyRewardChance` | Probability (0 to 1) that the Pokémon won is alpha or shiny |
| `rewardChance`, `rewardIvMin`, `rewardIvMax`, `rewardPerfectIvs`, `rewardLevel` | As in a tier. By default, 40 % probability and IVs from 25 to 31 |

Default file:

```json
{
  "formatVersion": 4,
  "enabled": false,
  "rotation": { "dayOfWeek": "MONDAY", "time": "04:00", "zone": "", "pickOrder": "SEQUENTIAL", "announce": true },
  "entrance": { "dimension": "minecraft:overworld", "x": 0.5, "y": 80.0, "z": 0.5, "yaw": 180.0 },
  "limits": { "attemptsPerWeek": 3, "rewardsPerWeek": 1 },
  "queue": { "turnSeconds": 30, "maxTurnMinutes": 15 },
  "raids": [
    {
      "id": "semana-charizard",
      "displayName": "Furia de Charizard",
      "mode": "DUEL",
      "boss": {
        "pokemon": { "species": "charizard", "level": 90, "moves": ["flareblitz", "dragonclaw", "roost", "airslash"] },
        "raid_tier": "TIER_FIVE",
        "raid_type": "FIRE",
        "health_multi": 25,
        "lives": 3,
        "required_damage": 0.2,
        "scale": 1.5
      },
      "duel": { "timeLimitSeconds": 240, "bossHealth": 200, "bossDamage": 6.0, "attackIntervalTicks": 50, "telegraphTicks": 20, "maxDamagePerHitFraction": 0.15 }
    }
  ]
}
```

!!! warning "Pending"
    Still missing: the full list of keys accepted by `raids[].boss` (those of Raid Dens' data format) and of its loot table. The mod accepts the ones it knows and passes the rest to Raid Dens untouched, warning in the log.

### Raid editor (in game)

- **How to open it:** `/ZianUtilities raid admin editor`, or the "Raid editor" card of the Zian menu.
- **Who can:** OP level 2 only. **It requires Cobblemon Raid Dens to be installed**; otherwise it warns.
- **What is edited:** duels (switch on, tier they start from, generation filter, reward delivery), the numbers of each tier (time, boss health and damage, phases, attacks, requirements, prize and extra prizes), and the weekly raid (rotation, entrance, limits, queue and each raid with its boss, mode and prizes).
- **How it saves:** it checks everything, makes a copy of each file (up to 10, in `world/data/zianutilities/raids_v1/config-backups`) and notes it in the log. There is **Undo**; `raid config deshacer` and `raid semanal deshacer` also exist.

![Raid editor](../assets/capturas/utilities-raids-editor.png){ loading=lazy }

## Slot machine

The **Slot Machine** block (`zianutilities:slot_machine`) is placed by an administrator (obtained with `/ZianUtilities tragaperras dar`). Each machine uses a **profile**: price, cooldown and prize table.

### `config/zianutilities-tragaperras.json`

It is created with an example profile. It is read on start and when saving from the editor. If the file is not valid, the slot machine stays closed (machines do not spin) and the file is not touched.

| Key | Type | Default | What it does |
|---|---|---|---|
| `formatVersion` | number | `2` | Format version |
| `profiles` | list | one `basica` profile | From 1 to 16 profiles |
| `profiles[].id` | text | `basica` | Technical name: `a-z`, `0-9`, `_` and `-`, 1 to 32 |
| `profiles[].name` | text | `Básica` | Name players see (1 to 32 characters) |
| `profiles[].price` | object | 1 gold coin | What a spin costs. `type` is `avecoins` (with `currency`) or `item` (with `item`), and `amount` from 1 to 100,000. It is never free |
| `profiles[].cooldownTicks` | number | `100` | Wait between spins of the same player, in ticks (20 to 72,000; 20 ticks = 1 s) |
| `profiles[].alwaysWins` | yes/no | `false` | "Always wins" mode: there can be no "no prize" rows |
| `profiles[].prizes` | list | 6 rows | From 1 to 24 prize rows |

Each prize row carries `weight` (1 to 1,000,000) and a `type`:

| `type` | Keys besides `weight` |
|---|---|
| `none` | – (the spin gives nothing) |
| `item` | `symbol`, `item`, `count` (1 to 6400) |
| `avecoins` | `symbol`, `currency`, `amount` (1 to 1,000,000) |
| `pokemon` | `symbol`, `species`, `level` (1 to 100), `shiny` |

The possible symbols are `siete`, `campana`, `cereza`, `diamante`, `barra` and `estrella`.

```json
{
  "formatVersion": 2,
  "profiles": [
    {
      "id": "basica",
      "name": "Básica",
      "price": { "type": "avecoins", "currency": "avecoins:goldcoin", "amount": 1 },
      "cooldownTicks": 100,
      "alwaysWins": false,
      "prizes": [
        { "type": "none", "weight": 55 },
        { "type": "item", "weight": 20, "symbol": "cereza", "item": "minecraft:iron_ingot", "count": 4 },
        { "type": "item", "weight": 10, "symbol": "campana", "item": "minecraft:gold_ingot", "count": 3 },
        { "type": "avecoins", "weight": 8, "symbol": "barra", "currency": "avecoins:goldcoin", "amount": 3 },
        { "type": "item", "weight": 5, "symbol": "diamante", "item": "minecraft:diamond", "count": 1 },
        { "type": "avecoins", "weight": 2, "symbol": "siete", "currency": "avecoins:goldcoin", "amount": 20 }
      ]
    }
  ]
}
```

A profile with an item, a currency or a species that does not exist on your server does not spin (it is left in the log with the reason). Pokémon prizes respect generation control and are delivered through the safe delivery with a journal.

### Slot machine editor (in game)

- **How to open it:** Shift + right click on the machine, or `/ZianUtilities tragaperras editor` while looking at it (within 6 blocks).
- **Who can:** OP level 2 only.
- **What is edited:** profiles (new, duplicate, delete), their name, price, cooldown, mode and prize rows with their weight and real probability; and which profile the machine you look at uses ("Assign to the machine").
- **How it saves:** it checks everything (including items and species), makes a copy (up to 10, in `config/zianutilities/tragaperras-backups`) and notes it in `config/zianutilities/tragaperras-changes.jsonl`. There is **Undo**. What players have already won does not change.

![Slot machine editor](../assets/capturas/utilities-tragaperras-editor.png){ loading=lazy }

## Gacha

A gacha is a prize catalog paid for with an AveCoins **ticket** (`avecoins:goldticket`, `avecoins:diamondticket` or `avecoins:netheriteticket`). There is no JSON file: gachas are created and edited from the screen and saved in `world/data/zianutilities/gacha_v1/pools.nbt`.

Its switch is in [`zianutilities-features.properties`](#quests-and-gachas-switches): `gachas.enabled` (the module) and `gachas.payments.enabled` (charging for rolls; when off, players cannot roll).

### Gacha editor (in game)

- **How to open it:** `/ZianUtilities gacha` or the Gachas card of the menu. An administrator also sees the editing buttons.
- **Who can edit:** OP level 2 only.
- **What is edited:** create and delete gachas (up to 8), the ticket and its cost, the prizes (up to 12, with their weight; the item you hold in your hand is added with **Add held item**), the icon (**Held item as icon**) and the description (up to 160 characters, **Save text**).
- **Draft and publish:** changing the prizes leaves the gacha as a **Draft**; until you press **Publish**, players do not see it. Players see the probabilities before spending a ticket.
- **How it saves:** with a copy (up to 10, in `world/data/zianutilities/gacha_v1/config-backups`) and a change log. **Undo** restores the previous state of all gachas.

<!-- captura: pantalla de gacha en modo administrador -->

## Breeding

### `config/zianutilities-breeding.json`

Pokémon breeding with a waiting time. It is **off by default**. It is read on start and with `/ZianUtilities breeding-admin reload`. Breedings already started keep the times they started with. An invalid file is rejected when read.

| Key | Type | Default | What it does |
|---|---|---|---|
| `enabled` | yes/no | `false` | Switches breeding on. When off, nobody starts or collects, and the ones in progress wait |
| `balanceRevision` | number | `1` | Internal balance number. Do not change it |
| `respectGenerationRestrictions` | yes/no | `false` | If `true`, offspring respect generation control |
| `baseMinutes` | number | `720` | Minutes of waiting without accelerating (720 = 12 hours). From 120 to 525,600 |
| `minimumMinutes` | number | `120` | Minutes you always have to wait even if you accelerate (2 hours at least). It cannot exceed `baseMinutes` |
| `defaultSlots` | number | `1` | Simultaneous breedings of a normal player (1 to 8) |
| `vipSlots` | number | `2` | Simultaneous breedings with the VIP slots permission. Between `defaultSlots` and `maxSlots` |
| `maxSlots` | number | `8` | Absolute cap (8 at most) |
| `alphaChance` | number | `0.05` | Probability (0 to 1) that an offspring is alpha |
| `currencyReductionsMinutes` | object | 8 currencies | Minutes each unit of each currency or ticket removes (1 to 525,600; up to 128 currencies) |

A currency that is not in `currencyReductionsMinutes` **cannot be used to accelerate** (it is never free).

```json
{
  "enabled": false,
  "balanceRevision": 1,
  "respectGenerationRestrictions": false,
  "baseMinutes": 720,
  "minimumMinutes": 120,
  "defaultSlots": 1,
  "vipSlots": 2,
  "maxSlots": 8,
  "alphaChance": 0.05,
  "currencyReductionsMinutes": {
    "avecoins:coppercoin": 2,
    "avecoins:ironcoin": 5,
    "avecoins:goldcoin": 10,
    "avecoins:diamondcoin": 20,
    "avecoins:netheritecoin": 40,
    "avecoins:goldticket": 60,
    "avecoins:diamondticket": 120,
    "avecoins:netheriteticket": 220
  }
}
```

!!! note "Updating from the previous version"
    If the file has the old 24-hour value and the untouched old currencies, the mod moves it to 12 hours with the current eight currencies on its own and saves the original as `zianutilities-breeding.json.before-12h.json`. Custom values are not touched.

Each player's **slots** come out like this: `defaultSlots`, or `vipSlots` with `zianutilities.breeding.slots.vip`, or N with an explicit `zianutilities.breeding.slots.N`; never more than `maxSlots`. See [Permissions](permissions.md).

### Breeding editor (in game)

- **How to open it:** `/ZianUtilities breeding-admin editor`, or the "Breeding editor" card of the Zian menu.
- **Who can:** OP level 2 or whoever has `zianutilities.breeding.admin`.
- **What is edited:** *General* tab (breeding on, respect active generations, base and minimum time in hours, normal, VIP and maximum slots, alpha probability) and *Currencies* tab (which currencies accelerate and how many minutes each unit removes).
- **How it saves:** it checks everything on the server, saves with a copy (up to 10, in `world/data/zianutilities/breeding_v1/config-backups`), notes the change and **applies it without restarting**. If the file changed while you were editing, it discards your changes and reads it again. There is **Undo** and **Default values** (which only changes the screen until you press Save).

![Breeding editor, Coins tab](../assets/capturas/utilities-crianza-monedas.png){ loading=lazy }

## Quests

Global quests (the Quests card of the menu) are capture quests that change every week and pay in AveCoins. They have no in-game editor.

### `config/zianutilities-features.properties` { #quests-and-gachas-switches }

Server switches. **Only read on start**: restart after changing it. If the file is missing, it is created with everything `true`. **If it cannot be read, a key is missing or a value is not `true` or `false`, all features and their payments are disabled.**

| Key | Type | Default | What it does |
|---|---|---|---|
| `quests.enabled` | yes/no | `true` | Global quests |
| `quests.rewards.enabled` | yes/no | `true` | Payment of quest rewards |
| `gachas.enabled` | yes/no | `true` | Gachas |
| `gachas.payments.enabled` | yes/no | `true` | Charging for gacha rolls |

```properties
quests.enabled=true
quests.rewards.enabled=true
gachas.enabled=true
gachas.payments.enabled=true
```

### Quest rewards (in the world)

The currencies quests pay are in `config.properties` files inside the world. They are created on their own with default values. It is best to edit them with the server **stopped**.

| File | Keys | Default |
|---|---|---|
| `world/data/zianutilities/global_quest_v1/config.properties` | `capture.currency`, `capture.amount`, `battle.currency`, `battle.amount` | `avecoins:coppercoin`, amount `1` in both |
| (the same) | `species.mode` | `world_spawn_pool` (species from the world's spawns) or `configured` |
| (the same) | `species.gen1` … `species.gen9` | List of species per generation, comma-separated, like `cobblemon:caterpie,cobblemon:pidgey` |
| `world/data/zianutilities/progression_quests_v1/config.properties` | `weekly.capture.currency` and `.amount`, `weekly.battle.currency` and `.amount`, `campaign.chapter1` to `chapter3` (`.currency` and `.amount`) | Copper coin; amounts 5 and 10 for the weekly ones, and 5, 10 and 15 for the chapters |

## Generation control

There is no configuration file: the state is saved in the world (`world/data/zianutilities_generation_state`) and is changed with `/ZianUtilities generation enable|disable <gen>`. See [Commands](commands.md#generation-control).

!!! warning "New world"
    It starts with no active generation. Until you switch some on, the mod cancels Cobblemon's natural, fishing and PokéSnack spawns. Switch them on before opening the server.

It is respected by: natural spawns, fishing, PokéSnack, Cobblenav, raids (`respectGenerationFilter`), breeding (`respectGenerationRestrictions`) and the Pokémon rewards of the pass and the slot machine.

## Flight and mount movement

### `config/zianutilities-riding.json`

It limits the speed and stamina of **all** Pokémon mounts. It is created on start and read on start and with `/ZianUtilities vuelo recargar`. Each `vuelo` command rewrites it. Players receive it when they join.

| Key | Type | Default | What it does |
|---|---|---|---|
| `enabled` | yes/no | `true` | Applies the limits. With `false`, mounts go at their normal pace |
| `speedPercent` | number | `65` | Speed percentage (25 to 100) |
| `staminaPercent` | number | `60` | Maximum stamina percentage (20 to 100) |
| `flightBlocked` | yes/no | `false` | With `true`, nobody takes off: mounts go over land and water and only glide |
| `formatVersion` | number | `2` | Format version. An earlier file (without a version) keeps its numbers |

```json
{
  "enabled": true,
  "speedPercent": 65,
  "staminaPercent": 60,
  "flightBlocked": false,
  "formatVersion": 2
}
```

!!! warning "Limits on from the factory"
    On a new server the limits are already on (65 % speed and 60 % stamina). If you do not want them, use `/ZianUtilities vuelo desactivar`.

There is no in-game editor: it is managed with commands.

## Storage

The mod's player data can be moved to a SQLite database (it needs Zian Core). It is done with the server stopped and with a backup. The `/zianstorage utilities` commands only show the state and set the retention (7 to 3650 days of history, 1 to 3650 of inactive players) in `world/zian-storage/storage.properties`.

!!! warning "Pending"
    Still to document: the procedure to move the data to SQLite and to clean the database, because the code ships it as an external maintenance tool and not as an in-game command.

## Mod messages

### `config/zianutilities/messages.json`

It changes the prefix the mod's messages carry in chat (`✦ Rassvet » message`). It is read every 5 seconds, without restarting. If the file is not valid, the last good prefix is kept.

| Key | Type | Default | What it does |
|---|---|---|---|
| `prefix` | text | `"Rassvet"` | Name shown in messages. 1 to 32 characters, no control characters |

```json
{
  "prefix": "Rassvet"
}
```

!!! tip "Put your server's name"
    Change `Rassvet` to your server's name so players see it in every message.
