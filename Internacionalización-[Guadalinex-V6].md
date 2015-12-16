 Internacionalización de Hermes 
==

 * **Coordinación**: Gcoronel
 * **Responsable**: Gcoronel
 * **Implicados**: 
 * **Dependencias**: 
 * **Categoría**: Escritorio
 * **Estado**: Pendiente de validación

--- 

 ¿Qué? 
===

 Descripción 
====
Se debe hacer Hermes fácilmente internacionalizable, para que cualquiera pueda traducirlo a su propio idioma. El idioma por defecto será el inglés.

--- 

 ¿Por qué? 
===

 Justificación 
====
Se pretende que Hermes sea incluido en otras distribuciones, como por ejemplo, Edgy + 1. Este objetivo no se puede realizar si Hermes no se puede traducir fácilmente a distintos idiomas. 

--- 

 ¿Cómo? 
===

 Casos de uso 
====
 * Art Spiegelman es desarrollador de una distribución polaca. Quiere incluir Hermes para la detección y configuración de hardware y quiere que esté en polaco. Se da cuenta de que Hermes es fácilmente traducible y crea el fichero .po para el idioma polaco.
 * Ubuntu quiere incluir Hermes en su siguiente distribución. El equipo de traducción lo integra en la plataforma rosetta y Hermes es traducido a varios idiomas.

 Requisitos 
====
 * Todos los mensajes que aparecen en Hermes se deben poder traducir de una manera fácil.
 * Se debe crear una página específica para el proyecto Hermes traducida al inglés (para que pueda ser consultada por otros proyectos: Ubuntu, otras distribuciones, etc).

 Diseño 
====
El diseño de esta specificación consta de dos pasos:

 * Detección de los puntos a traducir de Hermes.
 * Uso de la plataforma de traducción gettext.


 Implementación 
====
Para desarrollar esta specificación se utilizará la implementación en python de gettext: [internacionalización en python con gettext](http:docs.python.org/lib/node738.html)

--- 

 Relación con el entorno 
===
La internacionalización afecta a todas las demás tareas que se van a realizar sobre Hermes. De hecho, la internacionalización debe ser la primera a abordar, y estará presente en todas las demás, es decir, todo el desarrollo nuevo de Hermes debe incluir internacionalización.

Este desarrollo depende de la plataforma de traducciones gettext.
--- 

 Otros elementos a tener en cuenta 
===
 * Estudiar la posibilidad de incluir Hermes en [rosetta](https:launchpad.net/rosetta/) (sin necesidad de ser traducido por el equipo de desarrollo).
 * Avisar a otros proyectos de la existencia de Hermes, en particular a Ubuntu. Si no se conoce, es difícil que se use.

--- 
