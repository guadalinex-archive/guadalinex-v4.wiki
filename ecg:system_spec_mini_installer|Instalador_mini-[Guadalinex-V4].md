 Instalador mini 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: Carlos Parra Camargo
 * **Implicados**: 
 * **Dependencias**: Sistema de generación mini
 * **Categoría[s]**: Instalador-NoLive, Paquetería
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

La presente especificación describe el instalador del sabor mini de Guadalinex v4.

--- 

 ¿Por qué? 
===

 Justificación 
====

Es necesario un medio para obtener un sistema operativo instalado. El instalador basado en debian installer ha demostrado ser robusto y lleva muchos años de desarrollo, además de poseer modulos especiales para los ordenadores con poca RAM.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Pedro requiere instalar un sistema operativo en un antiguo pc con 64 MB de RAM.

 Requisitos 
====

 * Sistema ligero.
 * Comprobación de errores de entrada y salida. Muchos dispositivos antiguos tienen problemas con esto.
 * Instalar el software que compone la distribución.

 Diseño 
====

Ver el diseño del [Instalador no-live](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/system_spec_no_live_installer|Instalador_no-live-%5BGuadalinex-V4%5D). Este caso sería equivalente pero con un conjunto de paquetes distintos a incluir de serie.

 Implementación 
====

*[Aquí se expondrán las posibles soluciones técnicas o finales propuestas como implementación de la tarea, según el diseño definido.]*


 Relación con el entorno 
===

Ver la relación con el entorno del [Instalador no-live](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/system_spec_no_live_installer|Instalador_no-live-%5BGuadalinex-V4%5D).

--- 
