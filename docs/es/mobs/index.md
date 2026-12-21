# Zian Mobs

Zian Mobs añade a tu servidor criaturas y jefes animados, zonas de combate con oleadas, recompensas personales que no se pierden y una colección de compañeros que acompañan a cada jugador. Todo se configura dentro del juego, sin tocar archivos.

- **Mobs, jefes y NPC de combate**: creas plantillas con vida, daño, armadura, tamaño, efectos y equipo.
- **Zonas y encuentros**: defines una región, el grupo de mobs, el número de oleadas (1 a 16) y un jefe final opcional.
- **Recompensas personales**: tablas de loot con pesos que se entregan a cada jugador, con diario de entregas pendientes.
- **Compañeros**: 29 compañeros que un administrador desbloquea, que el jugador invoca, mejora y renombra.
- **Ranking (Top)** con hologramas, temporadas y estadísticas por jugador.

!!! note "Nada se activa solo"
    El mod no genera encuentros ni apariciones naturales por su cuenta. Hasta que crees y actives una zona, no ocurre nada.

## Requisitos

| Requisito | Versión | Obligatorio | Dónde |
|---|---|---|---|
| Minecraft | 1.21.1 | Sí | Cliente y servidor |
| NeoForge | 21.1.259 o superior (probado con 21.1.268) | Sí | Cliente y servidor |
| Java | 21 | Sí | Cliente y servidor |
| GeckoLib | 4.9.3 o superior de la serie 4 (no la 5); probado con 4.9.6 | Sí | Cliente y servidor |
| Zian Core (`ziancore`) | 1.0.0 o superior | Sí | Cliente y servidor |
| LuckPerms | Cualquiera que funcione en tu servidor | No | Servidor |
| Zian Manager | 0.3.0 | No, solo para importar el combate antiguo | Servidor |

!!! warning "Pendiente"
    No consta en el código una versión mínima de LuckPerms ni de Youer. El mod detecta LuckPerms tanto como mod como plugin de Bukkit.

La versión que describe esta guía es la **0.4.0**. Cobblemon, MythicMobs y ModelEngine no hacen falta.

## Próxima versión 0.4.1

!!! note "En preparación"
    Esta versión aún no está publicada. Lo siguiente llega con ella.

- Mobs tiene `/zianstorage mobs status` y `/zianstorage mobs retention`, con el nodo `zianmobs.admin.storage` (sin LuckPerms, OP 3). Mira [Comandos](commands.md#almacenamiento-admin).
- En Youer, el mod abre la raíz `/zianstorage` y cada rama comprueba su permiso.
- En la pantalla de compañeros, el texto de la derecha ya no pisa los botones: las líneas que no caben se omiten.

## Novedades de la versión 0.4.0

- Dos jefes nuevos, **Frostmaw** (Yeti Alfa) y **Zelvadia** (dragón con sueño, vuelo, derribo y vulnerabilidad). Se añaden a los mundos existentes sin pisar los identificadores que ya tengas, y sus ataques se editan en el juego.
- Mobs de dungeon nuevos (Súcubo y Esqueleto del Viajero Muerto) y el set de armas Anochecer.
- Hologramas del ranking con nombre, comandos para moverlos y ajustarlos, y confirmación antes de quitar el más cercano.
- Editor de criaturas y zonas más claro. Los OP reciben un aviso cuando una criatura no cabe en su zona.
- Ningún golpe de jefe supera el 80 % de la vida máxima del objetivo, y los ataques de área exigen línea de visión.
- Un marcador de siembra dañado ya no desactiva las zonas.
- El tamaño de los mobs y las estadísticas del ranking se pueden configurar.
- Todos los textos están también en inglés.
- Zian Core es obligatorio en cliente y servidor: aporta el driver SQLite y por eso el jar pesa mucho menos. Compilado para NeoForge 21.1.268 y GeckoLib 4.9.6.

!!! tip "Entorno probado"
    NeoForge 21.1.268 (Youer 1050), GeckoLib 4.9.6 y Zian Core 1.0.0. Haz copia del mundo antes de actualizar y sustituye el JAR antiguo, no conserves los dos.

## Instalación

1. Detén el servidor. Haz una copia del mundo, de la configuración y de la lista de mods.
2. Copia a la carpeta `mods` del servidor el archivo `zianmobs-0.4.0.jar` y, si no los tienes, GeckoLib y Zian Core.
3. Si actualizas, borra el archivo antiguo de Zian Mobs. No dejes dos versiones a la vez.
4. Pon **el mismo archivo** de Zian Mobs, y las mismas dependencias, en la carpeta `mods` de cada jugador. El mod añade criaturas, objetos y pantallas, así que el cliente también lo necesita.
5. Arranca el servidor y revisa el registro: no debe haber errores de Zian Mobs.
6. Entra con una cuenta con permiso de administrador y escribe `/zianmobs`. Se abre el panel de administración.

!!! tip "Jugadores con la versión equivocada"
    Si un jugador tiene otra versión del mod, el servidor puede rechazarlo al entrar. Comparte el mismo archivo con todos.

## Dónde se crean los archivos

Al primer arranque con el mundo cargado, el mod crea:

| Carpeta | Para qué |
|---|---|
| `<mundo>/data/zianmobs/` | Mobs, loot, zonas, ajustes, compañeros, estadísticas y entregas. Aquí está casi todo. |
| `config/zianmobs/messages.json` | El prefijo que se muestra delante de los mensajes del mod. Se crea la primera vez que el mod muestra un mensaje con prefijo. |

`<mundo>` es la carpeta del mundo del servidor (por defecto `world`). El detalle de cada archivo está en [Configuración](config.md).

## Siguientes páginas

- [Comandos](commands.md): todos los comandos y quién puede usarlos.
- [Permisos](permissions.md): nodos de LuckPerms y ejemplos para jugador, moderador y administrador.
- [Configuración](config.md): archivos, valores por defecto y editores dentro del juego.
