# Comandos de Zian Utilities

Casi todo cuelga de la raíz `/ZianUtilities`. Las excepciones son `/crianza` (atajo de la crianza) y `/zianstorage utilities` (almacenamiento). Si pulsas la tecla Tab, el juego te sugiere los subcomandos que puedes usar.

## Cómo leer la columna «Quién puede»

| Texto | Significa |
|---|---|
| **Todos** | Cualquier jugador, salvo que LuckPerms le niegue el nodo (`false`). |
| **OP 2 o LuckPerms** | OP de nivel 2, o tener el nodo (o `zianutilities.admin`) en `true`. Un `false` lo bloquea. La consola puede. |
| **Solo OP 2** | Exige OP de nivel 2. Un `true` de LuckPerms **no** basta; un `false` sí lo bloquea. La consola puede. |
| **OP 3** / **OP 4** | Nivel de OP fijo. LuckPerms no lo concede. |
| **Solo jugadores** | No se puede escribir desde la consola. |

La explicación completa está en [Permisos](permissions.md).

!!! note "Los mismos comandos con otros nombres"
    `/crianza` es lo mismo que `/ZianUtilities crianza`. `/ZianUtilities diario` es lo mismo que `/ZianUtilities calendario`. `/ZianUtilities movimiento` es lo mismo que `/ZianUtilities vuelo`.

## Menú Zian

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianUtilities` | Abre el menú Zian con las tarjetas de misiones, gachas, crianza, pase, diario y los editores a los que tengas acceso. | Todos · solo jugadores con el mod en el cliente |
| `/ZianUtilities menu` | Lo mismo que el anterior. | Todos |

![Menú Zian con las tarjetas de sección](../assets/capturas/utilities-hub.png){ loading=lazy }

El menú oculta lo que no puedes usar: los editores de pase y de raids salen solo con OP de nivel 2, el del diario forma parte del editor del pase y el de crianza sale con el permiso de administración de crianza.

## Pase de batalla y Tebex

Los jugadores usan estos comandos y, sobre todo, la pantalla del pase (botón del menú Zian). El pase está **apagado por defecto**: actívalo con `/ZianUtilities pase admin activar`.

### Para jugadores

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianUtilities pase ver` | Muestra tu nivel, tu XP y tus misiones en el chat. | `zianutilities.pase.use` · Todos · solo jugadores |
| `/ZianUtilities pase menu` | Abre la pantalla del pase. | `zianutilities.pase.use` · Todos · solo jugadores |
| `/ZianUtilities pase reclamar` | Entrega los premios pendientes. | `zianutilities.pase.use` · Todos · solo jugadores |

### Para administradores

Todo cuelga de `/ZianUtilities pase admin` y necesita `zianutilities.admin.pase` (OP 2 o LuckPerms), salvo lo indicado.

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianUtilities pase misiones` | Resume los ajustes del pase y las misiones de hoy y de esta semana. | OP 2 o LuckPerms |
| `/ZianUtilities pase admin xp dar <jugador> <cantidad>` | Da XP a un jugador conectado (1 a 10.000.000). | OP 2 o LuckPerms |
| `/ZianUtilities pase admin xp quitar <jugador> <cantidad>` | Quita XP (mismo rango). | OP 2 o LuckPerms |
| `/ZianUtilities pase admin nivel dar <jugador> <niveles>` | Sube niveles (1 a 10.000). | OP 2 o LuckPerms |
| `/ZianUtilities pase admin temporada ver` | Muestra la temporada actual y la anterior. | OP 2 o LuckPerms |
| `/ZianUtilities pase admin temporada nueva` | Empieza la temporada siguiente (`temporada-2`, etc.). | OP 2 o LuckPerms |
| `/ZianUtilities pase admin editor` | Abre el editor del pase. | Solo OP 2 · solo jugadores |
| `/ZianUtilities pase admin activar` | Enciende el pase. | Solo OP 2 |
| `/ZianUtilities pase admin desactivar` | No apaga nada: avisa de que los jugadores dejarán de ganar XP y pide repetir con `confirmar`. | Solo OP 2 |
| `/ZianUtilities pase admin desactivar confirmar` | Apaga el pase. Los datos de los jugadores se conservan. | Solo OP 2 |
| `/ZianUtilities pase admin recargar` | Vuelve a leer `zianutilities-pase.json` y los premios de la temporada. Si hay un fallo, se queda la configuración anterior. **No recarga el calendario** (el Diario se relee al arrancar y al guardar desde su editor). | OP 2 o LuckPerms |
| `/ZianUtilities pase admin dimension lista` | Lista las dimensiones abiertas a las misiones. | OP 2 o LuckPerms |
| `/ZianUtilities pase admin dimension abrir <dimension>` | Abre una dimensión (por ejemplo `minecraft:the_nether`) a las misiones. Guarda copia y recarga. | OP 2 o LuckPerms |
| `/ZianUtilities pase admin dimension cerrar <dimension>` | La cierra. | OP 2 o LuckPerms |
| `/ZianUtilities pase admin jugador reiniciar <jugador>` | Reinicia los contadores de hoy del jugador (topes, misiones y exploración de la temporada). | OP 2 o LuckPerms |
| `/ZianUtilities pase admin premios ver <jugador>` | Cuenta los premios pendientes, entregados y en revisión de un jugador y enseña hasta 8. | OP 2 o LuckPerms |
| `/ZianUtilities pase admin premios reentregar <jugador>` | Reabre los premios que quedaron sin entregar e intenta entregarlos. | OP 2 o LuckPerms |

### Premium y Tebex

Estos dos comandos son los que debe ejecutar Tebex desde la consola al vender o devolver el pase premium.

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianUtilities pase admin premium dar <jugador> <temporada> [transaccion]` | Da el pase premium de una temporada. `<jugador>` es un UUID o el nombre de un jugador conectado. `<temporada>` es la actual o la anterior (por ejemplo `temporada-1`). `[transaccion]` es el identificador de la compra (letras, números, `-`, `_` y `.`, máximo 64). Si repites la misma transacción, se ignora y no se da dos veces. Sin transacción, el mod inventa una manual. | **OP 4** y `zianutilities.admin.pase`. La consola sirve |
| `/ZianUtilities pase admin premium quitar <jugador> <temporada>` | Retira el premium (devolución) y anula los premios premium sin entregar. | **OP 4** y `zianutilities.admin.pase`. La consola sirve |

```text
/ZianUtilities pase admin premium dar 069a79f4-44e9-4726-a5be-fca90e38aaf5 temporada-1 tbx-12345
/ZianUtilities pase admin premium quitar 069a79f4-44e9-4726-a5be-fca90e38aaf5 temporada-1
```

!!! warning "Tebex y LuckPerms"
    Dar o quitar premium nunca se concede con LuckPerms: hace falta OP de nivel 4 (la consola lo tiene). Si algo falla, los OP conectados reciben un aviso `[Tebex]` y se puede **repetir el mismo comando** sin riesgo.

Ejemplos de administración:

```text
/ZianUtilities pase admin activar
/ZianUtilities pase admin xp dar Steve 800
/ZianUtilities pase admin dimension abrir minecraft:the_nether
/ZianUtilities pase admin temporada ver
```

## Diario del entrenador (calendario)

El Diario es un calendario de recompensas diarias que funciona aunque el pase esté apagado. Está **apagado por defecto**. Los comandos se pueden escribir con `calendario` o con `diario`.

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianUtilities calendario` | Abre el Diario del entrenador. Si no tienes permiso, te lo dice. | `zianutilities.calendario.use` · Todos · solo jugadores |
| `/ZianUtilities calendario ver <jugador>` | Muestra el ciclo, los días reclamados y lo pendiente de un jugador (conectado o no). | `zianutilities.admin.calendario` · Solo OP 2 |
| `/ZianUtilities calendario poner <jugador> <dia>` | Pone al jugador en el día indicado (de 1 a 28, y no más que la duración del ciclo). | Solo OP 2 |
| `/ZianUtilities calendario reiniciar <jugador>` | No hace nada: avisa de que reinicia al día 1 y pide añadir `confirmar`. | Solo OP 2 |
| `/ZianUtilities calendario reiniciar <jugador> confirmar` | Devuelve al jugador al día 1 (los premios pendientes se conservan). | Solo OP 2 |

```text
/ZianUtilities diario poner Steve 14
/ZianUtilities diario reiniciar Steve confirmar
```

## Recompensas

Comandos de diagnóstico para revisar las misiones y los pagos en AveCoins.

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianUtilities reward status` | Dice si las misiones y sus pagos están activados y si AveCoins es compatible, con las monedas que administra. | `zianutilities.admin.rewards` · OP 2 o LuckPerms |
| `/ZianUtilities reward balance` | Muestra tu saldo de `avecoins:coppercoin`. Es siempre esa moneda: no se puede elegir otra. | OP 2 o LuckPerms · solo jugadores |
| `/ZianUtilities reward inspect <claimId>` | Muestra un reclamo de recompensa por su identificador. | OP 2 o LuckPerms |
| `/ZianUtilities reward testcredit` | Prueba de crédito de una moneda de cobre. Solo existe si el servidor se arranca con `-Dzianutilities.rewardTestCreditEnabled=true`. | **OP 3** y esa opción · solo jugadores |

## Raids y raid semanal

!!! note "Duelos y tiers"
    Los duelos empiezan desde el tier configurado (por defecto el 5); los tiers inferiores usan la batalla normal de Raid Dens.

### Para jugadores

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianUtilities raid estado` | Dice si los duelos están activos y desde qué tier, si estás en un duelo y tus esperas. | `zianutilities.raid.use` · Todos · solo jugadores |
| `/ZianUtilities raid cooldown` | Tus esperas por tier. | Todos y administradores de raids · solo jugadores |
| `/ZianUtilities raid semanal ver` | Estado de la raid semanal. | Todos (jugadores) · OP 2 o LuckPerms (administradores) |
| `/ZianUtilities raid semanal salir-cola` | Sales de la cola de la raid semanal. | Todos · solo jugadores |

### Para administradores

Necesitan `zianutilities.admin.raid` (OP 2 o LuckPerms), salvo lo indicado.

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianUtilities raid cooldown ver <jugador>` | Esperas de otro jugador. Hay que escribirlo como jugador. | OP 2 o LuckPerms |
| `/ZianUtilities raid cooldown reset <jugador> [tier]` | Reinicia las esperas del jugador. Sin tier, las reinicia todas. Con tier (1 a 7), solo ese. `<jugador>` es un jugador conectado. Funciona también desde la consola. | OP 2 o LuckPerms |
| `/ZianUtilities raid reload` | Recarga `zianutilities-raids.json`. Si falla, conserva la anterior. | OP 2 o LuckPerms |
| `/ZianUtilities raid duelo cancelar <jugador>` | Cancela el duelo del jugador. El intento no se gasta. | OP 2 o LuckPerms |
| `/ZianUtilities raid config ver` | Muestra la configuración activa. | OP 2 o LuckPerms |
| `/ZianUtilities raid config deshacer` | Restaura la copia anterior de `zianutilities-raids.json`. | OP 2 o LuckPerms |
| `/ZianUtilities raid premios revisar` | Lista los premios de raid pendientes de revisión. | OP 2 o LuckPerms |
| `/ZianUtilities raid premios confirmar-entregado <id>` | Marca un premio como entregado. | OP 2 o LuckPerms |
| `/ZianUtilities raid admin editor` | Abre el editor de raids. | Solo OP 2 · solo jugadores |
| `/ZianUtilities raid semanal rotar` | Pasa a la siguiente raid semanal. | OP 2 o LuckPerms |
| `/ZianUtilities raid semanal fijar <id>` | Fija la raid semanal con ese id (el juego sugiere los de la configuración). | OP 2 o LuckPerms |
| `/ZianUtilities raid semanal deshacer` | Restaura la copia anterior de `zianutilities-weekly-raids.json`. La raid activa sigue con su copia hasta la próxima rotación. | Solo OP 2 |
| `/ZianUtilities raid semanal recargar` | Recarga `zianutilities-weekly-raids.json`. Si falla, conserva la anterior. | OP 2 o LuckPerms |
| `/ZianUtilities raid semanal jugador reiniciar <jugador>` | Reinicia los intentos y premios semanales de un jugador. | OP 2 o LuckPerms |
| `/ZianUtilities raid semanal reaparecer` | Hace reaparecer al jefe semanal en unos segundos. | OP 2 o LuckPerms |
| `/ZianUtilities raid semanal cola ver` | Lista quién juega, quién está llamado y quién espera. | OP 2 o LuckPerms |
| `/ZianUtilities raid semanal cola limpiar` | Vacía la cola. Quien está jugando conserva su turno. | OP 2 o LuckPerms |

```text
/ZianUtilities raid cooldown reset Steve 5
/ZianUtilities raid semanal fijar semana-charizard
```

## Tragaperras

El bloque `zianutilities:slot_machine` (Tragaperras) solo lo da y lo rompe un administrador. Todos los comandos necesitan `zianutilities.admin.tragaperras` y **Solo OP 2**.

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianUtilities tragaperras editor` | Abre el editor de la máquina que miras (a menos de 6 bloques). También se abre con Mayús + clic derecho sobre ella. | Solo OP 2 · solo jugadores |
| `/ZianUtilities tragaperras dar [jugador]` | Te da una tragaperras, o se la da a otro jugador. Queda en el registro. | Solo OP 2 |
| `/ZianUtilities tragaperras asignar <perfil>` | Asigna un perfil a la máquina que miras. | Solo OP 2 · solo jugadores |
| `/ZianUtilities tragaperras revisar <jugador>` | Lista las tiradas abiertas (sin resolver) del jugador. | Solo OP 2 |
| `/ZianUtilities tragaperras resolver <jugador> <tirada> cobrado <evidencia>` | Marca una tirada como cobrada. La evidencia es texto libre. | Solo OP 2 |
| `/ZianUtilities tragaperras resolver <jugador> <tirada> no_cobrado <evidencia>` | Marca una tirada como no cobrada. | Solo OP 2 |

Los jugadores juegan con clic derecho sobre la máquina (permiso `zianutilities.tragaperras.use`, **Todos**).

## Gacha

Se abre desde el menú Zian o con un comando. Requiere `gachas.enabled=true` en [`zianutilities-features.properties`](config.md#interruptores-de-misiones-y-gachas) y, para pagar, AveCoins.

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianUtilities gacha` | Abre la pantalla de gachas. | `zianutilities.gacha.use` · Todos · solo jugadores |
| `/ZianUtilities gacha review <jugador>` | Lista las tiradas pendientes de un jugador, con fase y motivo. | `zianutilities.admin.gacha` · Solo OP 2 |
| `/ZianUtilities gacha confirm-delivered <jugador> <idOperacion>` | Confirma una entrega que has verificado a mano y cierra la tirada. | Solo OP 2 |
| `/ZianUtilities gacha resolve-debit <jugador> <idOperacion> charged <evidencia>` | Dices que el cobro sí se hizo: el premio queda listo para reclamar. | Solo OP 2 |
| `/ZianUtilities gacha resolve-debit <jugador> <idOperacion> not-charged <evidencia>` | Dices que el cobro no se hizo: la tirada se descarta. | Solo OP 2 |
| `/ZianUtilities gacha confirm-compensated <jugador> <idOperacion> <evidencia>` | Confirma que has compensado al jugador y cierra la tirada. | Solo OP 2 |

!!! warning "Úsalos solo para tiradas dudosas"
    Estos comandos no crean premios nuevos: solo registran lo que tú has comprobado en el inventario, el PC o la cartera del jugador. La evidencia es una referencia de verificación de hasta 160 caracteres.

## Crianza

La crianza está **apagada por defecto** (`enabled` en `zianutilities-breeding.json`). Los jugadores también la usan desde su pantalla.

### Para jugadores

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianUtilities crianza` (o `/crianza`) | Abre la pantalla de crianza. | `zianutilities.breeding.use` · Todos · solo jugadores |
| `/ZianUtilities crianza status` | Lista tus crianzas con su estado y el tiempo que falta. | Todos · solo jugadores |
| `/ZianUtilities crianza start <primero> <segundo>` | Empieza una crianza con dos Pokémon de tu equipo. Los números son la ranura del equipo (1 a 6). | Todos · solo jugadores |
| `/ZianUtilities crianza claim <id>` | Recoge una crianza terminada (la cría va a tu PC). | Todos · solo jugadores |
| `/ZianUtilities crianza cancel <id>` | Cancela una crianza activa. | Todos · solo jugadores |
| `/ZianUtilities crianza accelerate <id> <moneda> <unidades>` | Acelera con una moneda o un ticket de AveCoins (al menos 1 unidad). | Todos · solo jugadores |

### Para administradores

Necesitan `zianutilities.breeding.admin` (OP 2 o LuckPerms).

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianUtilities breeding-admin editor` | Abre el editor de crianza. | OP 2 o LuckPerms · solo jugadores |
| `/ZianUtilities breeding-admin reload` | Recarga `zianutilities-breeding.json`. | OP 2 o LuckPerms |
| `/ZianUtilities breeding-admin inspect <id>` | Muestra dueño, estado, motivo y compras de una crianza. | OP 2 o LuckPerms |
| `/ZianUtilities breeding-admin complete <id>` | Adelanta una crianza para pruebas. La entrega sigue comprobando el PC y las generaciones. | OP 2 o LuckPerms |
| `/ZianUtilities breeding-admin resolve-debit <id> <true\|false> <evidencia>` | Resuelve un cobro incierto: `true` da el cobro por hecho, `false` por rechazado. No repite ni devuelve el cobro. La evidencia tiene de 8 a 256 caracteres. | OP 2 o LuckPerms |
| `/ZianUtilities breeding-admin resolve-delivery <id> <true\|false> <evidencia>` | Resuelve una entrega incierta: `true` la da por entregada. `false` la devuelve a activa, pero solo si el dueño está conectado y esa cría no está en su equipo, su PC ni su almacenamiento guardado. | OP 2 o LuckPerms |

```text
/crianza start 1 2
/crianza accelerate 4f3a avecoins:goldcoin 3
/ZianUtilities breeding-admin resolve-debit 4f3a true "Cobro visto en la cartera, 12/10"
```

## Misiones

`/ZianUtilities quest` abre la misión global de captura (también desde la tarjeta Misiones del menú). Funciona con `quests.enabled=true` en [`zianutilities-features.properties`](config.md#interruptores-de-misiones-y-gachas). Los pagos de las misiones dependen además de `quests.rewards.enabled`.

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianUtilities quest` | Abre la misión global. | Todos · solo jugadores |
| `/ZianUtilities quest plan` | Muestra el plan de captura. | `zianutilities.admin.quests` · OP 2 o LuckPerms |

### Comandos de prueba

Existen para probar el mod y **no están disponibles** salvo que el servidor se arranque con la opción de Java indicada (`-D...=true`). Un servidor normal no los necesita.

| Comando | Opción de Java | Quién puede |
|---|---|---|
| `/ZianUtilities quest test rotate` · `pool` · `weekly rotate` | `zianutilities.globalQuestTestEnabled` | OP 2 |
| `/ZianUtilities quest cycle start` · `assign <jugador>` · `status` | `zianutilities.captureCycleTestEnabled` | OP 3 (`status`, sin nivel) |
| `/ZianUtilities quest capture accept` · `assign <jugador>` · `status` | `zianutilities.captureMissionTestEnabled` | OP 3 (`status`, sin nivel) |
| `/ZianUtilities quest trial start` · `status` | `zianutilities.questTrialEnabled` | OP 3 |
| `/ZianUtilities quest shared accept` · `status` | `zianutilities.sharedCaptureMissionTestEnabled` | Sin nivel mínimo |

## Control de generaciones

Decide qué generaciones de Pokémon (`gen1` a `gen9`) pueden aparecer en el servidor de forma natural, pescando o con PokéSnack. También lo respetan la crianza, las raids, los premios del pase y Cobblenav.

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianUtilities generation enable <gen>` | Activa una generación. | `zianutilities.admin.generations` · OP 2 o LuckPerms |
| `/ZianUtilities generation disable <gen>` | Desactiva una generación. | OP 2 o LuckPerms |
| `/ZianUtilities generation active` | Lista las generaciones activas. | Todos |
| `/ZianUtilities generation status` | Cuántas generaciones hay activas de las nueve. | Todos |
| `/ZianUtilities generation status <gen>` | Si una generación está habilitada o deshabilitada. | Todos |

```text
/ZianUtilities generation enable gen1
/ZianUtilities generation enable gen2
/ZianUtilities generation active
```

!!! warning "Mundo nuevo"
    Al principio no hay ninguna generación activa. Mientras tanto, el mod cancela las apariciones naturales, de pesca y de PokéSnack de Cobblemon. Activa las que quieras antes de abrir el servidor. Si arrancas sin ninguna abierta, el registro lleva un `WARN` y cada OP que entra recibe un aviso con el comando `generation enable gen1`.

## Vuelo y movimiento de las monturas

Limita la velocidad y la estamina de **todas** las monturas Pokémon (volar, correr y nadar). No cambia el permiso de volar de los jugadores. Todos los subcomandos necesitan `zianutilities.admin.riding` (OP 2 o LuckPerms).

!!! note "Límites de fábrica"
    En un servidor nuevo los límites ya vienen activos: **65 % de velocidad y 60 % de estamina**. Cámbialos con `vuelo velocidad` y `vuelo estamina`, o quítalos con `vuelo desactivar`.

| Comando | Qué hace |
|---|---|
| `/ZianUtilities vuelo` o `vuelo ver` | Muestra el estado: activado o no, velocidad y estamina máxima. |
| `/ZianUtilities vuelo activar` | Activa los límites. |
| `/ZianUtilities vuelo desactivar` | Los desactiva: las monturas vuelven a ir a su ritmo normal. |
| `/ZianUtilities vuelo volar si` | Permite despegar. |
| `/ZianUtilities vuelo volar no` | Bloquea el despegue: las monturas van por tierra y agua y solo planean. |
| `/ZianUtilities vuelo velocidad <25-100>` | Porcentaje de velocidad. |
| `/ZianUtilities vuelo estamina <20-100>` | Porcentaje de estamina máxima. |
| `/ZianUtilities vuelo recargar` | Vuelve a leer `zianutilities-riding.json`. |

```text
/ZianUtilities vuelo velocidad 80
/ZianUtilities movimiento desactivar
```

## Almacenamiento (SQLite)

Es un comando aparte, con raíz propia, pensado para servidores que han pasado los datos del mod a SQLite.

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/zianstorage utilities status` | Muestra el estado del almacenamiento SQLite. | `zianutilities.admin.storage` (o el padre `zianutilities.admin`). Sin LuckPerms: OP 3 (la consola también) |
| `/zianstorage utilities retention <diasHistorial> <diasInactivos>` | Guarda cuántos días se conserva el historial (7 a 3650) y los datos de jugadores inactivos (1 a 3650). La limpieza se hace después, con el servidor parado y con copia. | `zianutilities.admin.storage` (o el padre `zianutilities.admin`). Sin LuckPerms: OP 3 (la consola también) |

A partir de Utilities 0.2.2, el nodo es `zianutilities.admin.storage` y ya no se usa `zianutilities.breeding.admin`. Un comodín de LuckPerms (`*`, `zianutilities.*`) no lo concede: da el nodo exacto o el padre `zianutilities.admin`. Un `false` sí lo quita. La raíz `/zianstorage` solo la ve quien puede usar al menos una rama. Los mensajes de error («Almacenamiento no disponible», «SQLite no está configurado» si usas `retention` sin SQLite, «No se pudo guardar la configuración del almacenamiento») están traducidos al español y al inglés.

!!! warning "Pendiente"
    Falta documentar cómo se activa y se ejecuta la migración fuera de línea a SQLite (herramienta de mantenimiento con el servidor parado). El código la incluye, pero no hay un comando del juego para lanzarla.
