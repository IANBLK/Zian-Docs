# Guía de los mods Zian

Los mods Zian son **siete mods para NeoForge 1.21.1** pensados para servidores **Youer** (NeoForge + Bukkit) con **Cobblemon**. Esta guía es para quien administra el servidor: explica cómo instalarlos, qué comandos y permisos tiene cada uno y qué se puede configurar sin leer código.

## Los siete mods

| Mod | Qué hace | Guía |
|---|---|---|
| **Zian Core** | Librería común: lleva una sola copia del controlador de SQLite para todos los demás. No tiene comandos ni permisos. | [Zian Core](core/index.md) |
| **Zian GTS** | Mercado de Pokémon (GTS) seguro y persistente, con interfaz nativa, pagos con AVECOINS, historial y recuperación de operaciones. | [Zian GTS](gts/index.md) |
| **Zian GUI** | Menús nativos configurables con botones, iconos y permisos que lanzan comandos del servidor. | [Zian GUI](gui/index.md) |
| **Zian Manager** | Cofres de botín personales, vaults vanilla reutilizables, NPC de diálogo con intercambios ilimitados, puntos de llegada seguros y hora del mundo configurable. | [Zian Manager](manager/index.md) |
| **Zian Mobs** | Compañeros animados con mejoras permanentes, NPC de combate, oleadas, recompensas personales duraderas y equipamiento de fantasía configurado en el juego. | [Zian Mobs](mobs/index.md) |
| **Zian RCT** | Entrenadores, progresión, medallas y recompensas duraderas, sobre RCTAPI. | [Zian RCT](rct/index.md) |
| **Zian Utilities** | Control de generaciones de Cobblemon, crianza con el equipo, misiones, gachas, equipamiento temático, un encantamiento de minado 3x3 solo por comando, y más (pase de batalla, incursiones, tragaperras). | [Zian Utilities](utilities/index.md) |

## Por dónde empezar

1. [Instalación](instalacion.md): en qué orden y en qué lado (servidor o cliente) va cada mod, y el aviso sobre Raid Dens 0.14.10 y Cloth Config.
2. [Permisos en Youer](permisos.md): cómo decide cada mod quién puede qué, con LuckPerms y con OP.
3. [Copias de seguridad](copias.md): qué carpetas hay que copiar.
4. [Preguntas frecuentes](faq.md): las dudas más comunes de administración.

## Descargas y código

- Los mods se descargan en **CurseForge**. Busca el nombre del mod, por ejemplo «Zian GTS». Zian Core está en <https://www.curseforge.com/minecraft/mc-mods/zian-core>.
- Versiones publicadas que describe esta guía: Zian Core 1.0.0, GTS 1.1.0, GUI 0.2.0, Manager 0.4.0, Mobs 0.4.0, RCT 0.3.0 y Utilities 0.2.1, probadas con NeoForge 21.1.268, Cobblemon 1.8.4, Kotlin for Forge 5.13, GeckoLib 4.9.6 y Architectury 13.0.12. Mira [Instalación](instalacion.md).
- Lo nuevo de `/zianstorage` llega con GTS 1.1.1, Manager 0.4.1, Mobs 0.4.1, RCT 0.3.1 y Utilities 0.2.2 (en preparación, aún no publicadas). Conviene actualizar los cinco mods a la vez.
- El código es **libre (licencia MIT)** y está en GitHub, un repositorio por mod:
  [Zian-Core](https://github.com/IANBLK/Zian-Core) · [Zian-GTS](https://github.com/IANBLK/Zian-GTS) · [Zian-GUI](https://github.com/IANBLK/Zian-GUI) · [Zian-Manager](https://github.com/IANBLK/Zian-Manager) · [Zian-Mobs](https://github.com/IANBLK/Zian-Mobs) · [Zian-RCT](https://github.com/IANBLK/Zian-RCT) · [Zian-Utilities](https://github.com/IANBLK/Zian-Utilities).
- Si encuentras un fallo, abre una incidencia en el repositorio del mod. No subas contraseñas, tokens, bases de datos de jugadores ni copias privadas del mundo.

!!! note "Arte de terceros"
    La licencia MIT cubre el código. Manager, Mobs, RCT y Utilities llevan además arte (skins, modelos) con permisos propios. Cada mod incluye un archivo de avisos con el detalle.

![Menú principal de Zian GUI en el juego](assets/capturas/gui-principal.png){ loading=lazy }
