 Instalador en Red 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: Juanje Ojeda
 * **Implicados**: 
 * **Dependencias**: [Instalador live](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/development_spec_live_instaler_%7C_Instalador_Live-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Instalador-Live, Live
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

El instalador en red es un *frontend* del [instalador live](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/development_spec_live_instaler_%7C_Instalador_Live-%5BGuadalinex-V4%5D) para instalar Guadalinex de forma masiva a través de la red.

--- 

 ¿Por qué? 
===

 Justificación 
====

Cada vez son más las distribuciones que se basan en Guadalinex y muchas de éstas necesitan instalarse en parques informáticos de muchos equipos; llegando a veces a los cientos o miles de equipos.

Para estos casos, la instalación individual de equipos es totalmente inviable y es preciso disponer de un sistema de instalación masiva.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Andrés es profesor de informática de un colegio y quiere instalar guadalinex en su aula para que los niños puedan usarlo.
 * Laura es la directora de un centro escolar que quiere habilitar varias aulas con ordenadores con conectividad a internet y programas ofimáticos.
 * Jorge es el encargado de mantener las salas de ordenadores de una facultad y necesita un sistema rápido de clonar equipos con Linux para clases específicas de un cuatrimestre.

 Requisitos 
====

 * Debe usar el *backend* del [instalador live](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/development_spec_live_instaler_%7C_Instalador_Live-%5BGuadalinex-V4%5D).
 * La instalación debe ser automática y desatendida.
 * Debe poder arrancarse el instalador desde un CD o vía PXE en los clientes.
 * Debe obtener la imagen a clonar de un equipo que haga de servidor.
 * Debe poderse especificar parametros tales como:
   * Nombre del usuario
   * Nombre del equipo
   * Dos modos de particionado. En ambos casos se usará el esquema de tres particiones: 1='/', 2='/home', 3='swap':
     - Usar todo el disco. 
     - Redimensionar usando el espacio libre. 
 
   * IP del servidor

 Diseño 
====

Esta tarea no implica demasiados cambios respecto a los desarrollos anteriores, simplemente añadir soporte de arranque de PXE y adaptarlo a los cambios que se hagan en el nuevo sistema e instalador live.


 Implementación 
====

*[Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]*


 Relación con el entorno 
===

 * Cualquier cambio que se haga al *backend* del [instalador live](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/development_spec_live_instaler_%7C_Instalador_Live-%5BGuadalinex-V4%5D) afectará al instalador en red, por lo que habrá que tener mucho cuidado con esto.

--- 

 Otros elementos a tener en cuenta 
===

 * Sistemas de arranque por red tipo [PXE](http:en.wikipedia.org/wiki/Preboot_Execution_Environment).
 * Proyecto [Etherboot](http:www.etherboot.org) para arranque por red desde disquetes.


--- 
