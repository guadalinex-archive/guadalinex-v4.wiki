 Selección de aplicaciones 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: 
 * **Implicados**: David Teyssiere Rubio
 * **Dependencias**: [Accesibilidad (recomendaciones generales)](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/system_spec_accesibility|Accesibilidad_%28recomendaciones_generales%29-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Escritorio, Paquetería
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Selección de las aplicaciones más adecuadas que cubran las funcionalidades de todo usuario.

--- 

 ¿Por qué? 
===

 Justificación 
====

Existe una gran diversidad de aplicaciones que cubren las mismas funcionalidades. Se pretende evaluar las presentes y recoger una aplicación por funcionalidad con idea de evitar redundancia de aplicaciones y obtener un sistema completamente funcional.

--- 

 ¿Cómo? 
===

 Casos de uso 
====
 * Antonio necesita hacer copia de seguridad de un DVD que acaba de comprar.
 * Pepe necesita escribir un documento de texto.
 * Ana necesita crearse un Curriculum y mandarlo por correo a una agencia de trabajo.
 * María es diseñadora y necesita hacer un cartel.

 Requisitos 
====

 * Aplicaciones nativas de gnome.
 * En español o con posibilidad de traducirlas.
 * Empaquetadas en ".deb".
 * Que cubra las siguientes funciones:
    * Reproducir música en el mayor nº de formatos posible.
    * Convertir música entre formatos (pasar CD's de música a mp3, etc...).
    * Reproducir vídeo en el mayor nº de formatos posible.
    * Navegar por internet con acceso al mayor nº de contenidos posible (plugins de audio/video, etc.).
    * Leer noticias (rss).
    * Editar y crear texto (procesador de textos).
    * Escanear y tratar imágenes, fotos, texto... .
    * Grabar CD's/DVD's (crear imágenes iso, grabar iso's, crear CD's de audio, de video...).
    * Escuchar la radio por internet.
    * Crear bases de datos y hojas de cálculo.
    * Jugar.
    * Cliente de FTP.
    * Mensajería instantánea (especial hincapié en MSN y Jabber)
    * Cliente de chat (IRC).
    * Gestor de particiones.
    * Crear imágenes 3D.
    * Gestor de archivos comprimidos que soporte el mayor nº de formatos posible.
    * Escribir y leer con facilidad personas con deficiencias físicas.
    * Usar la webcam como cámara de fotos o para videoconferencia.



 Diseño 
====

Se hará un examen concienzudo y exhaustivo de cada necesidad de cara al usuario y su posible solución en forma de aplicación de escritorio, teniendo como premisas los requisitos arriba expuestos y los que a continuación se detallan:

 * Usabilidad: que sea cómoda para el usuario.
 * Facilidad: que sea fácil de entender y aprender para el usuario.
 * Madurez: que tenga un determinado tiempo de desarrollo en la comunidad del software libre.
 * Estado del proyecto: que siga habiendo actividad en el desarrollo de la aplicación (actualizaciones).
 * Accesibilidad: Es menester que las aplicaciones cumplan unos mínimos de accesibilidad.
 * Evitar la redundancia: Con idea de no tener varias aplicaciones que realicen una misma tarea debe de inclinarse la balanza sobre una ganadora. Así se ahorrará espacio y se obtiene un menú más claro.
 * **Deben estar lo más preconfiguradas como sea posible**, de manera que el usuario tenga que intervenir lo menos posible en su configuración.

Para informar al usuario de las aplicaciones más relevantes que están disponibles, además de dar otra información relevante, hay que diseñar un **asistente de primeros pasos** que se inicie la primera vez.


A continuación se listan las funcionalidades y los posibles programas que podrían cubrir dicha funcionalidad:

 * reproducción de música
   * rhythmbox | banshee
   * configurar todas las radios de ámbito nacional
 * agregador rss
   * blam | liferea
   * configurar los periódicos de tirada nacional
   * analizar plugin para Firefox
 * mensajería instantánea
   * gaim
   * añadir todos los icónos y demás plugins que sean atractivos para el usuario
 * navegación
   * elinks -> modo texto, útil para accesibilidad y ligero
   * firefox
   * considerar plugins:
     * addblocks
     * video: mplayer | totem
   * configurar bookmarks
   * configurar barra de busquedas
   * asistente de instalación de flash
 * reproducción de video
   * totem con motor gstreamer, parece ser que está desbancando al backend de xine.
   * considerar mplayer
 * edición de video
   * kino, edición simple
   * cinelerra, demasiado grande
   * diva, avidemux, pytv, ...
 * grabación
   * k3b | brasero
   * serpentine (en principio, no es necesario; rythmbox graba audio)
   * Debe permitirse la grabación de DVDs con vídeos/películas
   * Debe permitirse la copia de DVDs
 * bases de datos y hojas de cálculo
   * openoffice
   * glom (para el sistema extendido)
 * procesador de texto, oficina
   * openoffice
 * mapas conceptuales
   * freemind (para el sistema extendido)
 * webcam/voip
   * ekiga
   * openwengo (para el sistema extendido)
 * accesibilidad
   * dasher
   * orca, festival, ...
   * El sistema debe ser lo más accesible posible; si esto plantea algún problema (de espacio o de cualquier otra índole) hay que analizarlo y buscar soluciones.
 * lector de correo
   * evolution
 * edición de imágenes
   * gimp
   * gnupaint (queda dentro, además de gimp)
   * inkscape
 * visor de imágenes
   * eog
   * f-spot
 * edición 3d (al sistema extendido)
   * blender
   * wings3d
 * edición de fórmulas (al sistema extendido)
   * kyle | texmax
 * visor pdf
   * evince (probar xpdf para formularios, also kpdf)
   * acrobat reader
   * Quedan dentro los dos anteriores; los PDF se asocian a Acrobat Reader
 * visor de documentos chm
   * xchm | gnochm (no visible en el menú)
 * wireless
   * network-manager (disponible para equipos portátiles y fijos)
 * compartición de ficheros
   * samba (evaluar comportamiento de GNOME; si no va bien, hay que buscar fórmulas alternativas)
   * gshare. A través de ftp. (al sistema extendido)
 * juegos
   * tuxpaint (al sistema extendido)
   * gnome-sudoku 
   * gnome-games
   * frozen bubble (si hay problemas de espacio, queda fuera)
   * westnorth (al sistema extendido)
 * grabación de pantalla
   * byzanz | istambul (si es estable, queda dentro)
 * gestor de arranque
   * grub-gfxboot -> ¿accesible?, ¿estable? si es así, queda dentro.
 * editor html
   * nvu (al sistema extendido)
 * herramienta de control de blogs
   * drivel, logjump (al sistema extendido)
 * indexado de escritorio
   * beagle (se debe poder activar/desactivar; si consume muchos recursos no se inicia por defecto)
 * eye-candy
   * desarrollo de un pequeño asistente de instalación y activación de beryl (xgl)
   * analizar gesklets para la opción de arranque "eye-candy"
   * incluir alguna opción de arranque con las opciones de xgl activadas
 * lenguajes
   * considerar incluir idiomas (al sistema extendido)
 * librería para leer DVDs (libdvdcss2)
 * herramienta para copias de seguridad de DVDs
   * dvd-rip (va dentro si no ocupa demasiado)
 * Otras aplicaciones de escritorio:
   * amule / gnome-bittorrent
   * lemurae (o plugin de Firefox)
   * watermain
   * diccionario (ver si está disponible un diccionario en castellano)
 * Información de cómo conectar a Internet (incluir en el *asistente*)
 * aplicación para ver televisión:
   * tvtime
 * aplicación para control parental:
   * accept -> DVD
 * **Aplicaciones de consola**
   * mc
   * ncftp
   * minicom
   * vi
   * ssh
   * wget
   * rsync
   * dillo
   * sqlite
   * nmap
   * gsmutils

 Implementación 
====

La implementación pasará por un meta paquete padre que englobe mediante dependencias a una estructura lógica de paquetes que compondrán la base de Guadalinex v4.

Nombre del paquete: meta-guadalinex-v4

--- 

 Relación con el entorno 
===

La elección de una aplicación u otra debe contemplar las librerías necesarias. Por ejemplo a lo mejor es más viable incluir banshee como reproductor de música (requiere librerías de mono) frente a amarok (requiere librerías de kde).

Hay que considerar tareas que son factibles en GNU/Linux, pero estan vetadas al gran público por ser de línea de comandos 100% y la posibilidad de disponer un script con Zenity o alguna otra simpleza para que se pueda usar a toque de ratón en la mayoría de casos.

--- 
