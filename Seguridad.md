**Explicación ¿por qué es importante la seguridad en el aula del proyecto?**

    La seguridad en un aula donde tendremos los equipos del proyecto es muy importante ya que la entrada de alumnos y profesores de diferentes ámbitos pueden entrar en ellas (puede suceder que entre gente no autorizada). Debido a esto cada usuario tiene una forma de tratar los equipos, diferentes cuentas y formas de acceso a los equipos. Además puede haber material sensible como software, aplicaciones,  bbdd del proyecto y se debe cuidar la E/S a Internet. Todo esto es lo más habitual en el aula 308 y puede haber otro tipo de riesgos que veremos. 

**Seguridad física**

* Control de acceso al aula 308 donde trabajamos: Personas y equipos autorizados tendrán llave para entrar a trabajar en la clase.
* Seguridad de equipos y periféricos que utilizaremos en el proyecto. Las raspis, cables y demás hardware a utilizar están guardados con llave en los armarios.
* Seguridad de la red interna, conexiones y cableado (switches, patch panel, regletas, cables Ethernet, etc.).
* Extintor antiincendios homologado.
* Doble filtro para controlar la electricidad del local con dos cuadros.
* Implementación del SAI (no utilizado en el proyecto).
* Copias de Seguridad en almacenamiento o soporte físico con los servidores (uso de NAS, Almacenamiento Conectado en Red). * Volcamos las copias de seguridad en un periodo de tiempo al servidor.

**Cluster Alta Disponibilidad**
**Monitorización HW de los servidores que utilizamos.**

**Planificación de la Seguridad lógica para los servidores**

**NAS (Ubuntu Server 16.04. Almacenamiento de copias de seguridad)**
* Contraseña de login
* Actualizaciones automáticas
* Comprobar la integridad del sistema con rkhunter
* Configuraciones DNS, IP
* Comprobación de la disponibilidad del sistema (comprobación de puertos, escuchas... con nmap).
* Cifrar copias de seguridad y guardarlas
* Auditoría de seguridad
**Servidor proxy (Ubuntu 16.04) + Firewall → squid 3**
* Contraseña de login
* Actualizaciones automáticas
* Comprobar la integridad del sistema con rkhunter
* Configuraciones DNS, IP
* Comprobación de la disponibilidad del sistema (comprobación de puertos, escuchas... con nmap).
* Auditoría de seguridad
* Firewall: IPTABLES o UFW
**Active Directory (Windows Server 2012, Dominio) → sfc**
* Políticas y directivas de seguridad
* Antivirus para windows
* Contraseña de login
* Actualizaciones automáticas
* Comprobar la integridad del sistema con rkhunter
* Configuraciones DNS, IP
* Comprobación de la disponibilidad del sistema (comprobación de puertos, escuchas... con nmap).
* Auditoría de seguridad
**Raspberry (Pixel y Lite) + Servidor web**
* Seguridad Web
* Certificado SSL
* Cluster de Alta Disponibilidad
* Apache 2 
* Contraseña de login en BBDD (mysql)
* Permisos FTP (no permitir anónimos)
* Actualizaciones automáticas
* Comprobar la integridad del sistema con rkhunter
* Configuraciones DNS, IP
* Comprobación de la disponibilidad del sistema (comprobación de puertos, escuchas... con nmap).
* Auditoría de seguridad

**Seguridad con las contraseñas y datos del equipo COD**
* Una de esas técnicas que podemos utilizar es el uso adecuado de contraseñas que estén compuestas por números, mayúsculas, minúsculas y símbolos.
* Mínimo 8 caracteres 
* El uso de software de seguridad informática como antivirus, firewall, proxy…
* Encriptación de los datos.

**Normas para los componentes de COD en el proyecto integrador**
* Respetar normas en todo momento (no permitir comer, beber o fumar en el aula…)
* Limpieza de los equipos (paños y productos adecuados).
* Sólo acceso de personal autorizado en el proyecto.
* Evitar entrar a páginas de internet poco seguras (el centro puede tener un proxy o utilizar uno externo).
* De cara al usuario de los equipos: Prevención de riesgos laborales (Posición correcta, protector de pantalla, cuidar que los cables estén en buen estado).


**Proxy**
Restricción de páginas web y de palabras
![Configuración](https://fotos.subefotos.com/ec5c3972dfc387feb1f86c7e6ae1eb20o.jpg)

Por último haremos las pruebas de monitoreo y auditoría de seguridad.
La auditoría web la haremos mediante ZAP una vez subida nuestra página al servidor.
