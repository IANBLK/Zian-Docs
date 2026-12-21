# Zian RCT commands

Admin commands use the LuckPerms node `zianrct.<name>`. If the player has no value set for that node, the mod requires **OP level 2**. Player commands, with no node set, **can be used by everyone**. Details in [Permissions](permissions.md).

The **console** and command blocks pass any command that asks for permission, as long as they have level 2 or higher. Commands that open screens or use your hand only work for players.

In the tables, "OP 2" means "any operator of level 2 or higher, if no LuckPerms node says otherwise".

## Medal Case (players)

| Command | What it does | Who can use it |
|---|---|---|
| `/medals` | Opens the Medal Case. | `zianrct.medals` · Everyone |
| `/medallas` | Same as `/medals`. | `zianrct.medals` · Everyone |

## Medals (admin)

| Command | What it does | Who can use it |
|---|---|---|
| `/zianrct medal give <player> <medal>` | Gives a medal from the active profile. Ids autocomplete. Fails if the player already has it. | `zianrct.admin.medal.give` · OP 2 |
| `/zianrct medal revoke <player> <medal>` | Takes a medal away. | `zianrct.admin.medal.revoke` · OP 2 |
| `/zianrct medal list <player>` | Lists the player's medals and how each was obtained (battle, command or history). | `zianrct.admin.medal.list` · OP 2 |

```text
/zianrct medal give Steve novato
/zianrct medal revoke Steve novato
/zianrct medal list Steve
```

## Level cap and progress (admin)

| Command | What it does | Who can use it |
|---|---|---|
| `/zianrct cap get <player>` | Shows the current level cap. | `zianrct.admin.cap.get` · OP 2 |
| `/zianrct cap set <player> <cap>` | Sets the cap (1 to 10000). Marks the matching chain leaders as defeated. If RCT does not confirm the value, the previous progress is restored. | `zianrct.admin.cap.set` · OP 2 |
| `/zianrct cap add <player>` | Raises the cap by one step (the profile's `step`). | `zianrct.admin.cap.add` · OP 2 |
| `/zianrct cap remove <player>` | Lowers the cap by one step. | `zianrct.admin.cap.remove` · OP 2 |
| `/zianrct progress <player>` | Shows profile, cap, defeated leaders, next leader and reachable caps. | `zianrct.admin.progress` · OP 2 |
| `/zianrct reload` | Rereads `config/zianrct.json` and reloads the trainer pack. It is all-or-nothing: it only applies if RCT verifies the generated progression. | `zianrct.admin.reload` · OP 2 |

```text
/zianrct cap set Steve 30
/zianrct progress Steve
/zianrct reload
```

!!! note "What `/zianrct reload` does NOT reread"
    It only rereads `config/zianrct.json`. It does not reread prizes (use `/zianrct reward reload`), battle formats (`zianrct-trainer-options.json`) or custom trainers (`zianrct-custom-trainers.json`): those two are read when the server restarts.

## Prizes (players)

| Command | What it does | Who can use it |
|---|---|---|
| `/zianrct reward next <trainer>` | Tells you how long until you can collect that trainer's prize again. | `zianrct.rewards.claim` · Everyone |
| `/zianrct reward pending` | Lists your pending or in-review prizes (up to 20), with a claim button. | `zianrct.rewards.claim` · Everyone |
| `/zianrct reward claim <operation>` | Claims a pending prize. Autocompletes with the references of your unclaimed prizes. | `zianrct.rewards.claim` · Everyone |

## Prizes (admin)

| Command | What it does | Who can use it |
|---|---|---|
| `/zianrct reward list` | Lists the configured prizes. | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward set-money <trainer> <currency> <amount>` | Sets the currency and amount (0 to 1728). | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward add-item <trainer>` | Adds the item in your main hand to the prize. Players only. | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward clear-items <trainer>` | Empties the prize's items. | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward remove <trainer>` | Deletes the trainer's prize. | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward policy <trainer> unique` | The prize can be collected only once per player. | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward policy <trainer> repeat <minutes>` | The prize can be collected again after the wait (10 to 43200 minutes). | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward enabled <true\|false>` | Turns the prize system on or off. Prizes already pending can still be claimed. | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward reload` | Rereads `config/zianrct-rewards.json`. It does not change prizes already reserved. | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward status` | Shows the state of the prize service. | `zianrct.admin.rewards.review` · OP 2 |
| `/zianrct reward review <player>` | Shows a player's claims and the phase of each part. | `zianrct.admin.rewards.review` · OP 2 |
| `/zianrct reward confirm-delivered <player> <operation> <part> <evidence>` | Closes a part that is in review as **delivered**. It delivers nothing by itself. The part goes from 1 to 9. | `zianrct.admin.rewards.resolve` · OP 2 |
| `/zianrct reward confirm-compensated <player> <operation> <part> <evidence>` | Same, but marks it as **compensated by hand**. | `zianrct.admin.rewards.resolve` · OP 2 |

```text
/zianrct reward set-money rassvet_leader_novato avecoins:coppercoin 150
/zianrct reward policy rassvet_leader_novato repeat 1440
/zianrct reward review Steve
/zianrct reward confirm-delivered Steve <reference> 1 Delivered by hand by support
```

!!! note "Undoing prize changes"
    There is no command to undo. Use the "Undo last prize change" button in the NPC manager (see [Configuration](config.md)).

## Legendary trials

| Command | What it does | Who can use it |
|---|---|---|
| `/zianrct legendary status` | Shows the state of your legendary trials. | Everyone (see note) |
| `/zianrct legendary claim` | Claims the Pokémon of a trial you passed. | Everyone (see note) |
| `/zianrct legendary confirm-delivered <player> <trainer> <evidence>` | Closes a trial that is in review as delivered. It does not generate another Pokémon. The evidence must be 8 to 256 characters long. | `zianrct.admin.legendary.resolve` · OP 2 |

!!! note "The `zianrct.legendary.claim` node is not checked"
    The first two commands always work for any player, even if LuckPerms says otherwise. This is deliberate: the node exists, but the mod always treats it as allowed.

## NPC manager (admin)

| Command | What it does | Who can use it |
|---|---|---|
| `/zianrct npc` | Opens the NPC manager. | `zianrct.admin.npc.edit` · OP 2 |
| `/zianrct npc edit` | Same as `/zianrct npc`. | `zianrct.admin.npc.edit` · OP 2 |

Each action inside the manager also asks for its own node. See [Permissions](permissions.md).

## League challenges

| Command | What it does | Who can use it |
|---|---|---|
| `/zianrctbattle accept <trainer>` | Accepts the pending challenge from a League trainer. | Everyone |
| `/zianrctbattle reject <trainer>` | Rejects that challenge. | Everyone |

You do not need to type them: when you talk to a League trainer, the chat shows **Accept** and **Reject** buttons for 15 seconds.

![Challenge message in chat with Accept and Decline buttons](../assets/capturas/rct-chat-desafio.png){ loading=lazy }

## Storage

| Command | What it does | Who can use it |
|---|---|---|
| `/zianstorage rct status` | Shows the state of Zian RCT's SQLite storage. | `zianrct.admin.storage`. Without LuckPerms: OP 3 |
| `/zianstorage rct retention <historyDays> <inactiveDays>` | Saves how many days history (7 to 3650) and inactive players' data (1 to 3650) are kept. Cleanup runs with the server stopped. | `zianrct.admin.storage`. Without LuckPerms: OP 3 |

From RCT 0.3.1, the `zianrct.admin.storage` node is enough (OP 3 used to be needed as well), and the `/zianstorage` root is only seen by someone who can use at least one branch. The error messages ("Storage not available", "SQLite is not configured" if you use `retention` without SQLite, "Could not save the storage configuration") are translated into Spanish and English.

!!! warning "Pending"
    Still to confirm: how SQLite storage is turned on and what the cleanup does; not described here.
