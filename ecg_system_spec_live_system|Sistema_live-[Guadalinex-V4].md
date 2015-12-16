 Sistema Live 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: Juanje Ojeda
 * **Implicados**: 
 * **Dependencias**: [system_spec_generation_system_live|Sistema de generación live](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/system_spec_generation_system_live|Sistema_de_generación_live-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Live
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Adaptación del sistema live de la Guadalinex v3 al nuevo sistema de ubuntu.

--- 

 ¿Por qué? 
===

 Justificación 
====

Se han cambiado cosas dentro de las últimas versiones de Ubuntu que afectan al sistema live, por lo que es necesario comprobar que éste va a seguir funcionando sin problemas.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Pepe quiere probar Guadalinex para decidir si se la instala o no.
 * María monta y vende equipos en una tienda y quiere comprobar que son compatibles con Guadalinex y Ubuntu
 * Jorge tiene problemas para arrancar su equipo y necesita un CD de rescate.

 Requisitos 
====

 * Debe arrancar Guadalinex, Ubuntu y distribuciones derivadas.
 * Debe soportar, como mínimo, el mismo número de dispositivos que Guadalinex v4.
 * Debe poder comprobarse la integridad del CD
 * Debe ser relativamente fácil de depurar
 * Debe poder usarse en modo rescate
 * Debe permitir añadir *suplementos* para: modificar el arranque live, añadir módulos, etc, a través de algún medio extraíble (CD-ROM, pen drive, firewire,...)

 Diseño 
====

No se implementará ninguna nueva función, simplemente se adaptará el sistema actualmente usado por Ubuntu a las posibles mejoras que se hayan realizado para Guadalinex v3.


 Implementación 
====

*[Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]*
--- 

 Relación con el entorno 
===

 * Depende del kernel y del initramfs
 * Se necesitan los modulos para el kernel de squashfs y unionfs
 * Si cambiara mucho la estructura o nomenclatura de los ficheros podría requerir cambios en el [development_spec_live_instaler|Instalador live](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/development_spec_live_instaler|Instalador_live-%5BGuadalinex-V4%5D).

--- 

 Otros elementos a tener en cuenta 
===

 * Hay que tener en cuenta los cambios hechos para el *casper* de Ubuntu.
 * Sería una buena idea los cambios hechos por Mario Debian para *Usebix* y *TCOS*

--- 
