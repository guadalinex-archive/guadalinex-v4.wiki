 Formularios de entrada de datos del instalador Live 
==

 * **Coordinación**: Gumersindo Coronel
 * **Responsable**: Juanje Ojeda
 * **Implicados**:
 * **Dependencias**: [Sistema de Accesibilidad](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/system_Spec_Accesibility_System|Sistema_de_Accesibilidad-%5BGuadalinex-V4%5D)
 * **Categoría[s]**: Instalador-Live, Live, Escritorio, Accesibilidad
 * **Estado**: Validado

---

 ¿Qué? 
===

 Descripción 
====


Definir las preguntas que se le harán al usuario, durante la instalación en modo live, de cara a obtener la información necesaria para poder instalar.

También cómo se formularán dichas preguntas y en qué orden.


---

 ¿Por qué? 
===

 Justificación 
====

Derivada de una primera versión del instalador Live de *Guadalinex V3* se realizó una implementación para ''Ubuntu Dapper'', adaptándolo a sus necesidades. Éstas son más generalistas que las de Guadalinex, así que en esta nueva versión habrá que readaptar el trabajo de Ubuntu a los requerimientos de los usuarios de Guadalinex.

Entre los requerimientos de los usuarios de Guadalinex está el que venga ya de forma predeterminada en castellano y que se obvien aquellas preguntas relacionadas con selección del país, huso horario y demás.

---

 ¿Cómo? 
===

 Casos de uso 
====

 * Pepe se está instalando Guadalinex y quiere definir su nombre de usuario y su contraseña.
 * María tiene un módem y desea que se configure en el nuevo sistema que está instalando.
 * Manuel no sabe que es una partición y le gustaría instalar Guadalinex sin tener que leer varios manuales.
 * Ana es una usuaria avanzada de linux y tiene otros sistemas operativos instalados en su ordenador, así que necesita especificar dónde y cómo instalar la nueva Guadalinex.

 Requisitos 
====

 * Debe existir un backend que acepte los datos necesarios para la instalación.
 * Debe obtenerse los siguientes datos:
   * Nombre del usuario.
   * Nombre del equipo (se podría incluir un nombre por defecto).
   * Clave del usuario.
   * Particiones raíz, home y swap donde instalar.
   * Configuración de la red.
 * Se debe poder configurar, en lo posible, elementos de red como:
   * Ethernet
   * Wireless
   * Módem
 * Debe poder saberse cuál es el estado del disco y las particiones antes y depués de la instalación.
 * Debe poderse parar en cualquier punto de la instalación.
 * Debe poderse modificar cualquier valor, y retroceder en las pantallas si hiciera falta para ello, hasta justo antes de aceptar el comienzo de la copia a disco.
 * Debe aceptar preconfiguraciones (*preseed*)
 * Hay que *humanizar* la selección de disco para GRUB
 * Hay que solucionar la desaparición de la pantalla final y paso a la barra de progreso
 * Hay que bloquear el sistema mientras se lleva a cabo la instalación

 Diseño 
====
TODO



 Implementación 
====
TODO

---

 Relación con el entorno 
===

 * Depende del *backend* del [Development Spec Live Installer|instalador live](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/Development_Spec_Live_Installer|instalador_live-%5BGuadalinex-V4%5D)
 * Debe ser compatible con otros métodos de entrada de datos al backend, tipo ''pressed'', [System Spec Net Installer|Instalador en red](https://github.com/junta-de-andalucia/Guadalinex-V4/wiki/System_Spec_Net_Installer|Instalador_en_red-%5BGuadalinex-V4%5D), etc.

---

 Otros elementos a tener en cuenta 
===

 * Debe reaprovecharse lo más posible del [[https:*wiki.ubuntu.com/Ubiquity|Ubiquity]]

---
