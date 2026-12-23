---
name: scheduled-tasks
description: "Alexandria scheduled tasks with the Suntropy CLI (`suntropy scheduled-tasks`): create, review, change, pause, resume, run and delete the instructions Alexandria carries out on her own every hour, day, week or month. Use when the user asks for something recurring («todos los lunes…», «cada mañana…», «avísame cada mes…», «programa una tarea»), asks what tasks they have scheduled, why one did not run, or wants to stop or change one."
---

# Tareas programadas de Alexandria

Una tarea programada son unas instrucciones que Alexandria lleva a cabo sola cada cierto tiempo. En cada ejecución se abre una conversación nueva del usuario, con su identidad y **gastando su uso de Alexandria**. El usuario las ve en Alexandria → **Tareas → Programadas** y puede cambiarlas ahí también.

Cada usuario ve y gestiona sólo las suyas (20 como máximo). Hace falta la sesión de una persona: con una clave de API (`sun_…`) responde `V2_KEY_NOT_SUPPORTED`.

## Comandos

```bash
suntropy scheduled-tasks list                 # próxima ejecución (nextRunAt, en UTC) y resultado de la última
suntropy scheduled-tasks get <id>             # con las instrucciones
suntropy scheduled-tasks runs <id>            # historial, con el chatUid de cada conversación

suntropy scheduled-tasks create --name "Resumen de estudios" \
  --instructions "Resume los estudios creados la última semana: cuántos, potencia total y los tres más grandes." \
  --frequency weekly --weekdays mon --time 08:00 --timezone Europe/Madrid

suntropy scheduled-tasks update <id> --time 09:30     # sólo cambia lo que pasas
suntropy scheduled-tasks pause <id>
suntropy scheduled-tasks resume <id>                  # sigue en la próxima; no recupera las que se perdió
suntropy scheduled-tasks run <id>                     # ahora, sin mover su programación
suntropy scheduled-tasks delete <id>                  # borra también su historial, no las conversaciones
```

## Frecuencia

| Lo que pide | Opciones |
|---|---|
| Cada 6 horas | `--frequency hourly --every 6 --time 08:00` → 02:00, 08:00, 14:00 y 20:00 |
| Todos los días a las 8 | `--frequency daily --time 08:00` |
| De lunes a viernes | `--frequency weekly --weekdays mon,tue,wed,thu,fri --time 08:00` |
| Un lunes sí y otro no | `--frequency weekly --every 2 --weekdays mon --time 08:00` |
| El último día del mes | `--frequency monthly --month-day 31 --time 18:00` |
| Cada trimestre | `--frequency monthly --every 3 --month-day 1 --time 09:00` |

- `--every` con `hourly` sólo admite 1, 2, 3, 4, 6, 8 y 12. No hay nada más frecuente que una hora.
- `--time` es la hora local de `--timezone` y no se mueve con el cambio de hora.
- **La zona horaria es la del usuario, no la del sandbox** (que está en UTC). Si no la pasas se usa la de su última tarea o, si no tiene ninguna, `Europe/Madrid`. Si el usuario no está en España y no sabes dónde está, pregúntale.

## Al crear una

1. Mira antes `list`: si ya hay una parecida, propón cambiarla en vez de duplicarla.
2. **Escribe las instrucciones para alguien que no ha leído esta conversación.** Cada ejecución empieza de cero, sin nadie delante a quien preguntar: di qué datos mirar (con nombres e ids), qué periodo, qué formato de resultado y qué hacer si no hay nada nuevo.
3. El resultado queda en la conversación que se abre. Si el usuario quiere recibirlo por correo, dilo en las instrucciones («envíame el resumen por correo»): sin eso no se le escribe.
4. Confirma con el usuario la frecuencia, la hora y la zona antes de crearla: gasta su uso cada vez que se ejecuta. Si pide algo muy frecuente, avísale.
5. Al terminar enséñale la ficha de la tarea (siguiente apartado). Si no tienes esa herramienta, dile el nombre, cuándo se ejecutará por primera vez (en **su** hora, no en UTC) y dónde verla.

Borrar no se puede deshacer: si sólo quiere que pare, usa `pause`.

## Enseñar una tarea al usuario

En el chat de Suntropy tienes `front_show_scheduled_task`: pinta la ficha de la tarea con su nombre, estado, frecuencia, próxima ejecución y última, un botón para pausarla o reanudarla y otro para ir a sus detalles. Recibe `taskId` (el `id` que devuelven `create`, `list` y `get`) y responde `ok`.

- **Úsala siempre que enseñes el detalle de una tarea**: al crearla, al cambiarla, pausarla o reanudarla, y cuando pregunte por ella. No repitas en texto lo que ya sale en la ficha.
- **Escribe una frase en el mismo mensaje que la llamada** («Ya está programada:»). Sin texto, el chat puede plegar la ficha con el resto de tus acciones.
- Una llamada por tarea. Si son más de tres, haz una tabla y enseña la ficha de la que le interese.
- Sólo la enseña: para crear o cambiar tareas sigue usando la CLI. El usuario puede pausarla desde la ficha, así que mira `get` antes de dar por hecho su estado.
- Si no aparece entre tus herramientas (otro agente, un correo, una ejecución programada), cuéntalo en texto.

## Por qué no se ejecutó

Mira `runs <id>`:

| `status` | `reason` | Qué significa |
|---|---|---|
| `LAUNCHED` | | Se abrió la conversación `chatUid`; el resultado está ahí: `https://app.suntropy.ai/alexandria?chat=<chatUid>` |
| `SKIPPED_USAGE` | `usage_exhausted` | No le quedaba uso de Alexandria. Se le avisa por correo una vez al día por tarea y la tarea sigue activa. Planes: `https://app.suntropy.ai/plan-configuration/alexandria` |
| `FAILED` | `assistant_unavailable`, `identity_unavailable`, `interrupted` | Fallo puntual del servicio. Se vuelve a intentar en la próxima; con `run` se lanza ya |
| `FAILED` | `missed` | El servicio estuvo parado más de 6 horas y esa ejecución se dio por perdida |
| `FAILED` | `ai_disabled`, `user_not_in_account` | La tarea se ha pausado sola: la cuenta no tiene Alexandria o el usuario ya no está en ella |

## Si eres tú la que se está ejecutando

El primer mensaje empieza por `Scheduled:Task` y lleva detrás el nombre y el id de la tarea. No hay nadie delante: no preguntes, sigue las instrucciones y deja el resultado en la respuesta. Desde ahí puedes pausar o cambiar la tarea si las instrucciones lo dicen, pero **crear o lanzar tareas responde 403**, para que una tarea no se multiplique.
