# Instalación

Esta página sirve para montar un servidor con varios mods Zian. Cada mod tiene además su propia página de «Instalación» con sus detalles.

## Qué va en el servidor y qué en el cliente

- **Los siete mods Zian van en el servidor y en cada cliente**, con **la misma versión** en los dos lados. Así lo indica el README de cada mod. Con versiones distintas, la red falla (por ejemplo, Zian GUI avisa «Instala la misma versión de Zian GUI en el cliente.»).
- **LuckPerms** va **solo en el servidor** (como mod de NeoForge o como plugin de Bukkit en Youer). Es opcional.
- Las librerías obligatorias (Cobblemon, Kotlin for Forge, Architectury, GeckoLib y RCTAPI, según el mod) van **en los dos lados**.

!!! tip "Una carpeta `mods` común"
    Lo más sencillo es mantener un único paquete de mods y copiarlo igual al servidor y a los clientes, quitando solo LuckPerms del cliente.

## Orden recomendado

El juego carga los mods según sus dependencias, así que el orden de copiado no importa. Este orden sirve para que no se te olvide nada:

1. **Servidor base:** Youer con Minecraft 1.21.1 y NeoForge 21.1.267 o superior, con Java 21.
2. **Librerías comunes:** Cobblemon (1.8.2 o superior, sin llegar a 1.9) y Kotlin for Forge (lo piden GTS, RCT y Utilities).
3. **Librerías de cada mod** (solo las de los mods que instales): AVECOINS, Architectury, GeckoLib y RCTAPI. Mira la tabla de abajo.
4. **[Zian Core](core/index.md)**, que necesitan GTS, Manager, Mobs, RCT y Utilities.
5. **Los mods Zian** que quieras.
6. **LuckPerms** (opcional) en el servidor.
7. Arranca el servidor y revisa el registro: no debe haber errores de dependencias.
8. Entra con un cliente que tenga los mismos mods y prueba el comando de cada mod.

## Dependencias de cada mod

Estas versiones salen del archivo de dependencias de cada mod (`neoforge.mods.toml`). Se pide siempre Minecraft 1.21.1.

| Mod (versión de esta guía) | NeoForge | Obligatorias | Opcionales |
|---|---|---|---|
| [Zian Core](core/index.md) 1.0.0 | 21.1.267 o superior (no 21.2) | Ninguna | Ninguna |
| [Zian GTS](gts/index.md) 1.0.3 | 21.1.228 o superior | Zian Core 1.0.0+, Cobblemon [1.8.2, 1.9), Kotlin for Forge [5.10, 6) | AVECOINS (**necesario en la práctica**: sin él el mercado no abre), LuckPerms (servidor) |
| [Zian GUI](gui/index.md) 0.1.1 | 21.1.228 o superior (no 21.2) | Ninguna | Los mods o plugins a los que enlacen tus botones |
| [Zian Manager](manager/index.md) 0.3.0 | 21.1.252 o superior | Zian Core 1.0.0+ | Lootr |
| [Zian Mobs](mobs/index.md) 0.3.2 | 21.1.259 o superior | Zian Core 1.0.0+, GeckoLib [4.9.3, 5) | Ninguna |
| [Zian RCT](rct/index.md) 0.2.4 | 21.1 o superior | Zian Core 1.0.0+, Cobblemon [1.8.2, 1.9), RCTAPI [0.16.2-beta, 0.17), Architectury [13.0.11, 14), Kotlin for Forge [5.12, 6) | AVECOINS |
| [Zian Utilities](utilities/index.md) 0.1.2 | 21.1 o superior | Zian Core 1.0.0+, Cobblemon [1.8.2, 1.9), Kotlin for Forge 5.10 o superior de la rama 5 (lo pide su README; su archivo de dependencias no lo declara) | Cobblemon Raid Dens [0.14.5, 0.15), Jade 15.10 o superior |

Los corchetes son versiones **incluidas** y el paréntesis, **excluidas**: «[1.8.2, 1.9)» vale de 1.8.2 a 1.8.x, pero no 1.9.

!!! warning "Zian RCT no convive con el mod original de entrenadores"
    Zian RCT declara como **incompatible** el mod con identificador `rctmod` (Radical Cobblemon Trainers). No instales los dos.

!!! tip "Una sola versión de Kotlin for Forge"
    GTS pide Kotlin for Forge 5.10 o más y RCT pide 5.12 o más. Con una versión 5.12.x o superior de la rama 5 cumples las dos.

## Después de instalar

Cada mod crea sus archivos la primera vez que arranca. Dónde, en la página de **Instalación** de cada mod. En general:

| Mod | Archivos de configuración | Datos en el mundo |
|---|---|---|
| Zian GTS | `config/ziangts/` | `<mundo>/ziangts-v2/` |
| Zian GUI | `config/zian_gui/menus/`, `config/ziangui/` | Ninguno |
| Zian Manager | `config/zianmanager/` | `<mundo>/data/zianmanager/` |
| Zian Mobs | `config/zianmobs/messages.json` | `<mundo>/data/zianmobs/` (incluye su configuración) |
| Zian RCT | `config/zianrct.json`, `config/zianrct-rewards.json`, `config/zianrct/` | `<mundo>/data/zianrct-*` |
| Zian Utilities | `config/zianutilities-*`, `config/zianutilities/` | `<mundo>/data/zianutilities/` |

Para saber qué copiar en una copia de seguridad, mira [Copias de seguridad](copias.md). Para configurar los permisos, [Permisos en Youer](permisos.md).

## Actualizar

1. Detén el servidor y haz una copia de seguridad del mundo y de `config/` ([copias](copias.md)).
2. Sustituye el archivo del mod por el nuevo. **No dejes dos versiones del mismo mod.**
3. Actualiza también todos los clientes.
4. Arranca y revisa el registro. Actualiza Zian Core a la vez que los demás mods.
5. Para volver atrás, restaura **toda** la copia (mundo, configuración y mods de la misma fecha). Nunca cambies a mano los números de versión de los archivos de datos para forzar una migración.
