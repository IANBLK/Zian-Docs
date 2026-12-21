# Permisos de Zian GUI

Zian GUI tiene dos tipos de permisos con reglas distintas:

- **De uso** (abrir menús y pulsar botones): LuckPerms decide primero; si no dice nada, se usa un valor por defecto.
- **De administración** (`zian.gui.edit` y `zian.gui.reload`): exigen ser OP de nivel 4. LuckPerms solo puede quitarlos.

## Permisos de uso

Para abrir un menú, el jugador necesita **`zian.gui.open`** y el **permiso del propio menú** (el campo `permission` del archivo del menú). Para pulsar un botón necesita además **todos** los permisos de su lista `permissions`.

El mod decide cada nodo así:

1. Si LuckPerms dice `false`, se **deniega**.
2. Si LuckPerms dice `true`, se **permite**.
3. Si LuckPerms no dice nada:
    - Los nodos `zian.gui.*` y los nodos «públicos» de la lista de abajo se resuelven con el valor por defecto de la tabla.
    - Cualquier otro nodo (por ejemplo, el de un plugin) se pregunta a Bukkit en Youer, así que vale lo que ese plugin haya registrado por defecto. En NeoForge puro, solo pasan los OP de nivel 2 o más.
4. Si LuckPerms está instalado pero falla (por ejemplo, el jugador aún no está cargado), se **deniega**.

!!! note "Diferencia con otros mods"
    Un `false` de LuckPerms siempre gana, y un `true` concede los permisos de uso (también con comodines, como `zian.gui.menu.*`). Para los dos permisos de administración, el `true` no basta.

### Tabla de nodos

| Nodo | Por defecto | Qué permite |
|---|---|---|
| `zian.gui.open` | Todos | Abrir cualquier menú (con la tecla Z o con `/ZianGui`). Un `false` bloquea todos los menús. |
| `zian.gui.menu.principal` | Todos | Abrir el menú `principal` (es el permiso que lleva el menú de ejemplo). |
| `zian.gui.menu.viajes`, `zian.gui.menu.pokemon`, `zian.gui.menu.actividades`, `zian.gui.menu.utilidades` | Todos | Abrir menús que lleven ese permiso en su archivo. |
| `zian.gui.menu.<otro>` | OP 2 | Cualquier otro permiso de menú que escribas tú (por ejemplo `zian.gui.menu.vip`): solo OP o quien lo reciba por LuckPerms. |
| `zian.gui.button.gacha` | Todos | Botón Gachas del menú de ejemplo. |
| `zian.gui.button.quests` | Todos | Botón Misiones del menú de ejemplo. |
| `zian.gui.edit` | Solo OP 4 | Abrir y usar el editor (`/ZianGui edit` y botón Editar). |
| `zian.gui.reload` | Solo OP 4 | `/ZianGui reload` y recibir el aviso al conectarse cuando los menús no cargaron. |

### Nodos de otros mods que usan los botones

Los botones de ejemplo piden nodos de otros mods o plugins. Estos se consideran «públicos» (permitidos a todos si nadie dice lo contrario):

`ziangts.use`, `ziangts.open`, `zianrct.medals`, `zianutilities.breeding.use`, `minecraft.command.ZianUtilities`, `minecraft.command.ZianGTS`, `minecraft.command.medals` y `minecraft.command.companions`.

El resto de nodos de los botones de ejemplo (`eternalcore.spawn`, `eternalcore.enderchest`, `eternalcore.fly`, `cobblemon.command.healpokemon.self`, `minecraft.command.healpokemon`, `cobblemon.command.pc` y `minecraft.command.pc`) los resuelve LuckPerms o Bukkit; en NeoForge puro solo pasan los OP.

!!! note "Los nodos `eternalcore.*` son de otro mod"
    Los botones `spawn`, `enderchest` y `fly` del menú de ejemplo usan comandos y permisos de **EternalCore**, que no viene con Zian. Sin EternalCore esos botones salen bloqueados o no funcionan: quítalos con el editor. El botón GTS del menú de ejemplo pide `ziangts.use` (el nodo que comprueba Zian GTS).

!!! note "Los nodos `eternalcore.*` son de otro mod"
    Los botones `spawn`, `enderchest` y `fly` del menú de ejemplo usan comandos y permisos de **EternalCore**, que no viene con Zian. Sin EternalCore esos botones salen bloqueados o no funcionan: quítalos con el editor. El botón GTS del menú de ejemplo pide `ziangts.use` (el nodo que comprueba Zian GTS).

!!! note "Un botón es tan permisivo como el comando que lanza"
    Los permisos del botón solo deciden si se **muestra desbloqueado**. Al pulsarlo, el comando se ejecuta como el jugador y debe pasar sus propios permisos. Si el botón está permitido pero el comando no, el jugador ve «No tienes acceso a esta función. Consulta los requisitos de tu rango.».

## Permisos de administración

`zian.gui.edit` y `zian.gui.reload` se conceden solo si se cumplen **las dos** cosas:

1. El jugador es **OP de nivel 4**.
2. LuckPerms **no** le dice `false` en ese nodo.

Un `true` en LuckPerms, `zian.gui.*` o `*` **no** dan estos permisos a quien no es OP 4. Si LuckPerms está instalado pero falla, se deniegan.

La **consola** puede ejecutar `/ZianGui reload`. `/ZianGui edit` es solo para jugadores.

!!! tip "Para un administrador sin OP"
    No es posible con este mod: el editor y el recargado necesitan OP 4. Si no quieres dar OP 4, haz tú los cambios desde la consola con `/ZianGui reload` después de editar los archivos a mano.

## Youer: nodos `minecraft.command.*`

Al terminar de arrancar, el mod registra estos nodos con valor por defecto «todos» y, si ya existían, **les cambia el valor por defecto a «todos»**:

| Nodo | Por defecto | Para qué |
|---|---|---|
| `minecraft.command.ZianGui` | Todos | Que cualquier jugador pueda ejecutar `/ZianGui`. |
| `minecraft.command.zgui` | Todos | Lo mismo para `/zgui`. |

Esto no abre `edit` ni `reload`, que siguen exigiendo OP 4. Un `false` explícito en LuckPerms sigue respetándose.

## Ejemplo para un servidor típico

=== "LuckPerms"

    ```text
    # Jugadores: abrir el menú principal (ya viene permitido por defecto;
    # solo hace falta si quieres dejarlo explícito).
    lp group default permission set zian.gui.open true
    lp group default permission set zian.gui.menu.principal true

    # Moderadores: un menú extra que hayas creado con el permiso zian.gui.menu.mod
    lp group moderador permission set zian.gui.menu.mod true

    # Administradores: ver todos los menús de uso. El editor y el recargado
    # NO se dan con LuckPerms: el administrador debe ser OP de nivel 4.
    lp group admin permission set zian.gui.menu.mod true
    ```

    Para impedir que un grupo abra los menús:

    ```text
    lp group novato permission set zian.gui.open false
    ```

=== "Solo OP"

    ```text
    # Para el editor y el recargado: OP de nivel 4.
    op NombreDelAdmin
    ```

    El nivel que recibe un OP nuevo lo marca `op-permission-level` en `server.properties` (en vanilla, 4 por defecto). Mira el nivel real en `ops.json`.
