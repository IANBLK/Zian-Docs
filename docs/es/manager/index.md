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
| NeoForge | 21.1.252 o superior (probado con 21.1.268) | Sí |
| Zian Core (`ziancore`) | 1.0.0 o superior | Sí |
| Lootr (`lootr`) | cualquiera | No |
| LuckPerms | cualquiera (mod de NeoForge o plugin de Youer) | No (recomendado para repartir permisos) |

- Todas las dependencias están marcadas como «ambos lados»: instala el mismo archivo de Zian Manager y Zian Core **en el servidor y en cada cliente**.
- Cobblemon **no** hace falta para Zian Manager.
- Si instalas Lootr, los cofres de Zian Manager quedan fuera de su conversión de cofres.
- Esta guía corresponde a la versión **0.4.0** (publicada en CurseForge), probada con NeoForge 21.1.268 (Youer 1050).

## Próxima versión 0.4.1

!!! note "En preparación"
    Esta versión aún no está publicada. Lo siguiente llega con ella.

- `/zianstorage manager` pide `zianmanager.admin` y, sin LuckPerms, OP 2 (ya no hace falta OP 3). Un comodín de LuckPerms no concede ese nodo. En Youer, el mod abre la raíz `/zianstorage`.
- El editor de loot dice «1 objeto por entrega» en singular.
- Los avisos para administradores llegan a los OP y también a quien tenga `zianmanager.admin` por LuckPerms.

## Novedades de la versión 0.4.0

- **Modo streamer** con Twitch: varios canales, canjes de puntos, pesos de los premios con porcentaje (se editan con -/+), premios fijos, sorteo, aviso de directo con botón para abrirlo y vinculación de cuenta por código.
- **Misiones** por jugador: progreso, entrega de objetos en un solo paso, máximo de misiones activas y editor en la GUI.
- **Skins de NPC**: subida por archivo o enlace, PNG validados, flujo pendiente/aprobada y caché limitada en el cliente.
- **Apodos** gratuitos para los jugadores.
- El editor de botín de NPC añade copias rotativas, registro de cambios y deshacer.
- Corregidos el prefijo de equipo duplicado sobre la cabeza, los bordes de las cajas de texto con escala de GUI 3-4 y los plurales.
- Todos los textos están también en inglés.
- Zian Core es ahora obligatorio en cliente y servidor: aporta el driver SQLite y el archivo de Zian Manager pesa mucho menos.
- El protocolo cambia (manager21): actualiza servidor y clientes a la vez.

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
