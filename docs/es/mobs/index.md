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
| NeoForge | 21.1.259 o superior | Sí | Cliente y servidor |
| Java | 21 | Sí | Cliente y servidor |
| GeckoLib | 4.9.3 o superior de la serie 4 (no la 5) | Sí | Cliente y servidor |
| Zian Core (`ziancore`) | 1.0.0 o superior | Sí | Cliente y servidor |
| LuckPerms | Cualquiera que funcione en tu servidor | No | Servidor |
| Zian Manager | 0.3.0 | No, solo para importar el combate antiguo | Servidor |

!!! warning "Pendiente"
    No consta en el código una versión mínima de LuckPerms ni de Youer. El mod detecta LuckPerms tanto como mod como plugin de Bukkit.

La versión que describe esta guía es la **0.3.2**. Cobblemon, MythicMobs y ModelEngine no hacen falta.

## Instalación

1. Detén el servidor. Haz una copia del mundo, de la configuración y de la lista de mods.
2. Copia a la carpeta `mods` del servidor el archivo `zianmobs-0.3.2.jar` y, si no los tienes, GeckoLib y Zian Core.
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
