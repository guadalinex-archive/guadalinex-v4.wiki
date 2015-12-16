 [Nombre del Spec] 
==

 * **Coordinación**: Persona que coordina el área al que pertenece esta especificación. Cparra (Sistemas) o Gcoronel (Desarrollo)
 * **Responsable**: Persona responsable de esta tarea.
 * **Implicados**: Desarrolladores, colaboradores y personas interesadas o que aporten al subproyecto.
 * **Dependencias**: Tareas o especificaciones de las que depende para realizarse o terminarse ésta.
 * **Categoría[s]**: Categoría o categorías a las que pertenece la tarea. Sirven para delimitar las áreas o ámbitos con los que está relacionada. Se pondrá una o más categorías de un grupo predefinido de ellas. En principio, la lista de las mismas es:
   * Instalador-Live
   * Instalador-NoLive
   * Live
   * Escritorio
   * Sistema base
   * Accesibilidad
   * Paquetería
   * Documentación
   * Sistema de generación
 * **Estado**: Estado en el que se encuentra el documento. Puede ser: 
   * Borrador
   * Pendiente de ECG (Encuentro de Colaboradores de Guadalinex)
   * En revisión
   * Pendiente de validación
   * Validado

--- 

 ¿Qué? 
===

 Descripción 
====

*[Una breve descripción de la tarea a cubrir con esta especificación.]*
--- 

 ¿Por qué? 
===

 Justificación 
====

*[Explicar brevemente las razones que llevan a necesitar esta tarea o funcionalidad. ¿Por qué es necesario lo que se define en esta especificación?]*


 ¿Cómo? 
===

 Casos de uso 
====

*[Una lista de los casos de uso más representativos para esta tarea. La lista debería ser lo más exhaustiva posible y cubrir todos los posibles casos.]*
*[Ejemplos:]* * Pepe necesita escribir un documento y mandarselo por correo a su primo que vive lejos.
 * Ana necesita crearse un Curriculum y mandarlo por correo a una agencia de trabajo.
 * María es traductora y necesita traducir, al *finés*, un documento que le han mandado en formato *.doc*.

 Requisitos 
====

*[Aquí deberá existir un listado con lo que debe hacer el objeto de la especificación a grandes rasgos]*
 Diseño 
====

*[Aquí se hará un análisis de los elementos anteriores y sobre todo de los casos de uso, para definir las especificaciones de la tarea.]*

 Implementación 
====

*[Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]*


 Relación con el entorno 
===

*[Describir cómo afecta esta tarea a otros elementos del sistema (kernel, otros paquetes, sistema de instalación), o cómo afecta esta tarea a otros elementos. Estén estos contenidos en especificaciones o no]*
*[Ejemplos (suponiendo que esta tarea es el Instalador Live):]* * Si el kernel no tiene soporte unionfs, el sistema live necesitará ser cambiado o integrarlo él mismo.
 * Si el instalador live detecta un modo de accesibilidad deberá instalarlo en el grub.

--- 

 Otros elementos a tener en cuenta 
===

*[Comentar temas que tengan relación con el proyecto, pero que no entren en otro apartado. Puede ser desde información referida a la tarea, proyectos relacionados, elementos que hay que tener presentes durante el desarrrollo, etc]*
*[Ejemplos:]* * Hay una implementación de esta característica en el proyecto X.
 * En el wiki Y existen bastantes referencias al problema que se trata en el diseño.
 * Es importante para Educación el chipset XXXX de ati.

--- 
