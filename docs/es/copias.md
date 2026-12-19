# Copias de seguridad

Los mods Zian guardan dinero, Pokémon, recompensas y progreso de jugadores. Una copia bien hecha te salva de un fallo de disco, de una actualización mala o de un error de configuración.

## Reglas básicas

1. **Detén el servidor** antes de copiar o de actualizar. Algunos mods mantienen diarios y bloqueos abiertos mientras funcionan (el GTS, por ejemplo), y una copia hecha en marcha puede quedar a medias.
2. **Copia el mundo y `config/` juntos**, de la misma fecha. Los datos y la configuración van a la par. Al restaurar, devuelve todo junto, con los mismos mods.
3. **No borres ni edites** diarios (`.wal`), recibos, archivos de la carpeta `recovery` ni bases de datos para «arreglar» un error. Si hay una operación dudosa, usa los comandos de recuperación del mod (por ejemplo, [los de GTS](gts/commands.md)).
4. **Guarda una copia fuera del servidor** y comprueba de vez en cuando que se puede restaurar.

## Qué carpetas copiar

Lo más sencillo y seguro es copiar **la carpeta del mundo entera** y **la carpeta `config/` entera**. Esta tabla dice dónde guarda cada mod lo suyo, por si quieres copias más pequeñas.

### Configuración (`config/`)

| Mod | Qué hay | Dónde |
|---|---|---|
| Zian GTS | Límites del mercado y prefijo | `config/ziangts/` (`market.json`, `market.json.bak`, `messages.json`) |
| Zian GUI | Menús y prefijo | `config/zian_gui/menus/` (los `.json` y sus `.bak`) y `config/ziangui/` |
| Zian Manager | Configuración y prefijo | `config/zianmanager/` |
| Zian Mobs | Prefijo de los mensajes | `config/zianmobs/` |
| Zian RCT | Configuración, recompensas y prefijo | `config/zianrct.json`, `config/zianrct-rewards.json` y `config/zianrct/` |
| Zian Utilities | Configuración de cada función y prefijo | `config/zianutilities-*.json` (breeding, raids, pase, calendario, tragaperras, riding…) y `config/zianutilities/` |
| Zian Core | Nada | No tiene configuración |

!!! warning "Guarda `config/zianmanager/` en privado"
    Esa carpeta tiene una subcarpeta `secrets`. No la compartas ni la subas a un repositorio público.

### Datos del mundo (`<mundo>/`)

La carpeta del mundo es la que indica `level-name` en `server.properties` (por defecto, `world`).

| Mod | Dónde guarda sus datos |
|---|---|
| Zian GTS | `<mundo>/ziangts-v2/` (ofertas, diario de operaciones, historial, reconciliación y `recovery/`) |
| Zian GUI | Ninguno (todo está en `config/`) |
| Zian Manager | `<mundo>/data/zianmanager/` |
| Zian Mobs | `<mundo>/data/zianmobs/` (aquí también está su `config.json`) |
| Zian RCT | `<mundo>/data/zianrct-*.json` (recompensas, referencias y pruebas legendarias) |
| Zian Utilities | `<mundo>/data/zianutilities/` y `<mundo>/data/zianutilities-references.json` |
| Zian Core y almacenamiento SQLite | `<mundo>/zian-storage/` (solo si algún mod usa el modo SQLite) |

Además, los datos de los jugadores (equipo y PC de Cobblemon, inventarios) están dentro de la carpeta del mundo, y AVECOINS guarda su cartera por su cuenta (mira la documentación de AVECOINS). Por eso **la copia del mundo entero es lo que importa**.

## Bases de datos de Zian Core (SQLite)

Si algún mod usa el modo SQLite, hay una carpeta `<mundo>/zian-storage/` con:

- `storage.properties`: qué mods usan SQLite y sus plazos de limpieza.
- Un archivo `<mod>.db` por cada mod: `gts.db`, `manager.db`, `mobs.db`, `rct.db`, `utilities.db`.

Para copiarlas:

1. Detén el servidor.
2. Copia la carpeta **`zian-storage` entera** (el `storage.properties` y todos los `.db` juntos).
3. No copies a medias ni mezcles un `.db` de una fecha con el `storage.properties` de otra.

Si ves un archivo `<mod>.maintenance`, hubo un mantenimiento sin terminar. No lo borres; revísalo antes de arrancar.

Con el servidor parado no hace falta cerrar nada más. Nunca edites ni borres un `.db` con el servidor en marcha.

## Las copias `.bak` no sustituyen a una copia de seguridad

Los editores del juego guardan **una** copia anterior junto al archivo (`market.json.bak`, `principal.json.bak`…). Sirven para deshacer el último cambio, no para recuperar un servidor. Se sobrescriben en cada guardado.

## Antes de actualizar un mod

1. Detén el servidor y copia mundo + `config/` + carpeta `mods`.
2. Sustituye el archivo del mod. No dejes dos versiones.
3. Actualiza los clientes y arranca.
4. Si algo sale mal, restaura **todo** (mundo, configuración y mods) de la misma copia. No cambies a mano los números de versión de los archivos de datos para forzar una migración.

Más detalles de instalación en [Instalación](instalacion.md).
