# Preguntas frecuentes

## No veo el comando de un mod, o me dice que no existe

Prueba por orden:

1. **¿Está el mod en el servidor?** Mira el registro del arranque. Si falta una dependencia, el mod no carga. Dependencias en [Instalación](instalacion.md).
2. **¿Es un administrador sin OP?** En Youer, un comando raíz sin permiso de Bukkit es solo para OP. Los mods Zian lo abren para todos (`minecraft.command.ziangts`, `minecraft.command.ZianGui`…). `/zianstorage` también, pero solo a partir de GTS 1.1.1, Manager 0.4.1, Mobs 0.4.1, RCT 0.3.1 y Utilities 0.2.2. Mira [Permisos en Youer](permisos.md).
3. **¿Alguien puso un `false`?** Un `false` en LuckPerms sobre el nodo del comando o sobre un `minecraft.command.<comando>` lo oculta. Para GTS, un `ziangts.use false` también.
4. **¿Es un atajo?** `/gts` solo existe si ningún otro mod tiene ese comando, y `/zgui` igual. Usa `/ZianGTS` y `/ZianGui`.
5. **¿Hay un plugin que bloquea comandos?** Un plugin de lista blanca de comandos puede ocultar los comandos públicos. Permite sus raíces y deja restringida la administración.

## Puse un permiso en LuckPerms y no hace efecto

- **Zian GUI:** `zian.gui.edit` y `zian.gui.reload` **no se dan con LuckPerms**: hace falta ser OP de nivel 4. LuckPerms solo puede quitarlos.
- **Manager y Mobs:** en sus nodos de administración, un `true` que viene de un comodín (`*`, `zianmanager.*`, `zianmobs.*`) no cuenta. Pon el nodo exacto (`zianmanager.admin`, `zianmobs.admin`).
- **GTS:** si el grupo tiene `ziangts.use false`, se deniega todo, también la administración.
- **`/zianstorage`:** a partir de GTS 1.1.1, Manager 0.4.1, Mobs 0.4.1, RCT 0.3.1 y Utilities 0.2.2, el mod abre la raíz en Youer y cada rama comprueba su permiso: ya no hace falta dar `minecraft.command.zianstorage` a mano. Un comodín de LuckPerms no concede los nodos de administración de `/zianstorage` (GTS, Mobs, Utilities y Manager): pon el nodo exacto. Un `false` sí lo quita.
- **LuckPerms no responde:** si está instalado pero no puede dar respuesta, los mods deniegan. Mira el registro.
- **Grupo equivocado:** comprueba con `lp user <jugador> permission check <nodo>` que el nodo le llega y qué grupo se lo da.

## Las incursiones (raids) de Utilities no funcionan o el servidor falla al cargar Raid Dens

Zian Utilities **exige Cobblemon Raid Dens 0.14.10 o posterior** y **Cloth Config**. Las versiones 0.14.8 y 0.14.9 están rotas. Raid Dens necesita además **Cloth Config**; sin él, Raid Dens no funciona. Mira [Instalación](instalacion.md).

## ¿Cómo recargo la configuración sin reiniciar?

| Mod | Cómo |
|---|---|
| Zian GTS | `/ZianGTS admin reload` (relee `market.json`). Si el archivo no es válido, no cambia nada y te dice el motivo. |
| Zian GUI | `/ZianGui reload` (relee todos los menús). Si falla un archivo, se conserva lo anterior. |
| Zian Manager | No hay recarga general: se lee al arrancar. Solo `/zianmanager vaults reload` (bóvedas); `messages.json` se relee solo. |
| Zian Mobs | `/zianmobs reload` (relee `config.json`; se niega con encuentros activos). |
| Zian RCT | `/zianrct reload` (`zianrct.json`) y `/zianrct reward reload` (`zianrct-rewards.json`). |
| Zian Utilities | Un comando por módulo: `/ZianUtilities pase admin recargar`, `raid reload`, `raid semanal recargar`, `breeding-admin reload` y `vuelo recargar`. |

Detalles en «Cuándo se lee» de la página **Configuración** de cada mod.

Los editores del juego aplican los cambios al guardar, sin recargar.

## ¿Dónde se edita el botín (loot) y las recompensas?

No se hace a mano en los archivos del mundo. Los mods con botín o recompensas (Manager, Mobs, RCT y Utilities) tienen **editores dentro del juego**, solo para administradores. Manager, RCT y Utilities guardan copia de seguridad en cada cambio; **Mobs no** (copia tú `<mundo>/data/zianmobs/` antes de cambios grandes). La sección de editores de la página **Configuración** de cada mod («Editores dentro del juego», o «Editor de … (dentro del juego)» en Utilities) explica cómo abrirlos, quién puede y qué se edita:

- [Manager](manager/config.md)
- [Mobs](mobs/config.md)
- [RCT](rct/config.md)
- [Utilities](utilities/config.md)

## El mercado GTS está bloqueado o dice «no disponible»

1. Escribe `/ZianGTS status`. Dice si está listo y el motivo si no lo está.
2. Si hay operaciones sin revisar, `/ZianGTS recovery` las lista. Comprueba cada una (cobro, equipo y PC del comprador, oferta en el mercado) y, solo entonces, `/ZianGTS recovery resolve <operación> confirm`. Después **reinicia el servidor**.
3. Si el motivo habla de AVECOINS, comprueba que está instalado y que su versión es compatible.
4. Si habla de `market.json`, lee la pregunta siguiente.

Los detalles están en [Comandos de GTS](gts/commands.md).

## Edité `market.json` y el mercado no abre

Con un valor fuera de rango (o JSON roto) **al arrancar**, el mercado no abre. Corrige el archivo o bórralo para volver a los valores por defecto, y reinicia. Si lo editas con el servidor en marcha, usa `/ZianGTS admin reload`: si es inválido, no cambia nada y te explica el error. Rangos en [Configuración de GTS](gts/config.md).

## Los menús de Zian GUI no cargan, o un botón sale bloqueado

- **«Menú inexistente o configuración inválida.»:** algún archivo de `config/zian_gui/menus/` falla (un solo archivo roto desactiva todos al arrancar), o no hay un menú con `id` `principal`. Los administradores con OP 4 ven el motivo al conectarse. Corrige el archivo y ejecuta `/ZianGui reload`.
- **Botón bloqueado:** al jugador le falta alguno de los permisos del botón. Al pasar el ratón se lee el requisito. Todos los permisos de la lista deben cumplirse.
- **«Este destino no está disponible»:** el comando del botón no existe en el servidor. El menú de ejemplo enlaza comandos de otros mods o plugins (`spawn`, `enderchest`, `fly`…). Quita o cambia esos botones con `/ZianGui edit`.
- **«Instala la misma versión de Zian GUI en el cliente.»:** al cliente le falta el mod o tiene otra versión.

## ¿Cómo cambio el nombre «Rassvet» que sale delante de los mensajes?

Cada mod tiene su archivo `messages.json` con una clave `prefix` (hasta 32 caracteres), por ejemplo `config/ziangts/messages.json` o `config/ziangui/messages.json`. Cámbialo por el nombre de tu servidor en cada mod. Se relee solo, como mucho cada 5 segundos, sin reiniciar. Rutas en cada página de **Configuración**.

## ¿Qué es `/zianstorage` y el modo SQLite?

Es una función **opcional** que guarda los datos de GTS, Manager, RCT, Utilities y Mobs en bases de datos SQLite en lugar de en archivos sueltos. Por defecto no está activa: `/zianstorage <mod> status` responde `mode=legacy`. El controlador lo pone [Zian Core](core/index.md). No actives ni toques nada de esto sin una copia completa ([Copias de seguridad](copias.md)).

## ¿Qué copio antes de actualizar?

El mundo entero y `config/`, con el servidor parado. Lista completa en [Copias de seguridad](copias.md).
