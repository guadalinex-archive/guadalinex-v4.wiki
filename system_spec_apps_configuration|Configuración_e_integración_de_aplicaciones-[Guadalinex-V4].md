 Configuración e integración de aplicaciones 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: 
 * **Implicados**: 
 * **Dependencias**: [Accesibilidad (recomendaciones generales)](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/system_spec_accesibility|Accesibilidad_%28recomendaciones_generales%29-%5BGuadalinex-V4%5D), [Selección de aplicaciones](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/system_spec_apps_selection%7CSelecci%C3%B3n_de_aplicaciones-%5BGuadalinex-V4%5D) 
 * **Categoría[s]**: Escritorio, Paquetería
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Adaptación de aplicaciones para que se instalen con determinadas configuraciones por defecto. Integración de la aplicación con el medio.

--- 

 ¿Por qué? 
===

 Justificación 
====

En múltiples ocasiones es preferible que las aplicaciones tengan un comportamiento por defecto que se ajusten a ciertas necesidades del sistema o de los usuarios. 
Siempre que la tecnología lo permita, es preferible dar hecho el trabajo de configuración e integración al usuario para que éste se centre en el uso y disfrute del sistema final.

--- 

 ¿Cómo? 
===

 Requisitos 
====

 * Configurar la imagen corporativa de la distribución:
   * Imagen de arranque del CD/DVD (isolinux).
   * Imagen de arranque de la distribución instalada (grub).
   * Imagen de inicio del sistema (usplash).
   * Apariencia del administrador de sesiones (gdm).
   * Imagen de inicio del escritorio (splash de GNOME).
   * Tema de escritorio.
   * Fondo de escritorio.
   * Página de inicio del navegador(www.guadalinex.org o la que proceda).  

 * Personalización del sistema:
   * Nombre de la distribución en el fichero ""/etc/lsb-release"".
   * Nombre de la distribución en el gestor de arranque (grub).
   * Cualquier otra modificación  de archivos de configuración del sistema que no afecten a las funcionalidades.
 * Comportamiento del sistema. Se debe modificar las configuraciones oportunas en el sistema para añadir mejoras en cuanto a funcionalidades, usabilidad, accesibilidad, etc.

 * Integración del sistema:
   * Cualquier aplicación tiene dependencias; es necesario comprobar que se cumplen y que la interacción entre ellas es correcta.
 
 Diseño 
====
Toda configuración se realizará de la forma más limpia posible, utilizando siempre que se pueda los sistemas de configuración presentes en un entorno GNOME/Ubuntu, tales como gconf, debconf y ficheros de configuración concretos.

 Implementación 
====

--- 

 Relación con el entorno 
===

 * debconf - medio para configurar paquetes debian.
 * gconf - medio para configurar aplicaciones gnome.
 * ficheros de configuración específicos de cada aplicación.

--- 
