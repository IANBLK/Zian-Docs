# Zian RCT configuration

## File overview

| File | What it is for | When it is read |
|---|---|---|
| `config/zianrct.json` | League profile, leader chain, medals and messages. | When the mod loads, when the server starts and with `/zianrct reload` (all-or-nothing). |
| `config/zianrct/messages.json` | Prefix of chat messages. | Reread automatically, at most every 5 seconds. |
| `config/zianrct-rewards.json` | Trainer prizes. | On startup and with `/zianrct reward reload`. The in-game editors update it right away. |
| `config/zianrct-trainer-options.json` | Battle format (singles or doubles) per trainer. | On startup. The NPC manager updates it right away. |
| `config/zianrct-custom-trainers.json` | Custom trainers (maximum 64). | On startup. The custom trainer editor updates it right away. |

!!! tip "How to change the configuration safely"
    For `zianrct.json` and `zianrct-rewards.json`: edit the file, save and run the reload command. If there is an error, the command says so and applies nothing. For the other two files, use the in-game screens (see below): they are safer than editing by hand.

!!! warning "An invalid `zianrct.json` stops the server from starting"
    On a dedicated server, if `zianrct.json` has an error the server stops on startup and the log says which key fails. Unknown keys are also rejected.

## `config/zianrct.json`

It is created with the default values the first time. It is written safely (to a temporary file first).

### Keys

| Key | Type | Default | What it does |
|---|---|---|---|
| `schemaVersion` | number | `1` | Format version. Must be `1`. |
| `activeProfile` | text | `"rassvet"` | Profile in use. Must exist in `profiles` (maximum 64 characters). |
| `profiles` | object | one `rassvet` profile | Available profiles. At least one is required. |
| `profiles.<profile>.initialCap` | number | `10` | Starting level cap (1 to 100). |
| `profiles.<profile>.step` | number | `10` | How much the cap rises with each leader (greater than 0). |
| `profiles.<profile>.maxCap` | number | `100` | Maximum cap (between `initialCap` and 100). |
| `profiles.<profile>.series` | text | `"rassvet"` | RCT trainer series. Cannot be empty. |
| `profiles.<profile>.chain` | list | the 10 leaders | Order in which trainers are defeated. At least 1. |
| `profiles.<profile>.chain[].trainer` | text | see example | Trainer id. Only lowercase letters, numbers, `_`, `.` and `-`; no repeats. |
| `profiles.<profile>.chain[].unlockCap` | number (optional) | calculated | Cap unlocked by defeating it. If you leave it out: `initialCap + step × position`, never above `maxCap`. It cannot go down from one step to the next. |
| `profiles.<profile>.medals` | list | 10 medals | The profile's medals (maximum 64). |
| `profiles.<profile>.medals[].id` | text | `"novato"`… | Unique medal id. |
| `profiles.<profile>.medals[].trainer` | text | `rassvet_leader_novato`… | Trainer who gives it. Must be in `chain`; one medal per trainer. |
| `profiles.<profile>.medals[].trainerName` | text (optional) | `"Novato"`… | Trainer name shown (maximum 64). |
| `profiles.<profile>.medals[].name` | text | `"Medalla Novato"`… | Medal name (maximum 256). |
| `profiles.<profile>.medals[].description` | text | one line per leader | Description in the Medal Case (maximum 1024). |
| `profiles.<profile>.medals[].texture` | text (optional) | `zianrct:textures/gui/medals/<id>.png` | Medal image (maximum 256). |
| `profiles.<profile>.medals[].color` | text (optional) | no color | Medal color (maximum 16 characters). |
| `profiles.<profile>.medals[].order` | number | 0 to 9 | Position in the Medal Case. Unique and not negative. |
| `profiles.<profile>.giveMedalItem` | yes/no | `false` | Reserved. It is a key with no effect: it is validated but does nothing, whatever you set. |
| `messages.capUnlocked` | text | `"Has desbloqueado el nivel {cap}."` | Only accepts `{cap}`. From RCT 0.3.1 it is sent when you win a battle that raises your level cap, with `{cap}` = the new cap. |
| `messages.medalObtained` | text | `"Has obtenido {medal}."` | Message when a medal is won. Only accepts `{medal}`. |
| `messages.reloadSuccess` | text | `"Configuración de Zian RCT recargada correctamente."` | Message after a successful reload. No placeholders allowed. |
| `messages.currentCap` | text | `"Tu tope de nivel actual es {cap}."` | Reply of `/zianrct cap get`. Only accepts `{cap}`. |

With the default values, the caps unlocked are 20, 30, 40, 50, 60, 70, 80, 90, 100 and 100 (the last leader is the master Aurelia).

The total size of the active profile's medals is limited to 256 KiB when sent to players. With 64 medals and normal texts you will not reach it.

### Example with the default values

```json
{
  "schemaVersion": 1,
  "activeProfile": "rassvet",
  "profiles": {
    "rassvet": {
      "initialCap": 10,
      "step": 10,
      "maxCap": 100,
      "series": "rassvet",
      "chain": [
        {
          "trainer": "rassvet_leader_novato"
        },
        {
          "trainer": "rassvet_leader_ferrum"
        },
        {
          "trainer": "rassvet_leader_aquila"
        },
        {
          "trainer": "rassvet_leader_voltar"
        },
        {
          "trainer": "rassvet_leader_engranaje"
        },
        {
          "trainer": "rassvet_leader_bruma"
        },
        {
          "trainer": "rassvet_leader_cognitus"
        },
        {
          "trainer": "rassvet_leader_forjax"
        },
        {
          "trainer": "rassvet_leader_glacius"
        },
        {
          "trainer": "rassvet_master_aurelia"
        }
      ],
      "medals": [
        {
          "id": "novato",
          "trainer": "rassvet_leader_novato",
          "trainerName": "Novato",
          "name": "Medalla Novato",
          "description": "Derrota a Novato, líder del primer gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/novato.png",
          "order": 0
        },
        {
          "id": "ferrum",
          "trainer": "rassvet_leader_ferrum",
          "trainerName": "Ferrum",
          "name": "Medalla Ferrum",
          "description": "Derrota a Ferrum, líder del segundo gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/ferrum.png",
          "order": 1
        },
        {
          "id": "aquila",
          "trainer": "rassvet_leader_aquila",
          "trainerName": "Aquila",
          "name": "Medalla Aquila",
          "description": "Derrota a Aquila, líder del tercer gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/aquila.png",
          "order": 2
        },
        {
          "id": "voltar",
          "trainer": "rassvet_leader_voltar",
          "trainerName": "Voltar",
          "name": "Medalla Voltar",
          "description": "Derrota a Voltar, líder del cuarto gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/voltar.png",
          "order": 3
        },
        {
          "id": "engranaje",
          "trainer": "rassvet_leader_engranaje",
          "trainerName": "Engranaje",
          "name": "Medalla Engranaje",
          "description": "Derrota a Engranaje, líder del quinto gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/engranaje.png",
          "order": 4
        },
        {
          "id": "bruma",
          "trainer": "rassvet_leader_bruma",
          "trainerName": "Bruma",
          "name": "Medalla Bruma",
          "description": "Derrota a Bruma, líder del sexto gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/bruma.png",
          "order": 5
        },
        {
          "id": "cognitus",
          "trainer": "rassvet_leader_cognitus",
          "trainerName": "Cognitus",
          "name": "Medalla Cognitus",
          "description": "Derrota a Cognitus, líder del séptimo gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/cognitus.png",
          "order": 6
        },
        {
          "id": "forjax",
          "trainer": "rassvet_leader_forjax",
          "trainerName": "Forjax",
          "name": "Medalla Forjax",
          "description": "Derrota a Forjax, líder del octavo gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/forjax.png",
          "order": 7
        },
        {
          "id": "glacius",
          "trainer": "rassvet_leader_glacius",
          "trainerName": "Glacius",
          "name": "Medalla Glacius",
          "description": "Derrota a Glacius, líder del noveno gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/glacius.png",
          "order": 8
        },
        {
          "id": "aurelia",
          "trainer": "rassvet_master_aurelia",
          "trainerName": "Aurelia",
          "name": "Medalla Aurelia",
          "description": "Derrota a Aurelia, Maestra de la Liga Rassvet, para obtener la medalla final.",
          "texture": "zianrct:textures/gui/medals/aurelia.png",
          "order": 9
        }
      ],
      "giveMedalItem": false
    }
  },
  "messages": {
    "capUnlocked": "Has desbloqueado el nivel {cap}.",
    "medalObtained": "Has obtenido {medal}.",
    "reloadSuccess": "Configuración de Zian RCT recargada correctamente.",
    "currentCap": "Tu tope de nivel actual es {cap}."
  }
}
```

## `config/zianrct/messages.json`

| Key | Type | Default | What it does |
|---|---|---|---|
| `prefix` | text | `"Rassvet"` | Name shown in front of the mod's messages. 1 to 32 characters, no control characters. |

```json
{
  "prefix": "Rassvet"
}
```

The file cannot exceed 4096 bytes. If a change is invalid, the mod keeps the last valid prefix and warns in the log.

## `config/zianrct-rewards.json`

Prizes a player collects after defeating each trainer. The mod creates it with example prizes for the ten leaders. You can edit it by hand (then run `/zianrct reward reload`), with the prize commands or from the NPC manager.

!!! warning "All keys must be present"
    Each trainer must have the five keys in the table. A missing or extra key makes the file be rejected. The file cannot exceed 1 MiB.

### Keys

| Key | Type | Default | What it does |
|---|---|---|---|
| `schemaVersion` | number | `3` | Format version. Old files (1 or 2) migrate by themselves and a `zianrct-rewards.json.v<N>.bak` copy is kept. |
| `enabled` | yes/no | `true` | Turns the prize system on or off. |
| `trainers` | object | one prize per leader | Each trainer's prize, by id. Maximum 256. |
| `trainers.<id>.currency` | text | `"avecoins:coppercoin"` | AveCoins currency, in the form `namespace:name`. Can be empty if there are no coins. |
| `trainers.<id>.coins` | number | 100 to 1000 | Amount of coins (0 to 1728). If greater than 0, a currency is required. |
| `trainers.<id>.items` | list of text | `[]` | Prize items (maximum 8). The editor adds them from your hand. |
| `trainers.<id>.mode` | text | `"UNIQUE"` | `UNIQUE` is collected once per player; `REPEAT` can be collected again after the wait. |
| `trainers.<id>.cooldownMinutes` | number | `0` | Wait in minutes. Must be `0` with `UNIQUE` and 1 to 43200 with `REPEAT` when the file is validated. By command or from the NPC manager the minimum is 10 minutes. |

By default each leader pays 100, 150, 200, 250, 300, 350, 400, 450 and 500 copper coins in order, and the master Aurelia pays 1000.

### Example with the default values

```json
{
  "schemaVersion": 3,
  "enabled": true,
  "trainers": {
    "rassvet_leader_novato": {
      "currency": "avecoins:coppercoin",
      "coins": 100,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_leader_ferrum": {
      "currency": "avecoins:coppercoin",
      "coins": 150,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_leader_aquila": {
      "currency": "avecoins:coppercoin",
      "coins": 200,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_leader_voltar": {
      "currency": "avecoins:coppercoin",
      "coins": 250,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_leader_engranaje": {
      "currency": "avecoins:coppercoin",
      "coins": 300,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_leader_bruma": {
      "currency": "avecoins:coppercoin",
      "coins": 350,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_leader_cognitus": {
      "currency": "avecoins:coppercoin",
      "coins": 400,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_leader_forjax": {
      "currency": "avecoins:coppercoin",
      "coins": 450,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_leader_glacius": {
      "currency": "avecoins:coppercoin",
      "coins": 500,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_master_aurelia": {
      "currency": "avecoins:coppercoin",
      "coins": 1000,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    }
  }
}
```

## `config/zianrct-trainer-options.json`

Stores the battle format of the trainers you change from the NPC manager. It does not exist until you change one. You do not need to edit it by hand.

| Key | Type | Default | What it does |
|---|---|---|---|
| `schemaVersion` | number | `1` | Format version. |
| `formats` | object | empty | Format per trainer id: `GEN_9_SINGLES` (singles) or `GEN_9_DOUBLES` (doubles). Maximum 256. |

```json
{
  "schemaVersion": 1,
  "formats": {
    "rassvet_leader_novato": "GEN_9_DOUBLES"
  }
}
```

## `config/zianrct-custom-trainers.json`

Stores the trainers you create with the in-game editor. The mod writes it on save; it does not exist until the first custom trainer. Maximum 64 trainers and 1 MiB.

| Key | Type | What it does |
|---|---|---|
| `id` | text | Must start with `zian_custom_` (then 1 to 48 lowercase letters, numbers or `_`). Cannot be changed later. |
| `name` | text | Visible name (maximum 64). |
| `difficulty` | text | `FACIL`, `NORMAL`, `DIFICIL` or `JEFE` (easy, normal, hard, boss). Adjusts IVs/EVs and AI. |
| `format` | text | `GEN_9_SINGLES` or `GEN_9_DOUBLES`. |
| `skin` | number | Position of the look, 0 to 32 (there are 33). |
| `team` | list | 1 to 6 Pokémon; in doubles, at least 2. Each has `species`, `level` (1 to 100) and `moves` (1 to 4). |
| `start`, `playerWins`, `playerLoses` | text | Dialogues at the start, when the player wins and when the player loses (maximum 256 characters). |
| `autoMoves` | yes/no | If `true`, moves are chosen automatically by difficulty. |
| `trial` | object (optional) | Legendary trial: `boss` (id of a custom `JEFE` trainer) and `shinyDenominator` (1 to 1000000). |

Example (not a default value: the file starts with no trainers):

```json
{
  "schemaVersion": 1,
  "trainers": [
    {
      "id": "zian_custom_guardabosques",
      "name": "Guardabosques Elena",
      "difficulty": "NORMAL",
      "format": "GEN_9_SINGLES",
      "skin": 4,
      "team": [
        {
          "species": "pikachu",
          "level": 30,
          "moves": [
            "thunderbolt",
            "quickattack"
          ]
        },
        {
          "species": "eevee",
          "level": 28,
          "moves": [
            "tackle",
            "swift"
          ]
        }
      ],
      "start": "¡Prepárate para el combate!",
      "playerWins": "Has ganado, buen trabajo.",
      "playerLoses": "Esta vez gano yo.",
      "autoMoves": false
    }
  ]
}
```

## Storage of player data

Player data (medals, claimed prizes, legendary trials and progress) is stored in the world's `data` folder, in files starting with `zianrct-`. This mod can move them to a SQLite database inside the world's `zian-storage` folder, which needs Zian Core.

!!! warning "Pending"
    Still to confirm: how SQLite storage is turned on and exactly what the old-data cleanup does. Until you turn it on, data stays in normal files.

## In-game editors

### Medal Case

Any player opens it with `/medals` or `/medallas` (permission `zianrct.medals`, everyone by default). It shows the active profile's medals, which ones the player has, which trainer each belongs to, the level cap it unlocks, the next one still missing and how it was obtained (Battle, Command or History). When a medal is won, a notice appears on screen.

![Medal case with obtained and locked medals](../assets/capturas/rct-medallero.png){ loading=lazy }

### NPC manager

Opened with `/zianrct npc`. It needs `zianrct.admin.npc.edit` (OP 2 by default). The title is "Zian RCT · NPC manager". Each button also checks its own permission (see [Permissions](permissions.md)).

![NPC Manager listing the loaded NPCs](../assets/capturas/rct-npc-lista.png){ loading=lazy }

**List.** It is the start screen. It shows the NPCs loaded in your dimension, nearest first. Buttons: **Create NPC**, **Refresh list**, **Rassvet League**, and **Modify** and **Delete** for each NPC.

**Create NPC.** Search a trainer by name or id, select it and press **Create the selected one...**. Then **Confirm creation**. The NPC appears in front of you, persistent and fixed. It needs `zianrct.admin.npc.spawn`. It will not let you create one if the same trainer is already within 16 blocks or there are too many nearby.

**Modify an NPC.** It lets you:

- **Persistent** and **Movement**: turn each one on or off.
- **Move to my block and direction** (`zianrct.admin.npc.move`).
- **Battle**: switch between singles and doubles (`zianrct.admin.npc.configure`). It is shared by all NPCs of the same trainer.
- **Delete this NPC...**, with confirmation (`zianrct.admin.npc.delete`). Players' medals and prizes are kept.
- **Edit custom definition**, if it is a custom trainer.
- The trainer's **prize** (see below).

An NPC cannot be changed while it is in a battle: the manager asks you to wait.

**Trainer prizes.** Everything is saved right away and the prize is shared per trainer id. `zianrct.admin.rewards.configure` is needed.

| Control | What it does |
|---|---|
| Reward type (change) | Switches between unique and repeatable. |
| Cooldown in minutes (24 h = 1440; minimum 10) and **Save type** | Sets the wait of a repeatable prize. |
| AVECOINS currency / amount and **Save coins (0 = remove)** | Sets the currency and amount. |
| **Add stack from my main hand** | Adds the item you are holding to the prize. |
| **Clear items** | Removes the items; coins do not change. Asks for confirmation. |
| **Remove trainer loot** | Removes the whole prize. Asks for confirmation. |
| **Undo last prize change** | Restores the most recent backup of `zianrct-rewards.json`. It cannot be redone. Asks for confirmation. |

Changes do not touch prizes already reserved for a player.

!!! note "No weights"
    Zian RCT prizes do not use weights: each trainer has a fixed prize (coins and items).

![NPC Manager editing a trainer reward](../assets/capturas/rct-npc-premio.png){ loading=lazy }

**Rassvet League.** The **Rassvet League** button in the list lets you adjust the League trainers' prizes without any NPC loaded. Choose a trainer, press **Edit prize** and use the same controls as above. Example prizes are marked "(example)".

### Custom trainer editor

Opened from the manager with **Define trainer from scratch** (create screen) or **Edit custom definition** (when modifying a custom NPC). It needs `zianrct.admin.npc.edit` and `zianrct.admin.trainer.create`. It has four tabs and the **Save trainer** button.

| Tab | What you edit |
|---|---|
| Identity | Own id (prefix `zian_custom_`), visible name, difficulty, singles or doubles, and look. The id cannot be changed after saving. |
| Team | Up to 6 slots with species and level (1 to 100), using the **Pokémon...** button. Moves (1 to 4) are typed or chosen with **Moves...**; or left **Automatic by difficulty**. |
| Dialogues | What it says at the start, when the player wins and when the player loses. |
| Trial | Turns on a legendary trial: id of the custom boss that unlocks it and shiny odds (1 in 512 by default). |

The legendary trial needs a single legendary or unique Pokémon, a singles battle and another custom trainer of BOSS difficulty as its boss. Whoever passes it gets the Pokémon in the PC, with random IVs from 25 to 30. It is unique per player and losing lets you try again. To create or change a trial you also need `zianrct.admin.legendary.configure`.

After saving, the editor asks you to wait for the reload, and then you create the NPC with the manager. The new trainer's prize is set separately, under **Modify**.

![Custom trainer editor, Team tab](../assets/capturas/rct-entrenador-equipo.png){ loading=lazy }

### Backups and log

| What | Where | Detail |
|---|---|---|
| Prizes | `config/zianrct/config-backups/` | A copy is saved before every prize change. The last 10 are kept. |
| Prize change log | `config/zianrct/config-changes.jsonl` | Who changed what. |
| Custom trainers and formats | `config/zianrct/config-backups/` | From RCT 0.3.1, a copy is made in that folder before saving `zianrct-custom-trainers.json` and `zianrct-trainer-options.json`. The last 10 are kept. They used to be saved safely but without a copy: on earlier versions, make your own copies. |

NPC manager actions and manual confirmations are written to the server log with the `[ZIAN-AUDIT]` tag.
