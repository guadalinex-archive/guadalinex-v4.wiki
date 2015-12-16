 Instalador Live 
==

 * **Coordinación**: Gumersindo Coronel
 * **Responsable**: Juanje Ojeda
 * **Implicados**: 
 * **Dependencias**: [Ayuda para desarrollo accesible](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/system_spec_accesibility_for_development%7CAyuda_para_desarrollo_accesible-%5BGuadalinex-V4%5D), [Sistema de particionado](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/development_spec_live_installer_partitioner%7CSistema_de_particionado-%5BGuadalinex-V4%5D), [Formularios de entrada de datos del instalador Live](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/development_spec_live_installer_dialogs%7CFormularios_de_entrada_de_datos_del_instalador_Live-%5BGuadalinex-V4%5D), [Soporte de accesibilidad](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/ecgdevelopment_spec_live_installer_accesibility_support%7CSoporteAccesibilidad-%5BGuadalinex-V4%5D), [Descripción del disco](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/development_spec_live_installer_disk_description%7CDescripci%C3%B3n_del_disco-%5BGuadalinex-V4%5D), [Configuración de la red](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/development_spec_live_installer_net_config%7CConfiguraci%C3%B3n_de_la_red-%5BGuadalinex-V4%5D), [Sistema live](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/ecg_system_spec_live_system%7CSistema_live-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Instalador-Live, Live, Escritorio, Sistema base, Accesibilidad
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Una de las principales tareas en el *Instalador Live* como conjunto es la integración de los cambios hechos en Ubuntu para su *Ubiquity* y las mejoras propuestas desde el concurso.

Algunas de estas partes o mejoras se han separado en *subtareas*, pero aquí se tratará esta integración a nivel general.

--- 

 ¿Por qué? 
===

 Justificación 
====

El *Ubiquity* de Ubuntu ha mejorado mucho la integración del antiguo *Ubuntu Express* de Guadalinex v3 con respecto al sistema de paquetería y a elementos que se usan en el *debian installer*. Es muy interesante aprovechar todas estas mejoras.


Además, se han detectado algunas carencias o nuevas necesidades que es necesario cumplir en esta nueva versión de Guadalinex.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Manuel prueba Guadalinex live y decide que le gustaría tenerlo instalado.

 Requisitos 
====

 * Debe cumplir unos mínimos de usabilidad y accesibilidad.
 * Debe dejar un sistema instalado como si se hubiera hecho desde los paquetes.
 * De forma predeterminada, preguntará lo mínimo necesario para instalar.
 * Deberán poderse configurar *algunas* opciones más, en un modo avanzado.
 * Debe coordinarse con el orden de instalación del instalador no live, en los puntos donde tenga sentido y/o sea posible.
 * Debe proporcionar información sobre el tamaño que ocuparán los suplementos (de forma aproximada).
 * El tamaño mínimo exigido para la instalación debe aumentarse con respecto al de la v3.
 * Debe tener en cuenta el sistema de *suplementos* habilitado para el sistema live, de manera que cualquier suplemento añadido durante la carga del sistema live se instale en el sistema final.


 Diseño 
====

No se pretende rediseñar ni reimplementar el instalador, simplemente adaptar algunos nuevos requerimientos al instalador ya existente en Ubuntu, basado en la anterior versión desarrollada para Guadalinex v3.

Dichos requerimientos no son otros que los especificados en las siguientes tareas:
 * [development_spec_live_installer_partitioner|Sistema de particionado](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/development_spec_live_installer_partitioner|Sistema_de_particionado-%5BGuadalinex-V4%5D)
 * [development_spec_live_installer_dialogs|Formularios de entrada de datos del instalador Live](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/development_spec_live_installer_dialogs|Formularios_de_entrada_de_datos_del_instalador_Live-%5BGuadalinex-V4%5D)
 * [development_spec_live_installer_accesibility_support|Soporte de accesibilidad](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/development_spec_live_installer_accesibility_support|Soporte_de_accesibilidad-%5BGuadalinex-V4%5D)
 * [development_spec_live_installer_disk_description|Descripción del disco](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/development_spec_live_installer_disk_description|Descripción_del_disco-%5BGuadalinex-V4%5D)
 * [development_spec_live_installer_net_config|Configuración de la red](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/development_spec_live_installer_net_config|Configuración_de_la_red-%5BGuadalinex-V4%5D)


 Implementación 
====

*[Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]*


 Relación con el entorno 
===

*[Describir cómo afecta esta tarea a otros elementos del sistema (kernel, otros paquetes, sistema de instalación), o cómo afecta esta tarea a otros elementos. Estén estos contenidos en especificaciones o no]*
*[Ejemplos (suponiendo que esta tarea es el Instalador Live):]* * Si el kernel no tiene soporte unionfs, el sistema live necesitará ser cambiado o integrarlo él mismo.
 * Si el instalador live detecta un modo de accesibilidad deberá instalarlo en el grub.

--- 

 Otros elementos a tener en cuenta 
===

 * Importantísimo tener en cuenta el desarrollo hecho por Ubuntu sobre el antiguo *Ubuntu Express*, al que han llamado *Ubiquity*.

--- 
