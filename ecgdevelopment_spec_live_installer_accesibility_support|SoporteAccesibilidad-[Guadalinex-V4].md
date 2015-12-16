Instalador Live: soporte de accesibilidad
=====

  * **Coordinación**: Gumersindo Coronel
  * **Responsable**: 
  * **Implicados**: 
  * **Dependencias**: [Instalador live](development_spec_live_installer|Instalador_Live [Guadalinex V4]), [Ayuda para desarrollo accesible](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/ecg:system_spec_accesibility_for_development%7CAyuda_para_desarrollo_accesible-%5BGuadalinex-V4%5D)
  * **Categoría[s]**: Instalador-Live, Live, Escritorio, Accesibilidad
  * **Estado**: Validado

---- 

¿Qué?
====

Descripción
===

Sistema para garantizar que se instalen los modos adecuados de accesibilidad y que se le aplique al nuevo usuario el nivel de accesibilidad, con sus configuraciones, que haya seleccionado para arrancar el CD live.

Por otro lado debe garantizarse unos mínimos niveles de accesibilidad en el propio instalador live.

---- 

¿Por qué?
====

Justificación
===

Dado que se piensa desarrollar un sistema de perfiles en función del nivel de accesibilidad requerido por el usuario, es necesario que el instalador lo tenga en cuenta para poder aplicarlo a los nuevos usuarios que cree y al arranque de la distro que instala.

Y el instalador debe poder ser usado por personas con dificultades sensoriales o motoras.

---- 

¿Cómo?
====

Casos de uso y requisitos
===

Suponiendo unos usuarios que cumplan estos perfiles (o similares):
  * María tiene parálisis cerebral por lo que le cuesta realizar movimientos precisos con el ratón o incluso dar a una sola tecla a la vez en el teclado.
  * Andrés tiene un alto grado de miopía y necesita tener unas fuentes de gran tamaño para poder leer los textos.
  * Pepe tiene una perdida de visión total pero desea probar y quizás instalar la Guadalinex. Su problema mayor reside en que no sabe cuando está el menú del arranque esperando para seleccionar su nivel de accesibilidad.

En estos casos el sistema de accesibilidad les debería haber dejado seleccionar un perfil o nivel adaptado a sus necesidades. Dicho //perfil// debe mantenerse en el sistema una vez se haya instalado.

Por otro lado, estos usuarios podrían encontrarse problemas al intentar utilizar el instalador live, o incluso oros casos como el siguiente: 
  * Paco ha estado probando Guadalinex y ha decidido instalarla en su equipo, pero necesita especificar la partición donde hacerlo, puesto que tiene una configuración particular del disco. El único problema que tiene es que no tiene ratón en ese momento, así que debería poder utilizar //todo// el instalador usando únicamente con el teclado.

Es necesario que todos estos usuarios tengan las mayores ayudas posibles de cara a realizar, por sí mismos, una instalación con éxito.

Requisitos para la accesibilidad en la interfaz
==

  * Debe soportar cambios de tipografía (en tipo y tamaño) por parte del sistema.
  * Debe soportar cambios de alto o bajo contraste mediante temas.
  * Debe estar descrita la interfaz, al menos los elementos con los que necesita interacturar el usuario, de forma que un lector de interfaces pueda describir, por voz, la misma (en Ubiquity no funciona correctamente; hay que tratar de solucionarlo).
  * Debe soportar distintas resoluciones de pantalla. Al menos las más estándares.
  * Debe poder navegarse por toda la interfaz sin necesidad de ratón.

Diseño
===

Esta tarea incluye dos partes bien diferenciadas:
  * Soporte para el sistema de accesibilidad creado para Guadalinex.
  * Soporte de accesibilidad en el propio instalador.

Soporte para el sistema de accesibilidad creado para Guadalinex
==

Consiste en detectar el perfil con el que se ha arrancado y aplicárselo al usuario que se crea durante la instalación. Además es necesario tener en cuenta que cierto perfiles necesitarán alguna configuración extra en el gestor de arranque de la distribución (Grub).

Los cambios que deba hacer el instalador en el gestor de arranque dependerá de los perfiles definidos en el [sistema de accesibilidad](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/ecg:system_spec_accesibility_system%7CSistema_de_accesibilidad-%5BGuadalinex-V4%5D), de los elementos que configuren y de las posibles opciones de arranque. Aunque, en principio, deberían minimizarse en la medida de lo posible.

Soporte de accesibilidad en el propio instalador
==

Simplemente hay que tener en cuenta las recomendaciones hechas en la [ayuda para desarrollo accesible](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/ecg:system_spec_accesibility_for_development%7CAyuda_para_desarrollo_accesible-%5BGuadalinex-V4%5D), para garantizar esos mínimos de accesibilidad requeridos.

Implementación
===

//[Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]//



Relación con el entorno
====

//[Describir cómo afecta esta tarea a otros elementos del sistema (kernel, otros paquetes, sistema de instalación), o cómo afecta esta tarea a otros elementos. Estén estos contenidos en especificaciones o no]//

//[Ejemplos (suponiendo que esta tarea es el Instalador Live):]//
  * Si el kernel no tiene soporte unionfs, el sistema live necesitará ser cambiado o integrarlo él mismo.
  * Si el instalador live detecta un modo de accesibilidad deberá instalarlo en el grub.

---- 

Otros elementos a tener en cuenta
====

* Analizar plugin de Orca para Ubiquity
* Colaboración con la ONCE para trabajar conjuntamente en tareas de accesibilidad

---- 