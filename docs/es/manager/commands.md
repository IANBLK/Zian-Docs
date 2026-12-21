# Comandos de Zian Manager

Zian Manager usa tres raíces: `/zianmanager` (casi todo), `/tiempos` (atajo para ver tu tiempo) y `/zianstorage manager` (almacenamiento).

Cómo se lee la columna «Quién puede»: primero va el nodo de LuckPerms y después lo que pasa **sin LuckPerms**.

- **Todos**: cualquier jugador.
- **OP 2**: operador de nivel 2 o más, si LuckPerms no dice otra cosa.
- **OP 4**: operador de nivel 4 y que LuckPerms no lo niegue. Un permiso de LuckPerms **no basta** para conceder estos.
- La **consola** y los bloques de comandos pasan en los comandos de admin si tienen nivel 2 o más. Los comandos que abren pantallas o usan lo que llevas en la mano solo funcionan para jugadores.

Detalles en [Permisos](permissions.md).

## Jugadores

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/zianmanager` | Si eres admin, abre el panel de administración. Si no, te muestra el tiempo que te queda hoy en cada perfil de tiempo. Solo jugadores. | Todos para ver el tiempo; abrir el panel exige `zianmanager.admin` · OP 2 |
| `/zianmanager time [perfil]` | Muestra el tiempo que te queda hoy. Perfiles: `dungeon`, `nether`, `end`, `farmeo`. Sin perfil, muestra todos. | Todos |
| `/tiempos` | Igual que `/zianmanager time` sin perfil. Solo se crea si ningún otro mod ya usa la raíz `tiempos`. | Todos |
| `/zianmanager rewards` | Abre «Mis recompensas»: tus premios pendientes y en revisión. | `zianmanager.loot` · Todos |
| `/zianmanager pending` | Lista en el chat tus premios pendientes; cada línea se puede pulsar para reclamarlo. | `zianmanager.loot` · Todos |
| `/zianmanager claim <referencia>` | Entrega un premio pendiente. La referencia es la que muestra `pending`. | `zianmanager.loot` · Todos |
| `/zianmanager misiones` | Muestra tus misiones en marcha, el paso en que vas y con qué NPC hablar. | Todos |

```text
/zianmanager time
/zianmanager time nether
/tiempos
```

## Streamer (jugadores y creadores)

Estos comandos solo existen si eres jugador con `zianmanager.streamer` o tienes algún permiso de streamer de admin. Para que funcionen, el modo streamer tiene que estar activado.

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/zianmanager streamer vincular` | Te da un código de 6 caracteres válido 10 minutos. Escríbelo en el chat de Twitch del canal así: `!zian CÓDIGO`. | `zianmanager.streamer` · Todos |
| `/zianmanager streamer desvincular` | Desvincula tu cuenta de Twitch. | `zianmanager.streamer` · Todos |
| `/zianmanager streamer estado` | Dice si el modo está activo, quién está en directo y el estado de tu cuenta (tiempo hacia el próximo premio y premios en cola). Los admins ven además la conexión con Twitch. | `zianmanager.streamer` · Todos |
| `/zianmanager streamer drops` | Lista tus premios pendientes (muestra hasta 20). | `zianmanager.streamer` · Todos |
| `/zianmanager streamer canal registrar` | Registra tu canal de Twitch para que el servidor vigile tu directo y tu chat. Necesitas tener la cuenta vinculada. | `zianmanager.streamer.creador` · OP 2 |
| `/zianmanager streamer canal quitar` | Quita tu canal de la vigilancia. | `zianmanager.streamer.creador` · OP 2 |

```text
/zianmanager streamer vincular
```

## Tiempo de dungeon y de otros mundos (admin)

Todos estos comandos piden `zianmanager.admin` · OP 2. El jugador tiene que estar conectado. Los minutos van de 1 a 1440. Un bono dura hasta el reinicio diario del tiempo.

| Comando | Qué hace |
|---|---|
| `/zianmanager removetime <jugador> <minutos>` | Descuenta minutos del tiempo de hoy del perfil `dungeon`. Falla si los límites están desactivados o si el jugador tiene tiempo ilimitado. |
| `/zianmanager bonustime all <minutos>` | Da un bono de minutos a todos en el perfil `dungeon`. |
| `/zianmanager bonustime player <jugador> <minutos>` | Da un bono de minutos a un jugador en el perfil `dungeon`. |
| `/zianmanager worldtime <perfil> remove <jugador> <minutos>` | Igual que `removetime`, para cualquier perfil (`dungeon`, `nether`, `end`, `farmeo`). |
| `/zianmanager worldtime <perfil> bonus all <minutos>` | Bono para todos en ese perfil. |
| `/zianmanager worldtime <perfil> bonus <jugador> <minutos>` | Bono para un jugador en ese perfil. |

```text
/zianmanager removetime Steve 15
/zianmanager bonustime all 30
/zianmanager worldtime nether bonus Steve 60
```

## Cofres y premios (admin)

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/zianmanager givechest` | Te da un «Arca de los Caminantes» (cofre de recompensa común) para colocar y configurar. | `zianmanager.admin` · OP 2 |
| `/zianmanager resolvekey <jugador> <referencia> <evidencia...>` | Cierra una revisión de llave de un jugador, dejando escrita la evidencia de que lo has comprobado. | `zianmanager.admin` · OP 2 |
| `/zianmanager resolve <jugador> <referencia> <parte> <evidencia...>` | Cierra la revisión de una parte de un premio (de 1 a 32), con la evidencia. | `zianmanager.admin` · OP 2 |
| `/zianmanager applyzone <zona>` | Detiene un encuentro antiguo de una zona heredada. No entrega premios. La configuración nueva de combate está en Zian Mobs. | `zianmanager.admin` · OP 2 |

!!! warning "Usa `resolve` y `resolvekey` con cuidado"
    Una entrega en revisión es una entrega de la que el mod no puede asegurar si se hizo. Comprueba primero el inventario del jugador. Confirmar una revisión **no** genera un segundo premio.

```text
/zianmanager resolve Steve REFERENCIA 1 Revisado el inventario, recibió el objeto
```

## Bóvedas (admin)

Todos piden `zianmanager.admin` · OP 2. Los comandos con «mira la bóveda» usan la bóveda a la que apuntas, a 6 bloques como máximo.

| Comando | Qué hace |
|---|---|
| `/zianmanager vaults` o `vaults help` | Muestra la ayuda. |
| `/zianmanager vaults status` | Estado de las bóvedas (activadas, en modo vanilla o bloqueadas por error) y los minutos normal y ominoso. |
| `/zianmanager vaults times <minutos>` | Pone el mismo tiempo de espera para las bóvedas normales y las ominosas. |
| `/zianmanager vaults times <normal> <ominoso>` | Pone un tiempo para cada tipo. |
| `/zianmanager vaults times normal <minutos>` | Cambia solo el tiempo de las bóvedas normales. |
| `/zianmanager vaults times ominous <minutos>` | Cambia solo el de las ominosas. |
| `/zianmanager vaults times both <minutos>` | Cambia los dos. |
| `/zianmanager vaults enabled <true\|false>` | Activa o desactiva la espera. Desactivada, las bóvedas vuelven al comportamiento vanilla. No borra el historial. |
| `/zianmanager vaults reset` | Quita **tu** espera en la bóveda que miras (no genera premio). |
| `/zianmanager vaults cooldown <minutos>` | Pone **tu** espera en la bóveda que miras (0 la quita). Sirve para probar. |
| `/zianmanager vaults reload` | Vuelve a leer `vault-cooldowns-settings.json`. |

Los minutos van de 1 a 43200 (30 días); en `cooldown`, de 0 a 43200. Cambiar los tiempos solo afecta a las siguientes aperturas: las esperas ya empezadas conservan su fecha.

```text
/zianmanager vaults times 30 60
/zianmanager vaults cooldown 1
/zianmanager vaults status
```

## Apodos (admin)

Piden `zianmanager.admin.nick` · OP 2. El jugador puede estar desconectado si ya había entrado antes. El apodo lleva de 3 a 16 caracteres: letras sin tilde, números y `_`.

| Comando | Qué hace |
|---|---|
| `/zianmanager apodo poner <jugador> <apodo>` | Pone un apodo. Se ve en el chat, en la lista de jugadores (Tab) y sobre la cabeza. |
| `/zianmanager apodo quitar <jugador>` | Quita el apodo. |
| `/zianmanager apodo ver <jugador>` | Muestra el apodo y la fecha en que se puso. |
| `/zianmanager apodo deshacer` | Deshace el último cambio de apodos o del filtro de palabras. Hay que repetir la orden en 30 segundos para confirmar. |

```text
/zianmanager apodo poner Steve Rey_Leon
/zianmanager apodo deshacer
```

## Misiones (admin)

Piden `zianmanager.admin.quests` · OP 2, salvo la lista blanca (último bloque). Las misiones se crean y editan en el panel, no por comando.

| Comando | Qué hace |
|---|---|
| `/zianmanager mision lista` | Lista hasta 50 misiones y cuántos comandos hay en la lista blanca. |
| `/zianmanager mision borrar <id>` | Borra una misión. Hay que repetir la orden en 30 segundos para confirmar. |
| `/zianmanager mision deshacer` | Deshace el último cambio de misiones o de la lista blanca (con la misma confirmación). |
| `/zianmanager mision reiniciar <jugador>` | Reinicia el progreso de todas las misiones de un jugador conectado. |
| `/zianmanager mision reiniciar <jugador> <id>` | Reinicia una sola misión. |
| `/zianmanager mision comandos` | Lista hasta 100 comandos de la lista blanca. |

La **lista blanca** decide qué comandos pueden ejecutar como recompensa las misiones y el modo streamer. Cambiarla es más estricto:

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/zianmanager mision comandos anadir <comando>` | Añade un comando (sin barra inicial; usa `{player}` para el jugador). Pide confirmación. | `zianmanager.admin.quests` y OP 4 |
| `/zianmanager mision comandos quitar <comando>` | Quita un comando. No se puede quitar si una misión o un premio lo usa. | `zianmanager.admin.quests` y OP 4 |

```text
/zianmanager mision lista
/zianmanager mision reiniciar Steve guardian_1
/zianmanager mision comandos anadir avecoins add {player} 100
```

## Skins propias (admin)

Piden `zianmanager.admin.skins` · OP 2. Las subidas por archivo se hacen desde el panel (ver [Configuración](config.md)).

| Comando | Qué hace |
|---|---|
| `/zianmanager skin lista` | Lista hasta 60 skins con su estado (aprobada o pendiente) y su modelo. |
| `/zianmanager skin link <nombre> <url> [slim\|normal]` | Descarga una skin desde un enlace `https` y la deja **pendiente**. El resultado llega al chat. El nombre es una sola palabra (hasta 32 caracteres); el id de la skin será `custom_` más ese nombre en minúsculas. Sin modelo al final, usa `normal`. |
| `/zianmanager skin aprobar <id>` | Aprueba una skin pendiente. Desde entonces se puede asignar a un NPC. El prefijo `custom_` es opcional al escribir el id. |
| `/zianmanager skin rechazar <id>` | Rechaza una skin: se borra su PNG y no se puede recuperar. No se puede si algún NPC la usa. Pide confirmación (repetir la orden en 30 segundos). |
| `/zianmanager skin deshacer` | Deshace la última acción sobre skins (repetir la orden en 30 segundos para confirmar). Un rechazo no se puede deshacer. |

```text
/zianmanager skin link heroe https://ejemplo.com/skin.png slim
/zianmanager skin aprobar heroe
```

## Modo streamer (admin)

Piden `zianmanager.admin.streamer` · OP 2. Los premios, premios fijos y canjes se editan en el panel.

| Comando | Qué hace |
|---|---|
| `/zianmanager streamer activar` | Enciende el modo streamer y la conexión con Twitch. |
| `/zianmanager streamer desactivar` | Lo apaga. No pierde nada de lo guardado. |
| `/zianmanager streamer intervalo <minutos>` | Minutos de directo que hay que ver para ganar premios (1 a 1440). |
| `/zianmanager streamer probabilidad <porcentaje>` | Probabilidad del premio sorteado en cada intervalo (1 a 100). |
| `/zianmanager streamer aviso <true\|false>` | Avisa en el chat cuando un canal entra en directo. |
| `/zianmanager streamer vision <true\|false>` | Da visión nocturna a cada streamer mientras su canal está en directo. |
| `/zianmanager streamer sorteo [canal]` | Hace un sorteo de premio entre los espectadores del canal (por defecto, el principal). |
| `/zianmanager streamer canal registrar <jugador>` | Registra el canal de Twitch vinculado de otro jugador. |
| `/zianmanager streamer canal quitar <jugador>` | Quita el canal de otro jugador. |
| `/zianmanager streamer desvincular <jugador>` | Desvincula la cuenta de Twitch de otro jugador. |
| `/zianmanager streamer deshacer` | Deshace el último cambio de configuración del modo streamer. |

```text
/zianmanager streamer intervalo 30
/zianmanager streamer sorteo zianblk
```

## Almacenamiento SQLite (admin)

Este comando es parte de la raíz `/zianstorage`, que comparten varios mods Zian. A partir de Manager 0.4.1 pide `zianmanager.admin` y, sin LuckPerms, **OP nivel 2** (ya no hace falta OP 3). Un comodín de LuckPerms no concede ese nodo: pon el nodo exacto. Un `false` sí lo quita.

| Comando | Qué hace |
|---|---|
| `/zianstorage manager status` | Muestra el estado del almacenamiento SQLite de este mundo. |
| `/zianstorage manager retention <díasHistorial> <díasInactivo>` | Guarda cuánto tiempo se conserva el historial (7 a 3650 días) y cuántos días sin entrar cuentan como inactivo (1 a 3650). Solo funciona si el SQLite está activado. La limpieza se hace con el servidor parado. |

Ver cómo se activa el SQLite en [Configuración](config.md#almacenamiento-sqlite-opcional).
