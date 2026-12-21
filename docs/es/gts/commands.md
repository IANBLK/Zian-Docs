# Comandos de Zian GTS

El comando principal es `/ZianGTS`. Si ningún otro mod usa ya `/gts`, Zian GTS también registra `/gts` como atajo con los mismos subcomandos. Si `/gts` no existe en tu servidor, usa `/ZianGTS`.

En la columna «Quién puede», «Todos» significa que cualquier jugador puede usarlo sin permisos extra. «OP 2» y «OP 3» son los niveles de operador que se usan cuando LuckPerms no dice nada. La consola siempre puede. Los nodos se explican en [Permisos](permissions.md).

## Jugadores

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianGTS` | Abre el mercado (pantalla «Mercado GTS»). | `ziangts.use`. Por defecto: Todos |
| `/ZianGTS open` | Igual que el anterior. | `ziangts.use`. Por defecto: Todos |
| `/gts` | Atajo de `/ZianGTS` (solo si ningún otro mod tiene `/gts`). Acepta los mismos subcomandos. | `ziangts.use`. Por defecto: Todos |

Estos comandos solo funcionan desde el juego: desde la consola dan el aviso «Este comando debe usarlo un jugador.».

Dentro de la pantalla, cada acción tiene su propio nodo (ver [Permisos](permissions.md)): ver el mercado, ver Mis anuncios y Ganancias, publicar, comprar, retirar y cobrar.

### Si el mercado no abre

Si el mercado está bloqueado o cerrado, el jugador recibe «Mercado GTS V2 de Zian no disponible» con el motivo. Si acaba de reconectarse, ve «Comprobando tu almacenamiento tras la reconexión… inténtalo de nuevo en unos segundos.».

## Administración del mercado

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianGTS status` | Dice si el mercado está listo y, si no, por qué. | `ziangts.admin.recovery`. Por defecto: OP 2 |
| `/ZianGTS admin reload` | Vuelve a leer `market.json` y aplica los límites sin reiniciar. Si el archivo no es válido, no cambia nada. | `ziangts.admin.reload`. Por defecto: OP 2 |
| `/ZianGTS admin editor` | Abre el editor de límites dentro del juego (solo jugadores). | `ziangts.admin.editor`. Por defecto: OP 2 |
| `/ZianGTS admin editor deshacer` | Restaura la copia anterior de `market.json` y la aplica al momento. | `ziangts.admin.editor`. Por defecto: OP 2 |

El editor y el recargado de la configuración se explican en [Configuración](config.md).

## Recuperación

Estos comandos son para cuando el mercado se bloquea tras un fallo (por ejemplo, el servidor se cayó en mitad de una compra).

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianGTS recovery` | Lista hasta 10 operaciones pendientes de revisión (referencia, jugador, operación, fase y motivo). Si no hay ninguna, lo dice. | `ziangts.admin.recovery`. Por defecto: OP 2 |
| `/ZianGTS recovery resolve <operación>` | Te recuerda qué comprobar (cobro, almacenamiento Pokémon y GTS). **No cambia nada.** | `ziangts.admin.recovery.resolve`. Por defecto: OP 2 |
| `/ZianGTS recovery resolve <operación> confirm` | Registra que ya revisaste esa operación a mano. Después hay que **reiniciar el servidor** para reabrir el mercado. | `ziangts.admin.recovery.resolve`. Por defecto: OP 2 |
| `/ZianGTS reconcile` | Lista las 10 entradas de reconciliación abiertas más antiguas (número, jugador, Pokémon, tipo y días de antigüedad). | `ziangts.admin.recovery.resolve`. Por defecto: OP 2 |
| `/ZianGTS reconcile close <número>` | Cierra a mano una entrada de reconciliación tras revisarla. | `ziangts.admin.recovery.resolve`. Por defecto: OP 2 |

`<operación>` es la referencia corta que muestra `/ZianGTS recovery` (empieza por «GTS-»); el comando la autocompleta con la tecla Tab. También vale el UUID de la operación.

!!! warning "Confirmar no devuelve nada"
    `confirm` solo deja constancia de que revisaste la operación. No reembolsa dinero ni devuelve el Pokémon. Primero comprueba el monedero del comprador, su equipo y su PC, y la oferta en el mercado. Si hace falta, devuelve el Pokémon o el dinero a mano (nunca las dos cosas) y solo entonces confirma.

!!! note "Solo con el mercado bloqueado"
    `recovery resolve ... confirm` solo funciona mientras el mercado está bloqueado por operaciones pendientes. Si el mercado está abierto, el comando responde con un error y no cambia nada.

### Ejemplo de recuperación

```text
/ZianGTS status
/ZianGTS recovery
/ZianGTS recovery resolve GTS-ABCD1234
/ZianGTS recovery resolve GTS-ABCD1234 confirm
```

Cambia `GTS-ABCD1234` por la referencia que te muestre `/ZianGTS recovery`. Al terminar, reinicia el servidor.

## Almacenamiento

El comando `/zianstorage` lo comparten GTS, Manager, Mobs, RCT y Utilities (Mobs, a partir de la 0.4.1). Sirve para el modo opcional de almacenamiento SQLite; en la configuración por defecto, `status` responde `mode=legacy`.

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/zianstorage gts status` | Muestra el modo de almacenamiento de GTS (`mode=legacy` o `mode=sqlite`, con número de documentos y tamaño). | `ziangts.admin.storage`. Por defecto: OP 3 |
| `/zianstorage gts retention <díasHistorial> <díasInactivo>` | Guarda cuánto tiempo se conserva el historial (7 a 3650 días) y cuántos días sin conectarse hacen inactivo a un jugador (1 a 3650). Solo funciona si el modo SQLite ya está activado. La limpieza no se hace sola: se ejecuta con el servidor parado y con copia. | `ziangts.admin.storage`. Por defecto: OP 3 |

Ejemplo:

```text
/zianstorage gts status
/zianstorage gts retention 90 30
```

A partir de GTS 1.1.1, la raíz `/zianstorage` ya no exige OP 3 por sí misma: solo la ve quien puede usar al menos una rama, y la rama `gts` mira `ziangts.admin.storage`. Sin LuckPerms, hace falta OP 3 (la consola también). Un comodín de LuckPerms no concede ese nodo: pon el nodo exacto. Un `false` sí lo quita.

## En Youer

En un servidor Youer, Zian GTS registra al arrancar los nodos `minecraft.command.ziangts` y `minecraft.command.gts` con valor «todos», para que cualquier jugador pueda ejecutar el comando raíz. Los subcomandos de administración siguen protegidos por sus propios nodos. Más detalles en [Permisos](permissions.md).
