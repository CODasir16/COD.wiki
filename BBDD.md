Diagrama Chen, modelo entidad-relación:
![DiagramaChen](https://fotos.subefotos.com/0eda0ae540477919a6f9116a44db52b9o.png)

Creación de la BBDD. Para ello crearemos un script .sql que insertaremos a las Raspberrys. Este modelo que contendrá a los usuarios dentro de un grupo que nos dirá si son administradores o son usuarios normales de dicha base de datos.
![Script](https://fotos.subefotos.com/044ed541345f0b1f0dac51c367477477o.jpg)

Además tendremos un CRUD donde gestionaremos los usuarios y serán redirigidos a la web o a la parte administrativa. Crearemos ahí los usuarios de la web, desde el registro CRUD y tendremos un admin. Para que sea seguro estará cifrado mediante HASH.