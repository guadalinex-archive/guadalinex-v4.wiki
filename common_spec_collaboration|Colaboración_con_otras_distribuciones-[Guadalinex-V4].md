 Colaboración entre distribuciones 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: 
 * **Implicados**: 
 * **Dependencias**: 
 * **Categoría[s]**: Instalador-Live, Instalador-NoLive, Live, Escritorio, Sistema base, Accesibilidad, Paquetería, Documentación, Sistema de generación
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

El desarrollo de Guadalinex conlleva desarrollos varios en distintas partes de una distribución. Guadalinex tiene un modelo de desarrollo abierto del cual se han beneficiado distintos entes. Se pretende analizar el modelo de desarrollo libre llevado hasta ahora en el proyecto y estudiar los posibles cambios para facilitar su derivación y, a su vez, la realimentación de otros proyectos similares (Ubuntu, distribuciones autonómicas, otras distribuciones de Linux,...).

--- 

 ¿Por qué? 
===

 Justificación 
====

El modelo de desarrollo abierto está en constante evolución. Las distribuciones, las herramientas, los entes relevantes, las personas... Debido a este constante cambio es necesario analizar y renovar, si procede, la metodología de trabajo en cuanto al modelo de desarrollo de software libre se refiere.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Guadalinex desarrolla una aplicación que le interesa a otras distribuciones autonómicas.
 * Una distribución deriva una aplicación desarrollada en Guadalinex, necesita cierta orientación sobre la arquitectura de la aplicación.
 * Guadalinex deriva una aplicación realizada en otra distribución autonómica o en otro proyecto.

 Requisitos 
====

 * Las derivaciones deben preocuparse de devolver los desarrollos añadidos.
 * Cuando se encuentra un error, la notificación y sincronización de información con upstream ayuda a solucionar el problema.
 * El desarrollo abierto, usando herramientas de libre acceso es más cercano al desarrollo de software libre.
 * En el caso de Guadalinex, hay muchos desarrollos alrededor de la distribución. Habría que considerar la manera de anunciar las mejoras o las liberaciones de los distintos desarrollos.

 Diseño 
====

Las múltiples distribuciones existentes actualmente parten de alguna base (Debian, Ubuntu, OpenSuSe, ...) Estas, a medida que avanzan, van rodeándose de herramientas, comunidad y, por tanto, facilidades para derivar.

La coordinación de los distintos esfuerzos en el mundo del software libre por parte de entes autonómicos, procedente de las universidades o incluso a nivel personal es una tarea pendiente en la que podrían mejorarse muchas cosas.

Desde que una distribución tiene distintas necesidades respecto a su vecina, cobra sentido su realización. Ahora bien, siempre suele existir una base común en la cual se debe hacer hincapié en la coordinación para optimizar los recursos destinados. Por otra parte, tenemos los desarrollos añadidos, estos pueden ser atractivos o no para una distribución vecina pero en cualquier caso debe de ser accesible por todos.

En Guadalinex, como en muchas otras distribuciones autonómicas, se está desarrollando software, algunas de estas piezas se han integrado en la distribución padre e incluso en otras distribuciones autonómicas.

Qué pueden hacer las distribuciones derivadas para beneficiar a la distribución padre?

 * Traducir
 * Desarrollar
 * Documentar
 * Resolver bugs
 * Soporte
 * Notificaciones y avisos

Qué pueden hacer las distribuciones derivadas para colaborar entre sí?

 * Sistemas de generación
 * Instaladores
 * Sistemas de personalización
 * Cursos
 * Documentación
 * Notificaciones y avisos

 Resultados del ECG 
====

Tras un intenso debate, se apuntaron diferentes opciones para coordinar iniciativas, proyectos y distribuciones de software libre, a saber:

 * Plantear colaboraciones en puntos concretos, comunes e interesantes para los diferentes proyectos (por ejemplo, en traducciones). Esto tiene el problema de encontrar _qué_ puntos concretos, lo que puede llevar a discusiones largas en el tiempo.
 * Utilizar la infraestructura UDA (Unión de Distribuciones Autonómicas). Uno de los problemas que plantea esta opción es _quién_ compra el dominio, gestiona y mantiene esta infraestructura. 
 * Tratar de ser menos ambiciosos y plantear un primer pequeño paso en la colaboración entre distribuciones: promover la información del trabajo que se está llevando a cabo en diferentes iniciativas. Esto tiene el problema de que es poco ambicioso y de que necesita un sitio más o menos centralizado donde realizar la publicación.

Al final, se llegó a la conclusión de que la mejor opción era la tercera, usando algún sitio _neutro_ para centralizar contenidos: rediris; una entidad pública, con una infrestructura rápida y estable, promotora de software libre y con facilidades para publicar contenidos y gestionar proyectos de software libre.

Aparte, se propuso usar el proyecto Metadistros como base para la comunicación y coordinación entre iniciativas. Es un proyecto que nació con esa idea y, por tanto, encaja perfectamente. Así pues, el siguiente paso es migrar el proyecto MD a rediris.

Además, se recogieron las direcciones de correo electrónico de todo el que estaba interesado para apuntarlos a una lista de correo y comenzar la comunicación. 

Se comentó la necesidad de que todos hiciéramos un esfuerzo para rellenar de contenidos la plataforma, publicando información sobre:

 * Requisitos del proyecto
 * Objetivos
 * Desarrollos y/o tareas previstas
 * Infraestructura de desarrollo
 
Las direcciones de correo recogidas fueron las siguientes:

 * julio _at_ molinux.info
 * antoniojose.saez _at_ isotrol.com
 * josedelcorral _at_ us.es
 * jlopezfranco _at_ us.es
 * jespinog _at_ gmail.com
 * aruiz _at_ softwarelibre.ulpgc.es
 * roberto.majadas _at_ openshine.com
 * garcia_luigis _at_ gva.es
 * projas _at_ gva.es
 * juanj.marin _at_ juntadeandalucia.es
 * rmartin _at_ emergya.es
 * cparra _at_ emergya.es
 * antonio _at_ hispafuentes.com
 * juan.conde _at_ juntadeandalucia.es
 * jojeda _at_ emergya.es
 * jaime.sanz _at_ intel.com
 * rafael.garcia.rivas _at_ juntadeandalucia.es
 * antoniosanchez.averroes _at_ juntadeandalucia.es
