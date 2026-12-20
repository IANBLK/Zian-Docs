# Configuración de Zian GTS

Zian GTS tiene dos archivos de configuración, los dos en `config/ziangts/` del servidor. Los límites del mercado además se pueden cambiar sin tocar archivos, con el editor del juego.

## `market.json`: límites del mercado

- **Ruta:** `config/ziangts/market.json`
- **Se crea:** al arrancar el servidor, con los valores por defecto, si no existe.
- **Cuándo se lee:** al arrancar el servidor, con `/ZianGTS admin reload` y al guardar desde el editor del juego. Los cambios se aplican en caliente, sin reiniciar.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `formatVersion` | número | `1` | Versión del formato. Lo escribe el mod. Si es mayor que la que entiende tu versión, el archivo se rechaza y no se toca. |
| `maxOffersPerPlayer` | entero (1 a 1000) | `20` | Ofertas que puede tener publicadas a la vez cada jugador. |
| `offerLifetimeHours` | entero (1 a 8760) | `48` | Horas que dura una oferta nueva antes de devolverse a su dueño. |
| `minPrice` | entero (1 o más) | `1` | Precio más bajo que se puede pedir. |
| `maxPrice` | entero (igual o mayor que `minPrice`) | `9223372036854775807` | Precio más alto que se puede pedir. El valor por defecto es el máximo posible, o sea, sin tope práctico. |
| `maxTotalOffers` | entero (1 a 1000000) | `20000` | Ofertas totales en todo el mercado a la vez. |

Si falta una clave, se usa su valor por defecto. Los precios se piden en las monedas y tickets de AVECOINS que elige el jugador al publicar.

```json
{
  "formatVersion": 1,
  "maxOffersPerPlayer": 20,
  "offerLifetimeHours": 48,
  "minPrice": 1,
  "maxPrice": 9223372036854775807,
  "maxTotalOffers": 20000
}
```

!!! warning "Un `market.json` inválido"
    - **Al arrancar:** si el archivo tiene un valor fuera de rango o no es JSON válido, **el mercado no abre** (el servidor sí). El motivo sale en el registro y en `/ZianGTS status`. Corrige el archivo o bórralo para volver a los valores por defecto, y reinicia.
    - **Con `/ZianGTS admin reload`:** si el archivo no es válido, **no se cambia nada** y el comando te dice el motivo.

!!! note "Qué pasa con las ofertas que ya existen"
    Si bajas un límite por debajo de lo que ya hay, no se borra nada: solo se impide publicar más. Las ofertas ya publicadas conservan su caducidad; el nuevo plazo solo cuenta para las nuevas.

## `messages.json`: prefijo de los mensajes

- **Ruta:** `config/ziangts/messages.json`
- **Se crea:** la primera vez que el mod envía un mensaje con prefijo.
- **Cuándo se lee:** cada vez que el mod necesita el prefijo, como máximo cada 5 segundos, y solo si el archivo ha cambiado. No hace falta reiniciar.

| Clave | Tipo | Por defecto | Qué hace |
|---|---|---|---|
| `prefix` | texto (hasta 32 caracteres, sin caracteres de control) | `Rassvet` | Nombre que aparece delante de los mensajes del GTS: `✦ Rassvet » mensaje`. |

```json
{
  "prefix": "Rassvet"
}
```

Cambia `Rassvet` por el nombre de tu servidor. Si el archivo no es válido (vacío, demasiado largo o de más de 4096 bytes), el mod avisa en el registro y conserva el último prefijo que funcionó.

## Editor del juego: límites del mercado

Los mismos cinco límites se editan en una pantalla del juego, sin abrir el archivo.

**Cómo se abre:** escribe `/ZianGTS admin editor` (o `/gts admin editor`) en el juego. Solo funciona desde un jugador, no desde la consola.

**Quién puede:** quien tenga `ziangts.admin.editor` (por defecto, OP 2). El servidor vuelve a comprobarlo al guardar.

![Editor de configuración del mercado GTS](../assets/capturas/gts-editor.png){ loading=lazy }

**Qué se edita** (pantalla «Configuración del mercado GTS»):

| Campo de la pantalla | Clave de `market.json` |
|---|---|
| Ofertas máximas por jugador | `maxOffersPerPlayer` |
| Caducidad de las ofertas (horas) | `offerLifetimeHours` |
| Precio mínimo | `minPrice` |
| Precio máximo | `maxPrice` |
| Ofertas máximas en todo el mercado | `maxTotalOffers` |

**Cómo se usa:**

1. Escribe los números (solo se admiten dígitos). Pasa el ratón por encima del **nombre** del campo (a la izquierda) para ver una ayuda con su rango y su valor por defecto.
2. Si un valor no es válido, el campo se marca en rojo con el motivo y el botón Guardar no se activa.
3. Pulsa **Guardar**. El botón cambia a **Confirmar** y avisa de que «Se aplica al instante a todo el servidor».
4. Pulsa **Confirmar**. Los límites se aplican en el acto. Si cambias un número antes de confirmar, hay que volver a pulsar Guardar.
5. El botón **Valores por defecto** rellena los campos con los valores de la tabla de arriba (no guarda hasta que confirmes). **Cancelar** cierra sin cambiar nada.

**Copia de seguridad y deshacer:** cada vez que guardas, el mod conserva la versión anterior en `config/ziangts/market.json.bak`. Para volver atrás escribe `/ZianGTS admin editor deshacer`: restaura esa copia y la aplica al momento. La copia guardada es solo una (la del último guardado). Si lo ejecutas dos veces seguidas, vuelves a la versión de antes de deshacer.

El guardado es atómico (se escribe en un archivo temporal y se sustituye al final), de modo que un corte de luz no deja un `market.json` a medias. Los cambios quedan anotados en el registro del servidor con la etiqueta `[ZIAN-AUDIT]`, el jugador que los hizo y los valores de antes y de después.

!!! tip "Editar a mano"
    Si editas `market.json` con un editor de texto, el cambio **no crea** `.bak`. Aplica los cambios con `/ZianGTS admin reload`.

## Almacenamiento SQLite (opcional)

Por defecto, Zian GTS guarda sus datos en archivos normales dentro de `<mundo>/ziangts-v2/`. Existe un modo opcional que los pasa a una base de datos SQLite en `<mundo>/zian-storage/gts.db`, marcado en `<mundo>/zian-storage/storage.properties` con la línea `gts=sqlite-v1`. Ese modo usa el controlador SQLite de [Zian Core](../core/index.md).

Con el modo SQLite ya activo, `storage.properties` admite estas claves para GTS:

| Clave | Por defecto | Qué hace |
|---|---|---|
| `gts.history-days` | `90` | Días que se conserva el detalle del historial (7 a 3650). |
| `gts.inactive-days` | `30` | Días sin conectarse para considerar inactivo a un jugador (1 a 3650). |

Se cambian con `/zianstorage gts retention <díasHistorial> <díasInactivo>` (ver [Comandos](commands.md)). La limpieza se hace con el servidor parado y no toca operaciones sin resolver ni ganancias sin cobrar.

!!! warning "Pendiente"
    Falta documentar el procedimiento para activar el modo SQLite en un servidor existente. Se hace con una herramienta que se ejecuta con el servidor parado, pero su uso exacto no está confirmado para administradores. No lo actives sin consultar antes y sin copia completa del mundo.
