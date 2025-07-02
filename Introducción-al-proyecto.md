# ¿Qué es un módulo de kernel?
<div style="text-align: justify;">
Definición: 

Un **módulo del kernel** es un fragmento de código que se puede cargar o descargar dinámicamente en el núcleo de Linux sin necesidad de reiniciar el sistema ni recompilar todo el kernel. Estos módulos amplían la funcionalidad del sistema operativo, por ejemplo, para añadir soporte a nuevos dispositivos, implementar sistemas de archivos o exponer información interna del sistema.

Módulo del Proyecto 

En el contexto de este proyecto, el módulo apunta a una funcionalidad de tipo **"informativa"**: al ser cargado, crea un archivo virtual en `/proc/uptime_mod` que el usuario puede leer para conocer el tiempo de actividad del sistema desde que el módulo fue insertado.  
El módulo calcula y muestra dos datos:
- **El uptime en segundos** (calculado usando `jiffies` y `HZ`)
- **El uptime en jiffies** (dato crudo del kernel)

Este módulo se apoya en la infraestructura del sistema de archivos `/proc`, diseñado específicamente para exponer información del núcleo al espacio de usuario.

---
