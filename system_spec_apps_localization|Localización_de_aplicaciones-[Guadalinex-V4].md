 Traducciones y adaptaciones locales de aplicaciones 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: David Teyssiere
 * **Implicados**: 
 * **Dependencias**: [Selección de aplicaciones](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/system_spec_apps_selection|Selecci%C3%B3n_de_aplicaciones-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Documentación
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Traducción al español de las aplicaciones contenidas en la distribución base, dando prioridad a las más relevantes y usadas por los usuarios así como al escritorio gnome y determinados mensajes de error e informaciones que éste arroja.
Adaptación a los formatos de fecha, símbolos monetarios, etc....


--- 

 ¿Por qué? 
===

 Justificación 
====

Los usuarios pueden verse desorientados y consternados por no entender los menús, mensajes y diálogos que el sistema o algunas aplicaciones mantengan en inglés así como formatos monetarios, de fecha u hora, por lo que es necesaria la traducción y adaptación local para suplir esta posible carencia.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Juan está iniciando sesión y gnome arroja un error en su idioma indicando que tiene que liberar espacio en su "home".
 * Pepe está manejando una aplicación de modelado 3D y busca una opción por los menús que aun no conociendo bien este programa es capaz de encontrar de forma intuitiva al estar en su idioma.
 * Angélica está realizando un informe de economato de su empresa y necesita soporte para el símbolo del euro.


 Requisitos 
====

Idioma español y adaptaciones monetarias, etc al vigente en españa. El sistema tiene que estar configurado con estas características.
 Diseño 
====

Las traducciones se harán usando la herramienta de traducción dentro del [Launchpad](http:launchpad.net) de Ubuntu: Rosetta. Se dará prioridad a aquellas aplicaciones que se incluyan en la distribución base y, dentro de ésta, aquellas más usadas por los usuarios. También tendrán prioridad las traducciones que fueran necesarias de GNOME. Se considerarán los siguientes casos:
 * Aplicación contenida en la distribución base y en la distribución padre: se coordinarán los esfuerzos de traducción con el equipo de traducción indicado en Rosetta para ese producto. Se localizará el archivo ".po" que contiene/n la/s cadena/s a traducir y se traducirá/n.
 * Aplicación contenida en la distribución base pero no en la distribución padre: si la aplicación cumple con el estandar "gettext" se añadirá el producto a la herramienta de coordinación Launchpad y se creará un equipo de traducción para ese producto, se subirán los archivos ".po" a traducir y las plantillas. Si el programa no cumple gettext habrá que ponerse en contacto con el autor de dicha aplicación. Con esto se pretende que el autor facilite información sobre localización del léxico de su programa para poder llevar a cabo las tareas de traducción.
Muchas aplicaciones usan la configuración monetaria y de formatos de fecha y hora que tenga el sistema por lo que habrá que adaptarlo convenientemente. Para las que no actúen de esta forma habrá que hallar la manera de adaptarlas para que se comporten de esa manera por defecto al ser instaladas.






 Implementación 
====

*[Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]*

