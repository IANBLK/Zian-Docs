# Configuración de Zian Mobs

Zian Mobs **no tiene un archivo de configuración general** en la carpeta `config` del servidor. Los mobs, el loot, las zonas y los ajustes viven dentro del mundo y se editan **dentro del juego** con `/zianmobs`. Esta página explica qué archivos hay, por si necesitas copiarlos, revisarlos o recuperarlos, y después cómo funcionan los editores.

!!! tip "Lo normal es no tocar los archivos"
    Usa los editores del juego: validan todo antes de guardar. Edita archivos a mano solo con el servidor parado y con una copia hecha.

## Dónde están los archivos

`<mundo>` es la carpeta del mundo del servidor (por defecto `world`).

| Archivo | Para qué | Cuándo se lee |
|---|---|---|
| `<mundo>/data/zianmobs/config.json` | Mobs, loot y zonas. | Al arrancar y con `/zianmobs reload`. |
| `<mundo>/data/zianmobs/tuning.json` | Ataques de jefes, NPC de combate y ajustes del mundo. | Al arrancar. |
| `<mundo>/data/zianmobs/companions.json` | Ajustes de cada compañero, accesos, mejoras y estado de cada jugador. | Al arrancar. |
| `config/zianmobs/messages.json` | Prefijo de los mensajes. | Cada pocos segundos (ver abajo). |

Todos se guardan de forma atómica: el mod escribe un archivo temporal y lo sustituye, así que un corte de luz no deja un archivo a medias.

!!! warning "Si un archivo no se puede leer"
    El mod **no lo sobrescribe**. Desactiva la función afectada (zonas o compañeros), lo apunta en el registro y avisa a los operadores al entrar. Corrige el archivo (o restaura una copia) y reinicia.

## `config.json`: mobs, loot y zonas

Límites: 256 mobs, 256 tablas de loot y 128 zonas. Si lo editas a mano, `/zianmobs reload` lo revisa entero y, si algo falla, se queda con la configuración anterior. No recarga mientras haya encuentros activos o en espera.

Claves de primer nivel:

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `schema` | número | `7` | Versión del formato. No la cambies. |
| `mobs` | objeto | Ver abajo | Plantillas de criaturas, jefes y NPC, por identificador. |
| `loot` | objeto | `{}` | Tablas de recompensa personal. Ninguna por defecto. |
| `zones` | objeto | `{}` | Zonas de combate. Ninguna por defecto. |

### Cada mob (`mobs`)

| Clave | Tipo | Por defecto al crear | Qué hace |
|---|---|---|---|
| `id` | texto | — | Igual que su clave. De 1 a 32: minúsculas, números y `_`. |
| `name` | texto | el id | Nombre visible, hasta 80 caracteres. |
| `entity` | texto | — | Tipo de mob, por ejemplo `minecraft:zombie` o `zianmobs:oni_brute`. Debe ser un mob. |
| `health` | número | 25 (con el comando) | Vida, de 1 a 1024. |
| `damage` | número | 3 | Daño, de 0 a 128. |
| `armor` | número | 0 | Armadura, de 0 a 30. |
| `toughness` | número | 0 | Dureza de la armadura, de 0 a 20. |
| `knockback` | número | 0 | Resistencia al empuje, de 0 a 1. |
| `effects` | lista | vacía | Hasta 8 efectos: `id`, `amplifier` (0 a 10) y `seconds` (1 a 86400). |
| `equipment` | objeto | vacío | Objetos por ranura: `mainhand`, `offhand`, `head`, `chest`, `legs`, `feet`. |
| `loot` | texto | vacío | Identificador de su tabla de recompensa personal. |
| `boss` | sí/no | `false` | Si cuenta como jefe. |
| `scale` | número | `1.0` | Tamaño, de 0,5 a 8. Por encima de 3 no se recomienda para criaturas normales. |

### Cada tabla de loot (`loot`)

| Clave | Tipo | Por defecto al crear | Qué hace |
|---|---|---|---|
| `id` | texto | — | Igual que su clave. |
| `category` | texto | `MOB` | `MOB`, `BOSS` o `CHEST`. |
| `rolls` | número | `1` | Cuántos objetos se sortean, de 1 a 32. |
| `entries` | lista | — | Hasta 64 objetos. Cada uno tiene `item`, `weight`, `min` y `max`. |
| `table` | texto | vacío | En vez de objetos, una loot table del juego (por ejemplo `minecraft:chests/simple_dungeon`). |
| `independent` | sí/no | `false` | Cambia el reparto a porcentajes independientes (ver abajo). |

Cada objeto de `entries`:

| Clave | Tipo | Qué hace |
|---|---|---|
| `item` | texto | El objeto completo, tal como lo guarda el juego. Se crea con «Añadir objeto de mi mano». |
| `weight` | número | Peso, de 1 a 10000. |
| `min`, `max` | número | Cantidad mínima y máxima. `min` es al menos 1 y `max` no pasa de 64 ni de lo que apila el objeto. |

**Cómo funciona el peso.** Un objeto con peso 30 sale el triple de veces que uno con peso 10. Cada vez que se sortea, se elige un objeto según su peso y **no se repite** dentro de la misma entrega. Si pides 2 tiradas y hay 5 objetos, salen 2 distintos. La cantidad de cada objeto se elige al azar entre `min` y `max`.

**Porcentajes independientes.** Con `independent` en `true`, cada objeto se tira por separado y el peso pasa a ser un **porcentaje de 1 a 100**. Puede salir ninguno, uno o varios. Reglas: solo para mobs normales (`MOB`), hasta 32 objetos, sin `table`, y no vale como premio de zona ni de jefe.

Una tabla debe tener al menos un objeto o una `table`. No se puede borrar ni cambiar una tabla mientras un encuentro que la use esté activo.

### Cada zona (`zones`)

Las zonas se crean y editan en el panel. Conviene no tocarlas a mano: los límites deben coincidir exactamente con el centro y los radios.

| Clave | Qué hace |
|---|---|
| `id`, `name` | Identificador y nombre visible (hasta 64 caracteres). |
| `dimension` | Dimensión, por ejemplo `minecraft:overworld`. |
| `center`, `radiusX`, `radiusZ`, `above`, `below` | Centro y tamaño. El máximo es 128 × 64 × 128 bloques. |
| `first`, `second` | Esquinas, calculadas a partir de lo anterior. |
| `enabled` | Si está activada. |
| `autoSpawn` | `true`: los mobs aparecen en suelo seguro de la zona. `false`: usan los puntos guardados. |
| `points` | Hasta 16 puntos de aparición, cada uno en un bloque distinto. |
| `waves`, `team`, `boss`, `waveTeams` | Plan sencillo antiguo: oleadas (1 a 16), mobs (hasta 8), jefe final y mobs de cada oleada. |
| `stages` | Etapas ordenadas (hasta 17): cada una es una `WAVE` (1 a 8 criaturas) o un `BOSS` (una criatura). Si existe, manda sobre el plan sencillo. |
| `pauseSeconds` | Pausa entre oleadas, de 1 a 3600 segundos. |
| `respawnSeconds` | Espera para volver a empezar, de 10 a 2592000 segundos. |
| `completionLoot` | Tabla del premio al completar la zona. |

### Valores por defecto

En un mundo nuevo, `config.json` empieza con `mobs` rellenado y `loot` y `zones` vacíos. Los mobs son: `cursed_one_forest`, `cursed_one_ice`, `cursed_one_crystal`, `oni_brute` (jefe), `snowbone`, un `npc_<skin>` por cada una de las 34 apariencias de NPC, y, la primera vez, `succubus`, `dead_traveler_skeleton`, `frostmaw` y `zelvadia` (estos dos, jefes). Ninguno tiene recompensa asignada. Si ya tenías 256 mobs, esas plantillas no se añaden y el mod avisa a los operadores.

Este es un extracto (los mobs que faltan siguen el mismo patrón):

```json
{
  "schema": 7,
  "mobs": {
    "cursed_one_forest": {
      "id": "cursed_one_forest", "name": "cursed_one_forest",
      "entity": "zianmobs:cursed_one_forest",
      "health": 25.0, "damage": 3.0, "armor": 0.0, "toughness": 0.0, "knockback": 0.7,
      "effects": [], "equipment": {}, "loot": "", "boss": false, "scale": 1.0
    },
    "oni_brute": {
      "id": "oni_brute", "name": "oni_brute",
      "entity": "zianmobs:oni_brute",
      "health": 50.0, "damage": 10.0, "armor": 0.0, "toughness": 0.0, "knockback": 0.7,
      "effects": [], "equipment": {}, "loot": "", "boss": true, "scale": 1.0
    },
    "snowbone": {
      "id": "snowbone", "name": "Snowbone · Vigía de la Escarcha",
      "entity": "zianmobs:snowbone",
      "health": 20.0, "damage": 3.0, "armor": 0.0, "toughness": 0.0, "knockback": 0.2,
      "effects": [], "equipment": {}, "loot": "", "boss": false, "scale": 1.0
    },
    "frostmaw": {
      "id": "frostmaw", "name": "Frostmaw, Yeti Alfa",
      "entity": "zianmobs:frostmaw",
      "health": 400.0, "damage": 12.0, "armor": 8.0, "toughness": 0.0, "knockback": 0.8,
      "effects": [], "equipment": {}, "loot": "", "boss": true, "scale": 1.0
    }
  },
  "loot": {},
  "zones": {}
}
```

Valores de los demás: `cursed_one_ice` y `cursed_one_crystal` como `cursed_one_forest`; `succubus` 40 de vida, 6 de daño y 0,2 de resistencia al empuje; `dead_traveler_skeleton` 45, 7, 4 de armadura y 0,2; `zelvadia` 450, 11, 6 y 0,8; cada `npc_<skin>` 40, 6, sin armadura ni empuje y una espada de hierro en la mano principal.

## `tuning.json`: ataques, NPC y ajustes

Se guarda desde el panel (Ajustes y herramientas). Solo se lee al arrancar.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `schema` | número | `1` | Formato. No la cambies. |
| `attacks` | objeto | `{}` | Ataques cambiados por criatura. Lo que no aparece usa los valores propios de cada criatura. |
| `gear` | objeto | `{}` | Reservado. El equipo tiene valores fijos y no se configura. |
| `settings.zones` | sí/no | `true` | Sistema de zonas activado. Con `false` se pausan las apariciones. |
| `settings.bossbars` | sí/no | `true` | Mostrar barras de vida de jefes. |
| `settings.leash` | sí/no | `true` | Mantener los mobs dentro de su zona. |
| `npcs` | objeto | `{}` | Apariencia y habilidades de cada NPC de combate. |

Cada ataque (`attacks`) admite: `enabled`, `cooldown` (espera en ticks, 20 a 1200), `windup` (preparación, 1 a 100), `radius` (1 a 8), `multiplier` (daño ×0 a 5), `poisonSeconds` (0 a 30), `leap` (0 a 1,5), `roarCooldown` (20 a 12000), `roarSeconds` (1 a 60) y `roarRadius` (1 a 24). Veinte ticks son un segundo. Los jefes tienen valores propios por defecto:

| Jefe | `cooldown` | `windup` | `radius` | `roarCooldown` | `roarSeconds` | `roarRadius` |
|---|---|---|---|---|---|---|
| `frostmaw` | 30 | 21 (máximo 43) | 3,5 | 400 | 4 | 5 |
| `zelvadia` | 30 | 11 (máximo 18) | 4,5 | 600 | 3 | 8 |

Cada NPC (`npcs`) admite: `skin`, `slim` (brazos delgados), `hostile` (atacar al ver al jugador; por defecto sí), `attackCooldown` (por defecto 30; de 20 a 400), `skillCooldown` (160; de 40 a 2400), `range` (20; de 4 a 32), `skillDamage` (6; de 0 a 64) y los cuatro interruptores de habilidad `sonic`, `dragon`, `wither` y `blaze` (todos apagados por defecto).

```json
{
  "schema": 1,
  "attacks": {},
  "gear": {},
  "settings": { "zones": true, "bossbars": true, "leash": true },
  "npcs": {}
}
```

## `companions.json`: compañeros

Contiene, por cada uno de los 29 compañeros, sus ajustes, y por cada jugador, sus accesos, mejoras y vida actual. Solo se lee al arrancar y se reescribe en marcha: **no lo edites con el servidor encendido**, tus cambios se perderían.

| Clave (por compañero, en `settings`) | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `enabled` | sí/no | `true` | Si el compañero está disponible. Desactivado, nadie puede usarlo. |
| `reviveSeconds` | número | 600 | Segundos que tarda en revivir. De 10 a 86400. |
| `maxHealth` | número | 36 (`kit` 45, `ghost` 24) | Vida máxima. De 1 a 4000. |
| `speed` | número | 0,23 (`otter` 0,28) | Velocidad. De 0,05 a 1. |
| `armor` | número | 6 | Armadura base. De 0 a 75. |
| `support` | sí/no | `true` | Habilidad de apoyo (da efectos buenos al dueño). |
| `supportCooldown` | número | 90 | Segundos entre apoyos. De 10 a 7200. |
| `supportDuration` | número | 15 | Segundos que duran los efectos. De 1 a 30. |
| `ranged` | sí/no | `true` | Ataque a distancia. |
| `attackDamage` | número | 4 | Daño a distancia. De 0 a 64. |
| `attackCooldown` | número | 4 | Segundos entre ataques. De 1 a 300. |
| `permission` | texto | `zianmobs.companions.<id>` | **No se usa** (ver [Permisos](permissions.md)). |

Las mejoras de los jugadores (hasta el nivel 10 en vida, daño, armadura, duración del apoyo, espera del apoyo y resurrección) se aplican sobre estos valores base.

## `messages.json`: prefijo de los mensajes

Ruta: `config/zianmobs/messages.json`. Se crea con este contenido la primera vez que hace falta. Se vuelve a leer cada unos segundos si el archivo cambia, sin reiniciar.

```json
{
  "prefix": "Rassvet"
}
```

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `prefix` | texto | `Rassvet` | Nombre que sale delante de los mensajes del mod. Hasta 32 caracteres y sin saltos de línea. |

Si el archivo no es válido (más de 4096 bytes, prefijo vacío o demasiado largo, o un enlace simbólico), se conserva el último prefijo bueno y se avisa en el registro.

## Otros archivos de `<mundo>/data/zianmobs/`

Los crea y mantiene el mod. No los edites.

| Archivo | Qué guarda |
|---|---|
| `encounters.json` | Estado de los encuentros por zona. |
| `claims.json` | Recompensas pendientes de cada jugador (el diario de entregas). |
| `references.json` | Referencias cortas de entregas, las que ves en `review` y `resolve`. |
| `stats.json` | Estadísticas, temporadas y hologramas del ranking. |
| `companion-names.json` | Nombres que los jugadores ponen a sus compañeros. |
| `model-mobs-seeded.json` | Marca de que las plantillas de modelo ya se añadieron. Si se daña, el mod avisa y no añade plantillas hasta que lo corrijas o lo borres. |
| `manager-combat-transfer.json` | Recibo de la importación desde Zian Manager. |

Copias de seguridad que el mod crea solo, antes de operaciones delicadas: `config-before-*.json` (al migrar `config.json` de una versión antigua y antes de importar de Manager), `tuning-before-beta4.json`, `tuning-before-beta6.json`, `companions.json.before-shadow-upgrades.json` y `stats-season-<n>.json` (al cerrar una temporada). Si `stats.json` está dañado, lo aparta como `stats-corrupt-<fecha>.json` y empieza vacío.

!!! note "Almacenamiento (`<mundo>/zian-storage/`)"
    A partir de Mobs 0.4.1, `/zianstorage mobs retention` guarda los plazos en `<mundo>/zian-storage/storage.properties` (claves `mobs.history-days` y `mobs.inactive-days`). `retention` falla si SQLite no está configurado. El inicio de sesión y la salida de jugadores se registran para la limpieza de inactivos.

!!! warning "Pendiente"
    No he podido confirmar el resto del contenido de `<mundo>/zian-storage/` (los archivos del almacenamiento opcional en base de datos). El mod solo lo usa si lo activas con su mantenimiento explícito.

## Editores dentro del juego

Escribe `/zianmobs` (necesitas `zianmobs.admin`). Se abre el panel con estas tarjetas.

![Panel de administración de Zian Mobs](../assets/capturas/mobs-panel.png){ loading=lazy }

| Tarjeta | Qué haces |
|---|---|
| NPC de combate | Crear NPC, elegir su apariencia, su arma y sus habilidades. |
| Criaturas normales | Crear y equipar mobs. |
| Jefes | Lo mismo para jefes. |
| Zonas y encuentros | Crear zonas, oleadas, etapas y jefes. |
| Recompensas | Editar las tablas de loot y sus pesos. |
| Catálogo de equipo | Ver el equipo del mod y pedir un objeto de prueba. |
| Compañeros | Abrir el refugio con las opciones de administración. |
| Top | Abrir el ranking. |
| Ajustes y herramientas | Ataques, ajustes del mundo, revisión de premios, importar de Manager y hologramas. |

### Cómo guardan

- Cada pantalla tiene un botón **Guardar** que aplica todo el formulario. El servidor revisa todos los valores y rechaza lo que no sea válido, con un mensaje que dice qué corregir.
- Un formulario abierto vale 5 minutos y solo el último que abras. Si la configuración cambia mientras lo tienes abierto (por ejemplo, otro administrador guardó antes), verás «La configuración cambió; vuelve a abrir el editor». Ábrelo de nuevo.
- Los datos se escriben de forma atómica. **No hay copia de seguridad en cada guardado ni deshacer.** Copia la carpeta `<mundo>/data/zianmobs/` antes de cambios grandes.
- Los cambios en una criatura se aplican a las **próximas** apariciones.
- Si un encuentro está activo o en espera en una zona afectada, el cambio se rechaza: cancela el encuentro antes.

### Criaturas, jefes y NPC

Se abren desde su lista (botón de nuevo, o una existente). Los campos están en pestañas:

| Pestaña | Qué hay |
|---|---|
| Básico | Nombre, entidad (mob o modelo) y si se muestra como jefe. |
| Combate | Vida, daño y tamaño. |
| Equipo | Elige una ranura, sostén un objeto y pulsa «Asignar objeto de mi mano», o «Quitar equipo de la ranura». |
| Premios | Elige la tabla de recompensa personal (la que creaste en Recompensas). |
| Avanzado | Armadura, dureza, resistencia al empuje y efectos con duración. «Eliminar criatura», que solo funciona si ninguna zona la usa. |

Los NPC de combate tienen además una pantalla de apariencia y habilidades: skin, brazos delgados, atacar al ver, esperas, alcance, daño especial y los cuatro ataques (sónico, dragón, wither y blaze). No dañan bloques.

### Recompensas: loot y pesos

Lista de tablas, con botón para crear una nueva. Dentro de cada tabla:

![Editor de una tabla de loot con objetos, pesos y cantidades](../assets/capturas/mobs-loot-editor.png){ loading=lazy }

1. Elige la **categoría**, las **tiradas** y, si quieres, una **loot table** del juego.
2. Para añadir un objeto, **sostenlo en la mano principal**, escribe peso, mínimo y máximo y pulsa «Añadir objeto de mi mano».
3. Cada línea se puede editar (peso y cantidades) o quitar.
4. Activa los **porcentajes independientes** si quieres que cada objeto tenga su propia probabilidad de 1 a 100.
5. Para borrar la tabla hay un botón con confirmación. No se puede si algún encuentro que la usa está activo.

Después, asigna la tabla a una criatura (pestaña Premios) o a una zona (pestaña Premios de la zona, que solo acepta tablas de pesos).

### Zonas y encuentros

Cada zona se organiza en pestañas: **Básico** (nombre, activación, grupo de mobs y número de oleadas), **Tamaño** (centro y radios, con vista previa de 60 segundos de los límites), **Encuentro** (oleadas, pausa, reaparición, escalado por jugadores y jefe final), **Puntos** (suelo automático o puntos guardados), **Premios** y **Avanzado** (etapas ordenadas, cancelar encuentro, eliminar).

![Editor de zona, pestaña Tamaño](../assets/capturas/mobs-zona-tamano.png){ loading=lazy }

En el modo sencillo, eliges un grupo de mobs y lo repites de 1 a 16 oleadas. La cantidad se ajusta sola: de 1 a 3 enemigos al principio, 2 más por cada jugador adicional y un máximo de 8. Con etapas ordenadas puedes mezclar oleadas y jefes (hasta 17 etapas).

Para activar una zona con puntos guardados hace falta al menos un punto, y tantos como criaturas fijas tenga la oleada más grande. Cada criatura necesita espacio libre: si no cabe por su tamaño, los operadores reciben un aviso.

### Ajustes y herramientas

- **Ataques de Cursed One y Oni**: los ataques de `cursed_one_forest`, `cursed_one_ice`, `cursed_one_crystal`, `oni_brute`, `frostmaw` y `zelvadia`.
- **Ajustes del mundo**: activar el sistema de zonas, mostrar barras de jefes y mantener mobs dentro de su zona.
- **Revisar premios pendientes**: elige un jugador conectado (o escribe un UUID), mira sus entregas, elige la parte y escribe la prueba. «Confirmar compensación realizada» solo marca la parte como resuelta. **No entrega objetos**: hazlo tú antes.
- **Importar combate antiguo de Manager**: muestra una vista previa y copia mobs, loot y zonas de Zian Manager 0.3.0 (tiene que estar instalado). Antes guarda `config-before-manager-combat-import.json`. No sobrescribe identificadores existentes y las zonas importadas quedan **desactivadas**. Los premios pendientes de Manager no se trasladan.
- **Hologramas del ranking** (solo con `zianmobs.admin.stats`): crear, mover, ajustar y borrar hologramas con sus categorías.

### Compañeros

`/companions` abre el refugio a cualquier jugador. Si eres administrador, ves además dos botones:

- **Ajustes del compañero**: los valores de la tabla de `companions.json` (disponible, armadura, resurrección, vida, velocidad, apoyo, ataque…). Al guardar, los compañeros activos de ese tipo vuelven al refugio.
- **Permisos y accesos**: dar o quitar acceso a un jugador, por un tiempo en segundos (de 10 a 31536000) o permanente con 0.

![Refugio de compañeros con los botones de administración](../assets/capturas/mobs-companeros-refugio.png){ loading=lazy }

Los jugadores pueden además ponerle nombre a su compañero (hasta 32 caracteres, gratis, y se puede restaurar el original) y mejorarlo con materiales.

!!! warning "Pendiente"
    Los materiales de mejora son objetos del mod («Shadow»). No consta ninguna receta ni forma de conseguirlos por defecto: hay que entregarlos con una tabla de loot o con comandos de objetos.
