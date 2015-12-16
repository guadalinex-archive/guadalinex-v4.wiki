 Sistema de actualización desde Gv3 
==

 * **Coordinación**: Gumersindo Coronel.
 * **Responsable**: Gumersindo Coronel.
 * **Implicados**: 
 * **Dependencias**: [Mejora del sistema de suplementos](
https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/development_spec_suplements_improvements|Mejoras_en_el_sistema_de_suplementos-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Escritorio, Paquetería
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Se desea realizar un sistema que permita actualizar desde Guadalinex v3 a Guadalinex v4 de la forma más cómoda posible para el usuario.

--- 

 ¿Por qué? 
===

 Justificación 
====

Actualmente existen muchas máquinas con una instalación de Guadalinex v3. Es obvio que cuando la versión v4 esté en la calle sería recomendable actualizar estas máquinas con la nueva versión, para estar a la última en cuanto a mejoras se refiere.

--- 


 ¿Cómo? 
===

 Casos de uso 
====
 * Emilio tiene en su equipo un sistema Guadalinex v3. Dispone de conexión de banda ancha. Durante una jornada normal de trabajo le aparece un mensaje que le informa de que hay una nueva versión del sistema operativo. Tras dar su consentimiento para instalarla, el sistema de actualización se descarga los paquetes necesarios y actualiza el sistema a la nueva Guadalinex v4.
 * Rosa tiene también un sistema Guadalinex v3. No dispone de conexión a internet, pero aún así quiere actualizarse a la nueva versión. Un amigo le ha pasado un CD/DVD que, tras ser introducido y detectado en su sistema v3 pide permiso para actualizar el sistema. 
 * Benito tiene instaladas múltiples aplicaciones adicionales a las incluidas en Guadalinex v3, intenta actualizar su sistema haciendo uso del CD/DVD publicado a tal efecto. El actualizador detecta al actualizar las apliaciones incluidas en el CD/DVD dejarían de satisfacerse las dependencias de los paquetes adicionales instalados, presenta un mensaje explicativo y propone suspender la actualización o desinstalar los paquetes adicionales que ocasionan el conflicto.
 * Eusebio tiene instaladas múltiples aplicaciones adicionales a las incluidas en Guadalinex v3, intenta actualizar su sistema haciendo uso del CD/DVD publicado a tal efecto. El actualizador detecta que no se encuentran disponibles en el CD/DVD paquetes requeridos para actualizar las aplicaciones adicionales, solicita permiso para descargarlo a través de la conexión a Internet que se encuentra activa y completa la actualización haciendo usa del repositorio de Guadalinex V4.
 * Séfora tiene instaladas múltiples aplicaciones adicionales a las incluidas en Guadalinex v3, intenta actualizar su sistema haciendo uso del CD/DVD publicado a tal efecto. El actualizador detecta que no se encuentran disponibles en el CD/DVD paquetes requeridos para actualizar las aplicaciones adicionales, no hay conexión a Internet disponible, pero las dependencias de las aplicaciones adicionales quedarán satisfechas si se actualizan los paquetes contemplados en el CD/DVD, produce mensaje expresivo del estado de desactualización de las aplicaciones afectadas y prosigue con la actualización del resto.
 
 Requisitos 
====
 * Se debe permitir actualizar a la nueva versión al mayor número de equipos posibles.
 * Debe poderse actualizar el sistema desde la red, a través del sistema de paquetes.
 * Debe poderse también actualizar el sistema a través de otros soportes, como por ejemplo, DVD, para las personas que no dispongan de conexión a internet.

 * El proceso de actualización debe ser lo menos traumático posible para el usuario. 
 * El sistema resultante tiene que ser similar, en la medida de lo posible, a una instalación de Guadalinex v4.

 Diseño 
====
Las tareas a abordar en el sistema de actualización son dos bien diferenciadas:

 - Seleccionar un conjunto de paquetes de actualización y crear un meta-paquete que los instale. 
 - Distribuir este meta-paquete y sus dependencias a través de diferentes medios, como puede ser internet o cd. Para la distribución  en CD se hará uso del sistema de suplementos presente en Guadalinex v3.

 Selección del conjunto de paquetes y creación del meta-paquete 
=====
Para la actualización de sistema podemos diferenciar dos tipos de paquetes a actualizar: las antiguas versiones del sistema base, actualizables con los paquetes del CD base de Guadalinex v4, y los paquetes que el usuario haya podido instalar.

El primer conjunto de paquetes estará seleccionado y sus actualizaciones se incluirán directamente en el actualizador. 

Para el segundo conjunto la cosa se complica un poco, ya que a priori no podemos conocer los paquetes que los usuarios tienen instalados. Además, este conjunto será distinto dependiendo de las necesidades de cada usuario. 

Para la opción de actualizar el sistema a través de la red no habría a priori ningún problema, siempre que los paquetes estuvieran en el repositorio. Sin embargo, para la opción  en CD/DVD, si optáramos por incluir las actualizaciones para todos los  paquetes que el  usuario pueda tener instalados, el espacio total que ocuparían el actualizador sería poco manejable.


 Distribución del actualizador 
=====
 * A través de la red. Al igual que su distribución madre, Ubuntu, esta opción permitiría actualizar a la nueva versión a cualquier instalación de Guadalinex v3 con conexión a internet. Esto se conseguiría utilizando el sistema *update-manager*, presente en Guadalinex v3, para notificar la disponibilidad de una nueva versión de la distribución y descargar e instalar los paquetes necesarios.
 * Utilizando el sistema de suplementos, a través de CD/DVD. Este método de distribución permitiría la actualización a los equipos que no disponen de conexión a internet. Se basa en el sistema anterior, y consiste en crear un suplemento con todos los paquetes de Guadalinex v4 base.


 Implementación 
====
Tareas a implementar:
 * Selección de paquetes a incluir en el actualizador. Esta selección estará basada en los paquetes presentes en Guadalinex v4 base.
 * Creación del meta-paquete de actualización, donde irá ubicada la lógica de comprobación de paquetes instalados de más (no presentes en Guadalinex v3 base) y cuya actualización pueda o no ser efectuada.
 * Creación de un *hook* para el sistema de suplementos (ver [Mejoras en el sistema de suplementos](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/development_spec_suplements_improvements|Mejoras_en_el_sistema_de_suplementos-%5BGuadalinex-V4%5D)) encargado de:
   - Comprobar que el suplemento se puede instalar
   - Informar adecuadamente al usuario en caso contrario.

--- 

 Relación con el entorno 
===
Este sistema de actualización depende en gran medida del sistema que se utilice para crear los paquetes. Esto se especifica en [Elegir el sistema de personalización (CDD, dpsyco, artwork ....)](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/development_spec_choose_branding_system_|_Elegir_el_sistema_de_personalización_(CDD,_dpsyco,_artwork_....)-%5BGuadalinex-V4%5D)

También hay que tener en  cuenta que habrá que efectuar algunas modificaciones en el programa *update-manager* presente en Guadalinex v3 para que avise de que se encuentra disponible una nueva versión de la distribución, al estilo de lo que se hizo en ubuntu entre las versiones Breezy y Dapper (sacado del registro de cambios del paquete *update-manager* de breezy:

<code>
 update-manager (0.42.2ubuntu12~breezy1) breezy-updates; urgency=low
 
   * backported to breezy
   * this update allows upgrades to the dapper version of ubuntu
</code>
--- 


 Otros elementos a tener en cuenta 
===

--- 
