# Zian Manager

Zian Manager reúne los servicios de dungeon y de servidor que necesita una comunidad: **cofres de recompensa personales** (cada jugador tiene su propio sorteo y su propia espera), **bóvedas vanilla reutilizables**, **NPC con diálogo, botones y comercio ilimitado**, **entradas de dungeon** con puntos de llegada seguros y **límites de tiempo diario por mundo** con temporizador en pantalla.

Además incluye **misiones por pasos entre NPC**, **apodos** con filtro de palabras, **skins propias para NPC** y un **modo streamer** para Twitch (premios por ver los directos). Todo se maneja desde un panel dentro del juego: `/zianmanager`.

!!! note "El combate está en Zian Mobs"
    Las zonas de dungeon, los mobs, los jefes, las oleadas y las recompensas de combate se configuran ahora en **Zian Mobs**. Zian Manager conserva sus definiciones antiguas para que puedas importarlas desde Zian Mobs (haz antes una copia de seguridad del mundo). Los recibos de entrega pendientes no se trasladan.

## Requisitos

| Requisito | Versión | Obligatorio |
|---|---|---|
| Minecraft | 1.21.1 | Sí |
| Java | 21 | Sí |
| NeoForge | 21.1.252 o superior | Sí |
| Zian Core (`ziancore`) | 1.0.0 o superior | Sí |
| Lootr (`lootr`) | cualquiera | No |
| LuckPerms | cualquiera (mod de NeoForge o plugin de Youer) | No (recomendado para repartir permisos) |

- Todas las dependencias están marcadas como «ambos lados»: instala el mismo archivo de Zian Manager y Zian Core **en el servidor y en cada cliente**.
- Cobblemon **no** hace falta para Zian Manager.
- Si instalas Lootr, los cofres de Zian Manager quedan fuera de su conversión de cofres.
- El código de esta guía corresponde a la versión **0.3.0**.

!!! warning "Pendiente"
    Los apodos, las misiones, las skins propias, el modo streamer y el almacenamiento SQLite están en el código de la versión 0.3.0, pero el registro de cambios publicado de esa versión solo habla de cofres, bóvedas, NPC, entradas y tiempos. Falta confirmar desde qué versión publicada llegan.

## Instalación

1. Copia en la carpeta `mods` del servidor el archivo de Zian Manager y el de Zian Core.
2. Copia los mismos dos archivos en la carpeta `mods` de cada jugador (modpack o instalación manual).
3. Si actualizas desde una versión anterior: detén el servidor, haz copia del mundo y de la carpeta `config`, **sustituye** el archivo antiguo (no dejes los dos) y vuelve a arrancar.
4. Arranca el servidor una vez. En el registro debe aparecer `Zian Manager ready` y, uno por uno, los avisos de apodos, misiones, skins y streamer listos.
5. Entra con un operador y escribe `/zianmanager`. Se abre el panel de administración.
6. Reparte los permisos con LuckPerms: consulta [Permisos](permissions.md).

!!! warning "Si Zian Manager no arranca"
    Si un archivo de datos está dañado, el mod **no lo borra ni lo repara**: lo conserva, apaga esa parte y avisa en el registro. Los operadores conectados reciben un aviso en rojo en el chat (por ejemplo «Zian Manager no pudo arrancar y está desactivado»). Mira el registro y arregla o restaura el archivo indicado.

## Qué archivos se crean

Las rutas son relativas a la carpeta del servidor. `<mundo>` es la carpeta del mundo.

| Archivo o carpeta | Cuándo se crea |
|---|---|
| `config/zianmanager/nick-filter.json` | Al arrancar el servidor, con la lista de palabras bloqueadas de ejemplo. |
| `config/zianmanager/messages.json` | La primera vez que el mod muestra un mensaje con prefijo. |
| `config/zianmanager/quests.json`, `quest-commands.json`, `quest-settings.json`, `streamer.json` | Al guardar el primer cambio de misiones, de la lista blanca, del máximo de misiones o del modo streamer. |
| `config/zianmanager/secrets/` | La creas tú a mano si usas el modo streamer. |
| `config/zianmanager/config-backups/` y `config-changes.jsonl` | Al cambiar loot, apodos, misiones, skins o modo streamer: copias de seguridad y registro de cambios. |
| `<mundo>/data/zianmanager/vault-cooldowns-settings.json` | Al arrancar el servidor. |
| `<mundo>/data/zianmanager/definitions.json`, `npc_trades.json`, `dungeon_entrances.json`, `dungeon-time.json` y demás | Al guardar el primer cofre, personaje, oferta, entrada o límite de tiempo. |
| `<mundo>/data/zianmanager/` (resto) | Datos de los jugadores: premios, llaves, apodos, progreso de misiones, esperas de bóvedas, tiempo usado. |

Los detalles de cada archivo están en [Configuración](config.md).

## Qué trae para los jugadores

- **Nueve cofres de recompensa** («arcas») y **cuatro llaves**, en la pestaña creativa «Zian Manager».
- Armas, martillos y herramientas con habilidades propias, en la misma pestaña.
- El NPC de diálogo (personaje con nombre, botones y, si hay, comercio y misiones).

## Siguientes pasos

- [Comandos](commands.md): todos los comandos, con quién puede usarlos.
- [Permisos](permissions.md): cómo decide el mod y ejemplos para LuckPerms.
- [Configuración](config.md): archivos y editores dentro del juego.
