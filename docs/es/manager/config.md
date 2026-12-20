# Configuración de Zian Manager

Zian Manager no tiene un archivo de configuración único: usa varios archivos JSON y casi todo se cambia **desde el panel del juego** (ver [Editores dentro del juego](#editores-dentro-del-juego)). Esta página explica los archivos por si necesitas revisarlos, copiarlos o editarlos a mano.

## Reglas comunes

- **Cuándo se leen.** Todos los archivos se leen **al arrancar el servidor**. No hay comando de recarga general; la única excepción es `/zianmanager vaults reload` para las bóvedas. Si editas un archivo a mano, para el servidor, edítalo y vuelve a arrancar. Mejor aún: usa el editor del juego, que aplica el cambio al momento.
- **`messages.json`** es la excepción: se vuelve a leer cada 5 segundos.
- **Qué pasa si un archivo está dañado.** El mod **no lo reemplaza ni lo repara**. Apaga esa parte (misiones, apodos, tiempos…), escribe el motivo en el registro y, si es un fallo grave, avisa en rojo a los operadores. Arregla el JSON o restaura una copia y reinicia.
- **Archivos de una versión más nueva.** Si un archivo dice que es de una versión de formato mayor que la del mod, el mod no lo toca. No cambies a mano los números de versión.
- **Guardado seguro.** Cada guardado se escribe en un archivo temporal y después se renombra, así que un corte de luz no deja un archivo a medias.
- **Copias de seguridad y deshacer.** Los cambios de **loot de cofres, apodos y su filtro, misiones y su lista blanca, skins y modo streamer** guardan antes una copia del estado anterior en `config/zianmanager/config-backups/` (hasta 10 por tipo, con nombre `<número>_<archivo>.bak`) y anotan una línea en `config/zianmanager/config-changes.jsonl`. Esas copias son las que usa el botón **Deshacer** (hay que pulsarlo dos veces en 30 segundos). Los cofres, NPC, entradas, bóvedas y tiempos no guardan copia: haz tú copia del mundo.
- **Límite de tamaño.** Ningún archivo puede pasar de 16 MiB.

## Archivos de `config/zianmanager/`

### `messages.json`

Prefijo que se pone delante de los mensajes del mod. Se crea solo la primera vez que hace falta.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `prefix` | texto | `Rassvet` | Nombre que sale delante de los mensajes del mod. De 1 a 32 caracteres, sin saltos de línea. |

```json
{
  "prefix": "Rassvet"
}
```

Si el archivo no es válido, el mod sigue con el último prefijo que funcionó y lo avisa en el registro. Cambia `Rassvet` por el nombre de tu servidor.

### `nick-filter.json`

Palabras que ningún apodo puede contener. Se crea al arrancar. También bloquea versiones con números (`0 1 3 4 5 7`) y con guiones bajos.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `version` | número | `1` | Versión del formato. No la cambies. |
| `words` | lista de textos | las 12 de abajo | Palabras bloqueadas: hasta 300; cada una de 3 a 32 caracteres, en minúsculas, solo letras sin tilde, números o `_`. |

```json
{
  "version": 1,
  "words": ["puta", "mierda", "pendejo", "cabron", "nigger", "nigga", "fuck", "shit", "bitch", "faggot", "cunt", "hitler"]
}
```

Se edita en el juego: **Apodos → Filtro…**.

### `quests.json`

Las misiones. **No existe** hasta que guardes la primera misión. Se crea y edita desde el panel; este es el formato por si necesitas revisarlo.

| Clave | Tipo | Qué hace |
|---|---|---|
| `version` | número | Versión del formato (`1`). |
| `quests` | lista | Las misiones. |
| `quests[].id` | texto | Identificador interno: de 1 a 32 letras minúsculas sin tilde, números o `_`. No se puede cambiar. |
| `quests[].name` | texto | Nombre que ven los jugadores (hasta 48 caracteres). |
| `quests[].startNpc` | texto | UUID del NPC con el que se empieza la misión. |
| `quests[].repeatable` | sí/no | Si se puede repetir. |
| `quests[].cooldownSeconds` | número | Segundos de espera para repetirla (0 a 2 592 000, es decir, 30 días). |
| `quests[].steps` | lista | De 1 a 16 pasos. Cada paso: `npc` (UUID del NPC con quien hablar), `text` (hasta 400 caracteres) y `deliveries` (hasta 8 entregas: `item` y `count` de 1 a 2304). |
| `quests[].rewards` | lista | Hasta 12 recompensas: un objeto (`item` y `count` de 1 a 2304) **o** un comando (`command`), nunca los dos. |

```json
{
  "version": 1,
  "quests": [
    {
      "id": "guardian_1",
      "name": "El guardián del puente",
      "startNpc": "00000000-0000-0000-0000-000000000000",
      "repeatable": false,
      "cooldownSeconds": 0,
      "steps": [
        {
          "npc": "00000000-0000-0000-0000-000000000000",
          "text": "Tráeme diez lingotes de hierro.",
          "deliveries": [ { "item": "minecraft:iron_ingot", "count": 10 } ]
        }
      ],
      "rewards": [
        { "item": "minecraft:diamond", "count": 2 },
        { "command": "avecoins add {player} 100" }
      ]
    }
  ]
}
```

Los UUID de ejemplo no son reales: en el juego eliges los NPC de una lista. Las entregas solo cuentan objetos «normales» (sin nombre propio, sin encantamientos y sin daño). Un comando de recompensa debe estar en la lista blanca (siguiente archivo).

### `quest-commands.json`

La **lista blanca** de comandos que pueden ejecutar como recompensa las misiones y el modo streamer. Se comparte entre los dos. No existe hasta que se añade el primer comando.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `version` | número | `1` | Versión del formato. |
| `commands` | lista de textos | vacía | Hasta 200 comandos de 1 a 256 caracteres, **sin barra inicial** y sin espacios al principio ni al final. `{player}` se cambia por el nombre del jugador. |

```json
{
  "version": 1,
  "commands": ["avecoins add {player} 100"]
}
```

Si el archivo está dañado, la lista queda **vacía** y ninguna recompensa de tipo comando se ejecuta hasta arreglarlo. Cambiarla exige OP 4 (ver [Permisos](permissions.md)).

!!! note "Comandos de plugins Bukkit en Youer"
    Los comandos de recompensa de misiones, del streamer y de los botones de NPC se ejecutan directamente con el despachador de comandos de NeoForge, nunca con el de Bukkit, y con permisos totales. Un comando que solo exista como comando de un plugin de Bukkit puede no funcionar en Youer: usa comandos de NeoForge o de mods, o pruébalo antes. Si el comando no tiene efecto, queda registrado como fallido y no se reintenta. Solo el comando de salida del tiempo de dungeon intenta primero el sistema de Bukkit (consola).

### `quest-settings.json`

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `version` | número | `1` | Versión del formato. |
| `maxActive` | número | `10` | Máximo de misiones en marcha por jugador (de 1 a 50). |

```json
{
  "version": 1,
  "maxActive": 10
}
```

No existe hasta que cambias el máximo. Se cambia en el juego: **Misiones → Máx. activas**.

### `streamer.json`

Configuración del modo streamer (Twitch). **No existe** hasta que guardas el primer cambio (por ejemplo, con `/zianmanager streamer intervalo 30` o desde el panel).

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `version` | número | `1` | Versión del formato. |
| `enabled` | sí/no | `false` | Enciende el modo streamer y la conexión con Twitch. |
| `channel` | texto | `zianblk` | Canal **principal** de Twitch que se vigila siempre. De 3 a 25 caracteres: minúsculas, números y `_`. |
| `intervalMinutes` | número | `30` | Minutos de directo que hay que ver para ganar premios (1 a 1440). |
| `dropChance` | número | `100` | Probabilidad (%) de que caiga el premio sorteado en cada intervalo (1 a 100). Los premios fijos caen siempre. |
| `announce` | sí/no | `true` | Avisa en el chat cuando un canal entra en directo. |
| `nightVision` | sí/no | `true` | Da visión nocturna a cada streamer mientras su canal está en directo. |
| `drops` | lista | vacía | Premios que se **sortean con peso** cada intervalo (hasta 100). |
| `fixedEntries` | lista | vacía | Premios que se dan **siempre** en cada intervalo (hasta 20). |
| `redemptions` | lista | vacía | Canjes de puntos del canal (hasta 50): `title` (título exacto del canje en Twitch, hasta 60 caracteres) y `reward` (el premio). |

!!! warning "Cambia el canal por el tuyo"
    El valor de fábrica de `channel` es `zianblk`. **No hay comando ni pantalla para cambiarlo**: edita `streamer.json` con el servidor parado. Para que el archivo exista, haz antes un cambio cualquiera (por ejemplo `/zianmanager streamer intervalo 30`).

```json
{
  "version": 1,
  "enabled": false,
  "channel": "zianblk",
  "intervalMinutes": 30,
  "dropChance": 100,
  "announce": true,
  "nightVision": true,
  "drops": [],
  "fixedEntries": [],
  "redemptions": []
}
```

Cada premio (`drops`, `fixedEntries` o el `reward` de un canje) tiene `id` (1 a 24 caracteres: minúsculas, números o `_`) y **o** un objeto (`item` y `count`, de 1 a 2304) **o** un comando de la lista blanca (`command`). Los `drops` llevan además `weight` (peso de 1 a 1000: cuanto más alto, más a menudo sale).

```json
{
  "drops": [
    { "id": "d1", "weight": 10, "item": "minecraft:diamond", "count": 1 },
    { "id": "d2", "weight": 2, "command": "avecoins add {player} 100" }
  ]
}
```

Cómo funciona:

- El servidor pregunta a Twitch **cada 60 segundos**.
- Cuenta el tiempo de quien está en el chat del canal aunque no escriba (solo si el jugador tiene la cuenta vinculada).
- Los premios se entregan al momento si el jugador está conectado; si no, **quedan en cola** (hasta 200 por jugador) y se entregan al conectarse.
- Para vincularse, el jugador escribe `!zian CÓDIGO` en el chat del canal.

### `secrets/twitch-bot.json` y `secrets/twitch-broadcaster.json`

Las credenciales de Twitch. **Las creas tú a mano**; el mod nunca las muestra ni las escribe en el registro. Ni el panel ni los comandos las enseñan.

| Archivo | Obligatorio | Para qué sirve |
|---|---|---|
| `twitch-bot.json` | Sí, para usar el modo streamer | Cuenta «bot»: lee el chat y la lista de espectadores. Permisos de Twitch: `moderator:read:chatters` y `user:read:chat`. Los creadores deben hacer **moderadora** a esa cuenta en su canal (`/mod NombreDelBot`). |
| `twitch-broadcaster.json` | No | Cuenta del canal principal: solo para los canjes de puntos del canal. Permiso: `channel:read:redemptions`. Si falta, los canjes se apagan y lo demás sigue funcionando. |

Los dos archivos tienen los mismos campos:

```json
{
  "client_id": "…",
  "client_secret": "…",
  "refresh_token": "…"
}
```

En `twitch-broadcaster.json` puedes omitir `client_id` y `client_secret`: se toman del bot. El mod solo reescribe `refresh_token` cuando Twitch lo cambia. El token del broadcaster tiene que ser el del canal que pusiste en `channel`.

## Archivos del mundo: `<mundo>/data/zianmanager/`

### `vault-cooldowns-settings.json`

Esperas de las bóvedas vanilla. Se crea al arrancar. Se lee al arrancar y con `/zianmanager vaults reload`.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `enabled` | sí/no | `true` | Activa la espera. Desactivada, las bóvedas funcionan como en vanilla. |
| `normalMinutes` | número | `30` | Minutos de espera por jugador en una bóveda normal (1 a 43200). |
| `ominousMinutes` | número | `60` | Minutos de espera por jugador en una bóveda ominosa (1 a 43200). |

```json
{
  "enabled": true,
  "normalMinutes": 30,
  "ominousMinutes": 60,
  "formatVersion": 1
}
```

La espera es por jugador y por bloque. Hace falta la llave nativa de la bóveda. Ni siquiera un operador se salta la espera. Si la política falla, las aperturas se detienen hasta que lo arregles (y se avisa a los operadores).

### `dungeon-time.json`, `nether-time.json`, `end-time.json` y `farmeo-time.json`

Los límites de tiempo diario. Cada **perfil** tiene su propio archivo, su propio saldo y sus propios mundos. Se crean al guardar por primera vez desde el editor «Tiempos por mundo». Al lado se crean `<perfil>-time-usage.json` (minutos usados hoy) y `<perfil>-time-warnings.json` (avisos ya enviados): no los toques.

| Clave | Tipo | Por defecto (`dungeon`) | Qué hace |
|---|---|---|---|
| `enabled` | sí/no | `false` | Activa el límite. Para activarlo hace falta al menos un mundo. |
| `worlds` | lista de textos | vacía | Mundos del perfil. Un mundo solo puede estar en un perfil. Hasta 64. |
| `timezone` | texto | `America/Guayaquil` | Zona horaria del reinicio diario (a las 00:00). |
| `defaultWeekday` | número | `30` | Minutos al día, de lunes a viernes, para todos (1 a 1440). |
| `defaultWeekend` | número | `90` | Minutos al día en sábado y domingo. |
| `vipWeekday` | número | `120` | Igual que `defaultWeekday` para quien tiene el permiso VIP. |
| `vipWeekend` | número | `180` | Igual que `defaultWeekend` para VIP. |
| `vipPermission` | texto | `zianmanager.dungeon.vip` | Nodo de LuckPerms que da el límite VIP. |
| `bypassPermission` | texto | `zianmanager.dungeon.bypass` | Nodo que da tiempo ilimitado. |
| `exitCommand` | texto | `bed` | Cómo se saca al jugador cuando se le acaba el tiempo. |
| `tiers` | lista | vacía | Rangos extra (hasta 16), ver abajo. |
| `resetMessage` | texto | `¡El tiempo diario de las dungeons se ha regenerado!` | Anuncio a las 00:01 de la zona horaria (hasta 512 caracteres). |
| `exhaustedMessage` | texto | `Se te acabó el tiempo por el día de hoy. Tu tiempo se renovará a las 00:00 UTC -5.` | Aviso al agotarse el tiempo. |
| `hudX` | número | `2` | Posición horizontal del temporizador en pantalla, de 0 a 100 %. |
| `hudY` | número | `12` | Posición vertical, de 0 a 100 %. |
| `hudEnabled` | sí/no | `true` | Muestra el temporizador. |
| `warningMessage` | texto | `[Dungeon] Te quedan {time} de tiempo para hoy.` | Aviso previo; debe incluir `{time}`. Se envía cuando quedan 5 minutos, 1 minuto y 30 segundos. |
| `hudTitle` | texto | `TIEMPO DE DUNGEON` | Título del temporizador (hasta 64 caracteres). |
| `worldTitles` | objeto | `{}` | Título distinto por mundo: `"mundo": "título"` (hasta 64). |

```json
{
  "enabled": false,
  "worlds": [],
  "timezone": "America/Guayaquil",
  "defaultWeekday": 30,
  "defaultWeekend": 90,
  "vipWeekday": 120,
  "vipWeekend": 180,
  "vipPermission": "zianmanager.dungeon.vip",
  "bypassPermission": "zianmanager.dungeon.bypass",
  "exitCommand": "bed",
  "tiers": [],
  "resetMessage": "¡El tiempo diario de las dungeons se ha regenerado!",
  "exhaustedMessage": "Se te acabó el tiempo por el día de hoy. Tu tiempo se renovará a las 00:00 UTC -5.",
  "hudX": 2,
  "hudY": 12,
  "hudEnabled": true,
  "warningMessage": "[Dungeon] Te quedan {time} de tiempo para hoy.",
  "hudTitle": "TIEMPO DE DUNGEON",
  "worldTitles": {},
  "formatVersion": 1
}
```

Cosas que conviene saber:

- **Mundos.** Escribe el identificador de la dimensión (por ejemplo `minecraft:the_nether`) o, en Youer, el **nombre del mundo de Bukkit** (por ejemplo `farmeo`). En el editor, el botón **Añadir mundo actual** escribe el correcto.
- **Salida.** `bed` te lleva a tu cama (o al spawn si no tienes); `worldspawn`, al spawn del mundo. Cualquier otro valor es un comando que debe incluir `{player}` y se ejecuta como consola; cambiarlo exige OP 4 y `zianmanager.admin.npc-commands`.
- **Mensaje de agotado.** El texto de fábrica dice «UTC -5»: si cambias `timezone`, cambia también el mensaje.
- **Rangos (`tiers`).** Cada rango es `{"name": "VIP2", "permission": "rango.vip2", "weekday": 150, "weekend": 200}`: nombre de hasta 64 caracteres, nodo de LuckPerms (minúsculas, números, `.`, `_`, `-`) y minutos de 1 a 1440. Los permisos no se pueden repetir. Se usa el valor más alto de todos los que tenga el jugador.
- **Quién no tiene límite.** Cualquier operador (nivel 2 o más) y quien tenga `bypassPermission` concedido de forma explícita.
- **Si el archivo falla.** El perfil se bloquea: nadie entra en sus mundos (salvo operadores) hasta que guardes límites válidos.

Los otros tres perfiles (`nether`, `end`, `farmeo`) tienen estas diferencias de fábrica:

| Clave | `nether` | `end` | `farmeo` |
|---|---|---|---|
| `worlds` | `["minecraft:the_nether"]` | `["minecraft:the_end"]` | `["farmeo"]` |
| `defaultWeekday` / `defaultWeekend` | `180` / `180` | `180` / `180` | `180` / `180` |
| `vipWeekday` / `vipWeekend` | `240` / `240` | `240` / `240` | `240` / `240` |
| `vipPermission` | `zianmanager.farming.rank` | `zianmanager.farming.rank` | `zianmanager.farming.rank` |
| `bypassPermission` | `zianmanager.farming.bypass` | `zianmanager.farming.bypass` | `zianmanager.farming.bypass` |
| `exitCommand` | `worldspawn` | `worldspawn` | `worldspawn` |
| `hudX` / `hudY` | `100` / `100` | `100` / `100` | `100` / `100` |
| `hudTitle` | `TIEMPO DE NETHER` | `TIEMPO DE END` | `TIEMPO DE FARMEO` |
| `warningMessage` | `[nether] Te quedan {time} para hoy.` | `[end] Te quedan {time} para hoy.` | `[farmeo] Te quedan {time} para hoy.` |

El resto de claves (`enabled`, `timezone`, `tiers`, `hudEnabled`, `worldTitles`) tienen los mismos valores que `dungeon`. Los mensajes `resetMessage` y `exhaustedMessage` llevan el nombre del perfil (por ejemplo «¡El tiempo diario de nether se ha regenerado!»).

### Otros archivos del mundo

Los crea y mantiene el mod. **No los edites a mano** con el servidor encendido.

| Archivo o carpeta | Qué guarda |
|---|---|
| `definitions.json` | Cofres colocados, NPC y tablas de recompensa de cofres (hasta 512 cofres, 256 NPC y 128 tablas). También conserva las definiciones antiguas de mobs y zonas para importarlas en Zian Mobs. |
| `npc_trades.json` | Ofertas de comercio de cada NPC (hasta 64 por NPC). |
| `npc_commands.json` | Diario de usos y esperas de los botones de NPC con comando. Si se llena (50 000 entradas), los NPC con comandos dejan de responder y se avisa a los operadores. |
| `dungeon_entrances.json` | Entradas de dungeon y sus puntos de llegada (hasta 64 dungeons y 32 puntos cada una). |
| `claims.json`, `keys.json` y carpetas `claims.json.players-*` | Premios de los jugadores, entregas en revisión y llaves gastadas. **No los borres**: guardan la prueba de lo entregado. |
| `nicks.json`, `known-names.json` | Apodos y nombres reales ya vistos. |
| `quest_progress/<uuid>.json` | Progreso de misiones de cada jugador. |
| `skins/` | `index.json` y un PNG por skin propia (`custom_<nombre>.png`). |
| `streamer/links.json` y `streamer/pending/<uuid>.json` | Cuentas de Twitch vinculadas, tiempo acumulado y cola de premios. |
| `vault-cooldowns/<uuid>.json` | Esperas de cada jugador en cada bóveda. |

## Almacenamiento SQLite (opcional)

Por defecto Zian Manager guarda sus datos en los archivos JSON de `data/zianmanager/`. Existe un modo **opcional** que los guarda dentro de una base de datos SQLite del mundo. No se activa solo al actualizar.

| Archivo | Qué es |
|---|---|
| `<mundo>/zian-storage/storage.properties` | Activa y configura el modo. La línea `manager=sqlite-v1` lo activa. |
| `<mundo>/zian-storage/manager.db` | La base de datos. |
| `<mundo>/zian-storage/manager.maintenance` | Marca de mantenimiento: si existe, el servidor se niega a usar los datos para no estropearlos. |

| Clave de `storage.properties` | Por defecto | Qué hace |
|---|---|---|
| `manager` | (ausente) | `sqlite-v1` activa el SQLite para Zian Manager. |
| `manager.history-days` | `90` | Días que se conserva el historial de premios ya completados (7 a 3650). |
| `manager.inactive-days` | `30` | Días sin entrar tras los cuales un jugador cuenta como inactivo (1 a 3650). |

Con el SQLite activado, `/zianstorage manager status` muestra su estado y `/zianstorage manager retention <díasHistorial> <díasInactivo>` cambia las dos últimas claves. La limpieza se hace **siempre con el servidor parado**. Si falta `manager.db` con el modo activado, el servidor se niega a volver a los archivos antiguos.

!!! warning "Pendiente"
    La herramienta que convierte los archivos al SQLite (`migrate-offline`, con `inspect-offline`, `cleanup-preview` y `cleanup-offline`) existe, pero falta documentar la orden exacta para lanzarla desde un servidor real. No actives el SQLite a mano.

## Editores dentro del juego

Escribe `/zianmanager` con un permiso de admin (`zianmanager.admin`). Se abre el panel con nueve secciones. **Los textos siguen el idioma del cliente (es_es, es_mx y en_us); esta guía nombra los botones en español.**

| Sección del panel | Para qué sirve |
|---|---|
| Cofres de dungeon | Cofres de recompensa y sus tablas. |
| Bóvedas vanilla | Esperas de las bóvedas. |
| Personajes y diálogos | NPC, botones, comercio y skins asignadas. |
| Entradas de dungeon | Puntos de llegada seguros. |
| Tiempos por mundo | Límites diarios de tiempo. |
| Apodos | Apodos y filtro de palabras. |
| Misiones | Misiones, pasos, recompensas y lista blanca. |
| Streamer | Modo streamer de Twitch. |
| Skins | Skins propias de NPC. |

![Panel principal de Zian Manager (primera página de secciones)](../assets/capturas/manager-panel-raiz.png){ loading=lazy }

!!! tip "Guarda antes de salir"
    Cada pantalla abierta es válida **5 minutos**. Si tardas más en pulsar Guardar, el servidor ignora la acción: vuelve a abrir la pantalla. Los textos de ayuda salen al pasar el ratón.

### Cofres de dungeon y recompensas

**Quién puede:** `zianmanager.admin`.

1. Consigue un cofre (`/zianmanager givechest` o la pestaña creativa «Zian Manager») y colócalo.
2. Pulsa **Mayús + clic derecho** sobre él. Se abre «Configurar cofre».
3. Elige la **recompensa** (tabla de loot) y los **minutos de renovación** (de 1 a 43 200 minutos). Los cofres con llave (los «sellados») pueden tener renovación 0, es decir, **sin espera**: solo cuesta una llave cada vez.
4. Guarda. Para quitar un cofre registrado: **Eliminar…** en esa pantalla, o romperlo en modo creativo siendo admin.

Un jugador normal que hace clic derecho recibe **su propio** sorteo, con su propia espera. Los premios que no caben se guardan como pendientes y no se vuelven a sortear.

Los nueve cofres son:

| Cofre | Nombre en español | Llave |
|---|---|---|
| `loot_common_crate` | Arca de los Caminantes | No |
| `loot_rare_crate` | Arca de la Aurora | No |
| `loot_legendary_crate` | Arca de los Soberanos | No |
| `loot_cosmetic_crate` | Relicario de los Espejismos | No |
| `loot_vote_crate` | Cofre de loot diario | No |
| `locked_common_crate` | Arca Sellada del Peregrino | `common_key` (Llave del Peregrino) |
| `locked_rare_crate` | Arca Sellada de la Aurora | `rare_key` (Llave de la Aurora) |
| `locked_epic_crate` | Arca Sellada del Eclipse | `epic_key` (Llave del Eclipse) |
| `locked_legendary_crate` | Arca Sellada de los Soberanos | `legendary_key` (Llave de los Soberanos) |

**Tablas de recompensa.** Dentro de «Cofres de dungeon» pulsa **Recompensas de cofres**. Cada tabla tiene:

- un **nombre** (id: de 1 a 32 letras minúsculas, números o `_`);
- cuántos **objetos por entrega** se sortean (de 1 a 32; 2 si no cambias nada);
- la lista de **objetos**: hasta 64 por tabla. Para añadir uno, **sostén el objeto en la mano** y pulsa «Añadir objeto que tengo en la mano»; se guarda con todos sus datos (nombre, encantamientos, componentes de otros mods);
- por cada objeto, su **peso** (de 1 a 10 000; cuanto más alto, más sale: la probabilidad es su peso entre la suma de todos) y su **cantidad mínima y máxima** (de 1 a 64, sin pasar del tamaño de pila del objeto);
- en «Opciones…», una **tabla externa** opcional (por ejemplo `minecraft:chests/simple_dungeon`) que sustituye a tus objetos.

Hay un botón **Deshacer** (dos pulsaciones en 30 segundos) que revierte el último cambio guardado, y **Eliminar tabla**, que no deja borrar una tabla que use algún cofre. Cada guardado deja copia previa y una línea en el registro de cambios.

![Editor de la tabla de recompensas con objetos y pesos](../assets/capturas/manager-loot-editor.png){ loading=lazy }

### Bóvedas vanilla

**Quién puede:** `zianmanager.admin`. Dos pestañas:

- **Ajustes:** activar la espera y los minutos de bóveda normal y ominosa. Se guarda con **Guardar cambios**; **Recargar ajustes** vuelve a leer el archivo.
- **Mi espera:** ajusta o quita **tu** espera en la bóveda que estás mirando (a 6 bloques o menos). Sirve para probar. No toca la de los demás jugadores.

Cambiar los minutos solo afecta a las siguientes aperturas.

### Personajes y diálogos (NPC)

**Quién puede:** `zianmanager.admin`. Hasta 256 NPC.

1. Pulsa **Crear nuevo**. El personaje aparece **en tu posición**.
2. **Apariencia:** nombre (hasta 80 caracteres) y skin. Las skins propias solo se pueden elegir si están aprobadas. **Mover a mi posición** lo cambia de sitio.
3. **Diálogo:** lo que dice (hasta 1024 caracteres, varias líneas).
4. **Acción:** el texto del botón, el **comando** que ejecuta (`{player}` es el jugador; hasta 2048 caracteres), la espera en segundos (de 0 a 2 592 000) y, en vez de un comando, una **dungeon de llegada aleatoria** (ver «Entradas de dungeon»). **Más botones…** añade hasta 7 botones extra con su propio comando y espera. **Restablecer usos** borra las esperas y revisiones de ese NPC.
5. **Guardar cambios**. Para quitarlo: **Eliminar…**.

!!! danger "Los comandos de NPC se ejecutan como consola"
    Guardar o cambiar un comando de un NPC exige **OP 4** y el nodo `zianmanager.admin.npc-commands`. El comando se ejecuta con permisos totales. Si el comando no devuelve éxito, la acción queda «pendiente de revisión» y **no se repite sola**.

**Comercio.** En la pestaña Acción, **Comercio…** abre el editor de ofertas (solo para NPC ya guardados):

1. Pon en tu barra de acceso rápido los objetos de **pago en las casillas 1 a 4** y los de **resultado en las casillas 6 a 9**. La casilla 5 se ignora. La cantidad de cada pila es la cantidad de la oferta.
2. Pulsa **Preparar desde inventario**: no te quita nada. Revisa la oferta.
3. Pulsa **Guardar oferta preparada**. Hasta 64 ofertas por NPC.

Cada oferta cambia de 1 a 4 pagos por de 1 a 4 resultados, con existencias **ilimitadas** y conservando los datos de los objetos de mods. El jugador necesita `zianmanager.npc` y `zianmanager.trade`, estar a 6 bloques o menos y tener hueco para el resultado completo.

**Misiones.** Si un NPC participa en una misión, su diálogo ofrece también los botones de la misión. Crea los NPC **antes** que las misiones.

![Editor de personaje, pestaña Acción](../assets/capturas/manager-npc-accion.png){ loading=lazy }

### Entradas de dungeon

**Quién puede:** `zianmanager.admin`. Una **entrada** es un grupo de puntos de llegada; el NPC lleva al jugador a uno de ellos **al azar**.

1. En la pestaña **Dungeon** pon el nombre (hasta 64 caracteres). La referencia (id) se crea sola y no se puede cambiar después.
2. En **Puntos**, colócate en el suelo de la entrada y pulsa **Añadir punto aquí**. El punto debe ser seguro: suelo firme, sin obstáculos ni lava, fuego, cactus, bloques de magma, hogueras, arbustos de bayas dulces ni nieve polvo. Hasta 32 puntos por entrada.
3. **Mover punto aquí** reemplaza el punto elegido y **Quitar punto…** lo borra.
4. En el NPC, pestaña Acción, elige esa entrada en «Dungeon de llegada aleatoria».

Si en el momento de entrar ningún punto es seguro, el jugador no se mueve. Un jugador montado no puede entrar. Una entrada enlazada a un NPC no se puede borrar hasta desvincularla. Respeta los límites de tiempo.

### Tiempos por mundo

**Quién puede:** `zianmanager.admin`. Elige un perfil (**Dungeon**, **Nether**, **End** o **Farmeo**). Pestañas:

| Pestaña | Qué se configura |
|---|---|
| Mundos | Activar, mundos (**Añadir mundo actual**) y zona horaria. |
| DEFAULT | Minutos de lunes a viernes y de fin de semana para todos. |
| VIP | Minutos VIP y su permiso. |
| Salida | Permiso «sin límite» y destino al agotarse el tiempo (**Cama → spawn**, **Spawn del mundo** o un comando). |
| Rangos | **Configurar rangos adicionales**: permiso y minutos de cada rango. |
| Mensajes | Anuncio de renovación, aviso de tiempo agotado y aviso previo. |
| Pantalla | Mostrar el temporizador, **Mover temporizador** (arrastrar a su sitio), título y **Nombres por mundo**. |

Las claves de cada pestaña son las de la tabla de arriba (`dungeon-time.json`). Se aplican al pulsar **Guardar cambios**.

![Editor de tiempos, pestaña Pantalla](../assets/capturas/manager-tiempos-pantalla.png){ loading=lazy }

### Apodos

**Quién puede:** `zianmanager.admin` y `zianmanager.admin.nick`. Lista de apodos con buscador (por apodo o por nombre real). Puedes **poner** un apodo a un jugador (conectado o que haya entrado antes), **quitarlo**, **Deshacer último** y abrir el **Filtro…** de palabras bloqueadas (**Añadir palabra** / **Quitar palabra**). El apodo se ve en el chat, la lista de jugadores y sobre la cabeza. Cuando un jugador entra con un nombre real que coincide con el apodo de otro, los admins reciben un aviso.

### Misiones

**Quién puede:** `zianmanager.admin` y `zianmanager.admin.quests`.

- **Nueva misión:** id, nombre, NPC de inicio, si es repetible y su espera, **Pasos** (con qué NPC hablar, qué decirle y qué entregarle) y **Recompensas** (objetos o comandos).
- **Máx. activas:** máximo de misiones en marcha por jugador.
- **Lista blanca…:** los comandos que pueden ser recompensa. Añadir o quitar exige OP 4; sin él, la pantalla es de solo lectura.
- **Deshacer último:** revierte el último cambio de misiones o de la lista blanca.

Al guardar, la misión se valida y, si algo falla, el aviso dice cómo arreglarlo sin perder lo escrito. Si borras una misión en marcha, los jugadores la pierden **sin premio** y se les avisa.

### Streamer

**Quién puede:** `zianmanager.admin` y `zianmanager.admin.streamer`. Muestra el estado de Twitch (apagada, conectando, conectada, con error), los canales en directo y las cuentas vinculadas. Permite encender o apagar el modo, el aviso de directo y la visión nocturna, cambiar el intervalo y la probabilidad, y editar tres listas: **Drops** (con peso), **Premios fijos** y **Canjes de puntos**. Para un premio puedes **añadir el objeto de tu mano** o **un comando** de la lista blanca (esto último exige OP 4). Los pesos se suben y bajan con botones (con Mayús, de 10 en 10).

### Skins

**Quién puede:** `zianmanager.admin` y `zianmanager.admin.skins`. Las skins propias son para los NPC.

- **Subir archivo o enlace…:** elige un PNG de la carpeta `zianmanager-skins` de **tu juego** (la del admin que sube, dentro de la carpeta del juego) o pega un enlace `https`. Pon un nombre y elige el modelo: **Slim** (brazos de 3 píxeles) o **Normal** (brazos de 4).
- La skin queda **pendiente**: solo la ven los admins hasta que pulses **Aprobar**. Entonces se puede asignar a un NPC y todos los jugadores la ven.
- **Rechazar** borra el PNG para siempre. No se puede rechazar una skin que use algún NPC.
- También hay cambiar entre Slim y Normal, **Actualizar** y **Deshacer último** (un rechazo no se deshace).

Requisitos del PNG: **64×64 o 64×32 píxeles** y **64 KB como máximo**. Hasta **200 skins** en total y **40 pendientes** a la vez. Los enlaces deben ser `https`, sin usuario, sin puerto distinto del 443 y hacia una dirección pública; se permiten hasta 3 redirecciones y la descarga tiene unos 10 segundos.

![Pantalla de Skins con una skin pendiente y los botones Aprobar y Rechazar](../assets/capturas/manager-skins.png){ loading=lazy }

### Pantallas de los jugadores

| Pantalla | Cómo se abre |
|---|---|
| Mis recompensas | `/zianmanager rewards`. Muestra tus premios pendientes y los que están en revisión. |
| Diálogo y comercio de un NPC | Clic derecho sobre el NPC, a 6 bloques o menos. |
| Cofre de recompensa | Clic derecho (sin Mayús) sobre el cofre. |
| Temporizador | Aparece solo, en un mundo con límite de tiempo. |
| Catálogo de skins | Los jugadores solo ven en él las skins aprobadas. |
