# UNIDAD 1

## Fundamentos de Linux

### Introducción a Sistemas Operativos

* Definiciòn de Kernel: 
Es el compente central y fundamental de un sistema Linux. Es el principal encargado de intermediar entre el hardware y el software del computador o servidor.
Entre sus principales funciones están:
  - Gestiona la asignación de la memoria RAM asignando y liberando el recurso según las aplicaciones.
  - Gestiona la asignración de la CPU decidiendo que programa lo usa y por cuanto tiempo.
  - Establece comunicación entre el hardware (disco de almacenamiento, periféricos de entrada y salida, entre otros) mediante controladores (Drivers).
  - Contralo los permisos para que los programas no puedan acceder al hardware sin autorización.

* Definición de Shell:
Es la interfaz que permite la comunicación entre el usuario y el kernel mediante una ventana de comandos.
Entre sus principales funciones tenemos:
  - Permite configurar y controlar el sistema mediante comandos ejecutados en una ventana terminal.
  - Permite la creación de scripts para la ejecución automática de tareas.
  - Permite gestionar las variables del sistema como permisos de archivos y directorios.

* Kernel vs Shell
Entre las principales diferencias entre ambos componentes tenemos:
  - El Kernel interactua directamente con el hardware mientras que el shell interactua directamente con el usuario.
  - El Kernel funciona en segundo plano mientras que el shell funciona en primer plano esperando los comandos del usuario.
  - En un equipo, el Kernel es único mientras que puede haber varios shell.

### Historia y Evolución de Linux

Para entender la historia de Linux, es importante iniciar conociendo sobre  Unix. Unix es un sistema operativo potente desarrollado por Bell. Al ser un sistema potente se popularizo rápidamente entre las grandes empresas y, por este motivo, se volvió comercial y costoso.
Posteriormente, Richard Stallman  inició el proyecto GNU con el objetivo de crear un sistema operativo libre, de codigo avierto y totalmente compatible con Unix. Obtuvieron grandes avances; sin embargo, faltaba algo muy importante que es el Kernel.
En 1991, Linus Torvald desarrolló un kernel como proyecto personal con el objetivo de obtener un sistema operativo de tipo Unix en su computador personal. A dicho kernel lo llamó como Linux.
Al combinar el kernel desarrollado por Linus con las herramientas de GNU se dió el nacimiento de un nuevo sistema operativo gratuito (codigo abierto) y funcional. 

### Distribuciones Linux

Existen 3 grandes familias que agrupan las principales distribuciones de Linux.

* Familia Debian
  - Debian: Utilizado en servidores web e infraestructura crítica por su gran estabilidad.
  - Ubuntu: Basado en Debian, se usa principalmente en computadores de escritorio y servidores en la nube como AWS, Azure y Google Cloud.
  - Linux Mint: Basado en Ubuntu, se usa principalmente en computadores de escritorio por la facilidad que ofrece su interfaz visual.

* Familia Red Hat:
  - Red Hat Enterprise Linux: Es de pago y es muy utilizado en grandes corporaciones financieras y de telecomunicaciones.
  - Fedora: Es utilizado para realizar las pruebas de nuevas tecnologías antes de pasar a RHEL, por lo tanto es muy utilizado por desarrolladores de software.

* Familia Arch
  - Arch Linux: Es utilizado por usuarios avanzados que desean personalizar cada componenten de su PC debido a su modelo rolling release e insalación desde cero.
  - SteamOS: Basada en Arch, se utiliza exclusivamente en entornos de videojuegos y consolas Steam.

* Otras distribuciones destacas:
  - Kali Linux: Es utilizada para entornos de ciberseguridad y hacking ético.
  - Alpine Linux: Es utilizada para el despliegue de Docker y microservicios debido a que es extremandamente ligero.

### Ventajas de Linux
 
Entre las principales ventajas de Linux tenemos:

* Open Source: No es necesario el pago de una licencia para su uso y cualquiera puede realizar o personalizar el código fuente.
* Seguro: La gestión de usuarios facilita limitar los accesos y permisos. Ademas, se encuentra en constante revisión contra malware y virus por parte de la comunidad.
* Bajo consumo de recursos: No exige recursos potentes para obtener un funcionamiento fluido y veloz.
* Gestión de software: Mediante la gestión de paquetes permite la instalación, actualización y desintalación de programas mediante comandos sencillos.
 

