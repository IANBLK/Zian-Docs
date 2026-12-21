# Zian RCT

Zian RCT añade a tu servidor una **Liga Rassvet** completa: diez líderes y una maestra que los jugadores van derrotando en orden. Cada victoria sube su **tope de nivel**, da una **medalla** para el **Medallero** y puede pagar un **premio** (monedas de AveCoins y objetos).

Además trae dos herramientas para administradores que se manejan desde el juego:

- el **Gestor de NPC**, para colocar, mover y borrar entrenadores y ajustar sus premios;
- el **editor de entrenador propio**, para crear tus propios entrenadores con su equipo, diálogos y, si quieres, una prueba legendaria.

Todo se configura con archivos JSON y con pantallas dentro del juego. No hace falta tocar código.

## Requisitos

| Requisito | Versión | Obligatorio |
|---|---|---|
| Minecraft | 1.21.1 | Sí |
| NeoForge | 21.1 o superior (probado con 21.1.268) | Sí |
| Cobblemon | de 1.8.2 a 1.8.x (menor que 1.9.0); probado con 1.8.4 | Sí |
| RCTAPI (`rctapi`) | de 0.16.2-beta a 0.16.x (menor que 0.17.0) | Sí |
| Architectury | de 13.0.11 a 13.x (menor que 14.0.0); probado con 13.0.12 | Sí |
| Kotlin for Forge | de 5.12.0 a 5.x (menor que 6.0.0); probado con 5.13.0 | Sí |
| Zian Core (`ziancore`) | 1.0.0 o superior (obligatorio en cliente y servidor) | Sí |
| AveCoins | cualquiera (el adaptador admite las versiones 3.0 y 4.1 o posteriores) | No (necesario solo para pagar premios en monedas) |
| LuckPerms | cualquiera | No (recomendado para repartir permisos) |

!!! warning "Incompatible con el mod RCT original"
    Zian RCT **no funciona junto al mod `rctmod`** (el RCT original). Si lo tienes instalado, quítalo: Zian RCT crea sus propios entrenadores.

!!! note "Servidor y cliente"
    Todas las dependencias están marcadas como «ambos lados». Los jugadores necesitan instalar Zian RCT y sus dependencias obligatorias para entrar y para ver el Medallero y los editores.

## Próxima versión 0.3.1

!!! note "En preparación"
    Esta versión aún no está publicada. Lo siguiente llega con ella.

- Al guardar los entrenadores propios (`zianrct-custom-trainers.json`) y las opciones de entrenadores (`zianrct-trainer-options.json`) se hace antes una copia en `config/zianrct/config-backups` (se guardan las 10 últimas), igual que con las recompensas.
- `messages.capUnlocked` ya se envía: al ganar un combate que sube tu tope de nivel, recibes ese mensaje con `{cap}` = el tope nuevo.
- `/zianstorage rct` solo pide `zianrct.admin.storage` (antes, además, OP 3). En Youer, el mod abre la raíz `/zianstorage`. Los mensajes de error están traducidos.

## Novedades de la versión 0.3.0

- El diario de premios pasa a un formato por jugador. Los OP reciben un aviso cuando llega al 50 % y al 80 % de su límite.
- Si el diario de premios no puede arrancar, los combates se bloquean con seguridad en vez de arriesgar premios.
- La espera mínima de un premio repetible (`REPEAT`) es de 10 minutos al configurarla por comando o desde el Gestor de NPC.
- Nueva sección **Liga Rassvet** en `/zianrct npc` para ajustar premios sin NPC cargado, con copias de seguridad, deshacer y registro de cambios.
- Un archivo de jugador corrupto solo bloquea la edición de pruebas.
- `/zianrct reload` es de todo o nada: si algo falla, no se aplica nada.
- Todos los textos son traducibles.
- Adaptador de AveCoins tolerante con las versiones 3.0 y 4.1 o posteriores.
- Zian Core es obligatorio en cliente y servidor (aporta el driver SQLite y por eso el jar es más ligero).

!!! tip "Entorno probado"
    NeoForge 21.1.268 (Youer 1050), Cobblemon 1.8.4, Kotlin for Forge 5.13 y Architectury 13.0.12. Haz copia del mundo antes de actualizar y sustituye el JAR antiguo.

## Instalación

1. Para el servidor, copia en la carpeta `mods` el archivo de Zian RCT y los de las dependencias obligatorias de la tabla (Cobblemon, RCTAPI, Architectury, Kotlin for Forge y Zian Core).
2. Si quieres premios en monedas, añade también AveCoins.
3. Haz lo mismo en la carpeta `mods` de cada jugador (modpack o instalación manual).
4. Arranca el servidor una vez. Se crean los archivos de configuración (ver abajo).
5. Mira el registro del servidor: no debe haber errores de Zian RCT. Si `zianrct.json` es inválido, el servidor dedicado **no arranca** y el error dice qué clave falla.
6. Reparte los permisos con LuckPerms: consulta [Permisos](permissions.md).

!!! warning "Premios de ejemplo sin AveCoins"
    En el primer arranque se crean premios de ejemplo para los diez líderes pagados con la moneda `avecoins:coppercoin`. Sin AveCoins (o sin esa moneda) esos premios quedan **en revisión** hasta que los cambies. Se avisa en el registro del servidor.

## Qué archivos se crean

Todos los nombres son relativos a la carpeta del servidor.

| Archivo | Cuándo se crea |
|---|---|
| `config/zianrct.json` | Al cargar el mod (también en el cliente de un jugador). |
| `config/zianrct-rewards.json` | Al arrancar un servidor o mundo, con los premios de ejemplo. |
| `config/zianrct/messages.json` | La primera vez que el mod necesita mostrar un mensaje con prefijo. |
| `config/zianrct-trainer-options.json` | Al cambiar por primera vez el formato de batalla de un entrenador en el Gestor de NPC. |
| `config/zianrct-custom-trainers.json` | Al guardar el primer entrenador propio. |
| `config/zianrct/config-backups/` y `config/zianrct/config-changes.jsonl` | Al cambiar premios: copias de seguridad y registro de cambios. |
| Carpeta `data/` del mundo (archivos `zianrct-*`) | Medallas, premios reclamados y pruebas legendarias de los jugadores. |

Los detalles de cada archivo están en [Configuración](config.md).

## Siguientes pasos

- [Comandos](commands.md): todos los comandos y quién puede usarlos.
- [Permisos](permissions.md): cómo decide el mod y ejemplos para LuckPerms.
- [Configuración](config.md): archivos, claves y editores dentro del juego.
