 e-Administración 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: Ernesto Revilla Derksen
 * **Implicados**: Ernesto Revilla Derksen, Gabriel Rodríguez Alberich
 * **Dependencias**: [Selección de aplicaciones](https://github.com/junta-de-andalucia/guadalinex-v4/wiki/system_spec_apps_selection%7CSelecci%C3%B3n_de_aplicaciones-%5BGuadalinex-V4%5D), [common_spec_user_guide|Guía de usuario]((https://github.com/junta-de-andalucia/guadalinex-v4/wiki/common_spec_user_guide%7CGuia_de_usuario-%5BGuadalinex-V4%5D))
 * **Categoría[s]**: Escritorio, Paquetería
 * **Estado**: Validado

--- 

 ¿Qué? 
===

 Descripción 
====

Dotar a Guadalinex v4 de una serie de facilidades para simplificar la interacción del usuario con la e-Administración andaluza.

--- 

 ¿Por qué? 
===

 Justificación 
====

La Administración provee de una infraestructura para posibilitar la comunicación electrónica del ciudadano con la Administración, pero esto implica el uso de conceptos como *firma digital* o *certificado digital*, que son de difícil comprensión para el usuario medio. Se pretende facilitar la integración del certificado digital en las aplicaciones de Guadalinex en que apliquen, con la posibilidad de portar el certificado en un contenedor externo.

--- 

 ¿Cómo? 
===

 Casos de uso 
====

 Web 
=====

 * Alice necesita hacer la declaración de la renta a través de Internet.
 * Bob quiere pedir un informe de vida laboral a la Seguridad Social a través de Internet.
 * Pepe quiere renovar el paro en la oficina virtual del Servicio Andaluz de Empleo.
 * Marta necesita un certificado de empadronamiento del Ayuntamiento de Sevilla.

 Correo electrónico 
=====

 * Alice desea enviar un correo electrónico firmado digitalmente.
 * Bob quiere cifrar un mensaje de correo electrónico a su amiga Alice.

 Oficina 
=====

 * Alice quiere firmar digitalmente un documento de OpenOffice.

 Requisitos 
====
El sistema ha de:
 * reconocer los lectores de tarjetas más habituales (Junta Andalucía)
 * reconocer las tarjetas criptográficas más habituales usadas por la FNMT
 * facilitar el uso de certificados digitales, con una única instalación/configuración del certificado privado para Firefox/Mozilla, Evolution, OpenOffice
 * detectar si una llave USB tiene certificado digital en directorio raíz o subdirectorio (/cert)
 * ofrecer ayuda al usuario acerca de certificados y firmas digitales y tarjetas/lectores de tarjetas

 Diseño 
====
 * mejorar detección de dispositivos de hermes, con instalación automática de los paquetes requeridos
 * unificación de la BD de certificados para uso con Mozilla/Firefox, Evolution y OpenOffice
 * crear documento de Ayuda/Howto para usuarios finales (explicando brevemente los conceptos)
 * documentar estado del arte de firma de PDFs.

 Implementación 
====
 * lista de dispositivos de tarjetas más usuales.
 * Actores hermes para lectores: instalación de paquetes, conversión certificado .crt a .pem ?
 * actualizar BD de tarjetas reconocidas y pruebas
 * crear HOWTO/Ayuda para GV4
 * documentar estudio de arte de firma de PDFs. (¿cómo lo hace acrobat?)

 Estado actual 
====

Linux tiene un buen soporte de certificados digitales, aunque su integración con las distintas aplicaciones no es sencilla ni directa (no mucho menos que en otros sistemas privativos).

El soporte para el navegador Firefox o Mozilla es el más conseguido, ya que la mayoría de las aplicaciones que usan certificación digital son basadas en web, y desde la propia FNMT se explica cómo instalar el certificado en el navegador (el propio proceso para conseguir el certificado digital personal se realiza mediante web). Para instalar certificados en el anillo de Firefox sin necesidad de usar Firefox (para poder hacerlo automáticamente desde un script, por ejemplo), el proyecto Mozilla proporciona las utilidades NSS (ver **Otros elementos a tener en cuenta**).

Evolution también utiliza un anillo de certificados en formato Berkeley DB mediante la librería NSS, así que aunque guarda sus ficheros en un directorio aparte, en principio se podrían integrar con las de Firefox (mediante enlaces simbólicos a un anillo padre, p. ej. en ''~/.ssl/'').

dem con OpenOffice.

Para transformar los certificados entre varios formatos (DER, PEM, P12) nos vale la utilidad openssl, en el paquete del mismo nombre.
---

 Documentación relevante 
===

 * Mirar [[http:open.itworld.com/5037/book_050425firefoxhacks/page_1.html|Chapter 2: Security]], concretamente el hack #17, de **Firefox Hacks** para una explicación de cómo manejar los certificados de Firefox desde la línea de comandos.
 * [[http:www.mozilla.org/projects/security/pki/nss/tools/index.html|NSS Security Tools]]
 * ''signtool'' ([[http:docs.sun.com/source/816-5531-10/app_sign.htm|doc]]) y ''certutil'' ([[http:www.mozilla.org/projects/security/pki/nss/tools/certutil.html|doc]]) están dentro del ''paquete libnss3-tools (dentro del repositorio Universe)''
 * [[http:oasis.dit.upm.es/~jantonio/firmadigital/|Certificados FNMT en Linux Mini-HOWTO]]
 * [[http:vradick.blogspot.com/2006/04/uso-prctico-de-certificado-digital.html|La morada de Vradick: Uso práctico de un certificado digital]]
 * [[http:vradick.blogspot.com/2006/01/utilizar-tarjeta-criptogrfica-en.html|Utilizar tarjeta criptográfica en GNU/Linux]]
 * [[http:vradick.blogspot.com/2006/01/instalar-driver-omnikey-cardman-2020.html|Instalar driver Omnikey CardMan 2020 usb]]
 * [[http:www.c3po.es/pv_ltc31.html|Instalación lectores C3PO en Linux]]
 * [[http:opensc-ceres.software-libre.org/|OpenSC-Ceres]]
 * [[http:www.kriptopolis.org/node/2399|Opinión de OpenSC-Ceres y FNMT con GNU/Linux]]
 * [[http:oasis.dit.upm.es/~jantonio/opensc-ceres/|Sitio alternativo para descargar OpenSC-Ceres]]
 * [[http:www.dnielectronico.es/descargas/PKCS11_para_Sistemas_Unix/index.html|Soporte GNU/Linux para e-DNI en Ministerio Interior]]

---

 Mesa de trabajo del ECG 
===

 Resumen 
=====

Lo que más le interesa a la gente es que se puedan usar las tarjetas criptográficas para lo cual tienen que funcionar un cojunto de capas hardware/software:

 * En la capa más baja de todo el sistema hay que asegurarse de que al menos los lectores criptográficos más utilizados funcionen. Parece que en la Junta se usan los de la marca C3PO y según el modelo hay algunos que funcionan sin muchos problemas y otros en los que hay que parchear el kernel. Nos comentan que en Cádiz se ha puesto en marcha el proceso de firma digital pero que no saben la marca de los lectores de tarjetas aún y se temen de que los finalmente elegidos no funcionen en Linux.
 * La siguiente capa es la que se encarga de leer las tarjetas criptográficas. Hay dos librerías conocidas: openceres y opensc. Parece que la librería openceres funcionaba antes pero no se sabe muy bien si con los kernels actuales funciona.
 * La última capa implicada es la que se encarga de leer el certificado que se encuentra en la tarjeta criptográfica para lo cual que será necesaria la colaboración con la FNMT y el Ministerio del Interior. Se propone contactar con Hispalinux para iniciar la colaboración.

Un representante de la distribución Molinux (de Castilla la Mancha) está muy interesado en que este proyecto tenga éxito y se ofrece para colaborar y compartir los resultados.

Otro punto importante es dar a conocer al usuario las posibilidades del certificado digital. Es decir, proporcionarle una lista de los trámites de la Junta de Andalucía que puede realizar con su certificado. Idealmente habría una página de la propia Junta de Andalucía que ofreciera esta información y desde Guadalinex v4 se proporcionaría un enlace rápido a dicha página.

El DNI digital está previsto para el 2007 y debemos adelantarnos a su salida para que Guadalinex v4 funcione correctamente con él.

La lista de aplicaciones que debe tener integración con el certificado digital es:

 * Navegador: Firefox.
 * Programa de correo electrónico: Evolution.
 * Suite ofimática: OpenOffice
 * También se sugiere que se pueda iniciar una sesión en el PC usando la tarjeta criptográfica correspondiente. Este último punto sería opcional.

El certificado digital se puede almacenar en distintos sitios:

 * En el disco duro
 * En un dispositivo de almacenamiento externo usb
 * En una tarjeta criptográfica
 * En el futuro también se podrá ubicar en el teléfono móvil. En este caso la conexión entre el teléfono y el ordenador se haría con un cable ya que conexiones por radio podrían implicar problemas de seguridad que siempre tenemos que evitar ante algo tan delicado como un certificado digital.


 Conclusiones 
=====

Lista de tareas por hacer:

 * Elaborar una lista de los tipos y modelos concretos de lectores smartcard mas utilizados
 * Estudiar la compatiblidad de los dispositivos más difundidos con Guadalinex
 * Revisar el estado de la librerias necesarias: openceres y opensc, libccid, pcscd, etc.
 * Recoger los requisitos del kernel con respecto a: a) la deteccion y funcionamiento del dispositvo y b) los requisitos criptograficos
 * Tanto la detección del lector de tarjetas como la inserción de la tarjeta criptográfica se hará a través del software Hermes
 * Unificar los almacenamientos de certificados para el Firefox, Evolution y OpenOffice: debe funcionar en modo escritorio y en modo live:
     * Uso del certificado que este instalado a traves del navegador
     * Uso de llave USB
     * Uso de tarjeta criptografica
 * Revision del estado del arte de la firma de documentos PDF
 * Documentacion para el usuario final: inspirar confianza para el uso del certificado digital y dar consejos para que la experiencia sea agradable
 * Pedir a Hispalinux que solicite a Ceres que tenga un centro de soporte Linux
 * DNI Digital: obtener informacion (Junta Andalucia, Ministerio del Interior, ...) para preparar a la ciudadania
 * Es interesante estudiar la posibilidad de autentificar al usuario en el sistema con una tarjeta smartcard

