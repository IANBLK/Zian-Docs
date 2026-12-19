# Comandos de Zian GUI

El comando principal es `/ZianGui`. Zian GUI registra además el atajo `/zgui`, siempre que ningún otro mod tenga ya un comando con ese nombre.

En la columna «Quién puede», «Todos» significa que cualquier jugador puede usarlo sin permisos extra. Los nodos y el modo de decidir se explican en [Permisos](permissions.md).

## Jugadores

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianGui` | Abre el menú `principal`. | Todos (necesita `zian.gui.open` y el permiso del menú, que por defecto tienen todos) |
| `/zgui` | Atajo de `/ZianGui`. Acepta los mismos subcomandos. | Igual que el anterior |
| `/ZianGui open` | Igual que `/ZianGui`. | Igual que el anterior |
| `/ZianGui open <menú>` | Abre el menú con ese identificador (por ejemplo `viajes`). El autocompletado solo propone los menús que el jugador puede abrir. | `zian.gui.open` y el permiso de ese menú |

También se abre con la tecla **Z** (configurable en Controles).

Estos comandos solo funcionan desde el juego: desde la consola responden «Abre Zian GUI desde el juego.».

### Mensajes que puede ver el jugador

| Mensaje | Qué significa |
|---|---|
| «Menú inexistente o configuración inválida.» | El menú no existe o los menús no se cargaron bien. Avisa a un administrador. |
| «No tienes permiso para abrir este menú.» | Le falta `zian.gui.open` o el permiso del menú. |
| «Instala la misma versión de Zian GUI en el cliente.» | Al cliente le falta el mod o tiene otra versión. |
| «Espera un instante antes de la siguiente acción.» | Hay una espera de unos 150 milisegundos entre acciones. |
| «No tienes permiso para usar este botón.» | Le falta alguno de los permisos del botón. |
| «Este destino no está disponible. Informa al administrador.» | El comando del botón no existe en el servidor. |
| «No tienes acceso a esta función. Consulta los requisitos de tu rango.» | El comando del botón existe, pero el jugador no tiene permiso para usarlo. |
| «No pudimos confirmar la acción…» | No se pudo confirmar que el comando se ejecutara. El jugador no debe repetirlo si pudo gastar objetos o monedas. |

## Administración

| Comando | Qué hace | Quién puede |
|---|---|---|
| `/ZianGui edit` | Abre el editor del menú `principal` (solo jugadores). | `zian.gui.edit`. Solo OP 4 |
| `/ZianGui edit <menú>` | Abre el editor de ese menú. | `zian.gui.edit`. Solo OP 4 |
| `/ZianGui reload` | Vuelve a leer todos los menús de `config/zian_gui/menus/`. Si algún archivo falla, **no se aplica nada** y se conserva lo anterior. Al recargar, se cierran las pantallas abiertas. | `zian.gui.reload`. Solo OP 4 (la consola puede) |

!!! warning "Aquí LuckPerms no basta"
    `zian.gui.edit` y `zian.gui.reload` exigen que el jugador sea **OP de nivel 4**. LuckPerms solo puede quitárselos con `false`. Un `true` (o un comodín como `zian.gui.*`) **no los concede**. Mira [Permisos](permissions.md).

Ejemplos:

```text
/ZianGui
/ZianGui open viajes
/ZianGui edit principal
/ZianGui reload
```

## Qué comandos pueden ejecutar los botones

El comando de un botón se escribe **sin la barra inicial** y se ejecuta como el jugador que pulsa. Reglas:

- Hasta 256 caracteres; sin barra `/` delante, sin saltos de línea y sin punto y coma (`;`).
- En Youer, Zian GUI busca el comando en Bukkit, comprueba que el jugador tenga permiso para usarlo y lo lanza como él. Si Bukkit no lo conoce, o si el servidor es NeoForge puro, usa los comandos del propio juego, también con los permisos del jugador. Si no existe, avisa de que el destino no está disponible.
- Un botón puede abrir otro menú con el comando `ZianGui open <menú>`.

## En Youer

Al terminar de arrancar, Zian GUI registra `minecraft.command.ZianGui` y `minecraft.command.zgui` con valor «todos» para que cualquier jugador pueda ejecutar `/ZianGui` y `/zgui`. Si esos nodos ya existían, **cambia su valor por defecto a «todos»**. Los subcomandos `edit` y `reload` siguen protegidos por sus propios nodos.
