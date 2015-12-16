 Selección de aplicaciones Mini 
==

 * **Coordinación**: Carlos Parra Camargo 
 * **Responsable**: Carlos Parra Camargo
 * **Implicados**: David Teyssiere
 * **Dependencias**: 
 * **Categoría[s]**: Escritorio, Paquetería
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Selección de las aplicaciones más adecuadas para las tareas que se necesitan cubrir.

--- 

 ¿Por qué? 
===

 Justificación 
====

El usuario necesita ciertas aplicaciones para poder realizar determinadas tareas. El sabor mini de Guadalinex pretende cubrir las funcionalidades comunes de todo usuario sobre equipos limitados de recursos. Por tanto, ha de elegirse un conjunto de aplicaciones que destaquen por su ligereza para cublir las funciones básicas informáticas.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Pepe necesita escribir un documento de texto.
 * Ana necesita crearse un Curriculum y mandarlo por correo a una agencia de trabajo.
 * María es diseñadora y necesita hacer un cartel.
 * José quiere ver el periódico en formato digital.
 * Luis tiene a un pariente en el extranjero y quiere comunicarse con él.

 Requisitos 
====

 * Aplicaciones que cubran funcionalidades similares a las incluidas en la versión "normal".
 * En español o con posibilidad de traducirlas.
 * Empaquetadas en ".deb".

 Diseño 
====

Se hará un examen concienzudo y exhaustivo de cada necesidad de cara al usuario y su posible solución en forma de aplicación de escritorio, teniendo como premisas los requisitos arriba expuestos y los que a continuación se detallan:
 * Usabilidad: que sea cómoda para el usuario.
 * Facilidad: que sea fácil de entender y aprender para el usuario.
 * Madurez: que tenga un determinado tiempo de desarrollo en la comunidad del software libre.
 * Estado del proyecto: que siga habiendo actividad en el desarrollo de la aplicación (actualizaciones).

Algunas aplicaciones que se ha propuesto incluir tras el ECG son las siguientes:

 * Entorno de escritorio:
   * wdm + icewm + rox
   * Analizar *enlightment* en lugar de wdm
 * Editor de textos 
   * Consola *Nano*
   * Gráfico *Vim* (modo de edición simple)
 * Ofimática
   * Procesador de textos Abiword
   * Hoja de cálculos GNumeric
 * Gráficos
   * Aplicación de dibujo Mtpaint
   * Visor de imágenes GQview
 * Multimedia
   * Reproductor de sonido Xmms
 * Navegador web
   * Links gráfico (en su versión SSL)
   * firefox (analizar si incluir epiphany en lugar de firefox)
   * analizar dillo y su plugin para sylpheed
 * Accesibilidad
   * Soporte para dispositivos braille BRLTTY
   * Hay que orientar la accesibilidad a la consola
 * Aplicaciones de consola
   * Incluir las mismsas que en la distribución padre

Se hará un estudio para los siguientes casos:

 * Gestor de impresión (xpp)
 * Reproductor de vídeo (gmplayer, xine, vlc)
 * Lector de textos para consola (festival, speak-up, JASR)
 * Visor pdf (xpdf, evince, gv)
 * Visualizador de presentaciones (criawips)
 * Automontaje de dispositivos (posibilidad de usar ivman)
 * Estudiar viabilidad de incluir *hermes*


 Implementación 
====

Se creará un meta paquete que englobe a todo el software elegido. Existirá una estructura lógica y jerárquica de paquetes en vistas de una clasificación clara y útil.

Nombre del meta paquete padre: meta-guadalinex-v4-mini

--- 

 Relación con el entorno 
===

Seleccionar una aplicación u otra puede hacer que se necesiten determinadas librerías, configuraciones del escritorio, etc., que hagan que el sistema se comporte de manera diferente.

La elección de la distribución padre será determinante para elegir la versión preferente del software a utilizar. Para una óptima integración sería conveniente utilizar el software que se encuentra en el repositorio de la distribución padre.



 Otros elementos a tener en cuenta 
===

La polémica CD o DVD. Si se opta porque Guadalinex "normal" vaya en DVD, una solución para los equipos que sólo tienen CD - presumiblemente equipos antiguos y cortitos de recursos - es usar la mini. Esto tiene el inconveniente de no disponer de algunas de las aplicaciones más usadas en la edición "normal" debido a su elevado consumo de recursos. Para los equipos que sólo tienen CD pero son "capaces" de ejecutar OOo con dignidad se podría dar solución con una mini que en el resto - actualmente vacío - del CD contuviese un disco de suplementos con las aplicaciones más populares de la edición "normal" que han sido excluidas de la "mini".


 Resultados del ECG 
===

Hubo varias opiniones e ideas sobre las aplicaciones que deberían ir incluídas en la variante Mini de GuadalinexV4. A continuación se detalla todo lo que se debatió y se consideran mejoras o nuevas funcionalidades necesarias para un usuario medio:

 * Editor *nano* para consola: se indicó que no había un editor de fácil uso para el entorno texto, lo que complicaba las opciones de accesibilidad. Gracias a esta opinión *nano* será incluído en la próxima versión de Guadalinex Mini.

 * Accesibilidad: la opinión era que Mini no era accesible, por lo que se propuso la inclusión de soporte para dispositivos braille (BRLTTY) en consola. Igualmente se contempló la posibilidad de incluír un lector de pantalla para personas con visibilidad reducida (Festival, speak-up, JASR). Se incluirá soporte para dispositivos braille y se estudiará la mejor opción para poner un lector de pantalla.

 * Navegador web: una carencia notoria que se discutió en la mesa de debate era la ausencia de un navegador modo texto por lo que se llegó a la conclusión de que *links* sería la mejor opción, cosa que se aprovecharía para sustituír a *dillo* por links modo gráfico. Firefox seguiŕa existiendo por razones de visibilidad de páginas web que necesitan plugin's (flash).

NOTA: haremos una prueba de los navegadores ligeros con un surtido de páginas web a ver qué tal se comportan [Test de navegadores ligeros](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/Test_de_navegadores_ligeros-%5BGuadalinex-V4%5D)


 * Ofimática: *abiword* seguirá siendo el procesador de textos predeterminado. En el campo de hojas de cálculo *gnumeric* se llevó todos los votos y se buscara un visualizador de presentaciones ligero ya que no se propuso ninguno en concreto.

 * Multimedia: en la reproducción de vídeo se hará un análisis de todo lo que se propuso, a saber: *xine*, *gmplayer* y *vlc*. En cuanto a la reproducción de música no hubo duda: *xmms*.

 * Accesorios: se indicó a gv como visor de pdf. Se hará un estudio para la mejor opción en este tema entre *xpdf*, *gv* y *evince*.

 * Gestor de impresión: se propuso a *xpp* como gestor de impresión ligero, se estudiará y se considerará su inclusión.
