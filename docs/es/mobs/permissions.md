# Permisos de Zian Mobs

## Cómo decide el mod

Cada vez que alguien usa un comando o abre una pantalla, Zian Mobs pregunta lo siguiente, por orden:

1. **Consola**: siempre se trata como operador de nivel 2. Puede usar todo lo que no necesite un jugador.
2. **Jugador, con LuckPerms**: se mira el nodo `zianmobs.<acción>` del jugador (con los permisos heredados de sus grupos).
    - Si el nodo vale **`false`**, se deniega. Siempre, aunque el jugador sea operador.
    - Si vale **`true`**, se permite.
    - Si no está definido, se usan los valores por defecto de la tabla de abajo.
3. **Jugador, sin LuckPerms** (o con el nodo sin definir): los comandos de administración piden ser operador de nivel 2 o superior (OP 2). Los públicos los puede usar todo el mundo.

El mod detecta LuckPerms instalado como mod de NeoForge o como plugin de Bukkit (Youer). Si LuckPerms está instalado pero falla al consultarlo, el mod **deniega** por seguridad.

!!! warning "Los comodines no dan permisos de administración"
    `*` y `zianmobs.*` **no** conceden `zianmobs.admin` ni `zianmobs.admin.*`. Para dar administración hay que poner el nodo exacto en `true`. Así un comodín puesto por descuido no convierte en administrador a un grupo. En cambio, un `false` sí se respeta siempre.

Los nodos `zianmobs.admin.companions` y `zianmobs.admin.stats` cuelgan de `zianmobs.admin`: quien tiene `zianmobs.admin` en `true` tiene también esos dos. Un `false` en el nodo hijo o en `zianmobs.admin` los quita.

## Nodos

| Nodo | Por defecto | Qué permite |
|---|---|---|
| `zianmobs.admin` | OP 2 | Panel de administración (`/zianmobs`), `reload`, `mob`, `loot`, `zone`, `review`, `resolve`, ajustes de compañeros y todo lo que cuelga de los dos nodos siguientes. |
| `zianmobs.admin.companions` | OP 2 (o `zianmobs.admin` en `true`) | `/zianmobs companion grant`, `revoke` y `status`. |
| `zianmobs.admin.stats` | OP 2 (o `zianmobs.admin` en `true`) | `/zianmobs stats …`: reinicio de temporada, ver jugadores y hologramas del ranking. |
| `zianmobs.admin.storage` | OP 3 | A partir de Mobs 0.4.1: `/zianstorage mobs status` y `retention`. Ningún comodín lo concede: hay que darlo exacto. |
| `zianmobs.top` | Todos | `/zianmobs top` y la pantalla del ranking. |
| `zianmobs.loot` | Todos | `/zianmobs rewards` y `/zianmobs pending`. |
| `zianmobs.companions.open` | Todos | `/zianmobs companions`, `/companions`, `/ziancompanions` y `/companeros`. También renombrar y mejorar los compañeros desbloqueados. |

!!! note "Quién entra en el panel de administración"
    El panel solo lo abre quien tiene `zianmobs.admin`. Un moderador con solo `zianmobs.admin.stats` puede usar los comandos `/zianmobs stats …`, pero no llegar a la pantalla de hologramas, que está dentro del panel.

!!! note "Poder abrir ≠ tener compañeros"
    `zianmobs.companions.open` solo deja abrir el refugio. Para usar un compañero, un administrador debe desbloqueárselo con `/zianmobs companion grant` o desde el panel (Compañeros, «Permisos y accesos»).

!!! danger "No existe un permiso por compañero"
    En `companions.json` cada compañero lleva un campo `permission` con un nombre como `zianmobs.companions.cubee_fire`. **El mod no lo comprueba.** Dar o quitar ese nodo en LuckPerms no cambia nada: el acceso depende únicamente de `/zianmobs companion grant` y `revoke`.

## Nodos que añade en Youer

En Youer (NeoForge con Bukkit), el comando raíz también pasa por el sistema de permisos de Bukkit. Al arrancar el servidor, Zian Mobs registra estos nodos con valor por defecto **verdadero** para todos:

| Nodo | Para qué |
|---|---|
| `minecraft.command.zianmobs` | Dejar escribir `/zianmobs` (las subórdenes de administración siguen protegidas por los nodos de arriba). |
| `minecraft.command.companions` | Dejar escribir `/companions`. |
| `minecraft.command.ziancompanions` | Dejar escribir `/ziancompanions`. |
| `minecraft.command.companeros` | Dejar escribir `/companeros`. |

Estos nodos nunca dan permisos de administración. Si en LuckPerms los pones en `false` para un grupo, ese grupo no podrá usar el comando.

!!! note "`/zianstorage` en Youer"
    A partir de Mobs 0.4.1, el mod abre también la raíz `/zianstorage` en Youer y la rama `mobs` comprueba `zianmobs.admin.storage` (sin LuckPerms, OP 3). Ya no hace falta dar `minecraft.command.zianstorage` a mano.

!!! tip "Si tu servidor bloquea comandos por defecto"
    Algunos servidores deniegan todos los `minecraft.command.*`. En ese caso pon esos cuatro nodos en `true` para el grupo `default`, como en el ejemplo de abajo.

## Ejemplo para un servidor típico

Tres grupos: `default` (jugadores), `moderador` y `admin`.

```text
# Jugadores: ranking, recompensas y compañeros (ya son públicos; esto lo deja explícito)
lp group default permission set zianmobs.top true
lp group default permission set zianmobs.loot true
lp group default permission set zianmobs.companions.open true
lp group default permission set minecraft.command.zianmobs true
lp group default permission set minecraft.command.companions true
lp group default permission set minecraft.command.ziancompanions true
lp group default permission set minecraft.command.companeros true

# Moderadores: dar y quitar compañeros, y cuidar el ranking
lp group moderador permission set zianmobs.admin.companions true
lp group moderador permission set zianmobs.admin.stats true

# Administradores: todo (el panel, zonas, loot y lo anterior)
lp group admin permission set zianmobs.admin true
lp group admin permission set zianmobs.admin.storage true
```

Para quitarle algo a un grupo, pon el nodo en `false`. Por ejemplo, para que los jugadores no vean el ranking:

```text
lp group default permission set zianmobs.top false
```
