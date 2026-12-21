# Permisos de Zian RCT

## Cómo decide el mod

Cada vez que alguien usa un comando o una acción del Gestor de NPC, el mod comprueba el nodo `zianrct.<nombre>` en este orden:

1. **LuckPerms primero.** Si el nodo está en `true` para el jugador, se permite. Si está en `false`, se **niega**, aunque sea operador.
2. **Si LuckPerms no dice nada** (nodo sin definir, o LuckPerms no instalado), se usa el valor por defecto:
    - nodos de **admin** (`zianrct.admin.*`): hace falta **OP nivel 2**;
    - nodos de **jugador** (`zianrct.medals`, `zianrct.rewards.claim`): **todos** pueden.
3. **Si LuckPerms da un error**, se niega.
4. **La consola** y los bloques de comandos no pasan por LuckPerms: necesitan nivel 2 o más.

!!! note "Dos nodos que no se comprueban"
    `zianrct.battle` y `zianrct.legendary.claim` se registran, pero el mod los da siempre por permitidos sin preguntar a LuckPerms. Ponerlos en `false` no tiene efecto.

!!! note "`/zianstorage` es aparte"
    A partir de RCT 0.3.1, la rama `rct` de `/zianstorage` solo mira `zianrct.admin.storage`: con LuckPerms basta el nodo, y sin LuckPerms hace falta OP 3. Antes pedía OP 3 y además el nodo.

## Permisos en Youer

Al arrancar, el mod registra en Bukkit los nodos `minecraft.command.zianrct`, `minecraft.command.medals`, `minecraft.command.medallas` y `minecraft.command.zianrctbattle`, todos con valor por defecto **permitido**. Sirven solo para dejar pasar el comando; el permiso real lo siguen decidiendo los nodos `zianrct.*` de la tabla.

Si en tu servidor negaste `minecraft.command.*` de forma general, concede de nuevo estos cuatro a los grupos que correspondan.

!!! note "`/zianstorage` en Youer"
    A partir de RCT 0.3.1, el mod abre también la raíz `/zianstorage` en Youer y la rama `rct` comprueba su permiso. Ya no hace falta dar `minecraft.command.zianstorage` a mano.

## Nodos de jugador

!!! note "Nodos que existen pero no se comprueban"
    `zianrct.battle` y `zianrct.legendary.claim` se registran, pero el mod los da siempre por permitidos: es deliberado. Ponerlos en `false` en LuckPerms no bloquea ni los combates ni las pruebas legendarias.

| Nodo | Por defecto | Qué permite |
|---|---|---|
| `zianrct.medals` | Todos | `/medals` y `/medallas` (abrir el Medallero). |
| `zianrct.rewards.claim` | Todos | `/zianrct reward next`, `pending` y `claim`. |
| `zianrct.legendary.claim` | Todos (no se comprueba) | `/zianrct legendary status` y `claim`. |
| `zianrct.battle` | Todos (no se comprueba) | Combatir contra los entrenadores NPC. |

## Nodos de admin

Por defecto, todos requieren **OP 2**.

| Nodo | Por defecto | Qué permite |
|---|---|---|
| `zianrct.admin.medal.give` | OP 2 | `/zianrct medal give`. |
| `zianrct.admin.medal.revoke` | OP 2 | `/zianrct medal revoke`. |
| `zianrct.admin.medal.list` | OP 2 | `/zianrct medal list`. |
| `zianrct.admin.cap.get` | OP 2 | `/zianrct cap get`. |
| `zianrct.admin.cap.set` | OP 2 | `/zianrct cap set`. |
| `zianrct.admin.cap.add` | OP 2 | `/zianrct cap add`. |
| `zianrct.admin.cap.remove` | OP 2 | `/zianrct cap remove`. |
| `zianrct.admin.progress` | OP 2 | `/zianrct progress`. |
| `zianrct.admin.reload` | OP 2 | `/zianrct reload`. |
| `zianrct.admin.rewards.configure` | OP 2 | Editar premios por comando (`reward list`, `set-money`, `add-item`, `clear-items`, `remove`, `policy`, `enabled`, `reload`) y desde el Gestor de NPC (monedas, objetos, tipo de premio, quitar premio y deshacer). |
| `zianrct.admin.rewards.review` | OP 2 | `/zianrct reward status` y `review`. |
| `zianrct.admin.rewards.resolve` | OP 2 | `/zianrct reward confirm-delivered` y `confirm-compensated`. |
| `zianrct.admin.legendary.resolve` | OP 2 | `/zianrct legendary confirm-delivered`. |
| `zianrct.admin.legendary.configure` | OP 2 | Cambiar o crear una prueba legendaria desde el editor de entrenador propio. |
| `zianrct.admin.npc.edit` | OP 2 | Abrir el Gestor de NPC (`/zianrct npc`). Es el requisito base de todas sus acciones. |
| `zianrct.admin.trainer.create` | OP 2 | Abrir y guardar el editor de entrenador propio. |
| `zianrct.admin.npc.spawn` | OP 2 | Colocar un NPC en el mundo. |
| `zianrct.admin.npc.move` | OP 2 | Mover un NPC a tu bloque. |
| `zianrct.admin.npc.configure` | OP 2 | Cambiar el formato de batalla (individual o doble) de un entrenador. |
| `zianrct.admin.npc.delete` | OP 2 | Eliminar un NPC. |
| `zianrct.admin.storage` | OP 3 | Rama `rct` de `/zianstorage`. |

!!! tip "El Gestor de NPC necesita dos niveles"
    Para usar una acción del Gestor hacen falta `zianrct.admin.npc.edit` **y** el nodo de esa acción. Por ejemplo, para colocar un NPC: `zianrct.admin.npc.edit` y `zianrct.admin.npc.spawn`.

## Ejemplo para un servidor típico

Sustituye `default`, `moderador` y `admin` por los nombres de tus grupos.

=== "Jugador (default)"

    No hace falta hacer nada: los nodos de jugador ya están permitidos por defecto. Si quieres dejarlo escrito:

    ```text
    lp group default permission set zianrct.medals true
    lp group default permission set zianrct.rewards.claim true
    ```

=== "Moderador"

    Puede consultar el estado de los jugadores y resolver premios en revisión, pero no cambiar nada.

    ```text
    lp group moderador permission set zianrct.admin.medal.list true
    lp group moderador permission set zianrct.admin.cap.get true
    lp group moderador permission set zianrct.admin.progress true
    lp group moderador permission set zianrct.admin.rewards.review true
    lp group moderador permission set zianrct.admin.rewards.resolve true
    lp group moderador permission set zianrct.admin.legendary.resolve true
    ```

=== "Admin"

    ```text
    lp group admin permission set zianrct.admin.medal.give true
    lp group admin permission set zianrct.admin.medal.revoke true
    lp group admin permission set zianrct.admin.medal.list true
    lp group admin permission set zianrct.admin.cap.get true
    lp group admin permission set zianrct.admin.cap.set true
    lp group admin permission set zianrct.admin.cap.add true
    lp group admin permission set zianrct.admin.cap.remove true
    lp group admin permission set zianrct.admin.progress true
    lp group admin permission set zianrct.admin.reload true
    lp group admin permission set zianrct.admin.rewards.configure true
    lp group admin permission set zianrct.admin.rewards.review true
    lp group admin permission set zianrct.admin.rewards.resolve true
    lp group admin permission set zianrct.admin.legendary.resolve true
    lp group admin permission set zianrct.admin.legendary.configure true
    lp group admin permission set zianrct.admin.npc.edit true
    lp group admin permission set zianrct.admin.trainer.create true
    lp group admin permission set zianrct.admin.npc.spawn true
    lp group admin permission set zianrct.admin.npc.move true
    lp group admin permission set zianrct.admin.npc.configure true
    lp group admin permission set zianrct.admin.npc.delete true
    ```

!!! tip "Quitar un permiso a un operador"
    Para impedir que un OP use algo, pon el nodo en `false` en su grupo o usuario, por ejemplo `lp user Pepe permission set zianrct.admin.cap.set false`.
