# Permisos de Zian Utilities

Zian Utilities funciona **con o sin LuckPerms**. Sin LuckPerms usa solo el nivel de OP. Con LuckPerms, tus reglas mandan y el OP es el plan B.

## Cómo decide el mod

Para cada comando o botón de un jugador, el mod hace estas preguntas por orden:

1. **¿Es la consola?** Entonces cuenta como OP de nivel 2 (y de nivel 4 para Tebex).
2. **¿Hay LuckPerms?** El mod lo busca como mod de NeoForge o como plugin de Bukkit (en Youer). Si LuckPerms está instalado pero **no puede responder** por algún motivo, el mod **deniega** por seguridad.
3. **¿LuckPerms dice `false` para el nodo?** Se deniega, aunque el jugador sea OP. Para los nodos de administración, un `false` en `zianutilities.admin` también deniega todo.
4. **¿LuckPerms dice `true`?** Se permite, salvo en los nodos marcados «Solo OP 2».
5. **¿LuckPerms no dice nada?** Los nodos públicos se permiten a todos. Los de administración se permiten a quien sea OP de nivel 2.

Hay tres tipos de nodo:

| Tipo | Con `true` en LuckPerms | Con `false` | Sin nada |
|---|---|---|---|
| **Todos** (nodos de jugador) | Permitido | Denegado | Permitido |
| **OP 2 o LuckPerms** (administración) | Permitido | Denegado | Solo OP de nivel 2 |
| **Solo OP 2** (editores y herramientas delicadas) | **No concede nada** | Denegado | Solo OP de nivel 2 |

!!! tip "Un nodo para todos los de administración"
    `zianutilities.admin` es el nodo padre de todos los `zianutilities.admin.*` de tipo «OP 2 o LuckPerms». Con `true` los concede todos; con `false` los deniega todos. **No** concede los de tipo «Solo OP 2»: para esos tiene que ser OP de verdad.

!!! warning "Dos comandos que LuckPerms no puede dar"
    `pase admin premium dar` y `pase admin premium quitar` (Tebex) exigen **OP de nivel 4**. LuckPerms no los concede nunca. La consola sí puede.

## Tabla de nodos

| Nodo | Por defecto | Qué permite |
|---|---|---|
| `zianutilities.admin` | No hace nada por sí solo | Padre de los `zianutilities.admin.*` de tipo «OP 2 o LuckPerms» |
| `zianutilities.pase.use` | Todos | Ver el pase, abrirlo y reclamar premios |
| `zianutilities.admin.pase` | OP 2 o LuckPerms. **Solo OP 2** para el editor, `activar` y `desactivar` | Dar XP y niveles, temporadas, dimensiones, premios de jugadores, misiones, recargar y avisos de Tebex. El editor del pase (con el Diario) y activar o apagar el pase |
| `zianutilities.calendario.use` | Todos | Abrir el Diario del entrenador |
| `zianutilities.admin.calendario` | Solo OP 2 | `calendario ver`, `poner` y `reiniciar` |
| `zianutilities.raid.use` | Todos | `raid estado`, `raid cooldown` (también los administradores de raids), `raid semanal ver` y `salir-cola`, y entrar en duelos |
| `zianutilities.admin.raid` | OP 2 o LuckPerms. **Solo OP 2** para el editor y `raid semanal deshacer` | Administrar raids y la raid semanal |
| `zianutilities.gacha.use` | Todos | Abrir las gachas y tirar |
| `zianutilities.admin.gacha` | Solo OP 2 | Revisar y resolver tiradas, y editar las gachas desde la pantalla |
| `zianutilities.tragaperras.use` | Todos | Jugar en la tragaperras |
| `zianutilities.admin.tragaperras` | Solo OP 2 | Comandos de tragaperras, abrir su editor y romper el bloque |
| `zianutilities.breeding.use` | Todos | `crianza` (y `/crianza`) y acelerar |
| `zianutilities.breeding.admin` | OP 2 o LuckPerms | `breeding-admin` y el editor de crianza |
| `zianutilities.admin.breeding` | OP 2 o LuckPerms | Respaldo del anterior: si `breeding.admin` no está definido, el mod mira este y `zianutilities.admin` |
| `zianutilities.breeding.slots.vip` | OP 2 o LuckPerms (los OP lo tienen). `zianutilities.admin` no lo concede | Da el número de ranuras VIP (`vipSlots`) |
| `zianutilities.breeding.slots.<N>` (1 a 8) | Nadie | Da N ranuras de crianza a la vez. Solo cuenta si está en `true` **de forma explícita** |
| `zianutilities.admin.generations` | OP 2 o LuckPerms | `generation enable` y `disable` |
| `zianutilities.admin.quests` | OP 2 o LuckPerms | `quest plan` y los avisos de recompensas pendientes |
| `zianutilities.admin.rewards` | OP 2 o LuckPerms | `reward status`, `balance` e `inspect` |
| `zianutilities.admin.riding` | OP 2 o LuckPerms | `vuelo` y `movimiento` |
| `zianutilities.admin.storage` | OP 3 (sin LuckPerms). A partir de Utilities 0.2.2 | `/zianstorage utilities status` y `retention`. Lo concede el padre `zianutilities.admin`, pero no un comodín (`*`, `zianutilities.*`) |

Los comandos de generaciones `generation active` y `generation status`, y `/ZianUtilities quest`, no piden ningún nodo: los puede usar cualquiera.

### Niveles de OP fijos

| Qué | Nivel |
|---|---|
| `pase admin premium dar` y `quitar` (Tebex) | OP 4 |
| `reward testcredit` y los comandos de prueba de misiones `cycle`, `capture accept/assign` y `trial` | OP 3 (además de la opción de Java que los activa) |
| `/zianstorage utilities ...` (solo sin LuckPerms; con LuckPerms basta el nodo) | OP 3 |

### Avisos a los administradores

El mod avisa por chat a los administradores conectados de problemas que necesitan revisión (premios pendientes, transacciones de Tebex sin completar, raids bloqueadas). Reciben el aviso quienes tengan el nodo de administración del módulo.

## Nodos de Youer (Bukkit)

En Youer, la raíz de cada comando se comprueba con un nodo de Bukkit `minecraft.command.<raíz>`. Para que los jugadores puedan usar el menú y la crianza, Zian Utilities registra en Bukkit estos dos nodos **con valor por defecto `true` para todos**:

| Nodo | Por defecto | Para qué |
|---|---|---|
| `minecraft.command.ZianUtilities` | Todos | Que cualquier jugador pueda escribir `/ZianUtilities`. Cada subcomando se protege después por sí mismo |
| `minecraft.command.crianza` | Todos | Que cualquier jugador pueda escribir `/crianza` |

Solo se crean si el servidor tiene Bukkit. Si un jugador tiene uno de ellos en `false` en LuckPerms, se respeta. **Nunca** se abren los comandos de administración: cada uno lleva su propia comprobación.

!!! note "`/zianstorage` en Youer"
    A partir de Utilities 0.2.2, el mod abre también la raíz `/zianstorage` en Youer y la rama `utilities` comprueba su permiso. Ya no hace falta dar `minecraft.command.zianstorage` a mano.

!!! note "Si usas un plugin de lista blanca de comandos"
    Deja pasar las raíces `ZianUtilities` y `crianza` para los jugadores, y mantén cerrados los comandos de administración.

## Ejemplo para un servidor típico

Tres grupos: `default` (jugadores), `moderador` y `admin`. Cambia los nombres por los de tu servidor.

```text
# Jugadores (grupo default)
# No hace falta nada: pase, diario, raids, gachas, tragaperras y crianza ya están permitidos.
# Una ranura de crianza extra para todos (2 en total):
lp group default permission set zianutilities.breeding.slots.2 true

# Un grupo vip con las ranuras VIP de crianza:
lp group vip permission set zianutilities.breeding.slots.vip true

# Si no quieres que los jugadores usen las gachas:
lp group default permission set zianutilities.gacha.use false
```

```text
# Moderadores
lp group moderador permission set zianutilities.admin.pase true
lp group moderador permission set zianutilities.admin.raid true
lp group moderador permission set zianutilities.breeding.admin true
```

```text
# Administradores: todos los de tipo "OP 2 o LuckPerms" de golpe
lp group admin permission set zianutilities.admin true
```

!!! warning "Los de «Solo OP 2» no se pueden dar con LuckPerms"
    Los editores del pase y de raids, las gachas de administración, la tragaperras y el Diario de administración exigen que el jugador sea OP de nivel 2. LuckPerms solo puede quitárselo con `false`.

![Menú Zian visto por un administrador](../assets/capturas/utilities-hub-admin.png){ loading=lazy }
