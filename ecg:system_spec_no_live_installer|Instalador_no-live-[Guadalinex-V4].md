 Instalador no live 
==

 * **Coordinación**: Carlos Parra Camargo
 * **Responsable**: Carlos Parra Camargo
 * **Implicados**: 
 * **Dependencias**: [Sistema de generación no-live](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/system_spec_generation_system_no_live|Sistema_de_generación_no-live-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Instalador no live.
 * **Estado**: Validado
   
--- 

 ¿Qué? 
===

 Descripción 
====

La presente descripción técnica plantea una solución completa al sistema de instalación basado en debian-installer. Se pretende crear un equivalante al denominado por Ubuntu 'Alternate Install CD' continuando así con la familia de instaladores iniciados en Guadalinex v3.

 ¿Por qué? 
===

 Justificación 
====

debian-installer es un proyecto maduro con una gran experiencia y gran soporte para multitud de hardware. El sistema live, mucho más atractivo visualmente, puede ser un arma de doble filo para hardware exótico dejando a algunos equipos sin posibilidad de instalación. 

Este sistema, al estar basado en texto, pretende garantizar un amplio conjunto de equipos en los que puede instalarse el sistema operativo.

La riqueza de funcionalidades que giran alrededor de debian-installer es otro de sus puntos fuertes.
--- 

 ¿Cómo? 
===

 Casos de uso 
====

 * La persona X tiene una tarjeta gráfica exótica y no puede instalar Guadalinex v4 con el sistema live.
 * La persona Y necesita algunas de las funcionalidades extras que aporta el sistema debian-installer.
 * La persona Z quiere instalar directamente el sistema operativo y no requiere cargar previamente el modo live.

 Requisitos 
====

 * Sistema de configuración de red
 * Dar de alta al usuario principal del sistema
 * Particionar
 * Instalar un gestor de arranque del sistema
 * Pre-configurar todas las respuestas óptimas para un hispanoparlante.
 * Añadir mensajes informátivos:
    * Al comienzo de la instalación.
    * Antes del particionado.
    * Antes de la instalación del gestor de arranque.
 * Coordinar los distintos puntos de instalación tal y como lo hace el sistema live.
 * Debe permitir la carga de módulos adicionales (si d-i lo permite de forma sencilla)

 Diseño 
====

debian-installer está organizado mediante módulos. Cada módulo está empaquetado en micro paquetes, cada uno de éstos son denominados como un "udeb".

Para cubrir los requisitos mencionados habrá que:

 * añadir módulos.
 * modificar módulos.
 * borrar módulos.

Los udebs tienen una estructura jerárquica en la que unos tienen dependencias sobre otros. Y no sólo eso, también tienen distintos niveles de precedencias. Esto es así para establecer un orden de aparición en el sistema de instalación.

Fases de desarrollo:

 1ª Fase: Recopilación de módulos y réplica del instalador 
=====

 * Localizar los udebs usados en el instalador de la distribución padre.
 * Obtener tanto los binarios como las fuentes.
 * Generar una primera réplica del instalado de la distribución padre.

 2ª Fase: Desarrollo, Integración y configuración de módulos 
=====

*Desarrollo de módulos informátivos**
 1. Módulo de inicio.
    * Texto de bienvenida.
    * Estimación de tiempo de la instalación.
 2. Módulo de información pre-partman.
 3. Módulo de información pre-grub.

*Configuración de módulos**
Toda configuración quedará plasmada a través del sistema de debconf.
Una fuente importante de configuración será el sistema preseed.

Importante: Hay una serie de módulos donde el preseed no llega. En concreto son todos los módulos de carga "temprana". Para configurar/incluir/quitar estos módulos es necesario regenerar el sistema de arranque.

*Eliminación de módulos**
Se analizarán y detectarán los módulos prescindibles para evaluar su posible descarte.

*Reordenación de módulos**
Es importante que el instalador live y el presente tengan un proceso similar de instalación. Para ello, probablemente haya que cambiar las prioridades de ciertos módulos.

 3ª Fase: Elementos externos a módulos 
=====

 * isolinux
   * imagen
   * textos
 * contenido extra del medio (documentación, herramientas de arranque, ...)

 4ª Fase: Pruebas 
=====

Una vez que se haya generado la primera versión, comenzará un banco de pruebas que tendrá especial atención a:

 * Veracidad del tiempo estimado al inicio de la instalación.
 * Soporte de hardware.
 * Preselecciones mediante debconf.
 * Sistema de arranque.

 Implementación 
====

FIXME

--- 

 Relación con el entorno 
===

 * Si el sistema de generación no live no funciona correctamente, el instalador no live será propenso a errores.
 * Con cierta periocidad, los errores de entrada y salida pueden estar presentes. Es menester identificarlos para no confundirlos con fallos técnicos.
 * Es de gran importancia el funcionamiento correcto del instalador puesto que se entiende que detrás del sistema de generación, el instalador es el segundo elemento en la cadena de producción y por tanto hay muchos elementos detrás que dependen de él.
 * Este sistema no deja de ser redundante con el sistema live puesto que ambos obtienen el mismo sistema operativo final instalado. 

--- 

 Otros elementos a tener en cuenta 
===

 * Nuevas características de debian installer respecto a la rc2
 * Educación hace uso de instalaciones masivas en red usando debian installer. 

--- 
