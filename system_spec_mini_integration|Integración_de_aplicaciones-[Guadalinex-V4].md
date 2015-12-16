 Integración de aplicaciones 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: Carlos Parra Camargo
 * **Implicados**: 
 * **Dependencias**: Selección de aplicaciones mini
 * **Categoría[s]**: Sistema base, Escritorio, Paquetería.
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

En el actual documento se describen las tareas de integración del software que se incluirá en el sabor mini de Guadalinex.

--- 

 ¿Por qué? 
===

 Justificación 
====

Una vez elegidas las aplicaciones que incluirá la distribución Guadalinex mini, es necesario darle forma al cemento con el que irán unidas todas las partes.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Eva necesita un procesador de textos, no le es suficiente con que dicho procesador esté instalado de serie, necesita un entorno gráfico, un menú y una entrada de menú para poder encontrar la aplicación.

 Requisitos 
====

 * Las aplicaciones deben tener su entrada en el menú.
 * Un pequeño conjunto de aplicaciones deben tener sus accesos directos en el escritorio.
 * Preparar inicio de sesión (Ej: icewm + rox)

 Diseño 
====

 Menu 
=====

 * Entradas para todas las aplicaciones. Todo software que tenga utilidad en el escritorio debe de ser accesible desde el menú, evitando así el uso del terminal.
 * Organización por categorías. La existencia de cientos de aplicaciones en un sistema no es útil si no hay una buena organización.

 Sesión 
=====

Es necesario realizar una serie de tareas al inicio del sistema. En la versión del hermano mayor, gdm2 + gnome + metacity se encargan de ello, hay que integrar la solución de aplicaciones para que se inicien correctamente.

 * rox
 * icewm

 Usuarios 
=====

Es común tener varios usuarios en un sistema operativo, por ello ha de prestarse atención a la generación correcta de nuevos usuarios.

 * /etc/skel
 * adduser script

 Implementación 
====

*[Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]*


 Relación con el entorno 
===

 * El entorno de escritorio (por ejemplo gnome) se apoya sobre el gestor de ventana (el de gnome es metacity en las últimas versiones), a su vez, este se apoya sobre el sistema gráfico (xorg en las últimas versiones de ubuntu), y éste, a su vez, se apoya sobre la base o núcleo del sistema. Un fallo en la cadena implicaría que el entorno de escritorio no funcione correctamente; por tanto, hay que tener especial cuidado en la integración de todos los componentes.

--- 
