Sistema de personalización (CDD, dpsyco, artwork ....)
=====

  * **Coordinación**: Gumersindo Coronel
  * **Responsable**: Gumersindo Coronel
  * **Implicados**: Juanje Ojeda
  * **Dependencias**: 
  * **Categoría[s]**: Paquetería
  * **Estado**: Validado

---- 

¿Qué?
====

Descripción
===

Esta especificación debe servir para decidir qué sistema de personalización se utilizará para generar los paquetes de configuración de Guadalinex v4.

---- 

¿Por qué?
====

Justificación
===

Es necesario disponer de un sistema que permita añadir configuraciones a los paquetes instalados en el sistema de la forma más limpia posible, así como añadir y configurar todo el aspecto gráfico (//artwork//) de la distribución.
En la anterior versión se utilizó un sistema (dpsyco) que presenta algunos problemas. Es necesario estudiar si es viable continuar con el mismo sistema o si debemos cambiarlo por otro.

---- 

¿Cómo?
====

Casos de uso
===

Para Guadalinex se quiere:
  * Que el escritorio tenga unos temas gráficos adecuados a los colores de Guadalinex.
  * Tener un fondo de pantalla representativo de la distribución.
  * Disponer de sonidos en el arranque del escritorio que permitan a las personas ciegas reconocer que se trata de Guadalinex.
  * Disponer de un sonido en el arranque del sistema que permita a las personas ciegas conocer el momento en que pueden introducir los parámetros de arranque requeridos.
  * Personalizar la página de inicio del navegador y sus marcadores.
  * Seleccionar tipos de letra por defecto en OOo.
  * Que en el arranque del sistema aparezca el nombre de la distribución y su logotipo.
  * Que cuando un usuario abra una consola virtual, ésta le muestre un mensaje de bienvenida determinado, en el que se menciona el nombre de la distribución.
  * Incluir algunas traducciones propias, que no vienen en la versión de la distro padre.
  * Actualizar un paquete con una versión parcheada, que soluciona un problema no resuelto (al menos, para esta versión) en la distro padre.
  * Cambiar una aplicación predeterminada por otra que se considera más úti, robusta, usable o por alguna otra razón.
  * Disponer de algunos ficheros de ejemplo para las aplicaciones más relevantes de modo que se facilite el primer contacto delusuario con las mismas.


Otros casos de uso:
  * Una universidad/colegio/empresa/ayuntamiento quiere utilizar Guadalinex como base para su distribución, pero quiere ponerle sus propios temas, logotipos y el nombre de su distribución.

Requisitos
===
  * El sistema debe permitir crear paquetes de configuración de programas de la forma más cómoda posible para el desarrollador.
  * Para archivos de configuración, que sólo haya que indicarle dónde guardar qué ficheros de configuración en el sistema.
  * Para configuraciones de Gnome que soporten //Gconf//, que se haga mediante //gconf//.
  * Se debe separar entre:
    * Paquetes que tengan que ver con la imagen corporativa de la distribución
    * Aquellas modificaciones de la distribución que sólo añadan o modifiquen funcionalidades, sin mostrar nada referente a la distribución a la que pertenecen (corrección de bugs, paquetes añadidos o sustituidos, traducciones que no hagan referencia al nombre de la distribución, configuraciones de cara a la usabilidad, etc).
  * Se debe evitar tener que recompilar los paquetes originales para configurar los distintos programas.
  * Se debe evitar hacer menciones a la distribución (su nombre o promotores) en aquellas partes del sistema en donde no sustituyan al nombre de la distribución padre o que no sea estrictamente necesario.

Diseño
===

La solución que se determine debe gestionar casuística de dos tipos: 
  * **Personalizar diferentes aspectos o partes de la distribución, dándole identidad frente a otras distribuciones.** Esto engloba el aspecto gráfico de la misma y las diversas menciones o referencias al nombre de la misma. Si no se aplican estas modificaciones a la distribución padre, debería quedar una distribución con las mejoras de Guadalinex, pero neutra.
  * **Configurar el comportamiento de diversas partes del sistema**, para lo que habitualmente es necesario cambiar uno o varios ficheros de configuración. Generalmente esto se refiere a cambiar el comportamiento de algún programa por motivos de usabilidad, añadir alguna nueva funcionalidad, corregir algún //bug//, traducir alguna parte del sistema, añadir o cambiar alguna aplicación, etc.  

Se plantean 3 opciones diferentes:

  - El antiguo //dpsyco// o sistema similar para cualquier modificación que se haga con respecto a la distribución padre.
  - Crear metapaquetes y paquetes de configuración que añadan los archivos o contenido extra de Guadalinex (artwork, documentación, etc) y que cambien todo aquello que sea necesario para que la distribución padre se transforme en Guadalinex. Y //recompilar paquetes// para aquellos casos que afecten a la primera casuística, por afectar a configuraciones o funcionalidades del sistema.
  - Crear metapaquetes y paquetes de configuración que añadan los archivos o contenido extra de Guadalinex (artwork, documentación, etc) y que cambien todo aquello que sea necesario para que la distribución padre se transforme en Guadalinex. Y utilizar un sistema //dpsyco// o similar para aquellos casos que afecten a la primera casuística, por afectar a configuraciones o funcionalidades del sistema.

\\
Tanto para la primera opción como para la tercera sería necesario un replanteamiento del uso o no de //dpsyco//, que podría separarse en 2 opciones:
  * [dpsyco](http://www.opal.dhs.org/programs/dpsyco/). Es la herramienta utilizada actualmente. Presenta algunos problemas a la hora de sobreescribir ficheros de configuración modificados por el usuario con los que se encuentren en los metapaquetes. Asimismo presenta problemas de velocidad; es relativamente lento. Sin embargo, es un sistema conocido por el equipo de desarrollo y están acotadas las tareas que habría que llevar a cabo para mejorar sensiblemente los inconvenientes que presenta.
  * [CDD](http://people.debian.org/~tille/cdd/). Es el que se plantea desde Debian para construir distribuciones derivadas. Es menos conocido por el equipo de desarrollo y habría que estudiarlo detenidamente para ver la viabilidad de esta opción.

Ambos sistemas deben ser estudiados a fondo y ampliamente discutidos.

\\
Y en los dos últimos casos, en los que se utilizan diferentes tecnologías para cubrir cada una de las casuísticas, podríamos querer separar aquellos aspectos de identidad de la distribución más visibles, de los que van más integrados con el sistema. O dicho de otro modo, aquéllos que afectan a lo que ve el usuario (escritorio, grub, barra de progreso, gestor de sesiones, etc), de aquéllos que sirven para identificar a la distribución a más bajo nivel (//lsb-release//, mensaje de bienvenida de la consola, etc).

Esta división puede resultar útil debido a que los aspectos de más bajo nivel son, generalmente, más difícilmente configurables desde paquetes o metapaquetes de configuración, por tener que modificar ficheros de configuración de otros paquetes.   

Implementación
===

//[Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]//

---- 

Relación con el entorno
====

//[Describir cómo afecta esta tarea a otros elementos del sistema (kernel, otros paquetes, sistema de instalación), o cómo afecta esta tarea a otros elementos. Estén estos contenidos en especificaciones o no]//

---- 

Otros elementos a tener en cuenta
====

  * Mirar cómo hacen //branding// la principales distribuciones derivadas de Ubuntu: Edubuntu, Kubuntu, Xubuntu...
Algunos ejemplos de cómo se configuran cosas en estas derivadas:

**Branding**

Paquetes:
  * ubuntu-artwork
  * ubuntu-artwork-usplash
  * ubuntu-docs
  * base-files
  * /etc/xdg/autostart/

**ubuntu-artwork**
  * Tema predeterminado: 
<code>
/usr/share/icons/default/index.theme -> /etc/alternatives/x-cursor-theme
</code>

  * Logo de la distro: 
<code>
/usr/share/icons/hicolor/48x48/apps/distributor-logo.png 
/usr/share/icons/Guadalinex/48x48/apps/distributor-logo.png
</code>

  * Gdm: /usr/share/gdm/themes/Human* 
<code>
update-alternatives \ --install /etc/gdm/gdm-cdd.conf \ gdm-config-derivative /usr/share/edubuntu-artwork/gdm/gdm-cdd.conf 55 
</code>

  * Gnome splash: 
<code>
/usr/share/pixmaps/splash/ubuntu-slick.png /usr/share/pixmaps/splash/ubuntu-splash.png 
</code>

  * Grub: 
<code>
/usr/share/pixmaps/grub/ubuntu-artwork.xpm.gz 
</code>

  * Backgrounds: 
<code>
/usr/share/gnome-background-properties/ubuntu-wallpapers.xml /usr/share/backgrounds 
</code>

  * Postinstall:
<pre><code>
update-alternatives \ --install /usr/share/icons/default/index.theme \ x-cursor-theme /usr/share/themes/Human/cursor.theme 40 
# mvo: grub splash is disabled until dapper+1 
# we can't use the alternatives system for grub because 
# of people with their own /boot partition, this needs to 
# be redone then as well (in a way that derivaties can 
# easily overwrite it) 
# add a alternative for grub 
#if [ -d /boot/grub ]; then 
# update-alternatives \ 
# --install /boot/grub/default-splash.xpm.gz \ 
# grub-artwork /usr/share/pixmaps/grub/ubuntu-artwork.xpm.gz 40 
#fi 
# and run update grub to install the splash image 
#if [ -x /sbin/update-grub ]; then 
# /sbin/update-grub 
#fi </postinst> 
</code></pre>

  * Cambios de Gconf: 
<code>
ln -s /usr/share/edubuntu-artwork/gconf/$theme /usr/share/gconf/defaults/20-edubuntu </postinst> /usr/sbin/update-gconf-defaults
</code>

**ubuntu-artwork-usplash**

  * Postinstall: 
<code>
update-alternatives --install /usr/lib/usplash/usplash-artwork.so usplash-artwork.so /usr/lib/usplash/edubuntu-splash.so 50 [ -x /usr/sbin/update-initramfs ] && /usr/sbin/update-initramfs -u
</code>

**ubuntu-docs**
  * Página de inicio del navegador y página de inicio según locales 
<code>
/usr/share/ubuntu-artwork/home /usr/share/ubuntu-artwork/home/firefox-index.html <postinst> update-alternatives \ --install 

/usr/share/ubuntu-artwork/home/index.html \ firefox-homepage /usr/share/ubuntu-artwork/home/firefox-index.html 40 \ --slave 

/usr/share/ubuntu-artwork/home/locales \ firefox-homepage-locales /usr/share/ubuntu-artwork/home/locales-ubuntu
</code>

**base-files**
<code>
/usr/share/base-files/dot.bashrc /usr/share/base-files/dot.profile /usr/share/base-files/info.dir /usr/share/base-files/motd.md5sums 

/usr/share/base-files/profile /usr/share/base-files/profile.md5sums /usr/share/base-files/motd /etc/issue /etc/issue.net 

/etc/lsb-release 
</code>

---- 