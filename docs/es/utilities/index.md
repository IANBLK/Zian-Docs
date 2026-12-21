# Zian Utilities

Zian Utilities es el mod más grande de la familia Zian. Reúne en un solo archivo las funciones de progreso y entretenimiento de un servidor Cobblemon:

- **Pase de batalla** con temporadas, misiones diarias y semanales, premios gratis y premium (compatible con Tebex) y un **Diario del entrenador** de recompensas diarias.
- **Raids** con duelos contra el jefe y una **raid semanal** rotatoria (con Cobblemon Raid Dens, obligatorio).
- **Crianza** de Pokémon con espera, ranuras y aceleración con monedas de AveCoins.
- **Gachas**, **tragaperras** y **misiones globales** de captura con recompensas.
- **Control de generaciones** de las apariciones, **límite de velocidad y estamina** de las monturas Pokémon y un encantamiento de minería 3×3.

Todo se configura con archivos JSON y, sobre todo, con **editores dentro del juego** que comprueban lo que escribes y guardan con copia de seguridad.

!!! note "Idioma"
    Los textos del juego existen en español de España (`es_es`), español de México (`es_mx`) e inglés (`en_us`).

## Próxima versión 0.2.2

!!! note "En preparación"
    Esta versión aún no está publicada. Lo siguiente llega con ella.

- Solo cambia `/zianstorage utilities`: tiene un nodo propio, `zianutilities.admin.storage` (ya no usa `zianutilities.breeding.admin`), y sus mensajes de error están traducidos. Mira [Comandos](commands.md#almacenamiento-sqlite) y [Permisos](permissions.md).
- En Youer, el mod abre la raíz `/zianstorage` y cada rama comprueba su permiso.

## Novedades de la versión 0.2.1

- Arreglos de colocación de textos: la cabecera del editor de gachas ya no pisa el botón Deshacer, «Guardar texto» cabe en su botón, la tarjeta de misiones globales y la ayuda del editor de tragaperras se ven bien.
- El rango admitido de Cobblemon Raid Dens empieza en la 0.14.10.

## Requisitos

| Pieza | Versión | ¿Obligatoria? |
|---|---|---|
| Minecraft | 1.21.1 | Sí |
| NeoForge | 21.1 o superior (compilado con 21.1.267) | Sí |
| Java | 21 | Sí |
| Zian Core | 1.0.0 o superior | Sí |
| Cobblemon | de 1.8.2 a 1.8.x (la versión probada es la 1.8.4) | Sí |
| Kotlin for Forge | 5.10 o una 5.x posterior | Sí |
| Cobblemon Raid Dens | 0.14.10 o posterior (rama 0.14) | **Obligatorio.** Las raids son las que hacen posible el PvP. Necesita Cloth Config |
| AveCoins | cualquier versión cuya cartera sea compatible (comprobada con 2.5 y 3.0) | Opcional. Hace falta para monedas y tickets (crianza acelerada, gachas, premios en monedas) |
| LuckPerms | cualquiera | Opcional. Ver [Permisos](permissions.md) |
| Zian RCT | cualquiera | Opcional. Si está, los Pokémon de premio del pase no superan el tope de nivel del jugador |
| Jade | 15.10 o superior | Opcional. Muestra datos en el cristal de raid |
| Cobblenav | cualquiera | Opcional. Aplica el filtro de generaciones a sus listas |

!!! warning "Vuelo con Pokémon"
    El control de velocidad y estamina de las monturas solo está probado con Cobblemon 1.8.4. Con otra versión puede desactivarse solo y el mod avisa en el registro del servidor.

!!! note "Sin AveCoins"
    Si AveCoins no está o su cartera no es compatible, solo se desactivan las funciones que usan monedas y el motivo queda en el registro. El resto del mod funciona.

## Instalación

El mismo archivo `.jar` y las mismas versiones de las dependencias deben estar en el **servidor y en cada cliente**. Los editores y las pantallas se dibujan en el cliente.

1. Para el servidor y haz una copia del mundo, de `config/` y de `mods/`.
2. Copia en `mods/` del servidor el `.jar` de Zian Utilities, el de Zian Core y el de Kotlin for Forge. Cobblemon debe estar ya instalado.
3. Copia también Cobblemon Raid Dens 0.14.10 o posterior y Cloth Config (obligatorios). Si quieres monedas y tickets, copia AveCoins.
4. Haz lo mismo en la carpeta `mods/` de cada jugador (o en el modpack que reparta tu servidor).
5. Arranca el servidor y mira el registro: debe aparecer `Pase listo`, `Calendario listo` y `Tragaperras lista`.
6. Entra al juego y escribe `/ZianUtilities`. Se abre el menú Zian.

!!! tip "Para actualizar"
    Para el servidor, haz copia, **sustituye** el `.jar` viejo por el nuevo (no dejes los dos) y vuelve a arrancar. No borres nunca los diarios de `world/data/zianutilities/`.

!!! warning "Control de generaciones en un mundo nuevo"
    En un mundo nuevo no hay ninguna generación activa y el mod cancela las apariciones naturales, de pesca y de PokéSnack de las especies cuya generación no esté activa. Activa las que quieras con `/ZianUtilities generation enable gen1` (hasta `gen9`) y comprueba con `/ZianUtilities generation active`. Ver [Comandos](commands.md#control-de-generaciones).

## Qué se crea al primer arranque

| Dónde | Qué |
|---|---|
| `config/zianutilities-pase.json` | Reglas del pase (apagado por defecto) |
| `config/zianutilities-pase-temporada-1.json` | Premios de ejemplo de la primera temporada (se crea al activar el pase) |
| `config/zianutilities-pase-commands.json` | Lista de comandos permitidos en premios (vacía; se crea al usar el pase) |
| `config/zianutilities-calendario.json` | Diario del entrenador con premios de ejemplo (apagado por defecto) |
| `config/zianutilities-breeding.json` | Crianza (apagada por defecto) |
| `config/zianutilities-raids.json` y `config/zianutilities-weekly-raids.json` | Raids y raid semanal (apagadas) |
| `config/zianutilities-tragaperras.json` | Un perfil de tragaperras de ejemplo |
| `config/zianutilities-riding.json` | Límites de las monturas (activos por defecto) |
| `config/zianutilities-features.properties` | Interruptores de misiones y gachas |
| `config/zianutilities/messages.json` | Prefijo de los mensajes del mod |
| `world/data/zianutilities/` | Datos de los jugadores y diarios de cada módulo. **No se editan a mano** |

El detalle de cada archivo está en [Configuración](config.md).

## Siguientes páginas

- [Comandos](commands.md): todo lo que se puede escribir, agrupado por módulo.
- [Permisos](permissions.md): cómo decide el mod quién puede qué, y ejemplos para LuckPerms.
- [Configuración](config.md): archivos, claves y editores dentro del juego.
