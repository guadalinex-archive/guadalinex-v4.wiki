 Sistema para el DVD de extras 
==

 * **Coordinación**: Gumersindo Coronel
 * **Responsable**: Juan Jesús Ojeda
 * **Implicados**: 
 * **Dependencias**: [Instalador Live](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/development_spec_live_instaler_|_Instalador_Live-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Paquetería, Instalador-Live
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Esta especificación trata de describir cómo será el sistema utilizado para instalación de contenido extra a través de un DVD Live instalable.

--- 

 ¿Por qué? 
===

 Justificación 
====

A la hora de instalar Guadalinex v4 es posible que al usuario le interese instalar algunos programas que no se encuentren en la distribución base. Es por ello que se hace necesario crear algún mecanismo para que el usuario que lo desee pueda seleccionar más componentes a instalar (entendiendo por componente un conjunto de paquetes).

--- 

 ¿Cómo? 
===

 Casos de uso 
====
 * Juan desea instalar Guadalinex v4. Es desarrollador, por lo que le interesa instalar también una serie de aplicaciones que no se encuentran por defecto en la instalación de Guadalinex v4. Decide utilizar el DVD con contenidos extra para seleccionar un componente que se encarga de instalarle todo lo necesario para desarrollar aplicaciones.
 * Joselito quiere instalar Guadalinex v4 para jugar, por  lo que decide utilizar el DVD de extras para realizar la instalación, seleccionando un componente encargado de instalar juegos adicionales a su Guadalinex.
 * Jerjes acaba de instalar Guadalinex V4 para probarlo, pero sólo ha hecho la instalación básica; al cabo de unos días, cautivado por las bondades manifiestas del sistema, decide instalar el suplemento de multimedia. Introduce de nuevo el DVD y selecciona el suplemento que desea.

 Requisitos 
====

 * Debe existir un listado de componentes entre los cuales el usuario puede elegir los que instalar. Se entiende por componente un conjunto de aplicaciones para un ámbito específico (como por ejemplo, desarrollo, juegos, diseño, etc.).
 * La selección e instalación de estos paquetes debe realizarse tras la instalación del sistema, es decir, como última etapa del instalador Live.
 * Este contenido extra debe materializarse en forma de paquetes .deb en el DVD, para dejar abierta la posibilidad de instalarlos en un sistema Guadalinex v4 instalado previamente (a modo, por ejemplo, de suplemento).

 Diseño 
====
El sistema que se debe utilizar para instalar el contenido extra debe ser en la medida de lo posible el sistema de suplementos de Guadalinex v4. Utilizando este sistema podemos ver el DVD Live con extras como un DVD de suplementos al que se le ha añadido la capacidad de instalarse. Este DVD permitirá instalar Guadalinex v4 y una vez instalado permitirá instalar los suplementos (contenido extra) presente en el DVD.

Con esto en mente, tenemos que decidir entre dos alternativas, siendo la primera la que en última instancia se utilizará si la otra no es posible, o su desarrollo es costoso:

 - Lanzar, tras la instalación, la aplicación  encargada de instalar lo suplementos.
 - Integrar el instalador de suplementos como último paso de la instalación Live.

El primer punto tiene como ventaja que su implementación no es muy compleja, ya que bastaría con lanzar dicha aplicación con el entorno apropiado (un chroot del nuevo sistema). Como desventaja principal, este sistema rompe la armonía del instalador live, ya que una vez finalizado éste se lanzaría como una aplicación independiente.

El segundo punto presenta todas las ventajas de una solución integrada, es decir, el instalador de suplementos formaría parte del instalador Live. Como principal inconveniente, este sistema requiere de un estudio previo para acotar la posibilidad de integración de dicho instalador con el Live.

 Implementación 
====

*Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.*
--- 

 Relación con el entorno 
===
Esta especificación depende del [instalador Live](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/development_spec_live_instaler_|_instalador_Live-%5BGuadalinex-V4%5D). De hecho se puede considerar como una modificación a éste.

--- 

 Otros elementos a tener en cuenta 
===
Para afrontar la tarea de integración del instalador de suplemento en el instalador Live, hay que estudiar a fondo el código de la apliación en la que el primero  se basa: [gnome-app-install](http:packages.ubuntulinux.org/edgy/gnome/gnome-app-install)

