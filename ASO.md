Lo primero de todo será hacer un _**inventariado**_ de los servidores que tenemos disponibles.
![Invent](https://fotos.subefotos.com/4828b07e356fc4b8dc0155de2ab9c6f9o.png)

**Instalación y configuración de los servidores** de Pother y **Configuración de Rapberrys**.

![](https://fotos.subefotos.com/3da802f6c6bd83a13bee504eca7c0790o.jpg)

Solución para los problemas con los permisos. Cambiamos los grupos y damos permisos para que solo nuestro grupo pueda modificar:

![](https://fotos.subefotos.com/d585b438efdb1ff88dfc37cc0f962ed1o.png)

**_Copias de seguridad programadas desde crontab:_** 10 18 tar -zcvf /home/cod1/bak/homecod1.tgz /home/cod1 && scp /home/cod1/bak/homecod1.tgz 192.168.1.6:/mnt/greyjoy/bak/cod/cod1/homecod1.tgz

Instalación de DNS y Directorio Activo en Targaryen. Después lo hemos configurado y hemos creado las GPO.

_**Problema con Lannister -->**_ Al final hemos utilizado una Raspberry con Ubuntu 14.04 para instalar después el proxy (Squid3).

Instalación de SAMBA para compartir recursos y acceso remoto mediante escritorio remoto de Windows. En Ubuntu usaremos RDP/VNC.

_**Script PHP para la rotación de las copias de seguridad.**_

