 Nuevo Hardware 
==

 * **Coordinación**: Gumersindo Coronel
 * **Responsable**: Gumersindo Coronel
 * **Implicados**: 
 * **Dependencias**: [Internacionalización de Hermes ](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/Internacionalizaci%C3%B3n-%5BGuadalinex-V4%5D), [Mejora selección de actores](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/development_spec_actor_select%7CMejora_selecci%C3%B3n_de_actores-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Escritorio
 * **Estado**: Validado

--- 


 ¿Qué? 
===

 Descripción 
====

Con esta especificación se pretende obtener un listado de nuevos dispositivos a soportar por Hermes, así como la funcionalidad necesaria para que éstos sean detectados y configurados por éste.

--- 

 ¿Por qué? 
===
 Justificación 
====
Desde que se desarrolló la versión de Hermes incluida en Guadalinex v3, han aparecido en el mercado nuevos dispositivos que no están soportados por ésta. 

Por ello es necesario crear una lista consensuada con los usuarios, en la que se incluyan los nuevos  dispositivos que interesan a la mayoría (un buen ejemplo puede ser el soporte a la televisión digital terrestre).

--- 

 ¿Cómo? 
===

 Casos de uso 
====
 * Pepe conecta su nuevo dispositivo de TDT (Televisión Digital Terrestre) en su equipo con Guadalinex. El sistema detecta este nuevo dispositivo y pide permiso a Pepe para instalar los programas necesarios para que pueda ver la televisión. Pepe da su consentimiento y tras la instalación de los programas adecuados, ve la televisión.


 Requisitos 
====
 * El nuevo sistema debe reconocer nuevos dispositivos para los que actualmente no dispone de actores.
 * Debe configurar el sistema (bajo el consentimiento del usuario), instalando cualquier programa que sea útil para que ese dispositivo pueda utilizarse.
 * La lista de nuevos dispositivos debe ser consensuada por todas las partes implicadas (usuarios, educación, desarolladores, etc).
 * Hay que tratar de que quede claro si un dispositivo no está soportado (no va a funcionar), a pesar que se informe sobre el mismo en Hermes.


 Diseño 
====
Para llevar a cabo esta mejora en Hermes se deben seguir dos pasos:

 - Crear una lista de nuevos dispositivos a soportar. Como consta en los requisitos, este listado debe ser consensuado con todas las partes implicadas.
 - Desarrollar los actores necesarios para ser utilizados con esos dispositivos. Para realizar esta tarea es necesario que Hermes sea internacionalizado previamente.

 Listado de dispositivos a soportar 
=====
 * Tarjetas de televisión digital. Sería interesante configurar la lista de canales a través de hermes.
 * Tarjetas Wifi que dependen de *ndiswrapper*. Para configurar estas tarjetas se le puede presentar un diálogo al usuario en el que éste busque el firmware en el CD que acompaña al dispositivo, el cual será instalado por *ndiswrapper*.
 * Lector de tarjetas inteligentes. Este soporte está pensado para su integración con los trabajos de e-Administración.
 * Soporte para algunos escáneres, a través de la *plataforma de auto-configuración de escáneres*.
 * Dispositivos firewire (en especial, cámaras de vídeo).

 Auto-configuración de escáneres 
=====
Para instalar la mayoría de escáneres soportados por SANE en linux es necesario instalar manualmente en el sistema el firmware del dispositivo, el cual se encuentra en el CD que lo acompaña. Sería interesante disponer de una plataforma que permita especificar para cada escáner el lugar donde se encuentra el firmware dentro del CD de drivers. Este mismo sistema sería el encargado de localizar ese fichero y de instalarlo en SANE. Los pasos podrían ser:

 * El usuario conecta el escáner, el cual es detectado por Hermes. 
 * Hermes busca en la plataforma de escáneres el modelo exacto del dispositio y pide al usuario que introduzca el CD con los drivers.
 * La plataforma de escáneres indica al Hermes dónde encontrar el firmware en el CD, Hermes lo instala y hace que esté disponible para SANE.
 * Hermes lanza el proceso xsane (o instala el paquete, según proceda) y el usuario finalmente puede escanear.

El objetivo a cubrir en Hermes sería la creación de esa plataforma y la inclusión de algunos modelos. Esta inclusión debe ser fácil y debe permitir a la comunidad detrás de Guadalinex añadir la información para los escáneres que no estén incluidos todavía.
 Implementación 
====

*[Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]*


 Relación con el entorno 
===
 * Es necesario disponer de las opiniones del mayor número de partes implicadas a la hora de crear la lista de dispositivos.
 * El sistema depende del soporte de hardware "a bajo nivel", es decir,  de los dispositivos que puedan funcionar en el núcleo que se incluya.

--- 


 Otros elementos a tener en cuenta 
===

 * Los nuevos dispositivos deben estar soportados por el núcleo o en su defecto, ser fácilmente soportables (compilar algún que otro módulo, etc.).
 * Conviene tener siempre en cuenta los mensajes del [sistema HAL](http:www.freedesktop.org/wiki/Software_2fhal) a la hora de desarrollar los nuevos actores.



--- 
