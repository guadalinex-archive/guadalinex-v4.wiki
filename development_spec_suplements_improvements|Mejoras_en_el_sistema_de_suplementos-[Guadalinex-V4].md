 Mejora en el sistema de Suplementos 
==

 * **Coordinación**: Gumersindo Coronel
 * **Responsable**: Gumersindo Coronel
 * **Implicados**: 
 * **Dependencias**: 
 * **Categoría[s]**: Escritorio, Paquetería
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====
En esta especificación técnica se pretende mejorar el sistema de suplementos, tanto en su proceso de configuración/generación como en el sistema de instalación de suplementos en sí, para hacer que la generación e instalación de suplementos sean lo más robustas posible.

--- 

 ¿Por qué? 
===

 Justificación 
====

El sistema actual de suplementos permite crear suplementos inconsistentes, es decir, suplementos cuyos paquetes pueden no estar preparados para instalarse sobre Guadalinex v3, en lo referente a dependencias entre ellos. Esto provoca que si no se tiene cuidado  a la hora de generar el suplemento, éste puede quedar en un estado en el que su instalación no es posible.

--- 

 ¿Cómo? 
===

 Casos de uso 
====
 * Manuel es un usuario de Guadalinex v4 que desea instalar un suplemento con juegos para esta distribución. Inserta el CD/DVD con el suplemento y el sistema le pide permiso para instalarlo. Tras aceptar lo que el sistema propone, el suplemento queda instalado y utilizable.
 * Movido por una curiosidad insaciable Abdón ha instalado múltiples paquetes en su portátil sobre Guadalinex V4; cae en sus manos un DVD con suplementos que se apresta a instalar en un momento en que su ordenador carece de conexión a Internet. El instalador detecta que se requieren paquetes adicionales a los instalados y a los incluidos en el DVD, comprueba que no se dispone de conexión al repositorio de Guadalinex configurado y presenta un mensaje inidicando la imposibilidad de instalar en las condiciones actuales".
 * Alejandra es una usuario de Guadalinex v4 sin conexión a la red. Dispone de la instalación estándar de Guadalinex v4 y desea instalar un suplemento con herramientas de desarrollo. Realiza los mismos pasos que Manuel y el suplemento queda instalado, sin  necesidad de descargarse ningún paquete a través de la red (de la que no dispone).
 * Pedro desea crear un suplemento para incluir el escritorio KDE en Guadalinex v4. Utiliza las herramientas para crear el suplemento. Dichas herramientas de advierten de algunas dependencias no cumplidas en el conjunto de paquetes que ha seleccionado. Pedro incluye los paquetes que faltan y genera un CD/DVD listo para ser instalado como suplemento sobre una Guadalinex v4 base.

 Requisitos 
====
 * Mejorar la interfaz con el usuario. Actualmente se le muestra la usuario un mensaje a través de Hermes (que es el que detecta el suplemento) cuya duración en pantalla es pequeña,  con lo que se puede hacer difícil el instalar el suplemento (si al usuario no le da tiempo a aprobar la instalación del suplemento tiene que sacar y meter otra vez el  CD/DVD con el  suplemento). Esta interfaz se debe mejorar, utilizando para confirmar la instalación un diálogo algo más persistente, por ejemplo.
 * Añadir al sistema generación de suplementos un subsistema de chequeo de dependencias de los paquetes incluidos en el suplemento.
 * Los CD/DVD de suplementos podrán contener uno o más suplementos que se podrán instalar conjunta o independientemente.
 * Incluir un mecanismo para la desinstalación de suplementos, siempre que esta sea posible.
 * Habilitar algún sistema que permita realizar alguna tarea antes de instalar el suplemento. A través de este sistema se podrá dotar al suplemento de la capacidad de ejecutar tareas arbitrarias antes de ser instalado.
 * Contemplar la posibilidad de indicar antidependencias entre suplementos, al igual que en el uso de paquetes debian (analizar "apt-get autoremove").
 * Solucionar algunos problemas de la actual versión del generador de suplemento a la hora de crear un suplemento.

 Diseño 
====

Este desarrollo se descompone en dos tareas: mejoras en el generador de suplementos y mejoras en el instalador de suplementos.

 Generador de suplementos 
=====
El generador de suplementos constará de una nueva capa para comprobar problemas de integridad de los paquetes que forman parte del suplemento. Esta capa debe ir integrada en el componente *sdg_build* y se encargará de probar que el suplemento se pueda instalar en una Guadalinex v4.


 Instalador de suplementos 
=====
El diseño de esta parte es bastante simple. Bastaría con hacer que en el actor de Hermes creado para la detección de suplementos en vez de mostrarse un mensaje utilizando el sistema de notificación del sistema, se mostrara una ventana con un diálogo que permita decidir al usuario si el suplemento se instala o no.

Para disponer de un mecanismo de ejecución de tareas previas a la instalación del suplemento en sí se ejecutará desde el programa de instalación del suplemento un script (un *hook*) contenido en el medio en el que se encuentra el suplemento (o dentro del metapaquete que lo representa). Con este sencillo sistema se permite ejecutar cualquier tarea antes de instalar el suplemento.

 Implementación 
====

**[Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]**
--- 


 Relación con el entorno 
===
El proceso de instalación de un suplemento hace uso de Hermes para detectar el CD/DVD en el que se encuentra el suplemento en sí. Más concretamente, crea un nuevo actor para Hermes que se encarga de la tarea de instalación. Es por ello que hay que tener en cuenta los cambios que se realizarán en éste, en especial [Internacionalización](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/Internacionalización-%5BGuadalinex-V6%5D) y [Mejora selección de actores.](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/development_spec_actor_select-%5BGuadalinex-V4%5D)

--- 

 Otros elementos a tener en cuenta 
===

Contemplar la posibilidad de desarrollar la parte de instalación de suplementos sin utilizar Hermes. Puede ser útil proveer una herramienta independiente, habría que estudiarlo detenidamente.

Personal de la ONCE nos ha comentado la conveniencia de que los suplementos destinados a personas ciegas para posibilitar que instalen software de accesibilidad en un equipo que no lo tiene habilitado, deberían poder reproducir locuciones pregrabadas para identificarse y proveer un cierto grado de accesibilidad "provisional".

El generador de suplementos debería producir un metapaquete o metapaquetes para que la instalación pudiera hacerse vía web con xapi o similar.

Sería interesante disponer de un repositorio de suplementos, de carácter no oficial, donde los distintos desarrolladores de suplementos publicaran su trabajo (por ejemplo, a través de una sección más de la [forja](http:forja.guadalinex.org ). En este repositorio los usuarios de Guadalinex tendrían un canal por el que informarse de los suplementos que se están desarrollando para su distribución y hacerse con ellos.

