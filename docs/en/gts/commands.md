# Zian GTS commands

The main command is `/ZianGTS`. If no other mod already uses `/gts`, Zian GTS also registers `/gts` as a shortcut with the same subcommands. If `/gts` does not exist on your server, use `/ZianGTS`.

In the "Who can" column, "Everyone" means any player can use it without extra permissions. "OP 2" and "OP 3" are the operator levels used when LuckPerms says nothing. The console can always use them. The nodes are explained in [Permissions](permissions.md).

## Players

| Command | What it does | Who can |
|---|---|---|
| `/ZianGTS` | Opens the market ("GTS Market" screen). | `ziangts.use`. Default: Everyone |
| `/ZianGTS open` | Same as above. | `ziangts.use`. Default: Everyone |
| `/gts` | Shortcut for `/ZianGTS` (only if no other mod has `/gts`). Accepts the same subcommands. | `ziangts.use`. Default: Everyone |

These commands only work in game: from the console they answer "This command must be used by a player.".

Inside the screen, each action has its own node (see [Permissions](permissions.md)): viewing the market, viewing My listings and Earnings, publishing, buying, withdrawing and collecting.

### If the market does not open

If the market is locked or closed, the player gets "Zian GTS V2 market unavailable" with the reason. If they have just reconnected, they see "Checking your storage after reconnecting… try again in a few seconds.".

## Market administration

| Command | What it does | Who can |
|---|---|---|
| `/ZianGTS status` | Says whether the market is ready and, if not, why. | `ziangts.admin.recovery`. Default: OP 2 |
| `/ZianGTS admin reload` | Re-reads `market.json` and applies the limits without a restart. If the file is not valid, nothing changes. | `ziangts.admin.reload`. Default: OP 2 |
| `/ZianGTS admin editor` | Opens the in-game limits editor (players only). | `ziangts.admin.editor`. Default: OP 2 |
| `/ZianGTS admin editor deshacer` | Restores the previous copy of `market.json` and applies it immediately. | `ziangts.admin.editor`. Default: OP 2 |

The editor and configuration reload are explained in [Configuration](config.md). Note that the undo subcommand is spelled `deshacer` (Spanish for "undo").

## Recovery

These commands are for when the market locks after a failure (for example, the server crashed in the middle of a purchase).

| Command | What it does | Who can |
|---|---|---|
| `/ZianGTS recovery` | Lists up to 10 operations pending review (reference, player, operation, stage and reason). If there are none, it says so. | `ziangts.admin.recovery`. Default: OP 2 |
| `/ZianGTS recovery resolve <operation>` | Reminds you what to check (payment, Pokémon storage and GTS). **Changes nothing.** | `ziangts.admin.recovery.resolve`. Default: OP 2 |
| `/ZianGTS recovery resolve <operation> confirm` | Records that you reviewed that operation by hand. Afterwards you must **restart the server** to reopen the market. | `ziangts.admin.recovery.resolve`. Default: OP 2 |
| `/ZianGTS reconcile` | Lists the 10 oldest open reconciliation entries (number, player, Pokémon, type and age in days). | `ziangts.admin.recovery.resolve`. Default: OP 2 |
| `/ZianGTS reconcile close <number>` | Closes a reconciliation entry by hand after you reviewed it. | `ziangts.admin.recovery.resolve`. Default: OP 2 |

`<operation>` is the short reference shown by `/ZianGTS recovery` (it starts with "GTS-"); the command autocompletes it with the Tab key. The operation's UUID also works.

!!! warning "Confirming gives nothing back"
    `confirm` only records that you reviewed the operation. It does not refund money or return the Pokémon. First check the buyer's wallet, party and PC, and the offer in the market. If needed, give the Pokémon or the money back by hand (never both) and only then confirm.

!!! note "Only while the market is locked"
    `recovery resolve ... confirm` only works while the market is locked by pending operations. If the market is open, the command answers with an error and changes nothing.

### Recovery example

```text
/ZianGTS status
/ZianGTS recovery
/ZianGTS recovery resolve GTS-ABCD1234
/ZianGTS recovery resolve GTS-ABCD1234 confirm
```

Replace `GTS-ABCD1234` with the reference shown by `/ZianGTS recovery`. When finished, restart the server.

## Storage

The `/zianstorage` command is shared by GTS, Manager, Mobs, RCT and Utilities (Mobs, from 0.4.1). It is used for the optional SQLite storage mode; with the default setup, `status` answers `mode=legacy`.

| Command | What it does | Who can |
|---|---|---|
| `/zianstorage gts status` | Shows GTS's storage mode (`mode=legacy` or `mode=sqlite`, with document count and size). | `ziangts.admin.storage`. Default: OP 3 |
| `/zianstorage gts retention <historyDays> <inactiveDays>` | Saves how long history is kept (7 to 3650 days) and how many days without logging in make a player inactive (1 to 3650). Only works if SQLite mode is already enabled. Cleanup does not run by itself: it runs with the server stopped and with a backup. | `ziangts.admin.storage`. Default: OP 3 |

Example:

```text
/zianstorage gts status
/zianstorage gts retention 90 30
```

From GTS 1.1.1, the `/zianstorage` root no longer requires OP 3 by itself: only someone who can use at least one branch sees it, and the `gts` branch checks `ziangts.admin.storage`. Without LuckPerms, OP 3 is needed (the console too). A LuckPerms wildcard does not grant that node: set the exact node. A `false` still removes it.

## On Youer

On a Youer server, Zian GTS registers the nodes `minecraft.command.ziangts` and `minecraft.command.gts` at startup with the value "everyone", so any player can run the root command. The administration subcommands remain protected by their own nodes. More details in [Permissions](permissions.md).
