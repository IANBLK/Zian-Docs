# Zian GUI

Zian GUI reúne en un menú del juego los comandos que más usan tus jugadores. Cada botón tiene un nombre, un icono, un comando y los permisos que hacen falta para usarlo. Al pulsar un botón, el servidor ejecuta el comando **como si lo hubiera escrito el jugador**, así que se respetan los permisos de cada comando.

Los menús se guardan en archivos JSON y se editan dentro del juego (`/ZianGui edit`) o a mano. Los botones sin permiso aparecen bloqueados y explican qué requisito les falta. Zian GUI no trae las funciones que enlaza: los botones pueden apuntar a otros mods Zian, a plugins o a comandos vanilla.

## Novedades de la versión 0.2.0

- Los menús llevan un campo `formatVersion`. Un archivo de una versión futura se rechaza y **no se sobrescribe**.
- `zian.gui.edit` y `zian.gui.reload` exigen **OP 4**: los comodines de LuckPerms ya no los conceden.
- Quien tiene `zian.gui.reload` recibe un aviso al entrar si algún menú no cargó.
- El botón GTS del menú de ejemplo pide `ziangts.use` y el aviso de permisos públicos nombra las raíces reales.
- Todos los textos de cliente, servidor y red se pueden traducir; correcciones del editor.
- Protocolo de red 5: **actualiza servidor y clientes a la vez**.

## Requisitos

| Requisito | Versión | Obligatorio |
|---|---|---|
| Minecraft | 1.21.1 | Sí |
| NeoForge | de 21.1.228 a 21.1.x (no 21.2) | Sí |
| Java | 21 | Sí |
| LuckPerms | cualquiera (mod o plugin) | Opcional |
| Otros mods Zian y plugins | los que uses en tus botones | Opcional |

La versión de esta guía es **Zian GUI 0.2.0** (probada con NeoForge 21.1.268). Zian GUI **no** necesita Zian Core.

## Instalación

1. Copia el archivo de Zian GUI en la carpeta `mods` del **servidor**.
2. Copia **el mismo archivo** en la carpeta `mods` de **cada cliente**. Zian GUI usa mensajes de red que exigen la misma versión en los dos lados. Si un jugador no lo tiene, el servidor le avisa con «Instala la misma versión de Zian GUI en el cliente.».
3. Arranca el servidor. En el registro aparece «[ZianGUI] cargado».
4. Entra al juego y pulsa la tecla **Z** (o escribe `/ZianGui`). Debe abrirse el menú principal.

!!! tip "La tecla Z"
    Zian GUI añade al juego la tecla «Abrir Zian GUI», en el grupo «Zian GUI» de Controles. Por defecto es **Z** y cada jugador puede cambiarla. Solo funciona en el juego, sin otra pantalla abierta, y abre siempre el menú `principal`.

## Dónde se crean los archivos

| Qué | Dónde | Cuándo |
|---|---|---|
| Menús | `config/zian_gui/menus/*.json` | Al arrancar el servidor. Si la carpeta no tiene ningún `.json`, se copia un menú `principal.json` de ejemplo. Nunca se sobrescribe un menú que ya exista. |
| Copia al editar | `config/zian_gui/menus/<menú>.json.bak` | Cada vez que guardas desde el editor del juego. |
| Prefijo de los mensajes | `config/ziangui/messages.json` | La primera vez que el mod envía un mensaje. |

!!! warning "El menú de ejemplo enlaza otras cosas"
    El `principal.json` de ejemplo incluye botones que llaman a comandos de otros mods o plugins (`spawn`, `enderchest` y `fly`, que son comandos de **EternalCore** y **no vienen con Zian**; `healpokemon` y `pc`, de Cobblemon; Zian Utilities, GTS y RCT). Si no tienes esos comandos, el botón no funciona y avisa de que el destino no está disponible. Quita o cambia esos botones con el editor. El botón GTS pide `ziangts.use`.

## Qué ve el jugador

El jugador ve el título del menú y una cuadrícula de botones con icono, con paginación y adaptada a la escala de la interfaz. Los botones que no puede usar salen bloqueados; al pasar el ratón se lee el requisito. Los administradores ven además el botón **Editar**.

![Menú principal de Zian GUI con botones activos y bloqueados](../assets/capturas/gui-principal.png){ loading=lazy }
![Lista de botones en el editor de Zian GUI](../assets/capturas/gui-editor-lista.png){ loading=lazy }

## Siguientes páginas

- [Comandos](commands.md): `/ZianGui`, `/zgui`, `edit` y `reload`.
- [Permisos](permissions.md): cómo decide el mod (las reglas de administración son más estrictas que en otros mods).
- [Configuración](config.md): formato de los menús, límites y editor del juego.
