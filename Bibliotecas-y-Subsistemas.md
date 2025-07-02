Para desarrollar el módulo, hicimos uso de varias bibliotecas del kernel y subsistemas fundamentales:

- **<linux/module.h>** y **<linux/init.h>**: para definir funciones de inicialización (`module_init`) y finalización (`module_exit`), y describir la metadata del módulo (`MODULE_LICENSE`, `MODULE_AUTHOR`, etc.).
- **<linux/proc_fs.h>**: para crear y administrar la entrada virtual `/proc/uptime_mod`.
- **<linux/seq_file.h>**: para utilizar la API `seq_file`, que facilita la escritura secuencial y segura de información en archivos `/proc`.
- **<linux/jiffies.h>**: para acceder a la variable global `jiffies` (contador de ticks desde el arranque del sistema) y a la constante `HZ` que indica el número de ticks por segundo.
- **Subsystem: /proc**: permite la comunicación entre espacio de núcleo y espacio de usuario mediante archivos virtuales.
- **Subsystem: seq_file**: simplifica la lógica de impresión cuando se usan archivos `/proc`.

Además, implementamos un pequeño programa en C en espacio de usuario (`lector_uptime`) que interactúa con el módulo leyendo y mostrando el contenido de `/proc/uptime_mod`.