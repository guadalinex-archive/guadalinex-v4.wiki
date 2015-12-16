 Instalador Live 
==

 * **Coordinación**: Gumersindo Coronel
 * **Responsable**: Juanje Ojeda
 * **Implicados**: 
 * **Dependencias**: [Ayuda para desarrollo accesible](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/system_spec_accesibility_for_development|Ayuda_para_desarrollo_accesible-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Instalador-Live, Live, Escritorio, Sistema base, Accesibilidad

--- 

 ¿Qué? 
===

 Descripción 
====

Una de las principales tareas en el *Instalador Live* como conjunto es la integración de los cambios hechos en Ubuntu para su *Ubiquity* y las mejoras propuestas desde el concurso.

Algunas de estas partes o mejoras se han separado en *subtareas*, pero aquí se tratará esta integración a nivel general.

--- 

 ¿Por qué? 
===

 Justificación 
====

El *Ubiquity* de Ubuntu ha mejorado mucho la integración del antiguo *Ubuntu Express* de Guadalinex v3 con respecto al sistema de paquetería y a elementos que se usan en el *debian installer*. Es muy interesante aprovechar todas estas mejoras.


Además, se han detectado algunas carencias o nuevas necesidades que es necesario cumplir en esta nueva versión de Guadalinex.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Manuel prueba Guadalinex live y decide que le gustaría tenerlo instalado.

 Requisitos 
====

 * Debe cumplir unos mínimos de usabilidad y accesibilidad.
 * Debe dejar un sistema instalado como si se hubiera hecho desde los paquetes.
 * De forma predeterminada, preguntará lo mínimo necesario para instalar.
 * Deberá poderse configurar *algunas* opciones más, en un modo avanzado.
 * Debe coordinarse con el orden de instalación del instalador no live.


 Diseño 
====

*[Aquí se hará un análisis de los elementos anteriores y sobre todo de los casos de uso, para definir las especificaciones de la tarea.]*

 Implementación 
====

*[Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]*
--- 

 Relación con el entorno 
===

*[Describir cómo afecta esta tarea a otros elementos del sistema (kernel, otros paquetes, sistema de instalación), o cómo afecta esta tarea a otros elementos. Estén estos contenidos en especificaciones o no]*
*[Ejemplos (suponiendo que esta tarea es el Instalador Live):]* * Si el kernel no tiene soporte unionfs, el sistema live necesitará ser cambiado o integrarlo él mismo.
 * Si el instalador live detecta un modo de accesibilidad deberá instalarlo en el grub.

--- 

 Otros elementos a tener en cuenta 
===

 * Importantísimo tener en cuenta el desarrollo hecho por Ubuntu sobre el antiguo *Ubuntu Express*, al que han llamado *Ubiquity*.

--- 
