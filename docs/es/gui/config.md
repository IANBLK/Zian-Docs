# Configuración de Zian GUI

Zian GUI se configura con **un archivo JSON por menú** y un archivo de mensajes. No hay archivo de configuración general.

## Menús: `config/zian_gui/menus/*.json`

- **Ruta:** `config/zian_gui/menus/` (cada menú es un archivo `.json`; el nombre del archivo da igual, lo que cuenta es el campo `id`).
- **Cuándo se lee:** al arrancar el servidor y con `/ZianGui reload`. Guardar desde el editor del juego también lo aplica al momento.
- **Límites:** hasta **16 menús**, hasta **24 botones** por menú y hasta **64 KiB** por archivo. Tiene que existir un menú con `id` `principal`.
- **Todo o nada:** si **un solo** archivo no es válido, no se aplica ninguno. En `/ZianGui reload` se conserva lo que había y el comando dice qué archivo falla. Al **arrancar**, los menús quedan desactivados y los jugadores ven «Menú inexistente o configuración inválida.». Los administradores con OP 4 reciben el aviso «Los menús de Zian GUI no cargaron y están desactivados» al conectarse.

!!! tip "Los archivos `.bak` no cuentan"
    Solo se leen los archivos que acaban en `.json`. Las copias `principal.json.bak` se ignoran.

### Campos de un menú

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `formatVersion` | número | `1` | Opcional. Versión del formato; si es mayor que la que entiende tu versión, el archivo se rechaza. |
| `id` | texto (`a-z`, `0-9`, `_`; 1 a 32) | obligatorio | Identificador del menú. Es lo que se escribe en `/ZianGui open <menú>`. Único entre menús. |
| `title` | texto (hasta 64) | obligatorio | Título que ve el jugador. No puede estar vacío. |
| `permission` | texto (`a-z A-Z 0-9 _ . -`; hasta 128) | obligatorio | Permiso que hace falta para abrir este menú. |
| `buttons` | lista (hasta 24) | obligatorio | Los botones, en orden de lectura: de izquierda a derecha y de arriba abajo. |

### Campos de un botón

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `id` | texto (`a-z`, `0-9`, `_`; 1 a 32) | obligatorio | Identificador del botón. Único dentro del menú. |
| `name` | texto (hasta 64) | obligatorio | Nombre que ve el jugador. |
| `icon` | texto `espacio:nombre` (hasta 128) | obligatorio | Objeto que se dibuja como icono, por ejemplo `minecraft:compass` o `cobblemon:pc`. |
| `permissions` | lista de textos (hasta 8) | obligatorio (puede ser `[]`) | Permisos que hacen falta. Hay que tenerlos **todos**. Con `[]` no se pide ninguno. |
| `command` | texto (hasta 256) | obligatorio | Comando que se ejecuta como el jugador, **sin** `/` delante, sin saltos de línea y sin `;`. |
| `requirement` | texto (hasta 160) | vacío | Ayuda que ve el jugador al pasar el ratón sobre un botón bloqueado (rango, coste, condición). |

Cualquier campo que no esté en estas tablas se rechaza («Campo no soportado»), y también se rechazan los campos repetidos. El JSON no puede ser más profundo de 8 niveles.

### Ejemplo: el menú de ejemplo (`principal.json`)

Este es el menú que se crea si la carpeta está vacía:

```json
{
  "id": "principal",
  "title": "Menú principal",
  "permission": "zian.gui.menu.principal",
  "buttons": [
    {
      "id": "spawn", "name": "Spawn", "icon": "minecraft:compass",
      "permissions": ["eternalcore.spawn"], "command": "spawn"
    },
    {
      "id": "heal", "name": "Curar Pokémon", "icon": "minecraft:golden_apple",
      "permissions": ["cobblemon.command.healpokemon.self", "minecraft.command.healpokemon"],
      "command": "healpokemon"
    },
    {
      "id": "pc", "name": "PC", "icon": "cobblemon:pc",
      "permissions": ["cobblemon.command.pc", "minecraft.command.pc"], "command": "pc"
    },
    {
      "id": "enderchest", "name": "Ender Chest", "icon": "minecraft:ender_chest",
      "permissions": ["eternalcore.enderchest"], "command": "enderchest"
    },
    {
      "id": "fly", "name": "Fly", "icon": "minecraft:feather",
      "permissions": ["eternalcore.fly"], "command": "fly"
    },
    {
      "id": "gacha", "name": "Gachas", "icon": "minecraft:gold_ingot",
      "permissions": ["zian.gui.button.gacha", "minecraft.command.ZianUtilities"],
      "command": "ZianUtilities gacha"
    },
    {
      "id": "quests", "name": "Misiones", "icon": "minecraft:book",
      "permissions": ["zian.gui.button.quests", "minecraft.command.ZianUtilities"],
      "command": "ZianUtilities quest"
    },
    {
      "id": "gts", "name": "GTS", "icon": "minecraft:emerald",
      "permissions": ["ziangts.open", "minecraft.command.ZianGTS"], "command": "ZianGTS"
    },
    {
      "id": "medals", "name": "Medallas", "icon": "minecraft:gold_nugget",
      "permissions": ["zianrct.medals", "minecraft.command.medals"], "command": "medals"
    }
  ]
}
```

!!! note "Para un menú nuevo"
    El editor del juego **no crea menús nuevos**. Para tener otro menú (por ejemplo `viajes`), crea un archivo `.json` en esa carpeta con su propio `id`, `title`, `permission` y `buttons`, y ejecuta `/ZianGui reload`. Puedes abrirlo desde un botón con el comando `ZianGui open viajes`.

## Mensajes: `config/ziangui/messages.json`

- **Ruta:** `config/ziangui/messages.json`
- **Se crea:** la primera vez que el mod envía un mensaje con prefijo.
- **Cuándo se lee:** como máximo cada 5 segundos, y solo si el archivo ha cambiado. No hace falta reiniciar.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `prefix` | texto (hasta 32 caracteres, sin caracteres de control) | `Rassvet` | Nombre que aparece delante de los mensajes: `✦ Rassvet » mensaje`. |

```json
{
  "prefix": "Rassvet"
}
```

Si el archivo no es válido (vacío, demasiado largo o de más de 4096 bytes), el mod avisa en el registro y conserva el último prefijo que funcionó.

## Editor de botones dentro del juego

**Cómo se abre:**

- Escribe `/ZianGui edit` (edita el menú `principal`) o `/ZianGui edit <menú>`.
- O pulsa el botón **Editar** que aparece en la pantalla del menú, solo para quien pueda editar.

**Quién puede:** quien tenga `zian.gui.edit`, o sea, **OP de nivel 4** sin un `false` en LuckPerms. El servidor lo vuelve a comprobar al guardar. Mira [Permisos](permissions.md).

![Editor de Zian GUI editando un botón](../assets/capturas/gui-editor-boton.png){ loading=lazy }

**Qué se edita:** los botones de un menú. No se cambian el título ni el permiso del menú (eso es a mano, en el archivo).

| Campo del editor | Qué es |
|---|---|
| ID | Identificador del botón. Si lo dejas vacío, se genera solo a partir del nombre. |
| Nombre | Texto del botón. |
| Comando | Comando que se ejecuta como el jugador. Se quita la barra inicial si la escribes. |
| Permisos | Permisos separados por comas. Vacío si no necesitas requisitos extra. |
| Posición | Orden de lectura: izquierda, derecha, siguiente fila. Empieza en 1 y llega hasta el número de botones más uno (máximo 24). |
| Requisito | Ayuda para el jugador cuando el botón está bloqueado. Ejemplo: «Disponible desde Guardián». |
| Icono | Se toma del objeto que tengas **en la mano principal** al guardar («Icono: objeto en la mano») o se conserva el actual («Icono: conservar actual»). Para añadir un botón nuevo es obligatorio sostener un objeto. |

**Botones de la pantalla:** **Añadir** (botón nuevo), **Guardar**, **Eliminar** (pide confirmación con «¿Eliminar?») y el contador «n/24 botones».

**Cómo guarda:**

1. Valida el menú con las mismas reglas que un archivo escrito a mano.
2. Guarda una copia del archivo anterior en `<menú>.json.bak` (solo una copia: la del guardado anterior).
3. Escribe el archivo nuevo y lo aplica al momento. Se cierran las pantallas abiertas de otros jugadores y el editor se reabre con el resultado.
4. Si alguien cambió el menú (otro administrador o un archivo editado a mano) desde que abriste el editor, **no guarda** y te pide cerrar y volver a abrir el editor.

La sesión del editor caduca a los 5 minutos y hay una espera de unos 150 milisegundos entre guardados. Cada guardado queda anotado en el registro con el identificador del administrador, el menú y el botón.
