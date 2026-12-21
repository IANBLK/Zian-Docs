# Comandos de Zian RCT

Los comandos de admin usan el nodo `zianrct.<nombre>` de LuckPerms. Si el jugador no tiene ese nodo definido, el mod exige **OP nivel 2**. Los comandos de jugador, sin nodo definido, **los puede usar todo el mundo**. Detalles en [Permisos](permissions.md).

La **consola** y los bloques de comandos pasan en cualquier comando que pida permiso, siempre que tengan nivel 2 o más. Los comandos que abren pantallas o usan tu mano solo funcionan para jugadores.

En las tablas, «OP 2» significa «cualquier operador de nivel 2 o más, si no hay nodo de LuckPerms que diga otra cosa».

## Medallero (jugadores)

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/medals` | Abre el Medallero. | `zianrct.medals` · Todos |
| `/medallas` | Igual que `/medals`. | `zianrct.medals` · Todos |

## Medallas (admin)

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/zianrct medal give <jugador> <medalla>` | Da una medalla del perfil activo. Ayuda a completar los ids. Falla si ya la tiene. | `zianrct.admin.medal.give` · OP 2 |
| `/zianrct medal revoke <jugador> <medalla>` | Quita una medalla. | `zianrct.admin.medal.revoke` · OP 2 |
| `/zianrct medal list <jugador>` | Lista las medallas del jugador y cómo las obtuvo (combate, comando o historial). | `zianrct.admin.medal.list` · OP 2 |

```text
/zianrct medal give Steve novato
/zianrct medal revoke Steve novato
/zianrct medal list Steve
```

## Tope de nivel y progreso (admin)

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/zianrct cap get <jugador>` | Muestra el tope de nivel actual. | `zianrct.admin.cap.get` · OP 2 |
| `/zianrct cap set <jugador> <tope>` | Fija el tope (de 1 a 10000). Marca como derrotados los líderes de la cadena que correspondan. Si RCT no confirma el valor, se restaura el progreso anterior. | `zianrct.admin.cap.set` · OP 2 |
| `/zianrct cap add <jugador>` | Sube el tope un paso (el `step` del perfil). | `zianrct.admin.cap.add` · OP 2 |
| `/zianrct cap remove <jugador>` | Baja el tope un paso. | `zianrct.admin.cap.remove` · OP 2 |
| `/zianrct progress <jugador>` | Muestra perfil, tope, líderes derrotados, siguiente líder y topes alcanzables. | `zianrct.admin.progress` · OP 2 |
| `/zianrct reload` | Vuelve a leer `config/zianrct.json` y recarga el paquete de entrenadores. Es de todo o nada: solo se aplica si RCT verifica la progresión generada. | `zianrct.admin.reload` · OP 2 |

```text
/zianrct cap set Steve 30
/zianrct progress Steve
/zianrct reload
```

!!! note "Qué NO relee `/zianrct reload`"
    Solo vuelve a leer `config/zianrct.json`. No relee los premios (para eso, `/zianrct reward reload`), ni los formatos de batalla (`zianrct-trainer-options.json`), ni los entrenadores propios (`zianrct-custom-trainers.json`): esos dos se leen al reiniciar el servidor.

## Premios (jugadores)

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/zianrct reward next <entrenador>` | Dice cuánto falta para volver a cobrar el premio de ese entrenador. | `zianrct.rewards.claim` · Todos |
| `/zianrct reward pending` | Lista tus premios pendientes o en revisión (hasta 20), con botón para reclamar. | `zianrct.rewards.claim` · Todos |
| `/zianrct reward claim <operación>` | Reclama un premio pendiente. Se completa con las referencias de tus premios sin cobrar. | `zianrct.rewards.claim` · Todos |

## Premios (admin)

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/zianrct reward list` | Lista los premios configurados. | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward set-money <entrenador> <moneda> <cantidad>` | Fija la moneda y la cantidad (de 0 a 1728). | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward add-item <entrenador>` | Añade al premio el objeto de tu mano principal. Solo jugadores. | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward clear-items <entrenador>` | Vacía los objetos del premio. | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward remove <entrenador>` | Elimina el premio del entrenador. | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward policy <entrenador> unique` | El premio se cobra una sola vez por jugador. | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward policy <entrenador> repeat <minutos>` | El premio se puede volver a cobrar tras la espera (de 10 a 43200 minutos). | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward enabled <true\|false>` | Activa o desactiva el sistema de premios. Los premios ya pendientes siguen siendo reclamables. | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward reload` | Vuelve a leer `config/zianrct-rewards.json`. No cambia premios ya reservados. | `zianrct.admin.rewards.configure` · OP 2 |
| `/zianrct reward status` | Muestra el estado del servicio de premios. | `zianrct.admin.rewards.review` · OP 2 |
| `/zianrct reward review <jugador>` | Muestra las reclamaciones de un jugador y la fase de cada parte. | `zianrct.admin.rewards.review` · OP 2 |
| `/zianrct reward confirm-delivered <jugador> <operación> <parte> <evidencia>` | Cierra como **entregada** una parte que está en revisión. No entrega nada por sí solo. La parte va de 1 a 9. | `zianrct.admin.rewards.resolve` · OP 2 |
| `/zianrct reward confirm-compensated <jugador> <operación> <parte> <evidencia>` | Igual, pero la marca como **compensada a mano**. | `zianrct.admin.rewards.resolve` · OP 2 |

```text
/zianrct reward set-money rassvet_leader_novato avecoins:coppercoin 150
/zianrct reward policy rassvet_leader_novato repeat 1440
/zianrct reward review Steve
/zianrct reward confirm-delivered Steve <referencia> 1 Entregado a mano por soporte
```

!!! note "Deshacer cambios de premios"
    No hay comando para deshacer. Se hace con el botón «Deshacer último cambio de premios» del Gestor de NPC (ver [Configuración](config.md)).

## Pruebas legendarias

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/zianrct legendary status` | Muestra el estado de tus pruebas legendarias. | Todos (ver nota) |
| `/zianrct legendary claim` | Reclama el Pokémon de una prueba superada. | Todos (ver nota) |
| `/zianrct legendary confirm-delivered <jugador> <entrenador> <evidencia>` | Cierra como entregada una prueba que está en revisión. No genera otro Pokémon. La evidencia debe tener entre 8 y 256 caracteres. | `zianrct.admin.legendary.resolve` · OP 2 |

!!! note "El nodo `zianrct.legendary.claim` no se comprueba"
    Los dos primeros comandos funcionan siempre para cualquier jugador, aunque LuckPerms diga lo contrario. Es deliberado: el nodo existe, pero el mod lo da siempre por permitido.

## Gestor de NPC (admin)

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/zianrct npc` | Abre el Gestor de NPC. | `zianrct.admin.npc.edit` · OP 2 |
| `/zianrct npc edit` | Igual que `/zianrct npc`. | `zianrct.admin.npc.edit` · OP 2 |

Cada acción dentro del Gestor pide además su propio nodo. Mira [Permisos](permissions.md).

## Desafíos de la Liga

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/zianrctbattle accept <entrenador>` | Acepta el desafío pendiente de un entrenador de la Liga. | Todos |
| `/zianrctbattle reject <entrenador>` | Rechaza ese desafío. | Todos |

No hace falta escribirlos: al hablar con un entrenador de la Liga, el chat muestra los botones **Aceptar** y **Rechazar** durante 15 segundos.

![Mensaje de desafío en el chat con los botones Aceptar y Rechazar](../assets/capturas/rct-chat-desafio.png){ loading=lazy }

## Almacenamiento

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/zianstorage rct status` | Muestra el estado del almacenamiento SQLite de Zian RCT. | `zianrct.admin.storage`. Sin LuckPerms: OP 3 |
| `/zianstorage rct retention <díasHistorial> <díasInactivo>` | Guarda cuántos días se conservan el historial (de 7 a 3650) y los datos de jugadores inactivos (de 1 a 3650). La limpieza se hace con el servidor parado. | `zianrct.admin.storage`. Sin LuckPerms: OP 3 |

A partir de RCT 0.3.1, basta el nodo `zianrct.admin.storage` (antes hacía falta además OP 3), y la raíz `/zianstorage` solo la ve quien puede usar al menos una rama. Los mensajes de error («Almacenamiento no disponible», «SQLite no está configurado» si usas `retention` sin SQLite, «No se pudo guardar la configuración del almacenamiento») están traducidos al español y al inglés.

!!! warning "Pendiente"
    Falta confirmar cómo se activa el almacenamiento SQLite y qué hace la limpieza; no se describe aquí.
