 Sistema de generación no live 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: Carlos Parra Camargo
 * **Implicados**: 
 * **Dependencias**: [Sistema de generación](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/system_spec_generation_system%7CSistema_de_generaci%C3%B3n-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Sistema de generación
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Esta descripción pretende plasmar las subtareas alrededor del sistema de generación que generará las imágenes no live.

--- 

 ¿Por qué? 
===

 Justificación 
====

Es necesario diseñar la solución que generará las imágenes que contendrá el sistema no live. Dentro de esta imagen final, tendremos un conjunto de paquetes que conforman la base de Guadalinex más un sistema de instalación no live. El presente sistema de generación inicia la cadena de producción de Guadalinex.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * La comunidad necesita las imágenes de instalación del sistema no live.

 Requisitos 
====

 * Sistema sólido.
 * Generación automática.
 * Generación basada en un repositorio.
 * Sistema de tareas.
 * Notificación de errores.

 Diseño 
====

Partiendo de los requisitos mencionados, el sistema debe cumplirlos a rajatabla prestando especial atención a la tolerancia a errores y su notificación puesto que el sistema debe ser automático.

Teniendo en cuenta que el sistema final será automático, hay que hacer especial hincapié en una fuerte dependencia con el repositorio.

Una vez implementado el sistema el único punto que debería modificarse sería el listado de aplicaciones a incluir en la imagen, pero no el código fuente de este.

El sistema, basándose en el mencionado listado de paquetes, debe buscar los paquetes en el repositorio automáticamente y generar la imagen con la versión más actual y comprobando previamente que las dependencias están en orden.

 Implementación 
====

Existen dos sistemas cercanos al diseño expuesto que cumplen la misma función: debian-cd y debian-images-generator.

debian-cd
 * estable.
 * usado en debian y ubuntu (con sus propias modificaciones) durante varios años.
 * complejo (bash + perl).

debian-images-generator
 * pretende ser el sucesor de debian-cd.
 * da mejores tiempos de generación de imágenes.
 * sistema basado en python.

En ambos sistemas habría que hacer algunas modificaciones, siendo éstas más sencillas en debian-images-generator debido a la cercanía del equipo de desarrollo a este proyecto.

--- 

 Relación con el entorno 
===

 * La actualización del kernel, implica regenerar el sistema de arranque. (Tarea de repositorio)
 * Los cambios de los udebs mínimos necesarios pueden traducirse en generaciones erróneas.
 * Que no existan los paquetes necesarios en el repositorio puede paralizar una generación.
 * El sistema de generación live y el presente deben generar imágenes similares con un conjunto de paquetes común y una parte de instalación distinta en cada uno.

--- 

 Otros elementos a tener en cuenta 
===

 * Habrá que documentar el sistema mediante una "guia de generación".
 * Otras distros han de poder reutilizar el sistema.

--- 
