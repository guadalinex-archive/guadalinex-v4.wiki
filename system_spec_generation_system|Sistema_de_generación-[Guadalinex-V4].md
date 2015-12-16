 Sistema de generación 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**:
 * **Implicados**: Carlos Parra Camargo, Juan Jesús Ojeda
 * **Dependencias**: 
 * **Categoría[s]**: Sistema de generación, Paquetería.
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

La presente especificación pretende cubrir lo que serán las bases de los distintos sistemas de generación. Las premisas aquí definidas han de ser tenidas en cuenta tanto en el sistema live como el no live.

--- 

 ¿Por qué? 
===

 Justificación 
====

Existen muchas funcionalidades comunes que deben ser cubiertas tanto por el sistema live como por el no live, en este punto intentan englobarse todos estos elementos comunes.

Como punto importante, el repositorio cobra especial importancia como elemento de entrada de ambos sistemas, ya que sobre él reside el software en forma de paquetes que irá en la distribución generada.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Pepe necesita una live, necesita que se genere de alguna forma.
 * Luis necesita una no live...
 * Pedro una mini...

 Requisitos 
====

*Requisitos generales**:
 * Generar los paquetes de cada uno de los elementos de Guadalinex, a partir de unas versiones especificadas.
 * Añadir esos paquetes en el repositorio.
 * Generar diferentes versiones de los paquetes y repositorios:
   * **Daily**: Cada día una versión con las versiones estables de los díferentes módulos, pero la inestable de los metapaquetes.
   * **Testing**: Cada menos tiempo generar una versión con la versión inestable de **todos** los módulos.
   * **Release**: Cada vez que haya una versión estable que liberar (alfa, beta, rcs, etc), se generaría una versión a partir de las versiones estables (no necesariamente la última) de cada uno de los módulos, incluyendo la de los metapaquetes.
 * Generar una imagen live tamaño base.
 * Generar una imagen live tamaño dvd.
 * Generar una imagen no live.
 * Generar una imagen de la mini.
 * Permitir generar periodicamente las imágenes.
 * Basarse en el software que se encuentre en el repositorio.
 * Poder separar la parte que genrera los paquetes y repositorios, de la que genera las isos. Incluso en máquinas diferentes.
 * Poder marcar claramente, de alguna forma, en el repositorio las diferentes versiones de la distribución (alfa, beta, RCs, etc).
\

*El sistema de generación debe**:
 * Generar las distintas instancias (live, no live, mini) con un comando sencillo. Hay que tener en cuenta que este comando será llamado periodicamente con la idea de generar imágenes con cierta regularidad.
 * Permitir la generación manual de cada instancia con un comando sencillo. Es posible que en determinados hitos de generación sea necesario generar las distintas imágenes fuera del periodo habitual, por tanto hay que considerar que el sistema pueda ser llamado de forma asíncrona.
 * La fuerte dependencia con el repositorio merece especial atención. Es necesario desarrollar procedimientos para incluir/borrar/actualizar paquetes al repositorio.
 * Considerar todos los errores que estén en este nivel y notificarlos a un lugar común.
\

*El repositorio debe**:
 * Proveer una herramienta para incluir un paquete.
   * Debe considerar que ya existan paquetes con su mismo nombre en el repositorio.
   * Dicha herramienta regenerará los Packages.
 * Herramienta para eliminar un paquete.
   * Debe regenerar los Packages.
 * Herramienta para generar los paquetes de configuración a partir del código más reciente en el SVN que corresponda. Esta herramienta debe:
   * Obtener la última versión de los paquetes de configuración.
   * Generar los paquetes si hay cambios.
   * Subir/actualizar los paquetes si hay cambios.

 Diseño 
====

El sistema se dividiría en 2 partes bien diferenciadas:
 * La generación de paquetes a partir de los diferentes módulos de Guadalinex y regeneración del repositorio.
 * La generación de las diferentes isos, de forma automática o manual, a partir de un repositorio local o remoto.

A continuación se describirán cada una de esas partes y sus componentes:

 Generación de paquetes y repositorio 
=====

Se trataría de un programa o script que recorrería todos los directorios */tags* del repositorio SVN y buscaría las últimas versiones congeladas y que no hayan sido empaquetadas todavía, para meterlas después en un repositorio. Debería actualizar también los archivos *Packages* y *Releases* del repositorio.

Para ello se necesita tener una versión actualizada del repositorio SVN completo.

Una posible estructura:
<code>
 repository/
   bin/    -> contendrá herramientas para interactuar con el repositorio.
   dists/
   pool/   -> repositorio de paquetes .deb, con todas las versiones de los paquetes.
</code>

 Generación de isos 
=====

Consistiría en un programa o script que generaría las isos de las diferentes versiones de Guadalinex (live, d-i, mini, live+extras). Este programa irá empaquetado y tendrá como dependencias otros paquetes que se corresponderán a los generadores específicos para cada una de esas versiones.

Las generaciones deberían poder ser manuales o automáticas, de forma que se puedan programar generaciones automáticas cada día y sacar versiones específicas, de congelaciones concretas (alfa, beta, etc).

Una posible estructura:
<code>
 generation-system/
   trunk/ -> contendrá herramientas para interactuar con los sistemas de generación.
   tags/  -> contendrá las versiones congeladas del sistema general de generación.
   d-i/   -> contendrá herramientas para generar la versión d-i.
   live/  -> contendrá los paquete y herramientas para la generación de la versión live.
</code>



\

El **formato del nombre de fichero de las imágenes generadas** será el siguiente:


guadalinex-v4-''$MEDIATYPE''-''$VERSION''-''$DATE''.iso


Donde:

*MEDIATYPE**. Tipo de medio: * *livecd*
 * *livedvd*
 * *di*
 * *mini*

*VERSION**. Version que represente al medio: * *rXXXX*. Las generaciones periódicas irán marcadas con el número de revisión del repositorio que corresponda al momento de generar las imágenes.
 * *alpha*, *beta*, *rc*... Las generaciones de mayor magnitud, irán marcadas con el nombre previsto.

*DATE**. Corresponderá a la fecha concatenada con la hora de generación:
 * *YYYYMMDDHHMM*


 Las versiones 
=====

Las versiones irán indicadas por los *metapaquetes* padres de la distribución y su nomenclatura dependerá de si se trata de una versión estable o una congelación.

Las versiones generadas de forma automática, y por tanto no consideradas como validadas, llevarán una versión en el formato del SVN (rXXXX), de no ser así, se trataría de alguna de las congelaciones: alfa, beta, rcs, final...

Esta versión figurará en la versión del paquete y en el nombre de la iso generada posteriormente. Por ellos es necesario que la parte del sistema encargado de la generación de las isos, extraiga del metapaquete padre, el nombre de la versión.

 Inclusión de paquetes 
=====

Es necesario definir una serie de procedimientos y las herramientas necesarias que hagan las siguientes tareas:
 * Incluir un paquete o conjunto de paquetes en el repositorio
 * Borrar un paquete o conjunto de paquetes del repositorio
 * Incluir un paquete en el sistema live, no live o mini.
 * Borrar un paquete del sistema live, no live o mini.
 * Hacer inestalable un paquete o conjunto.
 * Hacer que no se instale un paquete o conjunto.

Se diferencian tres niveles de inclusión:

 * Repositorio.
   * La integración de un paquete en un repositorio consiste en subir el binario correspondiente, regenerar las listas de paquetes. Previamente se requiere comprobar que las dependencias están en orden. También es necesario considerar la eliminación y actualización de paquetes.
 * Medio de distribución.
   * En el presente nivel, es necesario definir y proveer las herramientas para incluir o excluir una aplicación (.deb en este caso) en el medio. Ya sea una mini, un live dvd, un live base o un no live.
 * Instalación.
   * Ha de existir un procedimiento para incluir o excluir aplicaciones que se vayan a instalar en el sistema operativo final. Cobra especial relevancia diseñar un sistema de comprobación de dependencias que ayude a detectar posibles conflictos sin necesidad de regenerar una distribución.

 Implementación 
====
TODO

--- 

 Relación con el entorno 
===

Podría decirse que todo ente de guadalinex depende de este elemento puesto que es la forma de generar los distintos medios de instalación.

Existe una fuerte relación con el repositorio ya que la generación se basa en el software disponible a la hora de generar una instancia.

---
