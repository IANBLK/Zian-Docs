# Configuración de Zian RCT

## Resumen de archivos

| Archivo | Para qué sirve | Cuándo se lee |
|---|---|---|
| `config/zianrct.json` | Perfil de la Liga, cadena de líderes, medallas y mensajes. | Al cargar el mod, al arrancar el servidor y con `/zianrct reload` (de todo o nada). |
| `config/zianrct/messages.json` | Prefijo de los mensajes del chat. | Se vuelve a leer solo, como mucho cada 5 segundos. |
| `config/zianrct-rewards.json` | Premios de los entrenadores. | Al arrancar y con `/zianrct reward reload`. Los editores del juego lo actualizan al momento. |
| `config/zianrct-trainer-options.json` | Formato de batalla (individual o doble) por entrenador. | Al arrancar. El Gestor de NPC lo actualiza al momento. |
| `config/zianrct-custom-trainers.json` | Entrenadores propios (máximo 64). | Al arrancar. El editor de entrenador propio lo actualiza al momento. |

!!! tip "Cómo cambiar la configuración con seguridad"
    Para `zianrct.json` y `zianrct-rewards.json`: edita el archivo, guarda y ejecuta el comando de recarga. Si hay un error, el comando lo dice y no aplica nada. Para los otros dos archivos, usa las pantallas del juego (ver más abajo): son más seguras que editar a mano.

!!! warning "Un `zianrct.json` inválido impide arrancar"
    En un servidor dedicado, si `zianrct.json` tiene un error el servidor se detiene al arrancar y el registro indica qué clave falla. Las claves desconocidas también se rechazan.

## `config/zianrct.json`

Se crea con los valores por defecto la primera vez. Se escribe de forma segura (primero a un archivo temporal).

### Claves

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `schemaVersion` | número | `1` | Versión del formato. Debe ser `1`. |
| `activeProfile` | texto | `"rassvet"` | Perfil que se usa. Debe existir en `profiles` (máximo 64 caracteres). |
| `profiles` | objeto | un perfil `rassvet` | Perfiles disponibles. Hace falta al menos uno. |
| `profiles.<perfil>.initialCap` | número | `10` | Tope de nivel inicial (de 1 a 100). |
| `profiles.<perfil>.step` | número | `10` | Cuánto sube el tope con cada líder (mayor que 0). |
| `profiles.<perfil>.maxCap` | número | `100` | Tope máximo (entre `initialCap` y 100). |
| `profiles.<perfil>.series` | texto | `"rassvet"` | Serie de entrenadores de RCT. No puede estar vacío. |
| `profiles.<perfil>.chain` | lista | los 10 líderes | Orden en que se derrota a los entrenadores. Mínimo 1. |
| `profiles.<perfil>.chain[].trainer` | texto | ver ejemplo | Id del entrenador. Solo letras minúsculas, números, `_`, `.` y `-`; sin repetir. |
| `profiles.<perfil>.chain[].unlockCap` | número (opcional) | calculado | Tope que se desbloquea al vencerlo. Si no lo pones: `initialCap + step × posición`, sin pasar de `maxCap`. No puede bajar de un paso al siguiente. |
| `profiles.<perfil>.medals` | lista | 10 medallas | Medallas del perfil (máximo 64). |
| `profiles.<perfil>.medals[].id` | texto | `"novato"`… | Id único de la medalla. |
| `profiles.<perfil>.medals[].trainer` | texto | `rassvet_leader_novato`… | Entrenador que la da. Debe estar en `chain`; una medalla por entrenador. |
| `profiles.<perfil>.medals[].trainerName` | texto (opcional) | `"Novato"`… | Nombre que se muestra del entrenador (máximo 64). |
| `profiles.<perfil>.medals[].name` | texto | `"Medalla Novato"`… | Nombre de la medalla (máximo 256). |
| `profiles.<perfil>.medals[].description` | texto | frase de cada líder | Descripción en el Medallero (máximo 1024). |
| `profiles.<perfil>.medals[].texture` | texto (opcional) | `zianrct:textures/gui/medals/<id>.png` | Imagen de la medalla (máximo 256). |
| `profiles.<perfil>.medals[].color` | texto (opcional) | sin color | Color de la medalla (máximo 16 caracteres). |
| `profiles.<perfil>.medals[].order` | número | de 0 a 9 | Posición en el Medallero. Único y no negativo. |
| `profiles.<perfil>.giveMedalItem` | sí/no | `false` | Reservada. Es una clave sin efecto: se valida pero no hace nada, ponga lo que pongas. |
| `messages.capUnlocked` | texto | `"Has desbloqueado el nivel {cap}."` | Solo admite `{cap}`. A partir de RCT 0.3.1 se envía al ganar un combate que sube tu tope de nivel, con `{cap}` = el tope nuevo. |
| `messages.medalObtained` | texto | `"Has obtenido {medal}."` | Mensaje al ganar una medalla. Solo admite `{medal}`. |
| `messages.reloadSuccess` | texto | `"Configuración de Zian RCT recargada correctamente."` | Mensaje de recarga correcta. No admite marcadores. |
| `messages.currentCap` | texto | `"Tu tope de nivel actual es {cap}."` | Respuesta de `/zianrct cap get`. Solo admite `{cap}`. |

Con los valores por defecto, los topes que se desbloquean son 20, 30, 40, 50, 60, 70, 80, 90, 100 y 100 (el último líder es la maestra Aurelia).

El tamaño total de las medallas del perfil activo tiene un límite de 256 KiB al enviarse a los jugadores. Con 64 medallas y textos normales no se llega.

### Ejemplo con los valores por defecto

```json
{
  "schemaVersion": 1,
  "activeProfile": "rassvet",
  "profiles": {
    "rassvet": {
      "initialCap": 10,
      "step": 10,
      "maxCap": 100,
      "series": "rassvet",
      "chain": [
        {
          "trainer": "rassvet_leader_novato"
        },
        {
          "trainer": "rassvet_leader_ferrum"
        },
        {
          "trainer": "rassvet_leader_aquila"
        },
        {
          "trainer": "rassvet_leader_voltar"
        },
        {
          "trainer": "rassvet_leader_engranaje"
        },
        {
          "trainer": "rassvet_leader_bruma"
        },
        {
          "trainer": "rassvet_leader_cognitus"
        },
        {
          "trainer": "rassvet_leader_forjax"
        },
        {
          "trainer": "rassvet_leader_glacius"
        },
        {
          "trainer": "rassvet_master_aurelia"
        }
      ],
      "medals": [
        {
          "id": "novato",
          "trainer": "rassvet_leader_novato",
          "trainerName": "Novato",
          "name": "Medalla Novato",
          "description": "Derrota a Novato, líder del primer gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/novato.png",
          "order": 0
        },
        {
          "id": "ferrum",
          "trainer": "rassvet_leader_ferrum",
          "trainerName": "Ferrum",
          "name": "Medalla Ferrum",
          "description": "Derrota a Ferrum, líder del segundo gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/ferrum.png",
          "order": 1
        },
        {
          "id": "aquila",
          "trainer": "rassvet_leader_aquila",
          "trainerName": "Aquila",
          "name": "Medalla Aquila",
          "description": "Derrota a Aquila, líder del tercer gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/aquila.png",
          "order": 2
        },
        {
          "id": "voltar",
          "trainer": "rassvet_leader_voltar",
          "trainerName": "Voltar",
          "name": "Medalla Voltar",
          "description": "Derrota a Voltar, líder del cuarto gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/voltar.png",
          "order": 3
        },
        {
          "id": "engranaje",
          "trainer": "rassvet_leader_engranaje",
          "trainerName": "Engranaje",
          "name": "Medalla Engranaje",
          "description": "Derrota a Engranaje, líder del quinto gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/engranaje.png",
          "order": 4
        },
        {
          "id": "bruma",
          "trainer": "rassvet_leader_bruma",
          "trainerName": "Bruma",
          "name": "Medalla Bruma",
          "description": "Derrota a Bruma, líder del sexto gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/bruma.png",
          "order": 5
        },
        {
          "id": "cognitus",
          "trainer": "rassvet_leader_cognitus",
          "trainerName": "Cognitus",
          "name": "Medalla Cognitus",
          "description": "Derrota a Cognitus, líder del séptimo gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/cognitus.png",
          "order": 6
        },
        {
          "id": "forjax",
          "trainer": "rassvet_leader_forjax",
          "trainerName": "Forjax",
          "name": "Medalla Forjax",
          "description": "Derrota a Forjax, líder del octavo gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/forjax.png",
          "order": 7
        },
        {
          "id": "glacius",
          "trainer": "rassvet_leader_glacius",
          "trainerName": "Glacius",
          "name": "Medalla Glacius",
          "description": "Derrota a Glacius, líder del noveno gimnasio de la Liga Rassvet.",
          "texture": "zianrct:textures/gui/medals/glacius.png",
          "order": 8
        },
        {
          "id": "aurelia",
          "trainer": "rassvet_master_aurelia",
          "trainerName": "Aurelia",
          "name": "Medalla Aurelia",
          "description": "Derrota a Aurelia, Maestra de la Liga Rassvet, para obtener la medalla final.",
          "texture": "zianrct:textures/gui/medals/aurelia.png",
          "order": 9
        }
      ],
      "giveMedalItem": false
    }
  },
  "messages": {
    "capUnlocked": "Has desbloqueado el nivel {cap}.",
    "medalObtained": "Has obtenido {medal}.",
    "reloadSuccess": "Configuración de Zian RCT recargada correctamente.",
    "currentCap": "Tu tope de nivel actual es {cap}."
  }
}
```

## `config/zianrct/messages.json`

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `prefix` | texto | `"Rassvet"` | Nombre que aparece delante de los mensajes del mod. De 1 a 32 caracteres, sin caracteres de control. |

```json
{
  "prefix": "Rassvet"
}
```

El archivo no puede superar 4096 bytes. Si un cambio es inválido, el mod conserva el último prefijo válido y avisa en el registro.

## `config/zianrct-rewards.json`

Premios que cobra el jugador al vencer a cada entrenador. Lo crea el mod con premios de ejemplo para los diez líderes. Puedes editarlo a mano (y después `/zianrct reward reload`), con los comandos de premios o desde el Gestor de NPC.

!!! warning "Las claves deben estar todas"
    Cada entrenador debe llevar las cinco claves de la tabla. Una clave que falte o sobre hace que el archivo se rechace. El archivo no puede superar 1 MiB.

### Claves

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `schemaVersion` | número | `3` | Versión del formato. Los archivos antiguos (1 o 2) se migran solos y se guarda una copia `zianrct-rewards.json.v<N>.bak`. |
| `enabled` | sí/no | `true` | Activa o desactiva el sistema de premios. |
| `trainers` | objeto | un premio por cada líder | Premio de cada entrenador, por id. Máximo 256. |
| `trainers.<id>.currency` | texto | `"avecoins:coppercoin"` | Moneda de AveCoins, con el formato `espacio:nombre`. Puede ir vacía si no hay monedas. |
| `trainers.<id>.coins` | número | de 100 a 1000 | Cantidad de monedas (de 0 a 1728). Si es mayor que 0 hace falta moneda. |
| `trainers.<id>.items` | lista de textos | `[]` | Objetos del premio (máximo 8). Los añade el editor desde tu mano. |
| `trainers.<id>.mode` | texto | `"UNIQUE"` | `UNIQUE` se cobra una vez por jugador; `REPEAT` se puede volver a cobrar tras la espera. |
| `trainers.<id>.cooldownMinutes` | número | `0` | Espera en minutos. Debe ser `0` con `UNIQUE` y de 1 a 43200 con `REPEAT` al validar el archivo. Por comando o desde el Gestor de NPC el mínimo es 10 minutos. |

Por defecto cada líder paga 100, 150, 200, 250, 300, 350, 400, 450 y 500 monedas de cobre por orden, y la maestra Aurelia 1000.

### Ejemplo con los valores por defecto

```json
{
  "schemaVersion": 3,
  "enabled": true,
  "trainers": {
    "rassvet_leader_novato": {
      "currency": "avecoins:coppercoin",
      "coins": 100,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_leader_ferrum": {
      "currency": "avecoins:coppercoin",
      "coins": 150,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_leader_aquila": {
      "currency": "avecoins:coppercoin",
      "coins": 200,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_leader_voltar": {
      "currency": "avecoins:coppercoin",
      "coins": 250,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_leader_engranaje": {
      "currency": "avecoins:coppercoin",
      "coins": 300,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_leader_bruma": {
      "currency": "avecoins:coppercoin",
      "coins": 350,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_leader_cognitus": {
      "currency": "avecoins:coppercoin",
      "coins": 400,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_leader_forjax": {
      "currency": "avecoins:coppercoin",
      "coins": 450,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_leader_glacius": {
      "currency": "avecoins:coppercoin",
      "coins": 500,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    },
    "rassvet_master_aurelia": {
      "currency": "avecoins:coppercoin",
      "coins": 1000,
      "items": [],
      "mode": "UNIQUE",
      "cooldownMinutes": 0
    }
  }
}
```

## `config/zianrct-trainer-options.json`

Guarda el formato de batalla de los entrenadores que cambies desde el Gestor de NPC. No existe hasta que cambias uno. No hace falta tocarlo a mano.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `schemaVersion` | número | `1` | Versión del formato. |
| `formats` | objeto | vacío | Formato por id de entrenador: `GEN_9_SINGLES` (individual) o `GEN_9_DOUBLES` (doble). Máximo 256. |

```json
{
  "schemaVersion": 1,
  "formats": {
    "rassvet_leader_novato": "GEN_9_DOUBLES"
  }
}
```

## `config/zianrct-custom-trainers.json`

Guarda los entrenadores que creas con el editor del juego. Lo escribe el mod al guardar; no existe hasta el primer entrenador propio. Máximo 64 entrenadores y 1 MiB.

| Clave | Tipo | Qué hace |
|---|---|---|
| `id` | texto | Debe empezar por `zian_custom_` (después, de 1 a 48 letras minúsculas, números o `_`). No se puede cambiar después. |
| `name` | texto | Nombre visible (máximo 64). |
| `difficulty` | texto | `FACIL`, `NORMAL`, `DIFICIL` o `JEFE`. Ajusta los IV/EV y la IA. |
| `format` | texto | `GEN_9_SINGLES` o `GEN_9_DOUBLES`. |
| `skin` | número | Posición del aspecto, de 0 a 32 (hay 33). |
| `team` | lista | De 1 a 6 Pokémon; en dobles, al menos 2. Cada uno lleva `species`, `level` (1 a 100) y `moves` (de 1 a 4). |
| `start`, `playerWins`, `playerLoses` | texto | Diálogos al empezar, al ganar el jugador y al perder (máximo 256 caracteres). |
| `autoMoves` | sí/no | Si es `true`, los ataques se eligen solos según la dificultad. |
| `trial` | objeto (opcional) | Prueba legendaria: `boss` (id de un entrenador propio `JEFE`) y `shinyDenominator` (de 1 a 1000000). |

Ejemplo (no es un valor por defecto: el archivo empieza sin entrenadores):

```json
{
  "schemaVersion": 1,
  "trainers": [
    {
      "id": "zian_custom_guardabosques",
      "name": "Guardabosques Elena",
      "difficulty": "NORMAL",
      "format": "GEN_9_SINGLES",
      "skin": 4,
      "team": [
        {
          "species": "pikachu",
          "level": 30,
          "moves": [
            "thunderbolt",
            "quickattack"
          ]
        },
        {
          "species": "eevee",
          "level": 28,
          "moves": [
            "tackle",
            "swift"
          ]
        }
      ],
      "start": "¡Prepárate para el combate!",
      "playerWins": "Has ganado, buen trabajo.",
      "playerLoses": "Esta vez gano yo.",
      "autoMoves": false
    }
  ]
}
```

## Almacenamiento de los datos de los jugadores

Los datos de los jugadores (medallas, premios reclamados, pruebas legendarias y progreso) se guardan en la carpeta `data` del mundo, en archivos que empiezan por `zianrct-`. Este mod puede pasarlos a una base de datos SQLite dentro de la carpeta `zian-storage` del mundo, para lo que necesita Zian Core.

!!! warning "Pendiente"
    Falta confirmar cómo se activa el almacenamiento SQLite y qué hace exactamente la limpieza de datos antiguos. Mientras no lo actives, los datos siguen en archivos normales.

## Editores dentro del juego

### Medallero

Lo abre cualquier jugador con `/medals` o `/medallas` (permiso `zianrct.medals`, por defecto todos). Muestra las medallas del perfil activo, cuáles tiene, de qué entrenador son, el tope de nivel que desbloquean, la siguiente que le falta y cómo la obtuvo (Combate, Comando o Historial). Al ganar una medalla aparece un aviso en pantalla.

![Medallero con medallas obtenidas y bloqueadas](../assets/capturas/rct-medallero.png){ loading=lazy }

### Gestor de NPC

Se abre con `/zianrct npc`. Necesita `zianrct.admin.npc.edit` (por defecto, OP 2). El título es «Zian RCT · Gestor de NPC». Cada botón comprueba además su propio permiso (ver [Permisos](permissions.md)).

![Gestor de NPC con la lista de NPC cargados](../assets/capturas/rct-npc-lista.png){ loading=lazy }

**Lista.** Es la pantalla de inicio. Muestra los NPC cargados en tu dimensión, los más cercanos primero. Botones: **Crear NPC**, **Actualizar lista**, **Liga Rassvet**, **Modificar** y **Eliminar** de cada NPC.

**Crear NPC.** Busca un entrenador por nombre o id, selecciónalo y pulsa **Crear el seleccionado...**. Después **Confirmar creación**. El NPC aparece delante de ti, permanente y fijo. Necesita `zianrct.admin.npc.spawn`. No deja crear uno si ya hay el mismo entrenador a menos de 16 bloques o hay demasiados cerca.

**Modificar un NPC.** Permite:

- **Permanente** y **Movimiento**: activar o desactivar cada uno.
- **Mover a mi bloque y dirección** (`zianrct.admin.npc.move`).
- **Batalla**: cambiar entre individual y doble (`zianrct.admin.npc.configure`). Se comparte entre todos los NPC del mismo entrenador.
- **Eliminar este NPC...**, con confirmación (`zianrct.admin.npc.delete`). Las medallas y premios de los jugadores se conservan.
- **Editar definición propia**, si es un entrenador propio.
- El **premio** del entrenador (ver más abajo).

No se puede cambiar un NPC mientras está en combate: el Gestor pide esperar.

**Premios del entrenador.** Todo se guarda al momento y el premio se comparte por id de entrenador. Hace falta `zianrct.admin.rewards.configure`.

| Control | Qué hace |
|---|---|
| Tipo de premio (cambiar) | Alterna entre único y repetible. |
| Espera en minutos (24 h = 1440; mínimo 10) y **Guardar tipo** | Fija el tiempo de espera de un premio repetible. |
| Moneda AVECOINS / cantidad y **Guardar monedas (0 = quitar)** | Fija la moneda y la cantidad. |
| **Añadir stack de mi mano principal** | Añade al premio el objeto que llevas en la mano. |
| **Vaciar objetos** | Quita los objetos; las monedas no cambian. Pide confirmación. |
| **Quitar loot del entrenador** | Quita el premio completo. Pide confirmación. |
| **Deshacer último cambio de premios** | Restaura la copia de seguridad más reciente de `zianrct-rewards.json`. No se puede rehacer. Pide confirmación. |

Los cambios no tocan premios que ya estaban reservados para un jugador.

!!! note "No hay pesos"
    Los premios de Zian RCT no usan pesos: cada entrenador tiene un premio fijo (monedas y objetos).

![Gestor de NPC editando el premio de un entrenador](../assets/capturas/rct-npc-premio.png){ loading=lazy }

**Liga Rassvet.** El botón **Liga Rassvet** de la lista permite ajustar los premios de los entrenadores de la Liga sin tener ningún NPC cargado. Elige un entrenador, pulsa **Editar premio** y usa los mismos controles de arriba. Los premios de ejemplo se marcan con «(ejemplo)».

### Editor de entrenador propio

Se abre desde el Gestor con **Definir entrenador desde cero** (pantalla de creación) o **Editar definición propia** (al modificar un NPC propio). Necesita `zianrct.admin.npc.edit` y `zianrct.admin.trainer.create`. Tiene cuatro pestañas y el botón **Guardar entrenador**.

| Pestaña | Qué se edita |
|---|---|
| Identidad | Id propio (prefijo `zian_custom_`), nombre visible, dificultad, batalla individual o doble y aspecto. El id no se puede cambiar después de guardar. |
| Equipo | Hasta 6 plazas con especie y nivel (1 a 100), con el botón **Pokémon...**. Los ataques (de 1 a 4) se escriben o se eligen con **Ataques...**; o se dejan **Automáticos por dificultad**. |
| Diálogos | Lo que dice al empezar, cuando gana el jugador y cuando pierde. |
| Prueba | Activa una prueba legendaria: id del jefe propio que la desbloquea y probabilidad shiny (1 entre 512 por defecto). |

La prueba legendaria exige un solo legendario o singular, batalla individual y otro entrenador propio de dificultad JEFE como jefe. Quien la supera recibe el Pokémon en el PC, con IV aleatorios de 25 a 30. Es única por jugador y perder permite volver a intentarlo. Para crear o cambiar una prueba hace falta además `zianrct.admin.legendary.configure`.

Tras guardar, el editor pide esperar la recarga y después se crea el NPC con el Gestor. El loot del nuevo entrenador se configura aparte, en **Modificar**.

![Editor de entrenador propio, pestaña Equipo](../assets/capturas/rct-entrenador-equipo.png){ loading=lazy }

### Copias de seguridad y registro

| Qué | Dónde | Detalle |
|---|---|---|
| Premios | `config/zianrct/config-backups/` | Antes de cada cambio de premios se guarda una copia. Se conservan las 10 últimas. |
| Registro de cambios de premios | `config/zianrct/config-changes.jsonl` | Quién cambió qué. |
| Entrenadores propios y formatos | `config/zianrct/config-backups/` | A partir de RCT 0.3.1, antes de guardar `zianrct-custom-trainers.json` y `zianrct-trainer-options.json` se hace una copia en esa carpeta. Se conservan las 10 últimas. Antes se guardaban de forma segura, pero sin copia: en versiones anteriores, haz copias tú. |

Las acciones del Gestor de NPC y las confirmaciones manuales quedan en el registro del servidor con la etiqueta `[ZIAN-AUDIT]`.
