 Facilidades no libres 
==

 * **Coordinación**: Gumersindo Coronel
 * **Responsable**: Juan Jesús Ojeda
 * **Implicados**: David Teyssiere
 * **Dependencias**: 
 * **Categoría[s]**: Escritorio, Paquetería
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

En este documento se intenta especificar el proceso a seguir para la instalación de paquetes y programas no libres en Guadalinex, como por ejemplo, el plugin de flash para Firefox.

--- 

 ¿Por qué? 
===

 Justificación 
====

Algunos programas de uso diario para muchos usuarios, como puede ser el plugin de flash para firefox, o los codecs para ver películas en DVD, no se pueden distribuir mediante el CD/DVD de Guadalinex v4.  Se hace necesario crear un sistema que permita instalarse estos programas a través de la red, para no incurrir en violaciones de licencias.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Pedro quiere ver una película que ha alquilado en DVD,  instala los programas necesarios fácilmente y la ve.
 * María visita páginas web con alto contenido en flash. Instala el soporte para flash en el sistema y ya puede visitar esas páginas.

 Requisitos 
====

 * Facilidad de uso a la hora de instalar nuevas funcionalidades no libres.
 * Interfaz gráfica de usuario. 
 * No debe violarse ninguna de las licencias de los programas no libres a instalar.

 Diseño 
====

Se extraerá del código de [automatix](http:www.getautomatix.com/ | ) la metodología de descarga, instalación y desinstalación y se crearán paquetes .deb que sólo contendrán estas funciones (postinstall, postrm). Estos paquetes servirán para incluirse en gnome-app-install con lo que se provee al usuario de una manera centralizada y fácil de usar.
Se considerará la posibilidad de crear un repositorio con este tipo de paquetes.


 Implementación 
====

*[Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]*


 Resultados del ECG 
===

Las conclusiones a las que se llegaron en este debate fueron:

 - Uso de Automatix para extraer las metodologías de descarga,instalación y desinstalación de las distintas "facilidades no-libres".
 - Integración de estas metodologías en paquetes .deb "tontos" y creación de un repositorio aparte con un nombre del que se pueda deducir la naturaleza de estas aplicaciones. Esto tiene el problema del mantenimiento de estos paquetes ya que la URL de descarga o el método de instalación de un programa puede cambiar.
 - Integración en gnome-app-install de este repositorio. El usuario puede seleccionar una pestaña de "Aplicaciones no-libres" y se mostrará a continuación el listado disponible, cuando se seleccione una de estas aplicaciones para su instalación se le mostrará una ventana con la licencia correspondiente a ser aceptada por el usuario.

Habrá que hacer un análisis de las licencias de cada producto para no incurrir en violaciones.

Se consideró también incluir en el instalador live una opción para seleccionar aquellas aplicaciones más necesarias y con licencia restrictiva como pueden ser el plugin de flash y codecs multimedia.
