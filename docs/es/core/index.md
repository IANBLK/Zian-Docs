# Zian Core

Zian Core es una **librería común** de los mods Zian. No añade bloques, objetos, comandos ni permisos: no hay nada que configurar. Su trabajo es llevar **una sola copia del controlador de SQLite** (`sqlite-jdbc`, de Xerial) para que no la repita cada mod. Así cada mod Zian pesa menos y el servidor carga un solo controlador.

## Novedades de la versión 1.0.0

- Primera versión publicada. Un solo controlador SQLite (`sqlite-jdbc` 3.53.4.0) compartido por los mods Zian.
- Solo lleva las librerías nativas de Windows, Linux, Linux-Musl y macOS: unos 5 MB en vez de 11,7 MB.
- Es un recurso privado, no un módulo de Java, así que convive con el controlador SQLite que Bukkit trae en Youer.

## Qué mods la necesitan

Estos cinco mods declaran Zian Core como **obligatorio** (versión 1.0.0 o superior):

| Mod | Obligatorio |
|---|---|
| [Zian GTS](../gts/index.md) | Sí |
| [Zian Manager](../manager/index.md) | Sí |
| [Zian Mobs](../mobs/index.md) | Sí |
| [Zian RCT](../rct/index.md) | Sí |
| [Zian Utilities](../utilities/index.md) | Sí |

[Zian GUI](../gui/index.md) **no** la necesita.

Si falta Zian Core, el servidor no arranca el mod que la pide (NeoForge muestra el error de dependencia). Si en algún momento falta ya con el modo SQLite activado, el almacenamiento se bloquea con el aviso «Zian Core (ziancore) is missing; SQLite storage unavailable, writes blocked» en vez de escribir en otro sitio.

## Requisitos

| Requisito | Versión |
|---|---|
| Minecraft | 1.21.1 |
| NeoForge | 21.1.267 o superior (hasta 21.1.x, no 21.2) |
| Java | 21 |
| Versión de Zian Core de esta guía | 1.0.0 (probada con NeoForge 21.1.268) |

Funciona en NeoForge puro y en Youer. No depende de ningún plugin. Convive con el controlador SQLite que Bukkit ya trae en Youer.

## Instalación

1. Copia Zian Core en la carpeta `mods` del **servidor**.
2. Copia el **mismo archivo** en la carpeta `mods` de **cada cliente** (el mod declara que va en los dos lados). En un mundo de un solo jugador, el servidor local también usa la base de datos.
3. Actualiza Zian Core a la vez que los demás mods Zian. Cada mod indica en su ficha qué versiones de Zian Core acepta.
4. Arranca y mira el registro: debe aparecer «[ZianCore] loaded, version 1.0.0».

## Dónde guarda las bases de datos

Zian Core **no crea archivos por sí mismo** y no tiene configuración. El almacenamiento SQLite es una función opcional de cada mod (GTS, Manager, RCT, Utilities y Mobs) que usa el controlador de Zian Core. Mientras no lo actives, cada mod guarda sus datos en archivos normales, como siempre.

Cuando un mod usa SQLite, esto es lo que aparece dentro de la carpeta del mundo:

| Archivo | Qué es |
|---|---|
| `<mundo>/zian-storage/storage.properties` | Marca qué mods usan SQLite. Una línea por mod, por ejemplo `gts=sqlite-v1`, más los plazos de limpieza (`history-days`, `inactive-days`, `compress-cold-data`; para un mod concreto se escriben con su nombre delante, como `gts.history-days`). |
| `<mundo>/zian-storage/gts.db` | Base de datos de GTS. |
| `<mundo>/zian-storage/manager.db` | Base de datos de Manager. |
| `<mundo>/zian-storage/mobs.db` | Base de datos de Mobs. |
| `<mundo>/zian-storage/rct.db` | Base de datos de RCT. |
| `<mundo>/zian-storage/utilities.db` | Base de datos de Utilities. |

**No se juntan las bases de datos:** cada mod tiene su archivo y sus datos. Así un fallo o un bloqueo en un mod no toca el dinero, los Pokémon ni los premios de los demás. Los archivos `<mod>.maintenance` indican una tarea de mantenimiento a medias: no los borres a mano.

!!! warning "Nunca edites una base de datos con el servidor en marcha"
    Para las copias de seguridad, detén el servidor y copia la carpeta `zian-storage` entera. Mira [Copias de seguridad](../copias.md).

!!! warning "Pendiente"
    Falta documentar el procedimiento para activar el modo SQLite en un servidor ya existente (la migración se hace con el servidor parado). No lo actives sin consultarlo y sin una copia completa del mundo.

## El comando `/zianstorage`

Zian Core no registra comandos. El comando `/zianstorage` lo registran **GTS, Manager, Mobs, RCT y Utilities** (Mobs, a partir de la 0.4.1). Cada mod lo usa con su propio nombre detrás:

```text
/zianstorage gts status
/zianstorage manager status
/zianstorage mobs status
/zianstorage rct status
/zianstorage utilities status
```

`status` dice si ese mod usa archivos normales (`mode=legacy`) o SQLite (`mode=sqlite`). Con SQLite activo, `retention <díasHistorial> <díasInactivo>` guarda los plazos de limpieza. Los permisos de cada mod están en su página de Permisos; en GTS, por ejemplo, es [`ziangts.admin.storage`](../gts/permissions.md).

A partir de GTS 1.1.1, Manager 0.4.1, Mobs 0.4.1, RCT 0.3.1 y Utilities 0.2.2, la raíz `/zianstorage` ya no exige OP 3 por sí misma: solo la ve quien puede usar al menos una rama. Un jugador sin permiso no ve el comando. Cada rama comprueba su propio permiso.

!!! note "Los otros mods"
    El permiso de `/zianstorage` de Manager, Mobs, RCT y Utilities depende de cada mod. Míralo en su página de Permisos.
