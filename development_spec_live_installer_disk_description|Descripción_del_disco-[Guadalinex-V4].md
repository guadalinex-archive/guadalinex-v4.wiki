 Instalador Live: Descripción del disco 
==

 * **Coordinación**: Gumersindo Coronel
 * **Responsable**: 
 * **Implicados**: 
 * **Dependencias**: 
 * **Categoría[s]**: Instalador-Live, Live, Escritorio, Sistema base, Accesibilidad
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Representación del estado actual de las partitiones del disco o discos. Se trata de una pantalla o diálogo dentro del instalador en la que el usuario puede ver como está su disco y el espacio que tiene en él.

--- 

 ¿Por qué? 
===

 Justificación 
====

En determinados puntos de la instalación el usuario puede necesitar conocer el estado actual del disco y sus particiones para tomar alguna decisión respecto a ellas.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Pepe tiene varias particiones de linux, pero no recuerda qué contiene cada una y necesita elegir la futura partición raíz de Guadalinex.
 * Ana tenía instalados varios sistemas operativos y quiere sustituir uno de ellos por Guadalinex, pero quiere comprobar la partición que va a usar, antes de decírselo al instalador.

 Requisitos 
====

 * Mostrar todas las particiones de todos los discos.
 * Debe poder mostrar el contenido de las particiones cuyos sistemas de ficheros están soportados por linux. Pero sin posibilidad de modificarlo, únicamente verlo (en modo sólo lectura).
 * Debe estar disponible por el usuario antes de particionar y antes de elegir las particiones en las que instalar.

 Diseño 
====

Debe existir un *backend*, independiente de la interfaz, que devuelva una estructura de datos con la información necesaria para representar los discos y sus particiones:
 * Discos
 * Particiones
 * Número de partición
 * Tipo de partición
 * Tamaño
 * Sistema de ficheros
 * Si puede ser montada o no

También debería poder montar y desmontar, bajo demanda, las particiones soportadas. Aunque en modo sólo lectura.

Y desde la interfaz gráfica se proporcionará un dialogo que muestre dicha información, de forma entendible por el usuario.

Ademas pedirá, al *backend*, montar las particiones antes de mostrar la información y desmontar después de cerrar el dialogo de información sobre el disco.

Se habilitará un botón para lanzar dicho dialogo en dos puntos:
 *  En la pantalla de elección del método de particionado.
 *  En la de elección de las particiones *raíz* ('/'), *home* (/home) y *swap*.

Hay que identificar los tipos de sistemas de ficheros con nombres más humanos (NTFS -> Windows, EXT3 -> Linux,...)



 Implementación 
====

*[Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]*


 Otros elementos a tener en cuenta 
====

 Analizar *xandros*: sistema de particionado del instalador para ver contenido de las particiones

 Relación con el entorno 
===

*[Describir cómo afecta esta tarea a otros elementos del sistema (kernel, otros paquetes, sistema de instalación), o cómo afecta esta tarea a otros elementos. Estén estos contenidos en especificaciones o no]*


 Otros elementos a tener en cuenta 
===

*[Comentar temas que tengan relación con el proyecto, pero que no entren en otro apartado. Puede ser desde información referida a la tarea, proyectos relacionados, elementos que hay que tener presentes durante el desarrrollo, etc]*

