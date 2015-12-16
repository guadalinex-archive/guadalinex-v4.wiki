 Medios de distribución: CD/DVD 
==

 * **Coordinación**: Gumersindo Coronel
 * **Responsable**: Gumersindo Coronel
 * **Implicados**: David Teyssiere
 * **Dependencias**: 
 * **Categoría[s]**: 
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Tratar de definir los medios en los que se distribuirá Guadalinex v4, en sus versiones base, extra, mini, etc.

--- 

 ¿Por qué? 
===

 Justificación 
====

Dentro de Guadalinex v4 existen varios métodos para llevar a cabo la instalación de la distribución. Dependiendo de cada uno de ellos, podremos  instalar una selección básica de paquetes que formarían la distribución "base"; una serie de paquetes extras para dotar a la distribución de funcionalidades más específicas (programas para desarrolladores, más juegos, etc.); y un conjunto de paquetes para equipos antiguos (versión mini de Guadalinex v4). 

Todas estas selecciones de paquetes necesitan disponer de un medio adecuado para su distribución.
--- 

 ¿Cómo? 
===

 Casos de uso 
====
 * José quiere instalar Guadalinex v4 en su equipo antiguo. Utiliza el CD/DVD de la versión Mini.
 * Miguel se compra un ordenador nuevo y quiere instalar Guadalinex v4 y todas las aplicaciones necesarias para desarrollo. Utiliza el CD/DVD de Guadalinex v4 Extras para instalar el  sistema base y los programas de desarrollo.
 * Ángela quiere instalar Guadalinex v4 para sus tareas cotidianas (correo, navegar, escribir documentos, etc). Utilizar para ello la versión en CD/DVD de Guadalinex v4 Base.

 Requisitos 
====

 * Cada "sabor" de Guadalinex deberá ir en el medio que se considere más apropiado.

 Diseño 
====

La selección final de los medios de distribución se hará en el [Encuentro de Colaboradores](http:forja.guadalinex.org/webs/guadalinexv4/doku.php?id=encuentro_de_colaboradores_de_guadalinex). No obstante hay que tener en cuenta lo siguiente:
 * Las versiones en CD pueden llegar a más usuarios que las versiones en DVD.
 * El tamaño de la versión Base de Guadalinex v4 no diferirá mucho con respecto a su versión anterior, Guadalinex v3, por lo que sería conveniente distribuir esta versión a través de CD,.
 * Al  tener que funcionar en equipos antiguios, la versión Mini deberá ser distribuida en CD, casi por obligación.
 * El volumen de la versión Extra es excesivo para un CD. Habrá que contemplar la posibilidad de que sea distribuida en varios CDs o en un DVD.


 Implementación 
====

 * Live CD: Para Guadalinex *base*
 * Live DVD: Guadalinex *base* + suplementos (instalables a posteriori y compatibles con un sistema ya instalado)
 * No live CD: Para Guadalinex *base* en su versión no-live; si ocupa más de 1 CD, se utilizará un segundo CD.
 * No live mini CD: Para Guadalinex *mini*.
 * Instalador en red: Este sistema no tiene un medio de distribución concreto.

--- 

 Resultados del ECG 
===

Se llegó al consenso de que el modo live debe existir en CD y DVD, este último con extensiones.
Se propone al CD como medio de distribución para la base de guadalinex tanto como para el live como para el sistema basado en d-i.
