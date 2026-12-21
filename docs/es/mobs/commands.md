# Comandos de Zian Mobs

Casi todo se hace con el panel de `/zianmobs`, pero cada paso importante también tiene comando. Esta página los reúne por grupos.

**Cómo leer la columna «Quién puede»**: indica el nodo de permiso y qué pasa si no usas LuckPerms. «Todos» significa que cualquier jugador puede usarlo mientras LuckPerms no se lo prohíba. «OP 2» significa que hace falta ser operador de nivel 2 o superior (o tener el nodo en LuckPerms). Detalles en [Permisos](permissions.md).

!!! note "Consola"
    La consola puede usar los comandos de administración que no necesitan un jugador (por ejemplo `reload`, `mob`, `review`, `resolve`, `stats reset-temporada`, `companion`). Los que usan tu posición o tu mano (`loot create`, `zone create`, `holograma`…) solo funcionan siendo jugador.

## Jugadores

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/zianmobs` | Si eres administrador, abre el panel de administración. Si no, muestra una línea de ayuda. | Todos (el panel: `zianmobs.admin` · OP 2) |
| `/zianmobs rewards` | Abre tus recompensas personales. | `zianmobs.loot` · Todos |
| `/zianmobs pending` | Entrega las recompensas pendientes que aún no se hayan completado. Si no te caben, libera espacio y repite. | `zianmobs.loot` · Todos |
| `/zianmobs top [categoría] [alcance]` | Abre el ranking. Sin argumentos: mobs matados de la temporada actual. | `zianmobs.top` · Todos |
| `/zianmobs companions` | Abre tu refugio de compañeros. | `zianmobs.companions.open` · Todos |
| `/companions` | Alias de `/zianmobs companions`. | `zianmobs.companions.open` · Todos |
| `/ziancompanions` | Alias de `/zianmobs companions`. | `zianmobs.companions.open` · Todos |
| `/companeros` | Alias de `/zianmobs companions`. | `zianmobs.companions.open` · Todos |

Categorías del ranking: `kills` (mobs matados), `jefes` (jefes matados), `dano` (daño hecho), `tiempo` (tiempo en dungeon) y `muertes`. Alcance: `temporada` (por defecto) o `total`.

```text
/zianmobs top
/zianmobs top jefes total
/companeros
```

Los comandos de compañeros solo los puede usar un jugador, no la consola.

## Administración general

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/zianmobs reload` | Vuelve a leer `config.json` (mobs, loot y zonas). Se niega mientras haya encuentros activos o en espera: cancélalos antes. Si el archivo no es válido, se queda la configuración anterior. | `zianmobs.admin` · OP 2 |
| `/zianmobs mob list` | Lista los identificadores de los mobs. | `zianmobs.admin` · OP 2 |
| `/zianmobs mob create <id> <entidad>` | Crea un mob con 25 de vida, 3 de daño y sin armadura. La entidad es un identificador de tipo mob, por ejemplo `minecraft:zombie`. | `zianmobs.admin` · OP 2 |
| `/zianmobs mob attributes <id> <vida> <daño> <armadura>` | Cambia vida (1 a 1024), daño (0 a 128) y armadura (0 a 30). | `zianmobs.admin` · OP 2 |
| `/zianmobs mob loot <mob> <loot>` | Asigna a un mob su tabla de recompensa personal. | `zianmobs.admin` · OP 2 |
| `/zianmobs loot create <id>` | Crea una tabla con el objeto que llevas en la mano principal, con peso 100. | `zianmobs.admin` · OP 2 |
| `/zianmobs loot add <id> <peso>` | Añade a la tabla el objeto de tu mano con un peso de 1 a 10000. | `zianmobs.admin` · OP 2 |
| `/zianmobs review <jugador>` | Lista las entregas pendientes de revisar de un jugador. Solo informa. | `zianmobs.admin` · OP 2 |
| `/zianmobs resolve <jugador> <entrega> <parte> <prueba>` | Marca una parte de una entrega como compensada a mano. **No entrega objetos.** La parte va de 1 a 32 y la prueba es texto libre. | `zianmobs.admin` · OP 2 |

```text
/zianmobs mob create goblin minecraft:zombie
/zianmobs mob attributes goblin 40 5 2
/zianmobs loot create botin_goblin
/zianmobs loot add botin_goblin 30
/zianmobs mob loot goblin botin_goblin
```

!!! tip "Identificadores"
    Los identificadores de mobs, loot y zonas llevan de 1 a 32 caracteres: letras minúsculas, números y guion bajo.

!!! warning "Jugador sin conexión"
    En `review` y `resolve`, y en los comandos de compañeros, el nombre solo vale con el jugador conectado. Para uno desconectado escribe su UUID.

## Zonas y encuentros

Todos estos comandos necesitan `zianmobs.admin` (OP 2). Con encuentro activo o en espera, los cambios se rechazan: usa antes `zone cancel`.

| Comando | Qué hace |
|---|---|
| `/zianmobs zone create <id> <mob> <radio>` | Crea una zona desactivada centrada en ti. Radio de 2 a 64. Altura 4 por encima y 2 por debajo. 1 oleada, pausa de 5 s y reaparición de 60 s. |
| `/zianmobs zone point <id>` | Añade un punto de aparición donde estás. Debes estar dentro de la zona. |
| `/zianmobs zone enable <id>` | Activa la zona. Necesita al menos un punto, salvo que use suelo automático (se elige en el editor). |
| `/zianmobs zone disable <id>` | Desactiva la zona. |
| `/zianmobs zone loot <id> <loot>` | Premio al completar la zona. Debe ser una tabla de selección con pesos, no de porcentajes independientes. |
| `/zianmobs zone times <id> <oleadas> <pausa> <reaparición>` | Oleadas (1 a 16), pausa entre oleadas en segundos (1 a 3600) y reaparición en segundos (10 a 2592000). |
| `/zianmobs zone boss <id> <jefe|none>` | Jefe final (un mob marcado como jefe) o `none` para quitarlo. |
| `/zianmobs zone wave <id> <oleada> <mobs|default>` | Define los mobs de una oleada (hasta 8, separados por coma o espacio) o `default` para usar el equipo de la zona. |
| `/zianmobs zone team <id> <mobs>` | Define el equipo de la zona. No vale en zonas con etapas ordenadas: edítalas en el panel, en Zonas y encuentros. |
| `/zianmobs zone status <id>` | Muestra si está activada y en qué fase va el encuentro. |
| `/zianmobs zone cancel <id>` | Cancela el encuentro, retira sus mobs y desactiva la zona. |

```text
/zianmobs zone create bosque_norte goblin 20
/zianmobs zone point bosque_norte
/zianmobs zone times bosque_norte 3 10 300
/zianmobs zone enable bosque_norte
```

## Estadísticas y hologramas del ranking

Necesitan `zianmobs.admin.stats` (OP 2). Los de holograma solo los puede usar un jugador, porque usan tu posición.

| Comando | Qué hace |
|---|---|
| `/zianmobs stats reset-temporada` | Pide confirmación. Dispones de 60 segundos. |
| `/zianmobs stats reset-temporada confirmar` | Cierra la temporada, guarda una copia y empieza otra de cero. Los totales no cambian. |
| `/zianmobs stats ver <jugador>` | Muestra las estadísticas de un jugador. |
| `/zianmobs stats holograma poner <categoría> [nombre]` | Pone un holograma del ranking donde estás. |
| `/zianmobs stats holograma quitar` | Pide confirmación para quitar el holograma más cercano. |
| `/zianmobs stats holograma quitar <holograma>` | Pide confirmación para quitar el holograma indicado: en el chat aparece un botón de confirmar. |
| `/zianmobs stats holograma quitar <holograma> confirmar` | Lo quita. |
| `/zianmobs stats holograma mover [holograma]` | Lo mueve a tu posición. |
| `/zianmobs stats holograma ajustar <dx> <dy> <dz> [holograma]` | Lo desplaza entre -64 y 64 bloques por eje. |
| `/zianmobs stats holograma ir <holograma>` | Te lleva hasta él. |
| `/zianmobs stats holograma categoria <holograma> <categoría>` | Cambia lo que muestra. |
| `/zianmobs stats holograma lista` | Lista los hologramas. |

Puedes tener hasta 16 hologramas.

## Almacenamiento (admin)

A partir de Mobs 0.4.1, Mobs tiene la rama `mobs` de `/zianstorage`, la raíz que comparten GTS, Manager, Mobs, RCT y Utilities. Necesita `zianmobs.admin.storage`; sin LuckPerms, OP 3. Un comodín de LuckPerms no concede ese nodo: pon el nodo exacto.

| Comando | Qué hace |
|---|---|
| `/zianstorage mobs status` | Muestra el estado del almacenamiento de Mobs. |
| `/zianstorage mobs retention <díasHistorial> <díasInactivo>` | Guarda cuánto tiempo se conserva el historial (7 a 3650 días) y cuántos días sin conectarse hacen inactivo a un jugador (1 a 3650). Solo funciona si SQLite está configurado. |

Los mensajes de error («Almacenamiento no disponible», «SQLite no está configurado» si usas `retention` sin SQLite, «No se pudo guardar la configuración del almacenamiento») están traducidos al español y al inglés.

## Acceso a compañeros

Necesitan `zianmobs.admin.companions` (OP 2). Los compañeros no se consiguen solos: un administrador los desbloquea.

| Comando | Qué hace |
|---|---|
| `/zianmobs companion grant <jugador> <compañero> [segundos]` | Da acceso. Sin segundos o con `0` es permanente. Si pones tiempo, mínimo 10 segundos y máximo 31536000. |
| `/zianmobs companion revoke <jugador> <compañero>` | Quita el acceso y guarda en el refugio al compañero si estaba fuera. Sus mejoras se conservan. |
| `/zianmobs companion status <jugador> <compañero>` | Muestra el acceso, los niveles de mejora y la espera de resurrección. |

```text
/zianmobs companion grant Steve cubee_fire 3600
/zianmobs companion grant Steve kit
/zianmobs companion revoke Steve cubee_fire
```

### Identificadores de compañeros

| Id | Nombre en el juego |
|---|---|
| `otter` | Sleepy · Nutria de las Mareas |
| `kit` | Kit · Guardián del Vínculo |
| `clank` | Clank · Corazón de Acero |
| `ghost` | Espíritu del Lucero |
| `gift` | Regalo del Invierno |
| `cubee_baby_ghast` | Cubee · Pequeño Ghast |
| `cubee_bombardier_creeper` | Cubee · Bombardero |
| `cubee_cannon` | Cubee · Cañón |
| `cubee_desert` | Cubee · Desierto |
| `cubee_evil` | Cubee · Sombra |
| `cubee_fire` | Cubee · Ascua |
| `cubee_good` | Cubee · Luz |
| `cubee_grass` | Cubee · Brote |
| `cubee_hoody_fox` | Cubee · Zorro arquero |
| `cubee_jungle` | Cubee · Jungla |
| `cubee_llama` | Cubee · Llama |
| `cubee_lush` | Cubee · Cueva florida |
| `cubee_mushroom` | Cubee · Hongo |
| `cubee_plains` | Cubee · Pradera |
| `cubee_savanna` | Cubee · Sabana |
| `cubee_skeleton` | Cubee · Huesitos |
| `cubee_slingshot` | Cubee · Tirachinas |
| `cubee_snow` | Cubee · Nieve |
| `cubee_stone` | Cubee · Roca |
| `cubee_swag_pillager` | Cubee · Saqueador |
| `cubee_swamp` | Cubee · Pantano |
| `cubee_tnt` | Cubee · Dinamita |
| `cubee_twinkle_witch` | Cubee · Brujita |
| `cubee_water` | Cubee · Marea |
