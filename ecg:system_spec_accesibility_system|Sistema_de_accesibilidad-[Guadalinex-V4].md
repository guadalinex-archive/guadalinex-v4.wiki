 Sistema de accesibilidad 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: Juanje Ojeda
 * **Implicados**: 
 * **Dependencias**: 
 * **Categoría[s]**: Instalador-Live, Instalador-NoLive, Live, Escritorio, Sistema base, Accesibilidad
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Sistema que permite a los usuarios seleccionar, en el arranque, un nivel de accesibilidad que haga que, tanto el arranque como su sesión de Guadalinex, tengan los ajustes necesarios para que su entorno esté adaptado a sus necesidades.

--- 

 ¿Por qué? 
===

 Justificación 
====

La accesibilidad es muy importante para el proyecto Guadalinex, pero no son iguales las necesidades de alguien con problemas de movilidad reducida que los de alguien que tenga visión de tunel, daltonismo o ceguera completa.

Por eso es necesario que el usuario pueda indicar cuál es el nivel más adecuado para él y que los distintos elementos principales que interaccionan con el usuario conozcan esta elección, adaptándose en función de la misma.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * María tiene parálisis cerebral por lo que le cuesta realizar movimientos precisos con el ratón o incluso dar a una sola tecla a la vez en el teclado.
 * Andrés tiene un alto grado de miopía y necesita tener unas fuentes de gran tamaño para poder leer los textos.
 * Pepe tiene una pérdida de visión total pero desea probar y quizás instalar Guadalinex. Su problema mayor reside en que no sabe cuándo está el menú del arranque esperando para seleccionar su nivel de accesibilidad.
 * Paco e Isabel son hermanos y si bien Paco tiene problemas para ver los contornos de las figuras y bastante miopía, Isabel ve perfectamente. Necesitan que Paco tenga un tema de alto contraste con fuentes grandes en sus sesiones, mientras que Isabel necesita un tema de escritorio normal.

 Requisitos 
====

 * Debe poder seleccionarse el nivel de accesibilidad desde al arranque, tanto del sistema live como del sistema instalado.
 * Es necesario que estén disponibles todos los *perfiles* o configuraciones según todos los niveles existentes en los sistemas live e instalado.
 * Las configuraciones deben poder aplicarse a usuarios concretos, de manera que afecte sólo a sus sesiones.
 * Sería muy recomendable que los sistemas de arranque (isolinux y grub) cumplieran unos mínimos de accesibilidad (avisos sonoros, alto/bajo contraste, etc.).

 Diseño 
====

El sistema que aquí se presenta afecta a diferentes pares de Guadalinex. Por un lado, debe existir una serie de configuraciones agrupadas según el nivel de accesibilidad que necesite el usuario. A esto le podríamos llamar *perfiles*.

Una vez tenemos estos *perfiles*, debemos ver a qué partes del sistema se pueden o deben aplicar:
 * Los gestores de arranque del CD (isolinux+gfxboot) o de la distribución instalada (Grub).
 * El inicio de sesión (GDM).
 * El escritorio.

En el caso de los gestores de arranque, éstos tienen puntos diferentes donde se implementarán:
 * Arranque del CD: en el generador de la versión live o d-i.
 * Arranque de la distribución: en el instalador live o d-i. ''Nota: ¿se puede en el d-i?''

También se configurará en puntos diferentes:
 * Arranque del CD: el usuario elegirá una opción de las presentadas.
 * Arranque de la distribución:
   * El instalador establecerá opciones predeterminadas en función del perfil usado mientras se instalaba.
   * El usuario elegirá la que mejor se adapte a él.

En el caso del gestor de sesiones (GDM), éste será configurado por el instalador en función del perfil usado mientras se instalaba. Y en él el usuario podrá elegir un *perfil* diferente del que tiene asignado. ''Nota: ¿esto es útil, practico, necesario...?''

Y por último tenemos las configuraciones que el usuario (que no el sistema) tiene asignadas desde la instalación o desde la elección que hizo al arrancar el CD.

Una manera óptima de hacer esto sería mediante los *perfiles avanzados de Gnome* (Sabayon), de manera que para cada uno de estos perfiles que hemos definido al principio, se cree un perfil de escritorio que defina los tamaños de letra, los temas de iconos y ventanas, la activación o no de las diferentes herramientas y tecnologías de accesibilidad, etc.

 Implementación 
====

*Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.*
--- 

 Relación con el entorno 
===

 * El grub debe soportar la selección de los niveles y un mínimo de accesibilidad.
 * El isolinux debe soportar la selección de los niveles y un mínimo de accesibilidad.

--- 

 Otros elementos a tener en cuenta 
===

 * Ver el trabajo hecho en el *Casper* y el *isolinux/gfxboot* de Ubuntu.
 * Tener en cuenta las recomendaciones de la ONCE
 * Tener presente los sistemas de accesibilidad de Gnome.
 * El nuevo gestor de perfiles de Gnome ([Sabayon](http:www.gnome.org/projects/sabayon/)) puede ser interesante para implementar estos niveles de accesibilidad para las sesiones.

--- 

 Resultados del ECG 
===

La parte fundamental del sistema es la definición de los perfiles a usar. Y existen 2 niveles posibles de los mismos:
 * Perfiles del sistema. Se aplican a todo el sistema e incluyen carga de módulos del kernel y activación de un tema accesible en el gestor de sesiones:
   * Con accesibilidad activada
   * Sin accesibilidad activada
 * Perfiles de usuario. Se aplicarían a los usuarios, según el perfil que hayan elegido en el instalador. Los perfiles de accesibilidad corresponderían a las necesidades de configuración de usuarios con problemas:
   * **Visuales**:
     * **Leve**: Alto contraste y tipos de letra grandes.
     * **Moderado**: Magnificador o lupa
     * **Total** (ceguera): Orca tema accesible básico (es el que mejor soporta el sintetizador de voz) + braille
   * **Motrices**:
     * **Leve**: Características de accesibilidad de pulsaciones de teclado, de ratón y *gok*, *Dasher*.
     * **Total**: *¿Reconocimiento de voz?*, inputs alternativos (morseall)
   * **Auditivos**: Alertas visuales, aviso de programas de audio funcionando (¿Systray?)


*Nota**: Es posible que existan personas con varias características de estas asociadas (visuales leve + motrices leve, etc)
\
*A investigar**: * ¿Y los daltónicos y otras personas con problemas visuales diferentes?
Ver hilo «Accessibility module for colorblind people» iniciado el 6 de octubre de 2006 en la lista gnome-accessibility-list@gnome.org

 * ¿Existe algún programa de reconocimiento de voz libre y funcional, para linux?
Ver 
http:htk.eng.cam.ac.uk/ ,
http:htk.eng.cam.ac.uk/links/asr_tool.shtml ,
http:julius.sourceforge.jp/en/julius.html

 * ¿Es posible mezclar perfiles de Sabayon?




---
