El módulo sigue la estructura típica de un módulo del kernel:

- **Función de inicialización (`uptime_mod_init`)**: se ejecuta al insertar el módulo. Registra el tiempo inicial (`start_time`) usando `jiffies` y crea la entrada `/proc/uptime_mod` mediante `proc_create`.
- **Función de finalización (`uptime_mod_exit`)**: se ejecuta al quitar el módulo. Elimina la entrada `/proc/uptime_mod` con `remove_proc_entry` para liberar los recursos.
- **Función `uptime_show`**: define qué información mostrar al leer `/proc/uptime_mod`. Imprime:
  - El tiempo de carga del módulo (`start_time` en jiffies)
  - El tiempo actual (`jiffies`)
  - La diferencia (uptime) en jiffies
  - La diferencia convertida a segundos (`uptime_jiffies / HZ`)
- **Función `uptime_open`**: conecta la apertura del archivo `/proc/uptime_mod` con la función `uptime_show` usando `single_open`.
- **Estructura `proc_ops`**: define las operaciones sobre el archivo virtual, enlazando apertura, lectura, búsqueda y liberación.

En el espacio de usuario, el programa `lector_uptime.c` abre `/proc/uptime_mod` con `fopen` y lee el contenido con `fgets`, mostrándolo en la consola.
