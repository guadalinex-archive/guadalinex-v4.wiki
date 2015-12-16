 Instalador Live: Configuración de la red 
==

 * **Coordinación**: Gumersindo Coronel
 * **Responsable**: 
 * **Implicados**: 
 * **Dependencias**: 
 * **Categoría[s]**: Instalador-Live, Live, Escritorio, Accesibilidad
 * **Estado**: Descartado

--- 

NOTA: ** Este apartado queda fuera de las especificaciones para el instalador live**. No hay que configurar la red desde este instalador.

 ¿Qué? 
===

 Descripción 
====

En versiones anteriores del instalador live de Guadalinex se detectaba la configuración de la red del sistema live arrancado. Y ésta se aplicaba al nuevo sistema instalado.

Ahora se quiere que el usuario tenga la posibilidad de configurar su dispositivo de red (ethernet, wifi, modem, etc).

--- 

 ¿Por qué? 
===

 Justificación 
====

Aunque la mayoría de las redes caseras se configuran de manera automática (ADSL/Cable con dhcp) hay casos en los que la configuración puede no ser tan inmediata. Por esta razón y con la intención de facilitar la configuración a un mayor número de usuarios, se quiere integrar la configuración de la red en el instalador live. 

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Jorge tiene un portátil con una tarjeta wifi y quiere que se conecte a su router, que tiene clave WEP, con Guadalinex.
 * Ana trabaja en una empresa que tiene IPs asignadas a cada equipo, pero no da servicios de IP dinámica (dhcp) a los portátiles, sino que los asigna el administrador y tiene que configurarlos el dueño del portátil. Ana tiene una IP asignada para su nuevo portátil y quiere poder especificarla a la hora de instalar su Guadalinex.
 * Paco vive en un área donde no hay cobertura de ADSL o de Cable, así que se conecta mediante el clásico módem de 56K, por lo que tiene que indicar los datos de la conexión, para poder conectarse.
 * María tiene un portátil con módem, ethernet y wireless, pero sólo quiere configurar las conexiones ethernet y wireless. Aunque desea que la conexión de cable (la ethernet) sea la predeterminada. 

 Requisitos 
====

 * Debe poder configurar dispositivos del tipo:
   * Ethernet
   * Wireless
   * Modem
 * Debe ser lo más simple y sencillo posible
 * Es deseable una opción avanzada para especificar parámetros especiales.
 * Recomendable que esté lo más integrado posible con el instalador.
 * De haberse configurado varios dispositivos, debería poderse especificar cuáles se arrancarán siempre y cuáles cuando el usuario lo desee. ''Nota: ¿tendría sentido esto con el Gnomo Network Manager?''

 Diseño 
====

Existen dos posibles enfoques de esta parte del instalador:
 * Lanzar alguna utilidad existente para configuración de la red.
 * Integrar, ya sea como *backend* o empotrándola, alguna aplicación de configuración de la red.

Cada una tiene sus partes buenas y sus partes malas.

 Lanzar alguna utilidad existente para configuración de la red 
=====

Esta primera opción simplifica el desarrollo y permite aprovechar cualquier mejora en el programa principal, sin necesidad de tocar código.

La parte mala de esta solución es de cara a la usabilidad y experiencia del usuario. A esto hay que añadir que puede que no sea totalmente inmediata su implementación, debido a que los programas a usar no suelen contemplar la posibilidad de configurar un sistema distinto aquel en el que se están arrancando, mientras que la instalación live se realiza en un sistema aparte, en un entorno *chroot*.

En cualquier caso debería desarrollar un mínimo de interfaz dentro del instalador, ya que ha de detectarse que dispositivos de red existen y decidir que programas de configuración se deberán lanzar. Seguramente no se usaría la misma aplicación para todos los tipos de dispositivo. Salvo que se considere que las *Gnome-system-tools* configuran todos los dispositivos que se necesita configurar y se decida usar esta herramienta (o similar).

 Integrar, ya sea como "backend" o empotrándola, alguna aplicación de configuración de la red 
=====

Esta otra solución implica más trabajo de desarrollo, pero aumentaría considerablemente la sensación de que se sigue estando en el instalador y no sería tan intrusivo como el método anterior, de cara al usuario.

La manera ideal de implementar esta solución pasa por crear una interfaz gráfica dentro del instalador que se corresponda con lo que necesitamos pasarle al otro programa y usar, bien el programa en sí mismo, bien sus librerías, como *backend* de esa parte del instalador.

El poder hacerlo de esta manera dependerá en gran medida de la aplicación o aplicaciones que se elijan para configurar los distintos dispositivos y de la forma y lenguaje con los que hayan sido creados.


 Implementación 
====

*[Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]*


 Relación con el entorno 
===

*[Describir cómo afecta esta tarea a otros elementos del sistema (kernel, otros paquetes, sistema de instalación), o cómo afecta esta tarea a otros elementos. Estén estos contenidos en especificaciones o no]*

--- 

 Otros elementos a tener en cuenta 
===

 * Interesante mirar proyectos de configuración de elementos de red como las *Gnome-System-Tools*, *gnome-ppp*, *etherconf*, etc.

--- 

 Resultados del ECG 
===

Se ha planteado que es probable que no tenga mucho sentido preguntar al usuario la configuración de la red dentro del instalador por varios motivos:
 * Cuando un usuario arranca el CD live, una de las primeras cosas que prueba es la red y si no funciona, intentará configurarla.
 * Las herramientas de configuración de la red disponible en el escritorio, serán siempre más y mejores que las que podamos crear o integrar en el instalador.
 * Si se quedara algún dispositivo de red sin configurar (por no tener red el usuario en el momento de la instalación), siempre podría configurarla muy fácilmente con las herramientas de las que provee Gnome.
