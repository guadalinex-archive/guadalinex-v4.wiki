 Accesibilidad (recomendaciones generales) 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: Juanje Ojeda 
 * **Implicados**: 
 * **Dependencias**: 
 * **Categoría[s]**: Accesibilidad
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Se trata de dar unas breves recomendaciones generales sobre accesibilidad con el objetivo de que el sistema resultante sea lo más accesible posible

--- 

 ¿Por qué? 
===

 Justificación 
====

Hay decisiones desde el primer momento de la creación de una distribución que influyen en la posterior accesibilidad de la misma. Si desde ahora tenemos en cuenta ciertas consideraciones, podremos aumentar el grado de accesibilidad al sistema de cualquier usuario de Guadalinex.

--- 

 ¿Cómo? 
===

 Diseño 
====

Estas especificaciones pretenden abarcar:
 * La accesibilidad de todos los desarrollos llevados a cabo en guadalinex.
 * Selección de aplicaciones con un buen nivel de accesibilidad.
 * Un sistema de instalación accesible.
 * Distintos perfiles de accesibilidad.

Para ello, se realiza un desglose un poco más exhaustivo en los siguientes specs:
 * [Selección de aplicaciones de accesibilidad](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/ecg:system_spec_accesibility_apps_selection|Selección_de_aplicaciones_de_accesibilidad-%5BGuadalinex-V4%5D)
 * [Ayuda para desarrollo accesible](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/ecg:system_spec_accesibility_for_development|Ayuda_para_desarrollo_accesible-%5BGuadalinex-V4%5D)
 * [Sistema de accesibilidad](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/ecg:system_spec_accesibility_system|Sistema_de_accesibilidad-%5BGuadalinex-V4%5D) 

 Implementación 
====

*Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.*
--- 

 Relación con el entorno 
===

La accesibilidad en el sistema operativo Linux viene marcada por las librerías **at-spi** (Assistive Technology Service Provider Interface), **atk** (Accessibility Toolkit ) y **gail** (GNOME Accessbility Implementation Library). A través de la primera, las ayudas técnicas, como *revisores de pantalla* o *teclados en pantalla*, obtienen información de accesibilidad de las aplicaciones que se están ejecutando en un momento dado y la pueden presentar mediante motores de síntesis de voz o por líneas braille al usuario.

Esto nos hace ver que GNOME es el escritorio que se debería elegir, si hablamos desde un punto de vista de accesibilidad. KDE está trabajando en la línea de que sus aplicaciones dejen la información de accesibilidad utilizando la misma librería (at-spi) con lo que, por ejemplo, en un futuro cercano, el mismo revisor de pantallas hará accesibles tanto aplicaciones de GNOME como aplicaciones de KDE.

Siguiendo en esa línea, siempre que se pueda, se optará por aplicaciones basadas en GTK. 

En cuanto a las versiones de los paquetes a instalar, las librerías antes enumeradas, deberán ser lo más recientes posible, ya que manejarán más cantidad de información, mejorando la presentación de las aplicaciones al usuario final. Igual pasará con las librerías de síntesis de voz y braille (**gnome-speech** y **brltty**), y en general con GNOME. Por poner un ejemplo, hay una diferencia muy grande en cuanto a accesibilidad entre las versiones de Evolution de GNOME 2.14 y GNOME 2.16. 


--- 

 Otros elementos a tener en cuenta 
===

 * Se deberá intentar que el máximo número de aspectos de la distribución sean accesibles (instalación, uso, …). Por supuesto, siempre sin interferir o ralentizar el uso de Guadalinex por un usuario que no utilice estas ayudas técnicas.
 * Hay que ver la manera de modificar la creación de usuarios para que se puedan crear diferentes perfiles una vez instalado el sistema
 * Promover implicación y colaboración con la ONCE

--- 
