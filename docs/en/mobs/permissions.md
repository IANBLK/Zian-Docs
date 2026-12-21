# Zian Mobs permissions

## How the mod decides

Every time someone uses a command or opens a screen, Zian Mobs checks the following, in order:

1. **Console**: always treated as an operator of level 2. It can use everything that does not need a player.
2. **Player, with LuckPerms**: the player's `zianmobs.<action>` node is checked (including permissions inherited from their groups).
    - If the node is **`false`**, access is denied. Always, even if the player is an operator.
    - If it is **`true`**, access is allowed.
    - If it is not defined, the defaults in the table below apply.
3. **Player, without LuckPerms** (or with the node undefined): administration commands require operator level 2 or higher (OP 2). Public ones can be used by everyone.

The mod detects LuckPerms installed as a NeoForge mod or as a Bukkit plugin (Youer). If LuckPerms is installed but fails when queried, the mod **denies** access for safety.

!!! warning "Wildcards do not grant administration"
    `*` and `zianmobs.*` do **not** grant `zianmobs.admin` or `zianmobs.admin.*`. To give administration, you must set the exact node to `true`. This way a wildcard added by mistake does not turn a group into administrators. A `false`, on the other hand, is always respected.

The nodes `zianmobs.admin.companions` and `zianmobs.admin.stats` hang from `zianmobs.admin`: whoever has `zianmobs.admin` set to `true` also has those two. A `false` on the child node or on `zianmobs.admin` removes them.

## Nodes

| Node | Default | What it allows |
|---|---|---|
| `zianmobs.admin` | OP 2 | Administration panel (`/zianmobs`), `reload`, `mob`, `loot`, `zone`, `review`, `resolve`, companion settings and everything under the next two nodes. |
| `zianmobs.admin.companions` | OP 2 (or `zianmobs.admin` set to `true`) | `/zianmobs companion grant`, `revoke` and `status`. |
| `zianmobs.admin.stats` | OP 2 (or `zianmobs.admin` set to `true`) | `/zianmobs stats ...`: season reset, viewing players and ranking holograms. |
| `zianmobs.admin.storage` | OP 3 | From Mobs 0.4.1: `/zianstorage mobs status` and `retention`. No wildcard grants it: set the exact node. |
| `zianmobs.top` | Everyone | `/zianmobs top` and the ranking screen. |
| `zianmobs.loot` | Everyone | `/zianmobs rewards` and `/zianmobs pending`. |
| `zianmobs.companions.open` | Everyone | `/zianmobs companions`, `/companions`, `/ziancompanions` and `/companeros`. Also renaming and upgrading unlocked companions. |

!!! note "Who can enter the administration panel"
    Only someone with `zianmobs.admin` can open the panel. A moderator with only `zianmobs.admin.stats` can use the `/zianmobs stats ...` commands, but cannot reach the holograms screen, which is inside the panel.

!!! note "Being able to open it is not the same as owning companions"
    `zianmobs.companions.open` only lets you open the haven. To use a companion, an administrator must unlock it with `/zianmobs companion grant` or from the panel (Companions, "Permissions and access").

!!! danger "There is no per-companion permission"
    In `companions.json` each companion has a `permission` field with a name such as `zianmobs.companions.cubee_fire`. **The mod does not check it.** Giving or removing that node in LuckPerms changes nothing: access depends only on `/zianmobs companion grant` and `revoke`.

## Nodes it adds on Youer

On Youer (NeoForge with Bukkit), the root command also goes through Bukkit's permission system. When the server starts, Zian Mobs registers these nodes with a default value of **true** for everyone:

| Node | What for |
|---|---|
| `minecraft.command.zianmobs` | Allows typing `/zianmobs` (the administration subcommands remain protected by the nodes above). |
| `minecraft.command.companions` | Allows typing `/companions`. |
| `minecraft.command.ziancompanions` | Allows typing `/ziancompanions`. |
| `minecraft.command.companeros` | Allows typing `/companeros`. |

These nodes never grant administration. If you set them to `false` in LuckPerms for a group, that group will not be able to use the command.

!!! note "`/zianstorage` on Youer"
    From Mobs 0.4.1, the mod also opens the `/zianstorage` root on Youer and the `mobs` branch checks `zianmobs.admin.storage` (without LuckPerms, OP 3). You no longer need to give `minecraft.command.zianstorage` by hand.

!!! tip "If your server blocks commands by default"
    Some servers deny every `minecraft.command.*`. In that case set these four nodes to `true` for the `default` group, as in the example below.

## Example for a typical server

Three groups: `default` (players), `moderator` and `admin`.

```text
# Players: ranking, rewards and companions (already public; this makes it explicit)
lp group default permission set zianmobs.top true
lp group default permission set zianmobs.loot true
lp group default permission set zianmobs.companions.open true
lp group default permission set minecraft.command.zianmobs true
lp group default permission set minecraft.command.companions true
lp group default permission set minecraft.command.ziancompanions true
lp group default permission set minecraft.command.companeros true

# Moderators: grant and revoke companions, and look after the ranking
lp group moderator permission set zianmobs.admin.companions true
lp group moderator permission set zianmobs.admin.stats true

# Administrators: everything (the panel, zones, loot and the above)
lp group admin permission set zianmobs.admin true
lp group admin permission set zianmobs.admin.storage true
```

To take something away from a group, set the node to `false`. For example, so that players cannot see the ranking:

```text
lp group default permission set zianmobs.top false
```
