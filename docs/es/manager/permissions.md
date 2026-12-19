# Permisos de Zian Manager

## Cómo decide el mod

Cada vez que alguien usa un comando o una pantalla, el mod comprueba el nodo `zianmanager.<nombre>` en este orden:

1. **La consola y los bloques de comandos** no pasan por LuckPerms: necesitan nivel de operador 2 o más.
2. **LuckPerms primero.** Si el nodo está en `true` para el jugador, se permite. Si está en `false`, se **niega**, aunque sea operador.
3. **Si LuckPerms no dice nada** (nodo sin definir, o LuckPerms no instalado), se usa el valor por defecto:
    - nodos de **jugador** (`loot`, `npc`, `trade`, `streamer`): **todos** pueden;
    - nodos de **admin** (`admin`, `admin.*`, `streamer.creador`): hace falta **OP 2**.
4. **Si LuckPerms da un error** (por ejemplo, aún no ha cargado al jugador), se niega.

LuckPerms se detecta solo, tanto si está instalado como mod de NeoForge como si es un plugin de Youer.

!!! warning "Los comodines no dan permisos de admin"
    En los nodos de admin, un `true` que viene **solo de un comodín** (`*` o `zianmanager.*`) se trata como «sin definir» y vuelve a exigir OP 2. Para dar un permiso de admin sin ser operador, concede el nodo **exacto** (`zianmanager.admin`, `zianmanager.admin.nick`…). En los nodos de jugador sí valen los comodines.

!!! note "Comandos y pantallas piden cosas distintas"
    Los comandos `apodo`, `mision`, `skin` y `streamer` piden solo su nodo (`admin.nick`, `admin.quests`, `admin.skins`, `admin.streamer`). Las **pantallas del panel** piden además `zianmanager.admin`. Para que un moderador use el panel de apodos hacen falta los dos nodos.

!!! warning "Tres comprobaciones que LuckPerms no puede conceder"
    - `zianmanager.admin.quest-commands` y `zianmanager.admin.npc-commands` exigen **OP nivel 4**. Un `true` de LuckPerms (ni siquiera `*`) no basta; un `false` sí lo quita.
    - `/zianstorage` exige **OP nivel 3** y LuckPerms no puede saltarse ese requisito.

## Nodos de jugador

| Nodo | Por defecto | Qué permite |
|---|---|---|
| `zianmanager.loot` | Todos | Abrir los cofres de recompensa, recibir loot, `rewards`, `pending` y `claim`. |
| `zianmanager.npc` | Todos | Hablar con los NPC de diálogo (a 6 bloques o menos) y pulsar sus botones. |
| `zianmanager.trade` | Todos | Comerciar con un NPC. Hace falta también `zianmanager.npc`. |
| `zianmanager.streamer` | Todos | Vincular y desvincular tu cuenta de Twitch, ver el estado y tus premios del modo streamer. |

## Nodos de admin

| Nodo | Por defecto | Qué permite |
|---|---|---|
| `zianmanager.admin` | OP 2 | Abrir el panel `/zianmanager`, todos los editores, `worldtime`, `removetime`, `bonustime`, `givechest`, `resolve`, `resolvekey`, `applyzone`, `vaults` y `/zianstorage manager`. También es requisito de las pantallas de los demás módulos. |
| `zianmanager.admin.nick` | OP 2 | Comandos `apodo` y editor de apodos y de su filtro. |
| `zianmanager.admin.quests` | OP 2 | Comandos `mision` (salvo la lista blanca) y editor de misiones. |
| `zianmanager.admin.skins` | OP 2 | Comandos `skin` y editor de skins (subir, aprobar, rechazar). |
| `zianmanager.admin.streamer` | OP 2 | Comandos de admin del modo streamer y su editor. |
| `zianmanager.streamer.creador` | OP 2 | Registrar y quitar **tu propio** canal de Twitch. |
| `zianmanager.admin.quest-commands` | OP 4 | Cambiar la lista blanca de comandos y poner recompensas de tipo comando en misiones y modo streamer. |
| `zianmanager.admin.npc-commands` | OP 4 | Guardar o cambiar los comandos de los botones de un NPC y el comando de salida de los límites de tiempo. |

!!! note "Los comandos de NPC se ejecutan con permiso total"
    Un botón de NPC, una recompensa de misión y un premio de streamer ejecutan su comando **como consola** (nivel 4). Por eso exigen OP 4 para guardarlos. Editar un NPC sin cambiar sus comandos no pide el nodo.

## Nodos del tiempo de dungeon y de granja

Estos nodos solo cuentan si se **conceden de forma explícita** en LuckPerms: ni los comodines ni el valor por defecto los dan. Los nombres son los de fábrica; puedes cambiarlos en las pestañas del editor «Tiempos por mundo».

| Nodo | Por defecto | Qué permite |
|---|---|---|
| `zianmanager.dungeon.bypass` | Solo explícito (los operadores ya tienen tiempo ilimitado) | Sin límite de tiempo en el perfil `dungeon`. |
| `zianmanager.dungeon.vip` | Solo explícito | Límite de minutos VIP en `dungeon`. |
| `zianmanager.farming.bypass` | Solo explícito | Sin límite en los perfiles `nether`, `end` y `farmeo`. |
| `zianmanager.farming.rank` | Solo explícito | Límite VIP en `nether`, `end` y `farmeo`. |
| Nodos de «Rangos» | Solo explícito | Los que añadas tú (por ejemplo `rango.vip2`): cada uno da sus propios minutos. Se usa el valor más alto que tenga el jugador. |

!!! tip "Quién tiene tiempo ilimitado"
    Es ilimitado todo operador (nivel 2 o más) y quien tenga el nodo `bypass` del perfil concedido de forma explícita.

## Permisos en Youer

Al terminar de arrancar, si detecta Bukkit, el mod registra los nodos `minecraft.command.zianmanager` y `minecraft.command.tiempos` con valor por defecto **permitido**. Solo sirven para dejar pasar las dos raíces públicas; el permiso real lo siguen decidiendo los nodos `zianmanager.*` de arriba. Nunca dan acceso a los comandos de admin.

Si en tu servidor negaste `minecraft.command.*` de forma general, concede de nuevo esos dos nodos a todos.

!!! warning "Pendiente"
    `/zianstorage` no figura entre los nodos de Youer que registra el mod. Falta comprobar en un servidor real si Youer lo bloquea para operadores.

## Ejemplo para un servidor típico

Cambia los nombres de grupo por los tuyos. Los jugadores ya tienen los permisos de jugador por defecto: no hace falta escribirlos, salvo para negar algo.

```text
# Jugadores (grupo default): nada que conceder. Para quitar algo:
lp group default permission set zianmanager.trade false

# VIP: más minutos de dungeon
lp group vip permission set zianmanager.dungeon.vip true

# Streamers (pueden registrar su propio canal de Twitch)
lp group streamer permission set zianmanager.streamer.creador true

# Moderador: apodos y reinicio de misiones por comando
lp group moderador permission set zianmanager.admin.nick true
lp group moderador permission set zianmanager.admin.quests true

# Admin: panel completo y todos los módulos
lp group admin permission set zianmanager.admin true
lp group admin permission set zianmanager.admin.nick true
lp group admin permission set zianmanager.admin.quests true
lp group admin permission set zianmanager.admin.skins true
lp group admin permission set zianmanager.admin.streamer true
lp group admin permission set zianmanager.dungeon.bypass true
lp group admin permission set zianmanager.farming.bypass true
```

Los nodos `zianmanager.admin.quest-commands` y `zianmanager.admin.npc-commands` no se reparten con LuckPerms: los da el nivel de operador 4. Si quieres quitárselos a un operador concreto, pon el nodo en `false`.
