# Configuración de Zian Utilities

Esta página explica cada archivo del mod, cada clave y los **editores que hay dentro del juego**. Hay una sección por módulo.

## Reglas generales

- Los archivos de `config/` están en la carpeta `config/` del servidor. Los datos de jugadores viven en `world/data/zianutilities/` y **no se editan a mano**.
- Casi todos los archivos JSON se crean solos con valores por defecto la primera vez que arranca el servidor.
- **Un archivo roto no se arregla solo.** Si hay una clave desconocida, un valor fuera de rango, un JSON mal escrito o un `formatVersion` de una versión más nueva, el módulo se queda apagado y **no toca nada** (el motivo sale en el registro del servidor).
- Los editores del juego comprueban todo antes de guardar, hacen una **copia de seguridad (hasta 10)** del archivo anterior y apuntan el cambio en un registro (`changes.jsonl`). Casi todos tienen botón **Deshacer**.
- Si editas un archivo a mano con el servidor encendido y un editor estaba abierto, al guardar el editor se da cuenta, vuelve a leer el archivo y descarta lo que habías cambiado en pantalla.
- Un `true`/`false` va sin comillas. Un porcentaje de probabilidad suele ir como fracción (`0.05` = 5 %).

| Archivo | Módulo | ¿Existe sin hacer nada? | Se lee |
|---|---|---|---|
| `zianutilities-pase.json` | Pase | Sí (apagado) | Al arrancar y con `pase admin recargar` |
| `zianutilities-pase-temporada-N.json` | Pase | Se crea el de `temporada-1` | Al usarlo y con `pase admin recargar` |
| `zianutilities-pase-commands.json` | Pase | Se crea vacío | Al usarlo y con `pase admin recargar` |
| `zianutilities-calendario.json` | Diario | Sí (apagado) | Al arrancar y al guardar desde el editor |
| `zianutilities-breeding.json` | Crianza | Sí (apagada) | Al arrancar y con `breeding-admin reload` |
| `zianutilities-raids.json` | Raids | Sí (apagado) | Al arrancar y con `raid reload` |
| `zianutilities-weekly-raids.json` | Raid semanal | Sí (apagada) | Al arrancar y con `raid semanal recargar` |
| `zianutilities-tragaperras.json` | Tragaperras | Sí | Al arrancar y al guardar desde el editor |
| `zianutilities-riding.json` | Monturas | Sí | Al arrancar y con `vuelo recargar` |
| `zianutilities-features.properties` | Misiones y gachas | Sí | **Solo al arrancar** |
| `zianutilities/messages.json` | Mensajes | Sí | Cada 5 segundos |

## Pase de batalla y Tebex

El pase tiene **200 niveles** por defecto, una temporada de **2 meses** y XP ganada por misiones diarias y semanales, jefes y raids. Hay una pista gratis y una premium (la que vende Tebex). Pasados los 200 niveles hay niveles extra con un sorteo de premios.

### `config/zianutilities-pase.json`

Se lee al arrancar el servidor y con `/ZianUtilities pase admin recargar`. El pase está **apagado por defecto**: actívalo con `/ZianUtilities pase admin activar` o desde el editor.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `formatVersion` | número | `3` | Versión del formato. Un archivo antiguo (1 o 2) se actualiza solo y la copia queda en un `.bak` |
| `enabled` | sí/no | `false` | Enciende el pase |
| `xp.levels` | número | `200` | Niveles del pase (1 a 10000) |
| `xp.xpPerLevel` | número | `800` | XP que cuesta cada nivel |
| `xp.dailyCap` | número | `4000` | XP máxima al día (antes del refuerzo) |
| `xp.boostCap` | número | `8000` | Tope de XP de un día con refuerzo. No puede ser menor que `dailyCap` |
| `xp.boostFactor` | número | `2` | Multiplicador en los últimos días de la temporada (1 a 10) |
| `xp.boostDays` | número | `10` | Cuántos días finales de la temporada llevan refuerzo (0 a 365; 0 lo quita) |
| `xp.extraLevelXp` | número | `1500` | XP de cada nivel extra |
| `xp.maxExtraLevels` | número | `100` | Máximo de niveles extra |
| `season.months` | número | `2` | Duración de una temporada, en meses (1 a 24) |
| `season.firstStart` | texto | `""` | Inicio de la primera temporada, como `2026-12-01T00:00:00Z`. Vacío = se alinea con la hora de reinicio diario al crearse la primera temporada |
| `daily.resetTime` | texto | `"04:00"` | Hora (HH:mm) en que empieza el día de misiones |
| `daily.zone` | texto | `""` | Zona horaria, como `Europe/Madrid`. Vacío = la del sistema |
| `streak.enabled` | sí/no | `false` | Racha de días seguidos |
| `afk.seconds` | número | `150` | Segundos quieto para contar como AFK (5 a 3600) |
| `missions.dailyCap` | número | `1400` | XP máxima al día por misiones (no más del 35 % de `xp.dailyCap`) |
| `missions.perDay` | número | `4` | Misiones diarias por jugador (0 a 8) |
| `missions.unlockedDimensions` | lista | `["minecraft:overworld"]` | Dimensiones cuyas misiones pueden salir |
| `missions.pool` | lista | 33 misiones + `travel` apagada | Todas las misiones posibles (ver abajo) |
| `weekly.perWeek` | número | `3` | Retos semanales por jugador (0 a 8) |
| `weekly.weeklyCap` | número | `3000` | XP máxima a la semana por retos |
| `weekly.resetDay` | texto | `"MONDAY"` | Día de reinicio semanal, en inglés (`MONDAY` a `SUNDAY`) |
| `weekly.pool` | lista | 16 retos + `w-travel` apagado | Todos los retos semanales posibles |
| `ui.rouletteEnabled` | sí/no | `true` | Muestra la ruleta al reclamar un premio de nivel extra |
| `boss`, `raid`, `weeklyRaid` | objeto | ver abajo | XP que dan los jefes, las raids y la raid semanal |

Cada una de las tres fuentes (`boss`, `raid`, `weeklyRaid`) lleva `enabled` (sí/no, por defecto `true`), `xp` y `dailyCap`:

| Fuente | `xp` por defecto | `dailyCap` por defecto |
|---|---|---|
| `boss` | `400` | `1600` |
| `raid` | `500` | `1500` |
| `weeklyRaid` | `1500` | `1500` |

Cada misión del `pool` (diaria o semanal) lleva:

| Clave | Qué hace |
|---|---|
| `id` | Nombre técnico único, de 1 a 48 caracteres. No se puede repetir ni entre diarias y semanales |
| `type` | `breakBlocks`, `harvestCrops`, `killMobs`, `breedAnimals`, `trade`, `explore`, `fish`, `deliverItems` o `travel` |
| `filter` | Lista de bloques, objetos o entidades (ids o `#etiquetas`). Vacía = cualquiera. Los tipos `trade`, `explore`, `fish` y `travel` no admiten filtro |
| `target` | Cuántas veces o unidades hay que hacer (de 1 en adelante) |
| `xp` | XP que da al completarla |
| `weight` | Peso en el sorteo (0 a 100.000; 0 = no sale) |
| `enabled` | `false` la deja en el archivo pero no sale |
| `requiresDimension` | Dimensión donde cuenta (por defecto `minecraft:overworld`) |
| `name` | Nombre opcional que verán los jugadores (hasta 64 caracteres) |

La lista por defecto trae 24 misiones del mundo normal, 6 del Nether y 3 del End (las de otras dimensiones solo salen si abres esa dimensión) y 16 retos semanales (10, 4 y 2). Son materias primas, nunca lingotes ni bloques, para que otros mods no puedan duplicarlas. Un archivo con una entrada de «entrega» de lingotes, bloques o pepitas funciona, pero deja un aviso en el registro.

Archivo con los valores por defecto (el `pool` real es más largo; aquí se enseñan dos entradas de cada lista):

```json
{
  "formatVersion": 3,
  "enabled": false,
  "xp": {
    "levels": 200,
    "xpPerLevel": 800,
    "dailyCap": 4000,
    "boostCap": 8000,
    "boostFactor": 2,
    "boostDays": 10,
    "extraLevelXp": 1500,
    "maxExtraLevels": 100
  },
  "season": { "months": 2, "firstStart": "" },
  "daily": { "resetTime": "04:00", "zone": "" },
  "streak": { "enabled": false },
  "afk": { "seconds": 150 },
  "missions": {
    "dailyCap": 1400,
    "perDay": 4,
    "unlockedDimensions": ["minecraft:overworld"],
    "pool": [
      { "id": "mine-iron", "type": "breakBlocks", "filter": ["#minecraft:iron_ores"], "target": 32, "xp": 350, "weight": 10, "enabled": true, "requiresDimension": "minecraft:overworld" },
      { "id": "travel", "type": "travel", "filter": [], "target": 800, "xp": 350, "weight": 10, "enabled": false, "requiresDimension": "minecraft:overworld" }
    ]
  },
  "weekly": {
    "perWeek": 3,
    "weeklyCap": 3000,
    "resetDay": "MONDAY",
    "pool": [
      { "id": "w-mine-iron", "type": "breakBlocks", "filter": ["#minecraft:iron_ores"], "target": 96, "xp": 1000, "weight": 10, "enabled": true, "requiresDimension": "minecraft:overworld" }
    ]
  },
  "ui": { "rouletteEnabled": true },
  "boss": { "enabled": true, "xp": 400, "dailyCap": 1600 },
  "raid": { "enabled": true, "xp": 500, "dailyCap": 1500 },
  "weeklyRaid": { "enabled": true, "xp": 1500, "dailyCap": 1500 }
}
```

### `config/zianutilities-pase-temporada-N.json`

Un archivo por temporada con los premios de cada nivel. El de la primera es `zianutilities-pase-temporada-1.json` y se crea con un ejemplo la primera vez que el pase está activo. Cuando empieza otra temporada (`temporada nueva` o al acabar el plazo), hace falta su archivo (`zianutilities-pase-temporada-2.json`, etc.): **si falta, no se entrega nada de esa temporada** hasta que lo crees (los premios quedan pendientes). Copiar el de la anterior es lo más sencillo.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `formatVersion` | número | `1` | Versión del formato |
| `levelCap` | número | `100` (el ejemplo trae `50`) | Nivel máximo de los Pokémon de premio (1 a 100). Nunca supera el tope del jugador en Zian RCT, si está instalado |
| `levels` | objeto | – | Un apartado por nivel (`"1"`, `"2"`…) con dos listas: `free` (pista gratis) y `premium` |
| `extra.every` | número | `5` | Cada cuántos niveles extra toca un premio del sorteo |
| `extra.loot` | lista | – | Premios del sorteo de los niveles extra. Cada uno lleva `weight`, `reward` y `enabled` |

Ejemplo recortado del archivo que crea el mod (niveles 1 y 25 y parte del sorteo):

```json
{
  "formatVersion": 1,
  "levelCap": 50,
  "levels": {
    "1": {
      "free": [ { "type": "item", "id": "base", "item": "minecraft:bread", "count": 16 } ],
      "premium": [ { "type": "item", "id": "base", "item": "minecraft:diamond", "count": 2 } ]
    },
    "25": {
      "free": [
        { "type": "item", "id": "base", "item": "minecraft:coal", "count": 24 },
        { "type": "item", "id": "diamond", "item": "minecraft:diamond", "count": 2 },
        { "type": "pokemon", "id": "pokemon", "legendary": "none", "level": 10, "alpha": false, "shiny": false, "ignore_generation": false, "ignore_level_cap": false }
      ],
      "premium": [
        { "type": "item", "id": "base", "item": "minecraft:emerald", "count": 8 },
        { "type": "item", "id": "scrap", "item": "minecraft:netherite_scrap", "count": 2 }
      ]
    }
  },
  "extra": {
    "every": 5,
    "loot": [
      { "weight": 30, "reward": { "type": "item", "item": "minecraft:diamond", "count": 4 } },
      { "weight": 25, "reward": { "type": "coins", "currency": "avecoins:goldcoin", "amount": 8 } }
    ]
  }
}
```

El formato de cada premio es común a todo el mod: está en [Premios (formato común)](#premios-formato-comun).

### `config/zianutilities-pase-commands.json`

Lista blanca de comandos que un premio puede ejecutar. Por defecto está vacía, así que **ningún premio de comando funciona** hasta que añadas alguno.

```json
{
  "formatVersion": 1,
  "allowed": []
}
```

- Cada comando va sin la barra inicial, en una línea y con un máximo de 256 caracteres (hasta 200 comandos).
- En el comando puedes usar `{player}` (el nombre del jugador que recibe el premio) y `{uuid}`.
- Solo un **OP de nivel 4** puede cambiar la lista desde el editor. No se puede quitar un comando que algún premio todavía use.

Ejemplo: `"allowed": ["give {player} minecraft:diamond 5", "lp user {player} permission set zian.vip true"]`

### Editor del pase (dentro del juego)

- **Cómo se abre:** `/ZianUtilities pase admin editor`, o la tarjeta «Editor del pase» del menú Zian.
- **Quién puede:** solo OP de nivel 2 (LuckPerms no lo concede; un `false` lo bloquea).
- **Qué se edita:**
    - *Gratis* y *Premium*: los premios de cada nivel (ítems, monedas de AveCoins, comandos, Pokémon y premios aleatorios). Puedes añadir el ítem que llevas en la mano con todos sus datos.
    - *Extra (sorteo)*: la tabla de premios de los niveles extra, con pesos y la probabilidad real al lado.
    - *Misiones* y *Semanales*: añadir, editar, activar o quitar misiones y retos del pool, con su tipo, filtro, objetivo, XP y peso.
    - *Ajustes*: pase activo, misiones por día, retos por semana, topes de XP de misiones y de retos, hora y día de reinicio, ruleta y dimensiones abiertas.
    - *Comandos permitidos*: la lista blanca (solo OP de nivel 4).
- **Cómo guarda:** comprueba todo en el servidor, hace copia del archivo anterior (hasta 10, en `world/data/zianutilities/pase_v1/config-backups`) y lo anota en `changes.jsonl`. Hay botón **Deshacer**. Lo que ya está ganado o planificado no cambia; las misiones de hoy y de esta semana tampoco, hasta el próximo reinicio.
- **Lo que no se edita ahí:** `xp.levels`, `xp.xpPerLevel`, los topes de XP del día, el refuerzo, la duración de la temporada y las fuentes `boss`, `raid` y `weeklyRaid`. Esos se cambian a mano en el archivo y luego `pase admin recargar`.

![Editor del pase, pestaña Gratis](../assets/capturas/utilities-pase-gratis.png){ loading=lazy }
![Editor del pase, pestaña Ajustes](../assets/capturas/utilities-pase-ajustes.png){ loading=lazy }

!!! tip "Tebex"
    Tebex solo tiene que ejecutar el comando `pase admin premium dar <jugador> <temporada> <transacción>` desde la consola al vender, y `premium quitar` al devolver. Ver [Comandos](commands.md#premium-y-tebex). El mod apunta cada transacción para no dar el premium dos veces y deja las compras a medias marcadas para repetir el mismo comando.

## Diario del entrenador (calendario)

Es un calendario de **7 o 28 días** con un premio por día. Se reclama una vez cada día de juego y funciona aunque el pase esté apagado.

### `config/zianutilities-calendario.json`

Se crea con premios de ejemplo en el primer arranque. Está **apagado por defecto**. Se lee al arrancar y se vuelve a leer al guardar desde el editor. **`pase admin recargar` no lo recarga.** El día de juego cambia a la hora `daily.resetTime` del pase (por defecto las 04:00).

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `formatVersion` | número | `1` | Versión del formato |
| `enabled` | sí/no | `false` | Enciende el Diario |
| `cycleDays` | número | `28` | Duración del ciclo: solo `7` o `28` |
| `bigDays` | lista | `[7, 14, 21, 28]` | Días «grandes», destacados con borde dorado (1 a 28) |
| `minOnlineMinutes` | número | `0` | Minutos que hay que estar conectado ese día antes de reclamar (0 a 1440; 0 = sin mínimo) |
| `streak` | sí/no | `true` | Si dejas pasar un día de juego completo, vuelves al día 1. Lo ya entregado no se pierde |
| `onFinish` | texto | `"restart"` | `restart`: empieza un ciclo nuevo al día siguiente. `hold`: no da más premios hasta que un administrador reinicie el Diario |
| `rewards` | objeto | ejemplo | Premios de cada día, en el formato de una temporada. Solo cuenta la lista `free` de cada «nivel» (que es el día, de 1 a 28) |

El ejemplo trae objetos útiles de vanilla cada día, monedas de cobre y hierro de AveCoins en algunos días, monedas de oro los días 7 y 14, un premio aleatorio el día 21 y un Pokémon aleatorio de nivel 20 (sin legendarios) el día 28. Sin AveCoins, todo es de vanilla.

```json
{
  "formatVersion": 1,
  "enabled": false,
  "cycleDays": 28,
  "bigDays": [7, 14, 21, 28],
  "minOnlineMinutes": 0,
  "streak": true,
  "onFinish": "restart",
  "rewards": {
    "formatVersion": 1,
    "levelCap": 100,
    "levels": {
      "1": { "free": [ { "type": "item", "id": "base", "item": "minecraft:bread", "count": 16 } ], "premium": [] },
      "28": { "free": [ { "type": "item", "id": "base", "item": "minecraft:diamond", "count": 2 }, { "type": "pokemon", "id": "pokemon", "legendary": "none", "level": 20, "alpha": false, "shiny": false, "ignore_generation": false, "ignore_level_cap": false } ], "premium": [] }
    },
    "extra": { "every": 5, "loot": [] }
  }
}
```

### Editor del Diario (dentro del juego)

- **Cómo se abre:** desde el editor del pase (`/ZianUtilities pase admin editor`), en la pestaña **Diario**.
- **Quién puede:** solo OP de nivel 2.
- **Qué se edita:** el interruptor, el ciclo de 7 o 28 días, los días grandes, la racha, qué pasa al terminar (Quedarse o Reiniciar) y los minutos mínimos conectado, y los premios de cada día (los mismos tipos que en el pase).
- **Cómo guarda:** con copia (hasta 10, en `world/data/zianutilities/calendario_v1/config-backups`) y registro de cambios. Lo que los jugadores ya han reclamado no cambia.

![Editor del pase, pestaña Diario](../assets/capturas/utilities-pase-diario.png){ loading=lazy }

## Premios (formato común)

El pase, el Diario y los premios extra de las raids describen cada premio igual. Lo normal es crearlos con los editores del juego, pero este es el formato si lo escribes a mano. Cada premio lleva un `type`:

| `type` | Claves | Qué entrega |
|---|---|---|
| `item` | `item`, `count`, `components` (opcional) | Un objeto, con su cantidad y sus datos |
| `coins` | `currency` (como `avecoins:goldcoin`), `amount` | Monedas o tickets de AveCoins |
| `command` | `command` | Un comando de la lista blanca del pase |
| `pokemon` | `species` o `pool`, `legendary` (`any`, `only` o `none`), `level`, `ivs`, `iv_min`, `iv_max`, `min_perfect_ivs`, `alpha`, `shiny`, `ignore_generation`, `ignore_level_cap` | Un Pokémon |
| `random` | `table`: lista de `{ weight, reward, enabled }` | Un premio al azar de una tabla. No se puede anidar dentro de otro `random` ni usar en `extra.loot` |

- En los niveles del pase y del Diario, cada premio necesita un `id` propio (letras, números, `-`, `_` y `.`, máximo 40) que no se repita dentro de su nivel y pista. El mod usa ese `id` para no repetir ni perder premios cuando editas el archivo después.
- Si un ítem ya no existe (por ejemplo, quitaste un mod), ese premio **queda pendiente** hasta que vuelva o lo cambies. Una especie o un comando inválidos sí cierran los premios de la temporada.
- Un Pokémon de premio nunca pasa del menor entre `levelCap` y el tope de nivel del jugador (Zian RCT), salvo con `ignore_level_cap`.
- `weight`: cuanto mayor, más probable. Los editores enseñan el porcentaje real.

## Recompensas y avisos

Las recompensas en monedas de las misiones se pagan por AveCoins y quedan en un registro en `world/data/zianutilities/reward_claims/`. No hay archivo de configuración propio: se gobiernan con `quests.rewards.enabled` (ver más abajo) y se revisan con `/ZianUtilities reward status`.

## Raids y raid semanal

!!! warning "Necesitan Cobblemon Raid Dens"
    Sin Raid Dens no se crean estos archivos y no hay comandos ni editor de raids.

### `config/zianutilities-raids.json`

Duelos con un jefe a golpes, para los tiers altos de Raid Dens. Está **apagado por defecto** y se lee al arrancar y con `/ZianUtilities raid reload`. En el archivo por defecto solo aparecen los tiers 5, 6 y 7; los tiers 1 a 4 usan los mismos números de fábrica aunque no se escriban.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `formatVersion` | número | `5` | Versión del formato (1 a 5) |
| `enabled` | sí/no | `false` | Enciende los duelos |
| `duelFromTier` | número | `5` | A partir de este tier (1 a 7) la raid es un duelo. Los inferiores usan la batalla normal de Raid Dens |
| `respectGenerationFilter` | sí/no | `true` | Respeta el [control de generaciones](#control-de-generaciones) |
| `rewardDelivery` | texto | `"safe"` | `safe`: entrega segura con diario. `raiddens`: entrega de Raid Dens |
| `tiers` | objeto | tiers 5 a 7 | Un apartado por tier, `"1"` a `"7"` |

Cada tier lleva estas claves (todas opcionales; si falta una, se usa su valor de fábrica):

| Clave | Por defecto (tier 5 / 6 / 7) | Rango | Qué hace |
|---|---|---|---|
| `timeLimitSeconds` | 240 / 300 / 360 | 10 a 3600 | Tiempo límite del duelo |
| `bossHealth` | 200 / 300 / 400 | 1 a 1.000.000 | Vida del jefe |
| `bossDamage` | 6 / 8 / 10 | 0,5 a 1000 | Daño del jefe |
| `attackIntervalTicks` | 50 | 10 a 1200 | Ticks entre ataques (20 ticks = 1 s) |
| `telegraphTicks` | 20 | 5 a 200 | Ticks de aviso antes de cada ataque |
| `maxDamagePerHitFraction` | 0.15 | más de 0 hasta 1 | Tope del golpe de un jugador, como fracción de la vida del jefe |
| `cooldownMinutes` | 60 | 0 a 525.600 | Espera entre intentos del mismo jugador |
| `minPlayerLevel` | 0 | 0 a 1000 | Nivel de XP mínimo para entrar (0 = sin mínimo) |
| `minArmor` | 0 | 0 a 40 | Armadura mínima para entrar (0 = sin mínimo) |
| `attackAnimations` | `true` | sí/no | Animaciones de ataque |
| `bossArmor` | 0 | 0 a 30 | Armadura del jefe |
| `rewardChance` | 0.70 / 0.60 / 0.45 | 0 a 1 | Probabilidad de ganar el Pokémon de premio |
| `rewardIvMin` | 18 / 22 / 25 | 0 a 31 | IV mínimo de cada estadística |
| `rewardIvMax` | 31 | hasta 31 | IV máximo |
| `rewardPerfectIvs` | 0 | 0 a 6 | Cuántas estadísticas salen a 31 seguro |
| `rewardLevel` | (lo decide Raid Dens) | 1 a 100 | Nivel del Pokémon de premio |
| `phases` | 3 fases | 1 a 8 | Fases del jefe (ver abajo) |
| `extraRewards` | `[]` | hasta 100 | Premios extra: se sortea uno por victoria. Formato de [premios](#premios-formato-comun), con `weight` de 1 a 1.000.000 |

Cada fase lleva `hpBelow` (la fase empieza cuando la vida baja de esa fracción), `damageMult`, `intervalMult` y `radius`. La primera fase debe empezar en `1`. Las de fábrica son `1 / 1 / 1 / 3.5`, `0.66 / 1.15 / 0.8 / 4` y `0.33 / 1.3 / 0.6 / 4.5`.

```json
{
  "formatVersion": 5,
  "enabled": false,
  "duelFromTier": 5,
  "respectGenerationFilter": true,
  "rewardDelivery": "safe",
  "tiers": {
    "5": {
      "timeLimitSeconds": 240,
      "bossHealth": 200,
      "bossDamage": 6,
      "attackIntervalTicks": 50,
      "telegraphTicks": 20,
      "maxDamagePerHitFraction": 0.15,
      "cooldownMinutes": 60,
      "minPlayerLevel": 0,
      "minArmor": 0,
      "attackAnimations": true,
      "bossArmor": 0,
      "rewardChance": 0.7,
      "rewardIvMin": 18,
      "rewardIvMax": 31,
      "rewardPerfectIvs": 0,
      "phases": [
        { "hpBelow": 1, "damageMult": 1, "intervalMult": 1, "radius": 3.5 },
        { "hpBelow": 0.66, "damageMult": 1.15, "intervalMult": 0.8, "radius": 4 },
        { "hpBelow": 0.33, "damageMult": 1.3, "intervalMult": 0.6, "radius": 4.5 }
      ],
      "extraRewards": []
    }
  }
}
```

Los tiers 6 y 7 son iguales salvo los números de la tabla de arriba.

### `config/zianutilities-weekly-raids.json`

Una raid que rota cada semana, con cola de jugadores. Está **apagada** y se lee al arrancar y con `/ZianUtilities raid semanal recargar`. La raid activa trabaja con una copia congelada hasta la siguiente rotación. Si activas la raid semanal (`enabled: true`) la lista `raids` no puede estar vacía.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `formatVersion` | número | `4` | Versión del formato |
| `enabled` | sí/no | `false` | Enciende la raid semanal |
| `rotation.dayOfWeek` | texto | `"MONDAY"` | Día de la rotación, en inglés |
| `rotation.time` | texto | `"04:00"` | Hora de la rotación |
| `rotation.zone` | texto | `""` | Zona horaria. Vacío = la del sistema |
| `rotation.pickOrder` | texto | `"SEQUENTIAL"` | `SEQUENTIAL` (en orden) o `RANDOM_NO_REPEAT` (al azar sin repetir) |
| `rotation.announce` | sí/no | `true` | Anunciar la raid nueva |
| `entrance.dimension` | texto | `"minecraft:overworld"` | Dimensión de la entrada |
| `entrance.x`, `y`, `z`, `yaw` | número | `0.5`, `80`, `0.5`, `180` | Posición y giro de la entrada |
| `limits.attemptsPerWeek` | número | `3` | Intentos por jugador y semana (0 = sin límite, hasta 10000) |
| `limits.rewardsPerWeek` | número | `1` | Premios por jugador y semana (0 = sin límite) |
| `queue.turnSeconds` | número | `30` | Segundos para entrar cuando te llaman (30 a 600) |
| `queue.maxTurnMinutes` | número | `15` | Minutos máximos por turno (1 a 120) |
| `raids` | lista | una de ejemplo | Las raids de la rotación |

Cada raid de la lista lleva:

| Clave | Qué hace |
|---|---|
| `id` | Nombre técnico (`a-z`, `0-9`, `_`, `-`, hasta 40). Único |
| `displayName` | Nombre visible (1 a 80 caracteres) |
| `mode` | `DUEL` (por defecto) o `BATTLE` (batalla normal de Raid Dens) |
| `boss` | El jefe, con las claves de Raid Dens: `pokemon` (con `species`, `level` de 1 a 100, `moves`…), `raid_tier` (`TIER_ONE` a `TIER_SEVEN`), `raid_type` (por ejemplo `FIRE`), `health_multi`, `lives`, `required_damage` (de 0 a 1), `scale`, `loot_table`… |
| `duel` | Números del duelo (como en un tier de `zianutilities-raids.json`, sin la espera). Solo con `mode` `DUEL` |
| `limits` | `attemptsPerWeek` y `rewardsPerWeek` propios de esta raid |
| `extraRewards` | Premios extra de esta raid |
| `alphaBoss`, `shinyBoss` | El jefe es alfa o shiny |
| `alphaRewardChance`, `shinyRewardChance` | Probabilidad (0 a 1) de que el Pokémon ganado sea alfa o shiny |
| `rewardChance`, `rewardIvMin`, `rewardIvMax`, `rewardPerfectIvs`, `rewardLevel` | Como en un tier. Por defecto, 40 % de probabilidad y IVs de 25 a 31 |

Archivo por defecto:

```json
{
  "formatVersion": 4,
  "enabled": false,
  "rotation": { "dayOfWeek": "MONDAY", "time": "04:00", "zone": "", "pickOrder": "SEQUENTIAL", "announce": true },
  "entrance": { "dimension": "minecraft:overworld", "x": 0.5, "y": 80.0, "z": 0.5, "yaw": 180.0 },
  "limits": { "attemptsPerWeek": 3, "rewardsPerWeek": 1 },
  "queue": { "turnSeconds": 30, "maxTurnMinutes": 15 },
  "raids": [
    {
      "id": "semana-charizard",
      "displayName": "Furia de Charizard",
      "mode": "DUEL",
      "boss": {
        "pokemon": { "species": "charizard", "level": 90, "moves": ["flareblitz", "dragonclaw", "roost", "airslash"] },
        "raid_tier": "TIER_FIVE",
        "raid_type": "FIRE",
        "health_multi": 25,
        "lives": 3,
        "required_damage": 0.2,
        "scale": 1.5
      },
      "duel": { "timeLimitSeconds": 240, "bossHealth": 200, "bossDamage": 6.0, "attackIntervalTicks": 50, "telegraphTicks": 20, "maxDamagePerHitFraction": 0.15 }
    }
  ]
}
```

!!! warning "Pendiente"
    Falta la lista completa de claves que admite `raids[].boss` (las del formato de datos de Raid Dens) y de su tabla de botín. El mod acepta las que conoce y pasa las demás a Raid Dens sin tocarlas, avisando en el registro.

### Editor de raids (dentro del juego)

- **Cómo se abre:** `/ZianUtilities raid admin editor`, o la tarjeta «Editor de raids» del menú Zian.
- **Quién puede:** solo OP de nivel 2. **Exige tener Cobblemon Raid Dens instalado**; si no, avisa.
- **Qué se edita:** los duelos (activar, tier desde el que empiezan, filtro de generaciones, entrega de premios), los números de cada tier (tiempo, vida y daño del jefe, fases, ataques, requisitos, premio y premios extra), y la raid semanal (rotación, entrada, límites, cola y cada raid con su jefe, modo y premios).
- **Cómo guarda:** comprueba todo, hace copia de cada archivo (hasta 10, en `world/data/zianutilities/raids_v1/config-backups`) y lo anota en el registro. Hay **Deshacer**; también existen `raid config deshacer` y `raid semanal deshacer`.

![Editor de raids](../assets/capturas/utilities-raids-editor.png){ loading=lazy }

## Tragaperras

El bloque **Tragaperras** (`zianutilities:slot_machine`) lo coloca un administrador (se obtiene con `/ZianUtilities tragaperras dar`). Cada máquina usa un **perfil**: precio, espera y tabla de premios.

### `config/zianutilities-tragaperras.json`

Se crea con un perfil de ejemplo. Se lee al arrancar y al guardar desde el editor. Si el archivo no es válido, la tragaperras se queda cerrada (las máquinas no giran) y el archivo no se toca.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `formatVersion` | número | `2` | Versión del formato |
| `profiles` | lista | un perfil `basica` | De 1 a 16 perfiles |
| `profiles[].id` | texto | `basica` | Nombre técnico: `a-z`, `0-9`, `_` y `-`, de 1 a 32 |
| `profiles[].name` | texto | `Básica` | Nombre que ven los jugadores (1 a 32 caracteres) |
| `profiles[].price` | objeto | 1 moneda de oro | Qué cuesta una tirada. `type` es `avecoins` (con `currency`) o `item` (con `item`), y `amount` de 1 a 100.000. Nunca es gratis |
| `profiles[].cooldownTicks` | número | `100` | Espera entre tiradas del mismo jugador, en ticks (20 a 72.000; 20 ticks = 1 s) |
| `profiles[].alwaysWins` | sí/no | `false` | Modo «Siempre premia»: no puede haber filas «sin premio» |
| `profiles[].prizes` | lista | 6 filas | De 1 a 24 filas de premio |

Cada fila de premio lleva `weight` (1 a 1.000.000) y un `type`:

| `type` | Claves además de `weight` |
|---|---|
| `none` | – (la tirada no da nada) |
| `item` | `symbol`, `item`, `count` (1 a 6400) |
| `avecoins` | `symbol`, `currency`, `amount` (1 a 1.000.000) |
| `pokemon` | `symbol`, `species`, `level` (1 a 100), `shiny` |

Los símbolos posibles son `siete`, `campana`, `cereza`, `diamante`, `barra` y `estrella`.

```json
{
  "formatVersion": 2,
  "profiles": [
    {
      "id": "basica",
      "name": "Básica",
      "price": { "type": "avecoins", "currency": "avecoins:goldcoin", "amount": 1 },
      "cooldownTicks": 100,
      "alwaysWins": false,
      "prizes": [
        { "type": "none", "weight": 55 },
        { "type": "item", "weight": 20, "symbol": "cereza", "item": "minecraft:iron_ingot", "count": 4 },
        { "type": "item", "weight": 10, "symbol": "campana", "item": "minecraft:gold_ingot", "count": 3 },
        { "type": "avecoins", "weight": 8, "symbol": "barra", "currency": "avecoins:goldcoin", "amount": 3 },
        { "type": "item", "weight": 5, "symbol": "diamante", "item": "minecraft:diamond", "count": 1 },
        { "type": "avecoins", "weight": 2, "symbol": "siete", "currency": "avecoins:goldcoin", "amount": 20 }
      ]
    }
  ]
}
```

Un perfil con un objeto, una moneda o una especie que no existen en tu servidor no gira (queda en el registro con el motivo). Los premios Pokémon respetan el control de generaciones y se entregan por la entrega segura con diario.

### Editor de tragaperras (dentro del juego)

- **Cómo se abre:** Mayús + clic derecho sobre la máquina, o `/ZianUtilities tragaperras editor` mirándola (a menos de 6 bloques).
- **Quién puede:** solo OP de nivel 2.
- **Qué se edita:** los perfiles (nuevo, duplicar, borrar), su nombre, precio, espera, modo y filas de premio con su peso y la probabilidad real; y qué perfil usa la máquina que miras («Asignar a la máquina»).
- **Cómo guarda:** comprueba todo (incluidos objetos y especies), hace copia (hasta 10, en `config/zianutilities/tragaperras-backups`) y lo anota en `config/zianutilities/tragaperras-changes.jsonl`. Hay **Deshacer**. Lo que los jugadores ya han ganado no cambia.

![Editor de la tragaperras](../assets/capturas/utilities-tragaperras-editor.png){ loading=lazy }

## Gacha

Una gacha es un catálogo de premios al que se paga con un **ticket** de AveCoins (`avecoins:goldticket`, `avecoins:diamondticket` o `avecoins:netheriteticket`). No hay archivo JSON: las gachas se crean y se editan desde la pantalla y se guardan en `world/data/zianutilities/gacha_v1/pools.nbt`.

Su interruptor está en [`zianutilities-features.properties`](#interruptores-de-misiones-y-gachas): `gachas.enabled` (el módulo) y `gachas.payments.enabled` (cobrar las tiradas; apagado, los jugadores no pueden tirar).

### Editor de gachas (dentro del juego)

- **Cómo se abre:** `/ZianUtilities gacha` o la tarjeta Gachas del menú. Un administrador ve además los botones de edición.
- **Quién puede editar:** solo OP de nivel 2.
- **Qué se edita:** crear y eliminar gachas (hasta 8), el ticket y su coste, los premios (hasta 12, con su peso; el objeto que llevas en la mano se añade con **Añadir objeto en mano**), el icono (**Icono en mano**) y la descripción (hasta 160 caracteres, **Guardar texto**).
- **Borrador y publicar:** cambiar los premios deja la gacha en **Borrador**; hasta que no pulses **Publicar**, los jugadores no la ven. Los jugadores ven las probabilidades antes de gastar un ticket.
- **Cómo guarda:** con copia (hasta 10, en `world/data/zianutilities/gacha_v1/config-backups`) y registro de cambios. **Deshacer** restaura el estado anterior de todas las gachas.

<!-- captura: pantalla de gacha en modo administrador -->

## Crianza

### `config/zianutilities-breeding.json`

Crianza de Pokémon con espera. Está **apagada por defecto**. Se lee al arrancar y con `/ZianUtilities breeding-admin reload`. Las crianzas ya empezadas conservan los tiempos con los que empezaron. Un archivo inválido se rechaza al leerlo.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `enabled` | sí/no | `false` | Enciende la crianza. Apagada, nadie empieza ni recoge, y las que están en curso esperan |
| `balanceRevision` | número | `1` | Número interno del equilibrio. No lo cambies |
| `respectGenerationRestrictions` | sí/no | `false` | Si es `true`, las crías respetan el control de generaciones |
| `baseMinutes` | número | `720` | Minutos de espera sin acelerar (720 = 12 horas). De 120 a 525.600 |
| `minimumMinutes` | número | `120` | Minutos que siempre hay que esperar aunque aceleres (2 horas como mínimo). No puede pasar de `baseMinutes` |
| `defaultSlots` | número | `1` | Crianzas a la vez de un jugador normal (de 1 a 8) |
| `vipSlots` | número | `2` | Crianzas a la vez con el permiso de ranuras VIP. Entre `defaultSlots` y `maxSlots` |
| `maxSlots` | número | `8` | Tope absoluto (máximo 8) |
| `alphaChance` | número | `0.05` | Probabilidad (0 a 1) de que una cría salga alfa |
| `currencyReductionsMinutes` | objeto | 8 monedas | Minutos que quita cada unidad de cada moneda o ticket (de 1 a 525.600; hasta 128 monedas) |

Una moneda que no aparezca en `currencyReductionsMinutes` **no sirve para acelerar** (nunca sale gratis).

```json
{
  "enabled": false,
  "balanceRevision": 1,
  "respectGenerationRestrictions": false,
  "baseMinutes": 720,
  "minimumMinutes": 120,
  "defaultSlots": 1,
  "vipSlots": 2,
  "maxSlots": 8,
  "alphaChance": 0.05,
  "currencyReductionsMinutes": {
    "avecoins:coppercoin": 2,
    "avecoins:ironcoin": 5,
    "avecoins:goldcoin": 10,
    "avecoins:diamondcoin": 20,
    "avecoins:netheritecoin": 40,
    "avecoins:goldticket": 60,
    "avecoins:diamondticket": 120,
    "avecoins:netheriteticket": 220
  }
}
```

!!! note "Actualización desde la versión anterior"
    Si el archivo trae el valor antiguo de 24 horas y las monedas antiguas sin tocar, el mod lo pasa solo a 12 horas con las ocho monedas actuales y guarda el original como `zianutilities-breeding.json.before-12h.json`. Los valores personalizados no se tocan.

Las **ranuras** de cada jugador salen así: `defaultSlots`, o `vipSlots` con `zianutilities.breeding.slots.vip`, o N con `zianutilities.breeding.slots.N` explícito; nunca más de `maxSlots`. Ver [Permisos](permissions.md).

### Editor de crianza (dentro del juego)

- **Cómo se abre:** `/ZianUtilities breeding-admin editor`, o la tarjeta «Editor de crianza» del menú Zian.
- **Quién puede:** OP de nivel 2 o quien tenga `zianutilities.breeding.admin`.
- **Qué se edita:** pestaña *General* (crianza activada, respetar generaciones activas, tiempo base y mínimo en horas, ranuras normales, VIP y máximas, probabilidad de alfa) y pestaña *Monedas* (qué monedas aceleran y cuántos minutos quita cada unidad).
- **Cómo guarda:** comprueba todo en el servidor, guarda con copia (hasta 10, en `world/data/zianutilities/breeding_v1/config-backups`), anota el cambio y **lo aplica sin reiniciar**. Si el archivo cambió mientras editabas, descarta tus cambios y lo vuelve a leer. Hay **Deshacer** y **Valores por defecto** (que solo cambia la pantalla hasta que pulses Guardar).

![Editor de crianza, pestaña Monedas](../assets/capturas/utilities-crianza-monedas.png){ loading=lazy }

## Misiones

Las misiones globales (la tarjeta Misiones del menú) son misiones de captura que cambian cada semana y pagan en AveCoins. No tienen editor en el juego.

### `config/zianutilities-features.properties` { #interruptores-de-misiones-y-gachas }

Interruptores del servidor. **Solo se lee al arrancar**: reinicia después de cambiarlo. Si el archivo falta, se crea con todo en `true`. **Si no se puede leer, le falta una clave o tiene un valor distinto de `true` o `false`, todas las funciones y sus pagos quedan desactivados.**

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `quests.enabled` | sí/no | `true` | Misiones globales |
| `quests.rewards.enabled` | sí/no | `true` | Pago de las recompensas de las misiones |
| `gachas.enabled` | sí/no | `true` | Gachas |
| `gachas.payments.enabled` | sí/no | `true` | Cobro de las tiradas de gacha |

```properties
quests.enabled=true
quests.rewards.enabled=true
gachas.enabled=true
gachas.payments.enabled=true
```

### Recompensas de las misiones (en el mundo)

Las monedas que pagan las misiones están en archivos `config.properties` dentro del mundo. Se crean solos con valores por defecto. Conviene editarlos con el servidor **parado**.

| Archivo | Claves | Por defecto |
|---|---|---|
| `world/data/zianutilities/global_quest_v1/config.properties` | `capture.currency`, `capture.amount`, `battle.currency`, `battle.amount` | `avecoins:coppercoin`, cantidad `1` en las dos |
| (el mismo) | `species.mode` | `world_spawn_pool` (especies de las apariciones del mundo) o `configured` |
| (el mismo) | `species.gen1` … `species.gen9` | Lista de especies por generación, separadas por comas, como `cobblemon:caterpie,cobblemon:pidgey` |
| `world/data/zianutilities/progression_quests_v1/config.properties` | `weekly.capture.currency` y `.amount`, `weekly.battle.currency` y `.amount`, `campaign.chapter1` a `chapter3` (`.currency` y `.amount`) | Moneda de cobre; cantidades 5 y 10 en las semanales, y 5, 10 y 15 en los capítulos |

## Control de generaciones

No hay archivo de configuración: el estado se guarda en el mundo (`world/data/zianutilities_generation_state`) y se cambia con `/ZianUtilities generation enable|disable <gen>`. Ver [Comandos](commands.md#control-de-generaciones).

!!! warning "Mundo nuevo"
    Empieza sin ninguna generación activa. Mientras no actives alguna, el mod cancela las apariciones naturales, de pesca y de PokéSnack de Cobblemon. Actívalas antes de abrir el servidor.

Lo respetan: las apariciones naturales, la pesca, PokéSnack, Cobblenav, las raids (`respectGenerationFilter`), la crianza (`respectGenerationRestrictions`) y los premios Pokémon del pase y de la tragaperras.

## Vuelo y movimiento de las monturas

### `config/zianutilities-riding.json`

Limita la velocidad y la estamina de **todas** las monturas Pokémon. Se crea al arrancar y se lee al arrancar y con `/ZianUtilities vuelo recargar`. Cada comando de `vuelo` lo reescribe. Los jugadores lo reciben al entrar.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `enabled` | sí/no | `true` | Aplica los límites. En `false`, las monturas van a su ritmo normal |
| `speedPercent` | número | `65` | Porcentaje de velocidad (25 a 100) |
| `staminaPercent` | número | `60` | Porcentaje de estamina máxima (20 a 100) |
| `flightBlocked` | sí/no | `false` | En `true`, nadie despega: las monturas van por tierra y agua y solo planean |
| `formatVersion` | número | `2` | Versión del formato. Un archivo anterior (sin versión) mantiene sus números |

```json
{
  "enabled": true,
  "speedPercent": 65,
  "staminaPercent": 60,
  "flightBlocked": false,
  "formatVersion": 2
}
```

!!! warning "Límites activos de fábrica"
    En un servidor nuevo los límites ya vienen activos (65 % de velocidad y 60 % de estamina). Si no los quieres, usa `/ZianUtilities vuelo desactivar`.

No hay editor en el juego: se gestiona con comandos.

## Almacenamiento

Los datos de los jugadores del mod pueden pasarse a una base de datos SQLite (necesita Zian Core). Se hace con el servidor parado y con copia. Los comandos `/zianstorage utilities` solo muestran el estado y fijan la retención (7 a 3650 días de historial, 1 a 3650 de inactivos) en `world/zian-storage/storage.properties`.

!!! warning "Pendiente"
    Falta documentar el procedimiento para pasar los datos a SQLite y para limpiar la base de datos, porque el código lo trae como herramienta de mantenimiento externa y no como comando del juego.

## Mensajes del mod

### `config/zianutilities/messages.json`

Cambia el prefijo que llevan los mensajes del mod en el chat (`✦ Rassvet » mensaje`). Se lee cada 5 segundos, sin reiniciar. Si el archivo no es válido, se conserva el último prefijo bueno.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `prefix` | texto | `"Rassvet"` | Nombre que aparece en los mensajes. De 1 a 32 caracteres, sin caracteres de control |

```json
{
  "prefix": "Rassvet"
}
```

!!! tip "Pon el nombre de tu servidor"
    Cambia `Rassvet` por el nombre de tu servidor para que los jugadores lo vean en cada mensaje.
