 Integración con dispositivos móviles (Noodle) 
==

 * **Coordinación**: Gumersindo Coronel
 * **Responsable**: Ernesto Revilla Derksen
 * **Implicados**: Gabriel Rodríguez Alberich, Ernesto Revilla Derksen
 * **Dependencias**: [Selección de aplicaciones](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/system_spec_apps_selection%7CSelecci%C3%B3n_de_aplicaciones-%5BGuadalinex-V4%5D), [Guía de usuario](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/common_spec_user_guide%7CGuia_de_usuario-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Escritorio
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Facilitar al usuario la sincronización de los datos PIM entre Evolution y un conjunto de dispositivos móviles.

--- 

 ¿Por qué? 
===

 Justificación 
====

El mercado de la informática móvil es cada vez una realidad más importante, y por ello Guadalinex v4 debe facilitar en la medida de lo posible la sincronización de los datos de organización personal (contactos, calendario, tareas) con los dispositivos móviles más utilizados.

--- 

 ¿Cómo? 
===

 Casos de uso 
====


 - Alicia quiere sincronizar sus datos PIM de Evolution con su PDA para consultarlos en la calle.
 - Roberto desea sincronizar sus citas y contactos privados con el servidor de groupware OpenGroupware.org de la oficina.
 - Pepe desea sincronizar las citas y los contactos de su Smartphone con Evolution.

 Requisitos 
====

| Requisito      | Probabilidad       |
|---|---|
 Sincronización de Evolution y PocketPC   |  100%  |
 Integración de Evolution con OpenGroupware   |  100%  |
 Empaquetación de OpenGroupware para Guadalinex   |  75%  |


 Diseño 
====

 Sincronización de Evolution y PocketPC 
=====

Se pretende ofrecer al usuario final una solución de sincronización basada en [OpenSync](http:www.opensync.org/), la plataforma de sincronización llamada a sustituír a MultiSync. OpenSync integra a MultiSync >0.9 como interfaz gráfica de usuario, sobre el motor de sincronización y arquitectura de plugins que sirve el primero. Es una evolución de MultiSync <0.8 (usado en [Noodle <=0.2](http:noodle.yacoi.com/devel/roadmap/)) que era una arquitectura monolítica de interfaz gráfica, motor de sincronización y plugins, compleja y poco flexible.

En Noodle <0.2 se utilizó [SyncCE](http:sourceforge.net/project/showfiles.php?group_id=30550&package_id=22569) como método de comunicación entre un entorno GNU/Linux y MS Pocket OutLook, cliente PIM nativa en una PocketPC. El proyecto completó todas las sincronizaciones posibles [PocketPC<->Evo](http:people.yaco.es/~vigu/noodle/). Se analizará para Noodle >0.2 la posibilidad de usar [SyncML](http:www.openmobilealliance.org/tech/affiliates/syncml/syncmlindex.html), dado que en los últimos años ha pasado a ser un estandar de facto, con implementaciones libres muy completas para múltiples clientes (handhelds PCs y desktops) y de gran calidad como [Funambol](http:www.funambol.com/opensource/). Por otra parte, SynCE es un proyecto sin continuidad, abandonado por el coordinador del proyecto y sin soporte en OpenSync.

Se estudiará la viabilidad de empaquetar e integrar, o al menos documentar, Funambol en Guadalinex que, junto con el plugin de SyncML de OpenSync, o [SyncEvolution](http:www.estamos.de/projects/SyncML/), ofrecería una solución de sincronización más orientada a entornos corporativos. En su defecto se ofrefería documentación para sincronizar Evolution con un servicio externo como [ScheduleWorld](http:www.scheduleworld.com).

También se pretende implementar un actor de Hermes que detectaría la conexión de un PocketPC y ofrecería la posibilidad de sincronizar y/o mostrar la documentación relativa.

 Integración de Evolution con OpenGroupware 
=====

El estado actual es el siguiente. Evolution disponía de [Evolution-GroupDAV](http:www.opengroupware.org/en/projects/evolution/index.html), un conector que le servía para interactuar con OpenGroupware mediante el protocolo [GroupDAV](http:www.groupdav.org/). Este conector, que se desarrolló como subproyecto de Noodle, dejó de funcionar allá por la versión 2.2 de Evolution, por cambios de la API, contemplando [casi todos](http:people.yaco.es/~vigu/noodle/) los tipos de sincronización Evo<->OGo. Sin embargo, [recientemente](http:mail.opengroupware.org/pipermail/evolution/2006-August/000584.html) ha habido actividad en este sentido y parece que hay gente trabajando en ello y se planea una actualización en poco tiempo, aunque no se ha dado un plazo.

Por otro lado, Evolution ya dispone de soporte de [CalDAV](http:www.caldav.org/), protocolo que de momento **no** está soportado por OpenGroupware, pero el soporte está siendo desarrollado ahora mismo.

El curso de acción propuesto es estudiar el estado de funcionamiento de estas dos alternativas en la actualidad o en un futuro próximo para valorar si alguna de las dos es adoptable. En su defecto, la integración se limitaría a la recolección de datos de calendario y contacto mediante HTTP, en la que Evolution actuaría como lector unidireccional de OpenGroupware.

 Empaquetación de OpenGroupware para Guadalinex 
=====

Se pretende integrar y adaptar los [paquetes Debian](http:download.opengroupware.org/) de OpenGroupware en Guadalinex.

 Dispositivos necesarios 
===

 * Un smarphone de Nokia, serie 60.
 * Un smarphone de Nokia, serie E.
 * Una BlackBerry.
 * Un PocketPC moderno.
 * Un Palm reciente.

 Otros elementos a tener en cuenta 
===

 * [Sincronizar ScheduleWorld y Evolution](http:bulma.net/body.phtml?nIdNoticia=2328)

 Mesa de trabajo del ECG 
===

 Resumen 
====

*Protocolos de comunicación:**
 * SyncML es el estándar de facto más utilizado y con más proyección de futuro. Es el que menos problemas da.
 * SyncCE ofrece mucha funcionalidad para PocketPC pero es muy inestable y se suele colgar bastante.
 * El problema de SyncML es que las funcionalidades avanzadas de los dispositivos móviles no están soportadas al ser un protocolo que se basa en la filosofía de cubrir el ''máximo común denominador'' entre los dispositivos.
 * En principio SyncML solo funciona sobre http (TCP/IP) aunque hay que investigar si podría funcionar sobre conexiones serie simples.

*Aplicaciones de trabajo en grupo:**
 * OpenGroupware.Org paree ser la suite de trabajo en grupo más completa en cuanto a funcionalidad y protocolos soportados pero tiene el inconveniente de estar programada en Objetive C. Esto limita mucho la posibilidad de adaptarlo y modificarlo para necesidades concretas ya que no hay mucha gente que conozca Objetive C.
 * Gente de la mesa sugiere que se utilicen otras suites basadas en otros lenguajes más accesibles como PHP ya que afirman que si se utiliza OGO mucha gente simplemente no hara contribuciones.
 * Al final se ha llegado al acuerdo de que lo mejor es apostar por protocolos de comunicación estándares como GroupDav y que sean las aplicaciones las que implementen dichos protocolos. Como OGO tiene soporte para GroupDav se propone empaquetarlo para Guadalinex v4 a lo que la gente no ve inconveniente.
 * Por otro lado está Funambol, una aplicación cliente-servidor en Java que es interesante para entornos corporativos donde la información de sincronización de los dispositivos móviles debe estar disponible para mucha gente.

*Aplicaciones de escritorio:**
 * Todo el mundo está de acuerdo en utilizar Evolution para sincronizar datos de dispositivos móviles y también de aplicaciones de trabajo en grupo

*Multisync vs Opensync:**
 * Multisync ha cambiado de arquitectura y ahora mismo solo corresponde con la interfaz gráfica del antiguo multisync (<0.8). El nuevo sistema se llama OpenSync y debido al cambio de arquitectura algunos plugins del antiguo multisync no funcionan o funcionan peor que antes. En cualquier caso es una situación transitoria.

*Ideas y opiniones de Vodafone:**
 * Para ellos el problema en Linux es la enorme diversidad de aplicaciones y librerías. Esto hace que les cueste decidirse por una concreta
 * Según ellos Blackberry es el mejor dispositivo móvil del mercado y las aplicaciones (propietarias) que sirven para sincronizarlo con el PC son muy buenas. Están trabajando en un desarrollo para sincronizar Blackberry con Funambol que no estará listo para Guadalinex v4 pero que puede estarlo para la siguiente versión y están estudiando la posibilidad de liberarlo.
 * Comentan la existencia de algunos problemas para liberar ciertos los desarrollos que tienen hechos para soportar varios de sus dispositivos, aunque van a estudiarlo
 * Ante la réplica de que no hay excusa para usar protocolos de comunicación estándares y documentados (abiertos) no contestan
 * Lo que si tienen muy claro es que hay que apostar por las tecnologías PUSH. Básicamente es utilizar protocolos asíncronos porque tienen la gran ventaja de que ahorran mucha energía en los dispositivos móviles y por tanto, alargan la duración de las baterias.

 Conclusiones de la mesa de trabajo 
====

 * SyncML es el estandar actual mas prometedor
 * Para simplificar los escenarios de conectividad se establece OpenSync como elemento central y dispondra de plugins para otros sistemas:
   * Synce para conexiones serie
   * SyncML para conexiones TCP/IP
   * Evolution para sincronizar datos en el escritorio
 * Se sincronizará Evolution y OpenGroupware.Org mediante el protocolo GroupDAV usando el conector Evolution-GroupDAV y corrigiendolo si fuera necesario
 * Se empaquetara OpenGroupware.Org y se distribuira en un cd suplementario o en el repositorio de paquetes de Guadalinex
 * Se realizara un documento acerca de la instalacion Funambol en Guadalinex

 Esquema de componentes involucrados 
====



<img src="/guadalinex-archive/guadalinex-v4/wiki/media/ecg/esquema-sincronizacion-dispositivos.png" />
