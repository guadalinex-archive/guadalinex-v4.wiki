 Guía de generación 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: Carlos Parra Camargo
 * **Implicados**: 
 * **Dependencias**: [Sistema de generación](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/system_spec_generation_system|Sistema_de_generación-%5BGuadalinex-V4%5D), [Elegir el sistema de personalización (CDD, dpsyco, artwork ....)](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/development_spec_choose_branding_system_%7C_Elegir_el_sistema_de_personalizaci%C3%B3n_(CDD,_dpsyco,_artwork_....)-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Documentación, Sistema de generación, Paquetería.
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

La presente especificación describe una guía que describirá cómo generar Guadalinex v4.

--- 

 ¿Por qué? 
===

 Justificación 
====

Desde sus orígenes, Guadalinex se ha convertido en la base de otras distribuciones. Es necesario facilitar el camino a las derivadas de Guadalinex. Con esta guía se hace una apuesta generando documentación de calidad.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * La universidad X quiere generar una distribución con unas características especiales.
 * La comunidad autónoma Y necesita generar una distribución que cubra sus propias necesidades.
 * El usuario Z está interesado en el mundo de la distribuciones y quiere hacer pruebas.

 Requisitos 
====

 * Indicar cómo preparar un sistema de generación.
 * Cubrir el sistema de configuración utilizado en Guadalinex v4.
 * Documentar la arquitectura del sistema de generación.

 Diseño 
====

La guía está orientada a ser una referencia para regenerar Guadalinex. Entre los distintos campos que se van a abarcar se encuentran principalmente dos grandes bloques:

 * Sistema de configuración.
 * Sistema de generación.

El conjunto de la guía proveerá una forma de regenerar Guadalinex v4. Debido a que esta guía no está orientada a usuarios noveles, se presuponen algunos conocimientos del sistema operativo Debian y Ubuntu.

 Implementación 
====

FIXME

--- 

 Relación con el entorno 
===

Es necesario que todo el desarrollo alrededor de las siguientes tareas estén implementadas y probadas.

 * [Sistema de generación](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/system_spec_generation_system|Sistema_de_generación-%5BGuadalinex-V4%5D)
 * [Elegir el sistema de personalización (CDD, dpsyco, artwork ....)](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/development_spec_choose_branding_system_%7C_Elegir_el_sistema_de_personalizaci%C3%B3n_(CDD,_dpsyco,_artwork_....)-%5BGuadalinex-V4%5D)

Los cambios en estos sistemas implicarían un cambio en la guía de generación por tanto sería ideal esperar, como mínimo, a las primeras generaciones de Guadalinex v4 donde ambos sistemas han de estar prácticamente cerrados.

--- 

 Otros elementos a tener en cuenta 
===

El medio de redacción podría ser uno de los siguientes:

 * wiki
 * lyx

--- 
