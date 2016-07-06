 Mejora en la selección de actores (y en Hermes en general) 
==

 * **Coordinación**: Gumersindo Coronel
 * **Responsable**: Gumersindo Coronel
 * **Implicados**: 
 * **Dependencias**: [Internacionalización](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/Internacionalizaci%C3%B3n-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Escritorio
 * **Estado**: Validado

--- 

 ¿Qué? 
===
 Descripción 
====
Con esta especificación se pretende mejorar el funcionamiento de Hermes con dos líneas de trabajo:
 - Mejorar el mecanismo de selección del actor correcto cuando se detecta un nuevo dispositivo.
 - Añadir nuevas funcionalidades a Hermes como aplicación y como proyecto dentro de Guadalinex.

*Nota**: Un actor es una pieza software que se activa (muestra mensajes, instala paquetes, etc.) cuando se detecta algún dispositivo para el que es diseñado.--- 

 ¿Por qué? 
===
 Justificación 
====
El mecanismo de selección de actores que usa actualmente Hermes es limitado a la hora de seleccionar el actor óptimo a usar cuando se detecta un dispositivo.

Los dispositivos  para los que un actor debe lanzarse se describe en la implementación de dicho  actor, y se hace de la siguiente forma: 

Este actor es activado para los dispositivos cuya propiedad X1 tenga el valor Y1, la propiedad X2 el valor Y2, ..., y la propiedad Xn tenga el valor Yn."

De todos los actores en los que se cumplan todas sus condiciones se selecciona el que más condiciones tenga. 

Este sistema de selección es muy simple y robusto, pero poco flexible. No permite seleccionar actores para dispositivos cuya propiedad Xn esté comprendida, por ejemplo, en un rango o una lista.

Un añadido a este problema de simpleza, es una pauta que se ha venido observando en el funcionamiento de Hermes con algunos dispositivos: el número de mensajes mostrados para algunos  dispositivos es > 1, lo que en un principio puede despistar al usuario. Esto es debido a que la capa de abstracción de hardware (HAL) utilizada por Hermes entiende que para algunos dispositivos físicos (reales) existen varios  dispositivos lógicos. Por ejemplo, HAL detecta dos dispositivos al conectar un ratón: la controladora USB y el ratón en sí.

--- 


 ¿Cómo? 
===

 Casos de uso 
====
 * Un usuario doméstico de Guadalinex conecta su cámara digital en su equipo. El sistema debe mostrar un único mensaje informando de que se ha detectado y configurado su cámara digital.
 * Miguel conecta su tarjeta de televisión digital a su equipo a través del USB y éste muestra un único mensaje pidiéndole permiso  para instalarle los programmas necesarios para que la tarjeta funcione. Miguel acepta la instalación de los programas necesarios y tras un momento ya puede ver la televisión.
 * Rosa sabe programar en Python y quiere realizar un actor para Hermes que instale los paquetes necesarios para capturar video desde cualquier videocámara Sony. Sabe que las descripciones de las cámara para las que quiere desarrollar el actor contienen la palabra *handicap*. El sistema de descripción de actores de Hermes debe permitirle desarrollar un actor así.
 

 Requisitos 
====
 * Ser flexible en cuanto a la definición de actores. Es decir, se debe poder elegir para qué dispositivo se activa cierto actor con un sistema más flexible que el actual, el cual simplemente comprueba si el dispositivo detectado tiene ciertos valores para ciertas propiedades.
 * El nuevo sistema debe permitir activar un actor basándose en criterios tipo: "si la propiedad tal tiene el valor X o el valor Y".
 * Se debe mostrar un único mensaje por cada dispositivo detectado. Actualmente para algunos dispositivos USB se muestra más de un mensaje (por ejemplo, "Se ha detectado un  dispositivo USB" y "Ratón USB configurado" al insertar un ratón).

 Nuevas funcionalidades 
=====
 * Habilitar un mecanismo de envío de información sobre dispositivos desde los usuarios a algún lugar central de recogida de información (hardware _at_ guadalinex.org), con el objeto de obtener estadísticas de los dispositivos no soportados por Hermes. Con esto se podría conocer, por ejemplo, la necesidad de soportar en Hermes un dispositivo  que utiliza un número elevado de usuarios.
 * Añadir una pequeña aplicación de escritorio que permita detectar los dispositivos presentes en el sistema (los que no se enchufan en caliente) y que son susceptibles de ser configurados por Hermes. Por ejemplo, si un equipo tiene un dispositivo bluetooth integrado, a través de este sistema se podría instalar los paquetes necesarios para ser utilizados, como si de un bluetooth usb se tratara.
 * Desarrollar una pequeña aplicación de escritorio que permita al usuario ejecutar programas y scripts al insertar un dispositivo concreto.
 * Extraer la configuración de los paquetes a instalar, ubicada en el código de los actores, en ficheros de configuración separados. Con esto se permite crear distintos "sabores" de actores para, por ejemplo, instalar aplicaciones en entornos KDE, en otras distribuciones, etc., sin modificar el código de Hermes.

 Diseño 
====
Para llevar a cabo la selección de actores, se pueden utilizar distintos métodos. Aquí se presentan algunos que se podrían implementar por separado o a la vez. 

Hay que llegar a un término medio en cuanto a flexibilidad y complejidad del sistema final a implementar.

Para cumplir el segundo requisito, hay que modificar el sistema de selección de actores para que soporte ese tipo de criterios.

Para cumplir el tercero, habría que modificar el sistema de detección de eventos. Esta modificación es algo más compleja que la anterior; se basa en la creación de un árbol de dispositivos detectados, donde cada dispositivo físico creará una rama completa del árbol (varios dispositivos lógicos interpretados por HAL). Los actores se configurarán para activarse cuando se encuentre un camino concreto, especificado en forma de conjunto de dispositivos utilizando lo comentado en el segundo requisito.

 

<img src="/guadalinex-archive/guadalinex-v4/wiki/media//arbol.png" />

Lo marcado en gris contiene el conjunto de dispositivos lógicos que activan a un actor determinado.


 Implementación 
====



 Relación con el entorno 
===

--- 

 Otros elementos a tener en cuenta 
===



--- 
