# Permisos de Zian GTS

Zian GTS pregunta primero a LuckPerms (si está instalado, como mod o como plugin) y solo después usa el nivel de operador (OP). Todos los nodos empiezan por `ziangts.`.

## Cómo decide el mod

Para cada acción, el mod mira dos nodos: `ziangts.use` y el nodo de la acción.

1. Si **cualquiera de los dos** vale `false` en LuckPerms, se **deniega**. Un `false` siempre gana.
2. Si el nodo vale `true`, se permite.
3. Si LuckPerms no dice nada (el nodo no está definido):
    - Acciones de jugador (`use`, `list`, `mine`, `sell`, `buy`, `cancel`, `claim`): se **permite a todos**.
    - Acciones de administración (`admin.*`): se permite **solo a OP de nivel 2** o más (`/zianstorage`: nivel 3).
4. La **consola** (y los bloques de comandos) siempre puede.
5. Sin LuckPerms, solo cuenta el OP para las acciones de administración. Las de jugador son para todos.

!!! warning "Si LuckPerms falla, se deniega"
    Si LuckPerms está instalado pero no responde (por ejemplo, el jugador aún no se ha cargado), el mod **deniega** en vez de dejar pasar. Se nota porque nadie, ni siquiera un OP, puede usar el GTS. Mira el registro del servidor.

!!! note "`ziangts.use` indefinido no bloquea nada"
    `ziangts.use` solo deniega cuando vale `false`. Dejarlo sin definir equivale a permitirlo. Por eso, para quitar el GTS a un grupo, hay que poner `ziangts.use false` de forma explícita.

## Tabla de nodos

| Nodo | Por defecto | Qué permite |
|---|---|---|
| `ziangts.use` | Todos | Abrir el mercado con `/ZianGTS`, `/ZianGTS open` o `/gts`. Un `false` aquí bloquea también el resto de acciones del jugador y las de administración. |
| `ziangts.list` | Todos | Ver las ofertas de otros jugadores (pestaña Mercado). |
| `ziangts.mine` | Todos | Ver Mis anuncios, Ganancias e Historial. |
| `ziangts.sell` | Todos | Publicar un Pokémon (pestaña Publicar). |
| `ziangts.buy` | Todos | Comprar una oferta. |
| `ziangts.cancel` | Todos | Retirar un anuncio propio. |
| `ziangts.claim` | Todos | Cobrar las ganancias de las ventas. |
| `ziangts.admin.recovery` | OP 2 | `/ZianGTS status` y `/ZianGTS recovery` (solo mirar). Recibir el aviso al conectarte cuando el mercado se ha bloqueado. |
| `ziangts.admin.recovery.resolve` | OP 2 | `/ZianGTS recovery resolve ... confirm` y `/ZianGTS reconcile` (listar y cerrar). No lo incluye `ziangts.admin.recovery`. |
| `ziangts.admin.reload` | OP 2 | `/ZianGTS admin reload`. |
| `ziangts.admin.editor` | OP 2 | `/ZianGTS admin editor`, su comando `deshacer` y guardar cambios desde la pantalla del editor. |
| `ziangts.admin.storage` | OP 3 | `/zianstorage gts status` y `/zianstorage gts retention`. |

!!! note "Los nodos `admin.*` son independientes"
    Cada nodo de administración se comprueba por separado: no existe un nodo padre `ziangts.admin` que los incluya. Para darlos todos hace falta concederlos uno a uno o usar el comodín `ziangts.admin.*`. En este mod el comodín sí concede (a diferencia de Zian GUI). Aun así, te recomendamos nodos exactos.

!!! note "El nodo `ziangts.open`"
    Zian GTS **no** comprueba `ziangts.open`. Ese nombre solo lo usa el botón GTS del menú de [Zian GUI](../gui/index.md), donde cuenta como «público». Para impedir que un jugador use el GTS usa `ziangts.use`.

## Aviso de bloqueo

Los jugadores con `ziangts.admin.recovery` (o OP 2 si LuckPerms no dice nada) reciben un aviso rojo cuando el mercado se bloquea, tanto en el momento como al conectarse después. También ven en el chat las acciones de reconciliación automática (duplicado eliminado, Pokémon devuelto, etc.).

## Youer: nodos `minecraft.command.*`

En Youer, Bukkit pone un permiso a cada comando raíz con la forma `minecraft.command.<comando>`, y por defecto es solo para OP si nadie lo registra. Por eso Zian GTS, al terminar de arrancar el servidor, registra estos dos con valor por defecto «todos»:

| Nodo | Por defecto | Para qué |
|---|---|---|
| `minecraft.command.ziangts` | Todos | Que cualquier jugador pueda ejecutar `/ZianGTS`. |
| `minecraft.command.gts` | Todos | Lo mismo para el atajo `/gts`. |

Si alguno de los dos ya existe (por ejemplo, porque otro plugin lo definió), el mod **no lo toca** y lo deja con el valor que tuviera. Los subcomandos de administración **no** se abren con esto: siguen exigiendo los nodos `ziangts.admin.*`.

Si en LuckPerms pones `minecraft.command.ziangts false` a un grupo, ese grupo no podrá ejecutar el comando.

!!! warning "Pendiente"
    `/zianstorage` es un comando raíz distinto y el mod no registra su `minecraft.command.zianstorage`. Por el funcionamiento descrito arriba, un administrador sin OP necesitaría también ese nodo en Youer. No lo hemos probado en un servidor real.

## Ejemplo para un servidor típico

=== "LuckPerms"

    ```text
    # Jugadores: todo el GTS ya está permitido por defecto.
    # Solo hace falta escribir esto si quieres dejarlo explícito:
    lp group default permission set ziangts.use true

    # Para quitar el GTS a un grupo concreto (por ejemplo, "novato"):
    lp group novato permission set ziangts.use false

    # Moderadores: pueden mirar el estado y las operaciones pendientes,
    # pero no confirmar revisiones ni cambiar límites.
    lp group moderador permission set ziangts.admin.recovery true

    # Administradores: todo lo de GTS, con nodos exactos.
    lp group admin permission set ziangts.admin.recovery true
    lp group admin permission set ziangts.admin.recovery.resolve true
    lp group admin permission set ziangts.admin.reload true
    lp group admin permission set ziangts.admin.editor true
    lp group admin permission set ziangts.admin.storage true
    lp group admin permission set minecraft.command.zianstorage true
    ```

=== "Solo OP"

    ```text
    # Sin LuckPerms, los administradores son los OP.
    op NombreDelAdmin
    ```

    Con nivel 2 el administrador puede usar todo lo de GTS salvo `/zianstorage`, que pide nivel 3.

Los administradores con LuckPerms necesitan que `ziangts.use` no esté en `false`, o se les deniega todo.
