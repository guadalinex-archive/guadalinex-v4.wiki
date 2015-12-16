 Selección de aplicaciones de accesibilidad 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: Juanje Ojeda
 * **Implicados**: 
 * **Dependencias**: [Accesibilidad (recomendaciones generales)](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/system_spec_accesibility|Accesibilidad_%28recomendaciones_generales%29-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Escritorio, Sistema base, Accesibilidad
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

En esta especificación se tratará de enumerar las aplicaciones y librerías necesarias para proporcionar accesibilidad a personas discapacitadas a la nueva Guadalinex.  

--- 

 ¿Por qué? 
===

 Justificación 
====

Es necesario identificar y definir un conjunto de herramientas (ayudas técnicas) que abarquen el mayor número de discapacidades posibles. En esta primera revisión de la especificación, se hará hincapié en ayudas técnicas para personas ciegas y deficientes visuales, dejando el resto de discapacidades como contribución de otros expertos.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Pepe es ciego y quiere utilizar Guadalinex para gestionar sus correos y escribir sus documentos de clase. A veces utiliza la consola para ciertas tareas administrativas.
 * Ana tiene resto visual y necesita un magnificador de pantallas para trabajar. Quiere, como Pepe, poder utilizar y hacer las mismas cosas que con sus otros sistemas operativos. 


 Requisitos 
====

Se necesitan las siguientes ayudas técnicas instaladas en el sistema:

 * Un revisor de pantallas para el escritorio que se instale en Guadalinex
 * Una interfaz de salida para líneas braille y otra para sintetizadores de voz por software (*festival*, *ViaVoice*, *dectalk*,...)
 * Revisor de pantallas para la consola.
 * Acceso a aplicaciones Java
 * Acceso al paquete ofimático OpenOffice


 Diseño 
====

Para cada requisito se proponen las siguientes aplicaciones o librerías:

 * Como revisor de pantallas: **Orca**. El escritorio de KDE no tiene ningún revisor de pantallas por el momento y parece que en un futuro no muy lejano se podrá acceder a las aplicaciones de KDE con el revisor de pantallas Orca. La configuración por defecto de orca está en inglés, castellanizar.
 * Como interfaz de braille, el paquete **brltty** y como interfaz de salida **gnome-speech**
 * Como revisor de pantallas para el modo consola de Guadalinex se propone **Speakup**. El proyecto Speakup tiene varios subproyectos que habría que estudiar para incluir: http:www.linux-speakup.org/projects.html
 * En el CD debería estar la voz en español de festival (se podría sustituir por la de inglés si ocupa mucho espacio).
 * Si se incluye Java, también debería estar disponible la librería **java-acccess-bridge**. Habría que hacerle un paquete, ya que no tiene.
 * En cualquier caso es necesario que las librerías **at-spi**, **gail**, **atk**, **gnome-mag** y **gnome-speech** estén lo más actualizadas posible. 
 * Para que OpenOffice sea accesible, deberá ser una versión igual o mayor que la 2.0.3.
 * Considerar incluir un pitido en el gestor de arranque grub.
 * En el sistema de login, gdm, cambiar el sonido para identificar que estamos con guadalinex v4. Este cambio debería estar presente en toda versión distinta de guadalinex v4 para su identificación al iniciar.
 * Incluir aplicaciones que ya venían en guadalinex v3 en su versión más reciente: dasher, lupa, magnificador, ...
 * Considerar gok: gnome onscreen  keyboard, an open source project.
 * Incluir un navegador en modo texto: elinks preferiblemente.
 * Considerar incluir un pitido al final de la carga de gnome, para que así se perciba cuando está el escritorio totalmente cargado.
 * Estudiar morseall
 * No son libres pero sería interesante estudiar:
   * htk
   * ibm viavoice
 * Estudiar posibilidad de incluir un *osciloscopio* para disminuidos sonoros, que indique el nivel de audio que se está emitiendo

 Implementación 
====

Se podría abordar la tarea de un meta paquete de accesibilidad que englobe las aplicaciones y librerías necesarias.


--- 

 Relación con el entorno 
===

De la lista de aplicaciones arriba descrita, se deberá tener en cuenta que tienen muchas dependencias con librerías de GNOME, pero siempre se debeá intentar que, al menos las librerías at-spi, gail y atk sean lo más actuales posibles.
También hay que hacer mención al hecho de que una aplicación desarrollada en GNOME, por lo general, cuanto más moderna sea, mayor accesibilidad tendrá.

El revisor de pantallas **speakup** se instala en el sistema como un módulo del kernel. Asu vez, cada módulo dentro del Speakup es un sintetizador. Si se pueden poner todos, mejor, pero, al menos, deberían estar disponibles los de *softsynth* y *braille hablado*. Para que el módulo softsynth funcione y pueda utilizar las síntesis de voz instaladas en el sistema (viavoice, festival,...), debe estar en el sistema el **speech-dispatcher** y el **speechd-up**

--- 
