 Integración entre Guadalinex y Ubuntu 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: 
 * **Implicados**: 
 * **Dependencias**: 
 * **Categoría[s]**: 
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Directrices generales para la mejor colaboración, en ambas direcciones, entre Guadalinex y Ubuntu.

Se trata de averiguar cuál es la mejor manera de hacer las cosas en Guadalinex para aprovechar al máximo lo desarrollado para Ubuntu, al tiempo que se desarollan las nuevas funcionalidades de tal forma que sean fácilmente asimilables por Ubuntu.

--- 

 ¿Por qué? 
===

 Justificación 
====

Un objetivo principal en un proyecto de software libre debe ser siempre reaprovechar al máximo los esfuerzos realizados en otros proyectos, sobre todo si son proyectos de los que se deriva.

Al margen de esto, siempre es más que deseable que si se desarrolla alguna nueva funcionalidad para un sistema del que se parte, ésta se devuelva a la fuente.

Pero no siempre es fácil la integración de cambios hechos por proyectos derivados, por eso es importante establecer un protocolo de comunicación entre ambos proyectos.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * Ubuntu actualiza un paquete en la distro padre que use guadalinex.
 * Guadalinex corrige un paquete que pertenece a Ubuntu.
 * Hay un problema en la aplicación X que sucede en Guadalinex y Ubuntu -> coordinación.
 * Se quiere actualizar el sistema live, pero aprovechando al máximo el trabajo realizado para el *casper* de Ubuntu. Y a ser posible, subir las mejoras que se hagan al sistema a Ubuntu.
 * Se quiere partir del instalador para el sistema live *ubiquity* para implementar nuevas funcionalidades y mejorar su usabilidad, pero con la idea de que se puedan reaprovechar por Ubuntu posteriormente.
 * Se va a actualizar y mejorar el sistema de notificación de hardware *Hermes*, pero siempre desde la prespectiva de que sea posible integrarlo en Ubuntu.

 Requisitos 
====

El protocolo que se decida debe cumplir las siguientes condiciones:

 * Permita cumpir los requerimientos de Guadalinex.
 * Defina la manera correcta de generar código, documentación, traducciones y paquetes, para ser admitidos por los criterios de calidad de Ubuntu.
 * No sólo los problemas con sus soluciones han de llegar a Ubuntu, sino que las mejoras también deben llegar o al menos ser notificadas.

 Diseño 
====

Debería existir algún tipo de acuerdo informal, entre Ubuntu y Guadalinex, de que, si se sigue este protocolo, se intentarán integrar los desarrollos hechos por Guadalinex que lo cumplan.

Se deberían establecer unos sencillos documentos que describan la manera correcta de realizar las siguientes tareas y comprobar que cumplen las metodologías de Ubuntu:
 * Internacionalización
 * Empaquetado
 * Documentación
 * Codificación
 * Control de calidad y seguridad

* Plan de acción **
 * **Problema común para Guadalinex y Ubuntu.**
   * 1ª Fase: Una vez notificado un problema en Guadalinex que comparte con su distribución padre se procede a una busqueda de información en upstream (Ubuntu, gnome o ente que corresponda).
   * 2ª Fase: Si no existe una solución en upstream se analiza si tiene cabida e importancia la implementación del parche.
   * 3ª Fase: Una vez implementada una solución, comienza una fase de notificación de la solución.

* Casos concretos **
 * **Además de esta colaboración a nivel genérica, hay casos concretos que requieren atención especial, com por ejemplo:**

 * [Mejora selección de actores](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/development_spec_actor_select%7CMejora_selecci%C3%B3n_de_actores-%5BGuadalinex-V4%5D)
 * [Instalador Live](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/development_spec_live_installer|Instalador_Live-%5BGuadalinex-V4%5D)
 * [development_spec_live_installer_partitioner|Sistema de particionado](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/development_spec_live_installer_partitioner|Sistema_de_particionado-%5BGuadalinex-V4%5D)
 * [development_spec_live_installer_net_config|Configuración de la red del particionador live](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/development_spec_live_installer_net_config|Configuración_de_la_red_del_particionador_live-%5BGuadalinex-V4%5D)
 * [development_spec_choose_branding_system|Elegir el sistema de personalización (CDD, dpsyco, artwork ....)](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/development_spec_choose_branding_system|Elegir_el_sistema_de_personalización_(CDD,_dpsyco,_artwork_....)-%5BGuadalinex-V4%5D)

Puntos de colaboración con Ubuntu:
 * Reportando bugs en pro de la madurez. La interactuación del sistema de control de errores de guadalinex con malone es el punto clave. Debido a que mantis no está soportado por launchpad se proponen dos vías de actuación:
   * Cambio de mantis por un sistema de ticketing preparado para interactuar con launchpad
   * Desarrollo de la capa de interactuación de launchpad-mantis
 * Nuevos desarrollos que aporte nuevas funcionalidades. Podría usarse el sistema de especificaciones de launchpad, blueprint para ir notificando el estado de las aplicaciones/desarrollos. Esta mini especificación debería llevarse en inglés.
 * Soporte y garantías.
 * Documentación. Es común que la documentación sea útil a la distribución padre.
 * Traducciones. El uso de rosetta directamente ayudaría a la distribución padre. También cabe la posibilidad de usar rosetta con los paquetes de guadalinex que no existen en ubuntu. Para ello habría que dar de alta guadalinex como producto en launchpad, subir los .po y se obtendrían las salidas de forma manual.



 
