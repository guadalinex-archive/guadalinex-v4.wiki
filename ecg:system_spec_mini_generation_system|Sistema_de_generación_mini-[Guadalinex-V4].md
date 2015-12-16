 Sistema de generación mini 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: Carlos Parra Camargo
 * **Implicados**: 
 * **Dependencias**: [system_spec_generation_system_no_live|Sistema de generación no-live](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/system_spec_generation_system_no_live|Sistema_de_generación_no-live-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Sistema de generación.
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

La presente especificación describe el sistema de generación del medio instalable Guadalinex Mini.

--- 

 ¿Por qué? 
===

 Justificación 
====

El presente sistema de generación inicia la cadena de producción de este pequeño sabor. Tras él vienen el instalador y el escritorio. 

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Juan quiere instalar Guadalinex Mini en su viejo ordenador, necesita un medio para poder hacerlo.

 Requisitos 
====

Idénticos al [Sistema de generación no live](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/system_spec_generation_system_no_live|Sistema_de_generación_no-live-%5BGuadalinex-V4%5D)

 Diseño 
====

Idéntico al [Sistema de generación no live](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/system_spec_generation_system_no_live|Sistema_de_generación_no-live-%5BGuadalinex-V4%5D) salvo que la lista inicial de paquetes que se van a incluir varía puesto que el conjunto de aplicaciones es distinto.

 Implementación 
====

El sistema es el mismo que el [Sistema de generación no live](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/system_spec_generation_system_no_live|Sistema_de_generación_no-live-%5BGuadalinex-V4%5D). 

Hay que plantear dos posibles funcionamientos:
 * una instancia del programa totalmente independiente para cada version (padre y mini), o bien,
 * una misma instancia que gestione la creación de los dos medios.

--- 

 Relación con el entorno 
===

Idéntico al [Sistema de generación no live](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/system_spec_generation_system_no_live|Sistema_de_generación_no-live-%5BGuadalinex-V4%5D).

--- 
