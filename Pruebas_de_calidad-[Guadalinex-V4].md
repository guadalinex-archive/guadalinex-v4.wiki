
Por cada versión, se pasarán las pruebas definidas en [lista_de_comprobacion|Lista de comprobación](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/lista_de_comprobacion|Lista_de_comprobación-%5BGuadalinex-V4%5D) y se relacionarán aquí los resultados de cada test.

| Version | Fecha Version | Fecha Test | Responsable | Control de Errores | Fecha Validación |
|---|---|---|---|---|---|
 4.2alfa  | 28/12/2007 | 29/01/2008 | Calidad | [Ver](http:forja.guadalinex.org/webs/guadaqual/my_view_page.php) | 30/01/2008 |
 4.2beta1 | 25/02/2008 | 04/02/2008 | Calidad | [Ver](http:forja.guadalinex.org/webs/guadaqual/my_view_page.php) | 05/02/2008 |
 4.2RC2   | 27/06/2008 | 07/07/2008 | Calidad | [Ver](http:forja.guadalinex.org/webs/guadaqual/my_view_page.php) | - |
 4.2RC3   | 11/07/2008 | 16/07/2008 | Calidad | [Ver](http:forja.guadalinex.org/webs/guadaqual/my_view_page.php) | - |
 4.2   | 18/07/2008 | 18/07/2008 | Calidad | [Ver](http:forja.guadalinex.org/webs/guadaqual/my_view_page.php) | - |

Arranque en modo Live 
====
| Elemento a probar | 28/12/2007 | 25/02/2008 | 27/06/2008 | 11/07/2008 | 18/07/2008 |
|---|---|---|---|---|---|
 ¿ El CD/DVD arranca ? | SI | SI | SI | SI | SI |
 ¿ Aparece algún mensaje de error durante la pantalla de inicio gráfica (*splash*) ? | SI  | SI  | NO | NO | NO |
 ¿ Llega a verse bien el escritorio? | SI | SI | SI | SI | SI |
 ¿ La resolución de pantalla es correcta ? | SI | SI | SI | SI | SI |
 ¿ Detecta la red correctamente cuando hay un servidor DHCP disponible ? | SI | SI | SI | SI | SI |
 ¿ La lista de paquetes está actualizada ? | SI | SI | SI | SI | SI |
 ¿ Sobra algún servicio en background ? | NO | NO | NO | NO | NO |




 Instalación 
===
| Elemento a probar | 28/12/2007 | 25/02/2008 |  27/06/2008 | 11/07/2008 | 18/07/2008 |
|---|---|---|---|---|---|
 ¿ Ha podido completar el proceso de instalación? (hasta la expulsión del CD y el rearranque del equipo) | SI | SI | SI | SI | SI |
 ¿ Se conservan íntegros los demás sistemas operativos ? | SI | SI | SI | SI | SI |
 ¿ El menú de arranque (grub) permite acceder a los demás sistemas ? | SI | SI | SI | SI | SI |

| ¿ Se pueden reformatear particiones en... | 28/12/2007 | 25/02/2008 |  27/06/2008 | 11/07/2008 | 18/07/2008 |
|---|---|---|---|---|---|
 ¿ VFAT ? | SI | SI | SI | SI | SI |
 ¿ NTFS ? (incluyendo las variaciones de Windows Vista) | SI | SI | SI | SI | SI |
 ¿ EXT2 ? | SI | SI | SI | SI | SI |
 ¿ EXT3 ? | SI | SI | SI | SI | SI |
 ¿ ReiserFS ? | SI | SI | SI | SI | SI |


| ¿ Hay rastros de archivos temporales en la versión instalada ? | 28/12/2007 | 25/02/2008 | 27/06/2008 | 11/07/2008 | 18/07/2008 |
|---|---|---|---|---|---|
 /tmp | NO | NO | NO | NO | NO |


| Pruebas de usuario | 28/12/2007 | 25/02/2008 | 27/06/2008 | 11/07/2008 | 18/07/2008 |
|---|---|---|---|---|---|
 ¿ El usuario de instalación se ha creado correctamente ? | SI | SI | SI | SI | SI |
 ¿ Puede iniciar sesión y acceder a su directorio personal ? | SI | SI | SI | SI | SI |
 ¿ Tiene el usuario creado permisos de administración ? | SI | SI | SI | SI | SI |
 ¿ Sobra algún usuario ?  | NO | NO | NO | NO | NO |
 Caso de haber conservado la partición /home de una versión previa: | | | | | |
 ¿ Se han conservado los directorios de usuario y su contenido? | SI | SI | SI | SI | SI |
 ¿ Conserva su configuración de escritorio ? | SI | SI | SI | SI | SI |
 ¿ Observa un comportamiento anómalo de alguna de las aplicaciones que utilizaba en la versión previa? | NO  | NO  | NO  | NO  | NO  |
 ¿ Son correctos los requerimientos mínimos de hardware especificados ? | SI  | SI  | SI  | SI  | SI  |



 Escritorio 
===

| Pruebas | 28/12/2007 | 25/02/2008 | 27/06/2008 | 11/07/2008 | 18/07/2008 |
|---|---|---|---|---|---|
 ¿ Es correcto el fondo de pantalla ? | SI | SI | SI | SI | SI |
 ¿ Se identifica un portátil y muestra los iconos de gestión de energía ? | SI | SI | SI | SI | SI |
 ¿ Hay un botón que sirva claramente para apagar ? | SI | SI | SI | SI | SI |
 ¿ Hay iconos para las tareas más importantes ? | SI | SI | SI | SI | SI |
 ¿ El menú muestra la descripción y el nombre de cada programa ? | SI | SI | [NO] (https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/@1787|NO-%5BGuadalinex-V4%5D)|(17) | |[NO] (https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/@1787|NO-%5BGuadalinex-V4%5D) |
 ¿ Hay alguna aplicación en el menú que no llegue a arrancar correctamente o produzca mensajes de error ? | NO | SI [[|(15)]]| NO | NO | NO |


 Aplicaciones 
===
| Comprobaciones | 28/12/2007 | 25/02/2008 | 27/06/2008 | 11/07/2008 | 18/07/2008 |
|---|---|---|---|---|---|
 ¿ Están todas las aplicaciones solicitadas ? | ?¿ | ?¿ | ¿? | ¿? | ¿? |
 ¿ Hay utilidades para todas las tareas básicas de administración ? | SI | SI | SI | SI | SI |
 ¿ Están traducidas ? | SI | SI | SI | SI | SI |
 ¿ Permiten usar caracteres españoles y el euro ? | SI | SI | SI | SI | SI |



 Conectividad 
===
|¿ Es posible conectarse a Internet... | 28/12/2007 | 25/02/2008 | 27/06/2008 | 11/07/2008 | 18/07/2008 |
|---|---|---|---|---|---|
 ¿ Con modem ADSL ? | - | - | - | - | - |
 ¿ Con router ? | SI | SI | SI | SI | SI |
 ¿ Con modem RTB ? | - | - | - | - | - |
 ¿ Con WIFI ? | SI | SI | SI | SI | SI |
 ¿ Con GPRS/UMTS ? | - | - | - | SI  | SI  |

| Navegadores | 28/12/2007 | 25/02/2008 | 27/06/2008 | 11/07/2008 | 18/07/2008 |
|---|---|---|---|---|---|
 ¿ Están asignados correctamente los tipos MIME en nautilus y en el navegador de Internet ? | NO|(4) | SI | SI | SI |]
 ¿ Está personalizada la página de inicio del navegador ? | SI | SI | SI | SI | SI |
 ¿ Están personalizados los favoritos del navegador ? | SI | SI | SI | SI | SI |



 Formatos de Audio y vídeo 
===
| ¿ Se pueden reproducir todos los formatos de audio ? | 28/12/2007 | 25/02/2008 | 27/06/2008 | 11/07/2008 | 18/07/2008 |
|---|---|---|---|---|---|
 CD de música | SI | SI | SI | SI | SI |
 MP3 | SI | SI | SI | SI | SI |
 OGG | SI | SI | SI | SI | SI |
 Flac | SI | SI | SI | SI | SI |
 MPC | SI | SI | SI | SI | SI |
 AAF | SI | SI | SI | SI | SI |
 WMA | SI | SI | SI | SI | SI |
 APE | NO [[|(5)]] | NO [[|(5)]] | SI | SI | SI |
 RealAudio | NO [[|(6)]] | NO [[|(6)]] | SI | SI | SI |

| ¿ Se pueden reproducir todos los formatos de vídeo ? | 28/12/2007 | 25/02/2008 | 27/06/2008 | 11/07/2008 | 18/07/2008 |
|---|---|---|---|---|---|
 DVD CSS (protegido) | NO [[|(7)]] | SI [[|(16)]] | SI | SI | SI |
 VideoCD (VCD, SVCD) | [NO](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/@1788|NO-%5BGuadalinex-V4%5D) (https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/@1788|NO-%5BGuadalinex-V4%5D) | [NO ](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/@1788|NO-%5BGuadalinex-V4%5D)|(8) | [NO](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/@1788|NO-%5BGuadalinex-V4%5D) |
 CVCD | SI | - | - | - | - |
 KVCD | SI | - | - | - | - |
 DivX | SI | SI | SI | SI | SI |
 Xvid | SI | SI | SI | SI | SI |
 Mpg | SI | SI | SI | SI | SI |
 OGG | SI | SI | SI | SI | SI |
 WMV | SI [[|(9)]]| SI [[|(9)]] | SI [[|(9)]] | SI [[|(9)]] | SI [[|(9)]] |
 RealVideo | NO [[|(10)]] | NO [[|(10)]] | SI | SI | SI |
 Quicktime | SI | SI | SI | SI | SI |
 H.264 Mpeg 4 (HD Vídeo) | SI | SI | SI | SI | SI |

| ¿ Hay visores/editores para los archivos más usuales ? | 28/12/2007 | 25/02/2008 | 27/06/2008 | 11/07/2008 | 18/07/2008 |
|---|---|---|---|---|---|
 TXT | SI | SI | SI | SI | SI |
 PDF | SI | SI | SI | SI | SI |
 DOC | SI | SI | SI | SI | SI |
 RTF | SI | SI | SI | SI | SI |
 XLS | SI | SI | SI | SI | SI |
 PPT | SI | SI | SI | SI | SI |
 CHM | SI | SI | SI | SI | SI |
 ODT | SI | SI | SI | SI | SI |
 ODS | SI | SI | SI | SI | SI |
 ODP | SI | SI | SI | SI | SI |
 PS  | SI | SI | SI | SI | SI |
 JPG | SI | SI | SI | SI | SI |
 PNG | SI | SI | SI | SI | SI |
 GIF | SI | SI | SI | SI | SI |
 BMP | SI | SI | SI | SI | SI |




 Funcionalidades 
===

| Operaciones habituales | 28/12/2007 | 25/02/2008 | 27/06/2008 | 11/07/2008 | 18/07/2008 |
|---|---|---|---|---|---|
 ¿ Se puede apagar el ordenador ? | SI | SI | SI | SI | SI |
 ¿ Se puede suspender y recuperar ? | SI | SI | SI | SI | SI |
 ¿ Se puede hibernar y recuperar ? | SI | SI | SI | SI | SI |
 ¿ Se puede acceder a discos compartidos ? | SI | SI | SI | SI | SI |
 ¿ Se puede acceder a impresoras compartidas ? | SI | SI | SI | SI | SI |
 ¿ Se pueden compartir discos ? | SI | SI | SI | SI | SI |
 ¿ Se pueden compartir impresoras ? | SI | SI | SI | SI | SI |
 ¿ Se puede acceder a una disquetera ? | SI | SI | SI | SI | SI |
 ¿ Se puede acceder a un CD/DVD ? | SI | SI | SI | SI | SI |
 ¿ Se puede acceder a una memoria USB ? | SI | SI | SI | SI | SI |
 ¿ Se puede acceder a otras particiones ? | SI | SI | SI | SI | SI |
 ¿ Funciona bien un ratón (incluida rueda) ? | SI | SI | SI | SI | SI |
 ¿ Se puede configurar una impresora e imprimir ? | SI | SI | SI | SI | SI |
 ¿ Se puede ver la TV (digital/analógica) con una sintonizadora ? | NO [[|(11)]] | SI | SI | SI | SI |
 ¿ Funciona la aceleración 3d en hard soportado ? | [NO](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/@1789|NO-%5BGuadalinex-V4%5D) [pruebas_de_calidad#[12|(12)](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/@1789|NO-%5BGuadalinex-V4%5D) | [NO [pruebas_de_calidad#[12](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/@1789|NO-%5BGuadalinex-V4%5D)|(12) | [NO](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/@1789|NO-%5BGuadalinex-V4%5D) (https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/@1789|NO-%5BGuadalinex-V4%5D) |
 ¿ Se puede acceder a las fotos al conectar una cámara digital ? | SI | SI | SI | SI | SI |
 ¿ Se puede acceder a ficheros al conectar un reproductor MP3 ? | SI | SI | SI | SI | SI |
 ¿ Se puede grabar DVD/*VCD a partir de ficheros de video ? | SI | SI | SI | SI | SI |
 ¿ Se puede copiar un CD de datos ? | SI | SI | SI | SI | SI |
 ¿ Se puede grabar un DVD de datos ? | SI | SI | SI | SI | SI |
 ¿ Se pueden hacer copias de seguridad de vídeos en DVD ? | NO [[|(13)]] | NO [[|(13)]] | NO [[|(13)]] | NO [[|(13)]] | NO [[|(13)]] |
 ¿ Se puede grabar sonido con el micrófono ? | SI | SI | SI | SI | SI |
 ¿ Se puede usar una webcam ? | SI | SI | SI | SI | SI |




 Aspecto 
===

| Personalización de Guadalinex | 28/12/2007 | 25/02/2008 | 27/06/2008 | 11/07/2008 | 18/07/2008 |
|---|---|---|---|---|---|
 ¿ Está personalizada la pantalla de ISOLINUX ? | SI | SI | SI | SI | SI |
 ¿ Está personalizada la pantalla de USPLASH ? | SI | SI | SI | SI | SI |
 ¿ Está personalizada la pantalla de inicio de Gnome ? | SI | SI | SI | SI | SI |
 ¿ Está personalizada la pantalla de login (GDM) ? | SI | SI | SI | SI | SI |
 ¿ El tema de Gnome es acorde con el escritorio ? | SI | SI | SI | SI | SI |
 ¿ Está personalizada la página de inicio del navegador ? | SI | SI | SI | SI | SI |
 ¿ Está personalizada la página de prueba de impresión ? | NO | SI | SI | SI | SI |
 ¿ Hay ejemplos de varios tipos de fichero en el directorio de usuario ? | SI | SI | SI | SI | SI |
 ¿ Estan disponibles los tipos de letra requeridos ? | SI | SI | SI | SI | SI |
 ¿ Se encuentran configurados los tipos de letra por defecto adecuados ? | SI | SI | SI | SI | SI |



 Accesibilidad 
===

| Ayudas del sistema | 28/12/2007 | 25/02/2008 | 27/06/2008 | 11/07/2008 | 18/07/2008 |
|---|---|---|---|---|---|
 ¿ Está incluido el sintetizador de voz en español ? | SI | SI | SI | SI | SI |
 ¿ Está incluido el magnificador ? | SI | SI | SI | SI | SI |
 ¿ Está incluido el teclado en pantalla ? | SI | SI | |[SI](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/@1787|SI-%5BGuadalinex-V4%5D)|(17) | [SI](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/@1787|SI-%5BGuadalinex-V4%5D) (https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/@1787|SI-%5BGuadalinex-V4%5D) |
 ¿ Es fácil habilitar las opciones de accesibilidad ? | SI | SI | SI | SI | SI |
 ¿ Existe el perfil de accesibilidad adecuado ? | SI | SI | SI | SI | SI |



 Varios 
===

| Otras pruebas | 28/12/2007 | 25/02/2008 | 27/06/2008 | 11/07/2008 | 18/07/2008 |
|---|---|---|---|---|---|
 ¿ Son correctas las fuentes de paquetes (/etc/apt/sources.list) ? | SI | SI | SI | SI | SI |
 ¿ Hay rastros de ficheros temporales o datos sobrantes ? | NO | NO | NO | NO | NO |








 OBSERVACIONES 
=

 [1] 
=====
Mensaje de error de configuración de Gnome
 [2] 
=====
En todas las aplicaciones usadas no se ha encontrado ningún comportamiento anómalo
 [3] 
=====
En equipos con los requerimientos mínimos funciona, pero excesivamente lento en modo live y con un comportamiento lento en equipos ya instalada
 [4] 
=====
No funcionan bien los elinks. Los de extensión .mpc no los abre 
 [5] 
=====
Totem no tiene el codec de audio necesario. Desde el navegador no sabe abrirlo 
 [6] 
=====
Totem no tiene el codec de audio necesario. Hay que instalar paquetes adicionales.
 [7] 
=====
Totem no tiene los medios necesarios
 [8] 
=====
Totem no detecta el vcd,svcd... no lee el archivo .dat de la capeta mpegav/
 [9] 
=====
Instalando los codecs
 [10] 
=====
Totem: No hay un manejador de URI implementado para «pnm».
 [11] 
=====
Probada con modelo zl0353
 [12] 
=====
No nVidia 7600 Gs.
 [13] 
=====
Con dvd::rip
 [14] 
=====
Página de Cups genérica

 [15] 
=====
Aplicaciones que fallan:

 - Aplicaciones > Internet > Asistente para conexión móvil 3G
 - Aplicaciones >Internet > Vodafone Mobile Connect
 - Sistema > Ayuda > Acerca de Guadalinex

Aplicaciones con fallo menor de aspecto:
 - OpenOffice arranca con el Splash de Ubuntu


 [16] 
=====
Prueba efectuada con DVD 58818 ("Troya")
 - Totem reproduce el DVD, pero no se muestran los menues de navegación y preferencias del disco, pasando directamente a la reproducción.
 - La reproducción se inicia automáticamente, pero muestra el mismo fallo de falta de medios al intentar iniciarlo manualmente.
 - El idioma por defecto es Inglés, sin subtítulos.
 - Al cambiar el idioma desde el menú de Totem, se pierde la pista de audio y sólo puede recuperarse saltando de capítulo.
 - El salto de capítulo es muy lento, demorando hasta 5-10 segundos al no cargar el índice del DVD.
 - Tras 3 ó 4 saltos de capítulo, Totem se bloquea.

 [17] 
=====
Problemas encontrados:
 - Descripción de teclado en pantalla en inglés
 - Asistente conexión movil 3G sin descripción
 - Vodafone Mobile Connect sin descripción

 [18] 
=====
Probado con un móvil Movistar
