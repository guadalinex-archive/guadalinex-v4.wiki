 Instalador Live: Particionador 
==

 * **Coordinación**: Gumersindo Coronel
 * **Responsable**: Juanje Ojeda
 * **Implicados**: 
 * **Dependencias**: 
 * **Categoría[s]**: Instalador-Live, Live, Escritorio, Accesibilidad
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Sistema de particionado sencillo, que permita a los usuarios menos expertos instalar Guadalinex sin mucha dificultad.

--- 

 ¿Por qué? 
===

 Justificación 
====

El particionado es la parte más crítica del instalador ya que puede destruir datos del usuario e incluso puede llegar a dejar inservible su disco. A esto hay que añadir que los usuarios normales no suelen tener conocimientos sobre qué es una partición o cómo se particiona.

Por esta razón es necesario analizar los sistemas existentes y buscar la manera de que cumplan los requisitos de nuestros usuarios.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Ana tiene un Windows instalado en su ordenador y quiere instalar Guadalinex. Pero ella no sabe, no quiere saber nada sobre particiones ni *cosas raras de esas*. El windows de Ana está instalado en una única particion, que ocupa todo el disco.
 * Pedro es usuario de Windows, pero un amigo le instaló una vez una Guadalinex, que no ha usado mucho, reduciendo la partición de Windows. Ahora quiere actualizar la Guadalinex y empezar a darle uso.
 * María tiene una tienda de informática y quiere vender equipos preinstalados con Guadalinex, así que va a instalarlos en los discos nuevos y vacíos que traen esos equipos.
 * Paco es un usuario avanzado de linux y tiene varias distribuciones instaladas en sus diversos discos. Ha probado Guadalinex y ha decidido probar dos cosas:
   * Instalarla en su segundo disco, usando el espacio que le queda sin particionar.
   * Borrar alguna partición y hacerle un hueco, a mano, a la nueva Guadalinex, en el primer disco.
 *Anselmo es un usuario avanzado como Paco, pero muy despistado. Quiere instalar Guadalinex en una de las múltiples particiones de alguno de los discos de su ordenador, pero al llegar a la selección de particiones no recuerda cual y tiene que abortar, arrancar algún sistema operativo, ojear las particiones, tomar nota en un papel y volver a la instalación. Quiere poder ojear las particiones sin abandonar la instalación.

 Requisitos 
====

 * Debe ser lo más simple posible.
 * Debe tener alguna opción avanzada para editar manualmente las particiones.
 * Las opciones automáticas deben contemplar los siguientes casos:
   * Reducir una partición, si no queda hueco sin particionar, para crear hueco a Guadalinex. 
   * Usar el espacio libre sin particionar, si el espacio es lo suficientemente grande para instalar en él.
   * Usar todo el disco y particionarlo de la manera más óptima para el nuevo sistema.
   * Reutilizar las particiones de un linux anterior.
 * En el sistema debe primar la seguridad e integridad de los datos anteriores frente a nuevas funcionalidades.
 * Se debe avisar al usuario cuando no se pueda realizar alguna tarea o ésta falle.
 * Se debe informar al usuario del estado actual de los discos y el estado posterior, antes de que éste pueda aceptar y se realicen las tareas pertinentes.
 * Debe contemplar los casos de uso de particionado del instalador de la v3

 Diseño 
====

Como primera fase del diseño deberá analizarse el actual sistema del *Ubiquity* y contrastarlo con los requisitos arriba descritos.

Se intentará siempre buscar la mejor manera de adaptar el sistema de particionado ya existente o reutilizar el desarrollo hecho para la Guadalinex v3, antes de plantear nuevos desarrollos.


 Implementación 
====

* [Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]*


 Relación con el entorno 
===

* [Describir cómo afecta esta tarea a otros elementos del sistema (kernel, otros paquetes, sistema de instalación), o cómo afecta esta tarea a otros elementos. Estén estos contenidos en especificaciones o no]*
* [Ejemplos (suponiendo que esta tarea es el Instalador Live):]* * Si el kernel no tiene soporte unionfs, el sistema live necesitará ser cambiado o integrarlo él mismo.
 * Si el instalador live detecta un modo de accesibilidad deberá instalarlo en el grub.

--- 


 Otros elementos a tener en cuenta 
===

En caso de particionado manual o de tener que confirmar ai se borra o formatea una partición, a las personas sin experiencia o poco previsoras les entra la duda de si será esa partición la que quieren usar o borrar u otra; es fácil salir de esa duda ojeando la partición, por lo que sería muy conveniente disponer en determinados momentos de la instalación de una opción que montase y visualizase sistemas de ficheros. No tiene que estar siempre presente, pero debe poder retroceder hasta ella en caso de necesidad, sin tener que abortar la instalación y re-arrancar el equipo.

--- 
