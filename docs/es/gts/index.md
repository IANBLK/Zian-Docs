# Zian GTS

Zian GTS es un mercado de Pokémon (GTS) para servidores con Cobblemon. Los jugadores publican Pokémon de su equipo, buscan ofertas, compran con confirmación, retiran sus anuncios y cobran sus ventas desde una interfaz nativa. Los pagos se hacen con las monedas y los tickets de AVECOINS.

Cada compra pasa por un diario de operaciones: si el servidor se cae a mitad de una operación, el mercado se bloquea y el administrador revisa qué pasó antes de reabrirlo. Los límites del mercado (ofertas por jugador, caducidad, precios) se cambian dentro del juego.

## Requisitos

| Requisito | Versión | Obligatorio |
|---|---|---|
| Minecraft | 1.21.1 | Sí |
| NeoForge | 21.1.228 o superior | Sí |
| Java | 21 | Sí |
| Cobblemon | de 1.8.2 a 1.8.x (no 1.9) | Sí |
| Kotlin for Forge | de 5.10 a 5.x | Sí |
| [Zian Core](../core/index.md) | 1.0.0 o superior | Sí |
| AVECOINS | 2.5 y 3.0 comprobadas; otras versiones sirven si sus clases de monedero coinciden | Ver aviso |
| LuckPerms | cualquiera (mod o plugin) | Opcional, solo en el servidor |

La versión de esta guía es **Zian GTS 1.0.3**.

!!! warning "AVECOINS es opcional solo en el papel"
    El mod declara AVECOINS como opcional, pero al arrancar comprueba su monedero y, si no está o no coincide, **el mercado queda cerrado** (el servidor sigue funcionando). Instala AVECOINS si quieres que el mercado abra.

## Instalación

1. En el servidor, pon estos archivos en la carpeta `mods`: Zian GTS, Zian Core, Cobblemon, Kotlin for Forge y AVECOINS. LuckPerms es opcional.
2. Pon **los mismos archivos de mod** (Zian GTS, Zian Core, Cobblemon, Kotlin for Forge y AVECOINS) en la carpeta `mods` de cada cliente. Los dos lados deben tener la misma versión de Zian GTS.
3. Arranca el servidor y mira el registro. Con el mercado listo aparece una línea parecida a «Zian GTS V2 runtime ready».
4. Entra al juego y escribe `/gts` (o `/ZianGTS`). Debe abrirse la pantalla «Mercado GTS».

!!! tip "Antes de actualizar"
    Detén el servidor y haz copia de seguridad del mundo y de `config/`. Después sustituye el archivo viejo por el nuevo (no dejes los dos). Mira [Copias de seguridad](../copias.md).

## Dónde se crean los archivos

| Qué | Dónde | Cuándo |
|---|---|---|
| Límites del mercado | `config/ziangts/market.json` | Al arrancar el servidor, si no existe |
| Prefijo de los mensajes | `config/ziangts/messages.json` | La primera vez que el mod envía un mensaje |
| Datos del mercado, diario de operaciones, historial y recuperación | `<mundo>/ziangts-v2/` | Al arrancar el servidor |

En `<mundo>/ziangts-v2/` hay, entre otros, `market-v2.state` (ofertas y ganancias), `transactions-v2.wal` (diario de operaciones), `history-v2.wal` (historial), `reconciliation-v1.log` y la carpeta `recovery/`. **No borres ni edites** estos archivos para «arreglar» un error: usa los comandos de recuperación de la página [Comandos](commands.md).

## Qué ve el jugador

Al abrir `/gts` el jugador ve las pestañas **Mercado**, **Mis anuncios**, **Publicar**, **Ganancias** e **Historial**. Puede buscar por especie o vendedor, filtrar (Shiny, Alpha, Legendarios…), ordenar (más recientes, precio, nivel…), ver los detalles de cada Pokémon y confirmar cada compra o retirada. Los anuncios caducados dejan de verse en el mercado público, pero su dueño los puede retirar.

![Mercado GTS con la lista de ofertas de Pokémon](../assets/capturas/gts-mercado.png){ loading=lazy }
![Pantalla Publicar Pokémon con moneda y precio de venta](../assets/capturas/gts-publicar.png){ loading=lazy }

## Siguientes páginas

- [Comandos](commands.md): comandos de jugador y de administración.
- [Permisos](permissions.md): nodos de LuckPerms y valores por defecto.
- [Configuración](config.md): `market.json`, mensajes y el editor del juego.
