 Sistema de generación live 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: Juanje ojeda
 * **Implicados**: 
 * **Dependencias**: [system_spec_generation_system|Sistema de generación](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/system_spec_generation_system|Sistema_de_generación-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Instalador-Live, Live, Sistema de generación
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Programa, script o conjunto de ellos necesarios para poder generar la imagen iso de Guadalinex capaz de arrancar en modo live.

--- 

 ¿Por qué? 
===

 Justificación 
====

La versión live de Guadalinex es la que ha popularizado la distribución. Pero el sistema usado hasta ahora cumplía su cometido de forma limitada y era dificil de automatizar.

Por eso es necesario un rediseño de dicha infraestructura.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Generar Guadalinex live a partir de la versión estable del repositorio.
 * Generar isos diarias o semanales con los últimos cambios.
 * Alguien se crea una distribución derivada de Guadalinex y necesita generar el CD Live a partir de su propio repositorio y metapaquetes.

 Requisitos 
====

 * Que pueda ser interactivo.
 * Que pueda ser automatizable.
 * Que se genere a partir de un repositorio.
 * El repositorio a usar debe poder ser tanto local como remoto.
 * Que esté empaquetado.
 * Debe minimizar las dependencias del sistema de configuraciones externas al programa. Como por ejemplo, tener que instalar el tema del *usplash* que se usará en la distribución en el sistema de generación. O un *initramfs*, *kernel* o *busybox* específicos.

 Diseño 
====

La idea es que a partir de un repositorio y una herremienta tipo *debootstrap* o *cdebootstrap*, se instale un sistema base más los metapaquetes padres necesarios (con sus dependencias) en un entorno *chroot*.

A partir de ese entorno *chroot* debe generarse la imagen comprimida de la distribución y añadir todo lo necesario al sistema de arranque (isolinux) para que se configure la versión y configuraciones necesarias.

Se deben tener en cuenta elementos tales como:
 * Ficheros de comprobación de cada uno de los demás ficheros de la iso, para poder comprobar la integridad del medio durante el arranque.
 * Se deben controlar las versiones de las isos, con respecto a la versión del metapaquete padre más la fecha/hora.
 * Las versiones deben figurar tanto en la pantalla del arranque como en el nombre de la iso y sería deseable que en algún archivo *version*, en la raíz del CD.
 * Junto con los paquetes que instala el paquete padre de la distribución será necesario instalar, ya sea en el archivo comprimido o en otro que se superponga para simular la instalación, el instalador live y sus dependencias.


 Implementación 
====

*[Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]*
--- 

 Relación con el entorno 
===

 * Ha de ser fácil de llamar desde el [system_spec_generation_system|Sistema de Generación](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/system_spec_generation_system|Sistema_de_Generación-%5BGuadalinex-V4%5D), ya que la idea es que se pueda automatizar desde este último.

--- 

 Otros elementos a tener en cuenta 
===

 * Tener en cuenta el proyecto [[https:*forja.rediris.es/projects/gendist/|Gendist]], basado en antiguo sistema de generación, pero mucho más completo.

--- 
