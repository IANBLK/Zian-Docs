# Permisos en Youer

Esta página explica la idea general. Cada mod tiene su propia página de **Permisos** con la lista completa de nodos.

## LuckPerms frente a OP

Los mods Zian funcionan con **LuckPerms** (como mod de NeoForge o como plugin de Bukkit en Youer) y también sin él, solo con **OP**. Si LuckPerms está instalado, siempre se le pregunta primero.

### El patrón común

Para cada acción, el mod le pregunta a LuckPerms por un nodo. Hay tres respuestas posibles:

| LuckPerms dice | Resultado |
|---|---|
| `false` | **Se deniega.** Un `false` explícito siempre gana. |
| `true` | **Se permite.** |
| Nada (nodo sin definir) | Se usa el **valor por defecto** del nodo: «todos» para las acciones de jugador o el nivel de OP indicado para las de administración (normalmente OP 2). |

Si LuckPerms está instalado pero **falla** (por ejemplo, el jugador aún no está cargado), los mods **deniegan** en vez de dejar pasar.

!!! warning "Las excepciones importan"
    Algunos nodos delicados **no se conceden con un simple `true`**. Zian GUI (`zian.gui.edit` y `zian.gui.reload`) exige ser OP de nivel 4; Utilities tiene editores y herramientas «Solo OP 2» que `zianutilities.admin` no concede; Manager y Mobs ignoran un `true` que llegue de un comodín (`zianmanager.*`, `zianmobs.*` o `*`) en sus nodos de administración, y piden el nodo exacto. Para estar seguro, **concede siempre nodos exactos**, nunca comodines, en los permisos de administración.

### La consola

La consola (y los bloques de comandos) **siempre puede** ejecutar los comandos de administración, como si fuera un OP. Los comandos que solo tienen sentido en el juego (abrir una pantalla) responden que deben usarse desde el juego.

### Niveles de OP

| Nivel | Se usa en los mods Zian para |
|---|---|
| OP 2 | Casi toda la administración: recargar configuración, abrir editores, recuperación. |
| OP 3 | Respaldo sin LuckPerms de las ramas de `/zianstorage` de GTS, Mobs, RCT y Utilities (Manager: OP 2) y, en Utilities, los comandos de prueba de misiones. |
| OP 4 | Zian GUI (editor y recargado), los comandos que ejecutan otros comandos como OP (comandos de NPC y de misiones de Manager) y `pase admin premium dar` y `quitar` (Tebex) de Utilities. |

Con `op NombreDelAdmin`, el nivel que recibe lo marca `op-permission-level` en `server.properties` (en vanilla, 4 por defecto).

## Youer: nodos `minecraft.command.*`

Youer pone a cada comando raíz un permiso de Bukkit con la forma `minecraft.command.<comando>`. Si nadie lo registra, es **solo para OP**, y un jugador sin OP no puede ni escribir el comando. Por eso, al terminar de arrancar el servidor, los mods Zian registran estos nodos con valor por defecto «todos»:

| Mod | Nodos que registra | Si ya existían |
|---|---|---|
| Zian GTS | `minecraft.command.ziangts`, `minecraft.command.gts` | Los deja como estaban |
| Zian GUI | `minecraft.command.ZianGui`, `minecraft.command.zgui` | Les pone el valor «todos» |
| Zian Manager | `minecraft.command.zianmanager`, `minecraft.command.tiempos` | Les pone el valor «todos» |
| Zian Mobs | `minecraft.command.companions`, `minecraft.command.ziancompanions`, `minecraft.command.companeros`, `minecraft.command.zianmobs` | Les pone el valor «todos» |
| Zian RCT | `minecraft.command.zianrct`, `minecraft.command.medals`, `minecraft.command.medallas`, `minecraft.command.zianrctbattle` | Los deja como estaban |
| Zian Utilities | `minecraft.command.ZianUtilities`, `minecraft.command.crianza` | Les pone el valor «todos» |

Esto solo abre el **comando raíz**. Los subcomandos de administración siguen protegidos por los nodos de cada mod. Un `false` explícito en LuckPerms sobre uno de estos nodos sigue funcionando para cerrar un comando a un grupo.

!!! note "Otros comandos raíz"
    Un comando raíz que **no** aparezca en la tabla sigue siendo solo para OP en Youer. `/zianstorage` es un caso aparte: a partir de GTS 1.1.1, Manager 0.4.1, Mobs 0.4.1, RCT 0.3.1 y Utilities 0.2.2, los cinco mods abren la raíz (`minecraft.command.zianstorage`) y cada rama comprueba su propio permiso, así que ya no hace falta dar ese nodo a mano. Mira la [página de permisos de GTS](gts/permissions.md).

## Resumen: administración de cada mod

| Mod | Comando raíz | Nodo de administración | Sin LuckPerms | Página |
|---|---|---|---|---|
| Zian GTS | `/ZianGTS` (`/gts`) | No hay padre. Son nodos sueltos: `ziangts.admin.recovery`, `ziangts.admin.recovery.resolve`, `ziangts.admin.reload`, `ziangts.admin.editor`, `ziangts.admin.storage` | OP 2 (`storage`: OP 3) | [Permisos de GTS](gts/permissions.md) |
| Zian GUI | `/ZianGui` (`/zgui`) | `zian.gui.edit`, `zian.gui.reload` | OP 4, y LuckPerms solo puede quitarlos | [Permisos de GUI](gui/permissions.md) |
| Zian Manager | `/zianmanager` (`/tiempos`) | `zianmanager.admin` (y `zianmanager.admin.npc-commands`, `zianmanager.admin.quest-commands`) | OP 2 (los dos últimos: OP 4) | [Permisos de Manager](manager/permissions.md) |
| Zian Mobs | `/zianmobs` | `zianmobs.admin` (y nodos `zianmobs.admin.*`) | OP 2 (`/zianstorage`: OP 3) | [Permisos de Mobs](mobs/permissions.md) |
| Zian RCT | `/zianrct` | No hay padre. Son nodos sueltos `zianrct.admin.*` (por ejemplo `zianrct.admin.reload`) | OP 2 (`/zianstorage`: OP 3) | [Permisos de RCT](rct/permissions.md) |
| Zian Utilities | `/ZianUtilities` | `zianutilities.admin` (y nodos `zianutilities.admin.*`) | OP 2 (`/zianstorage`: OP 3) | [Permisos de Utilities](utilities/permissions.md) |

[Zian Core](core/index.md) no tiene comandos ni permisos.

## Plantilla de grupos para un servidor típico

Tres grupos: `default` (jugadores), `moderador` y `admin`. Los jugadores ya pueden usar casi todo sin permisos extra; la plantilla se centra en la administración.

=== "LuckPerms"

    ```text
    # --- Jugadores: ya vienen permitidos por defecto; esto solo lo deja explícito ---
    lp group default permission set ziangts.use true
    lp group default permission set zian.gui.open true
    lp group default permission set zian.gui.menu.principal true

    # --- Moderadores: mirar el estado del mercado GTS y sus operaciones pendientes ---
    lp group moderador permission set ziangts.admin.recovery true

    # --- Administradores: GTS completo, con nodos exactos ---
    lp group admin permission set ziangts.admin.recovery true
    lp group admin permission set ziangts.admin.recovery.resolve true
    lp group admin permission set ziangts.admin.reload true
    lp group admin permission set ziangts.admin.editor true
    lp group admin permission set ziangts.admin.storage true

    # --- Administradores: nodos padre de los demás mods ---
    lp group admin permission set zianmanager.admin true
    lp group admin permission set zianmobs.admin true
    lp group admin permission set zianutilities.admin true
    # RCT no tiene padre: concede los zianrct.admin.* que necesites. Ejemplo:
    lp group admin permission set zianrct.admin.reload true

    # Zian GUI (editor y recargado): LuckPerms NO basta, hace falta OP de nivel 4.
    ```

    Para quitar una función a un grupo, pon el nodo en `false`. Por ejemplo, para que los novatos no usen el GTS:

    ```text
    lp group novato permission set ziangts.use false
    ```

=== "Solo OP"

    ```text
    op NombreDelAdmin
    ```

    Con OP de nivel 2 el administrador puede usar casi toda la administración. Para el editor y el recargado de Zian GUI hace falta nivel 4, y para `/zianstorage`, nivel 3 (en Manager, nivel 2).

!!! tip "Los administradores también necesitan `ziangts.use`"
    Un administrador al que le pongas `ziangts.use false` pierde también los comandos de administración de GTS. Déjalo sin definir o en `true`.

## Cómo comprobar un permiso

```text
lp user NombreDelJugador permission check ziangts.admin.reload
lp user NombreDelJugador permission info
```

Los cambios de LuckPerms se aplican normalmente de inmediato, sin reiniciar. Si un permiso «no hace efecto», mira primero las excepciones de arriba y la [FAQ](faq.md).
