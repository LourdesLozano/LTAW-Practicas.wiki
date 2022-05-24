
![](https://github.com/LourdesLozano/LTAW-Practicas/blob/main/P0/wiki/p2.png)

## Documentación técnica

### Front-end
* La tienda deberá tener al menos una página principal donde se muestren todos los productos disponibles (Al menos debe haber 3 productos). Cada producto tendrá su propia página donde aparecerá toda su información (que se leerá de la base de datos) y un botón para añadir al carrito de la compra. Deberá tener una página para hacer el login del usuario, y otra para hacer el procesamiento del pedido

### Usuarios
* En la tienda debe haber al menos dos usuarios: root y otro, que ya están previamente registrados y son los que usaremos para las pruebas. La primera vez que te conectas la tienda mostrará su página principal, donde estará la opción de acceder a tu cuenta (login). Si no has accedido a tu cuenta no podrás realizar ninguna compra, aunque sí navegador por ella de forma anónima

### Login

* El acceso a tu cuenta se hará mediante una opción disponible en la página principal. Al acceder a esa opción se pedirá que introduzcas el nombre del usuario. Si el usuario es correcto, aparecerá la página principal y se te indicará que estás conectado como el usuario tal (por simplicidad el acceso será sólo con el nombre del usuario. Pedir un password se deja como mejora)

### Carrito de compra
* Se implementará un carrito de la compra donde se irán añadiendo todos los productos. Para simplificar, no habrá opción de quitar del carrito

### Procesamiento de la compra
* Una vez que el usuario ya ha metido productos en el carrito, pinchará en una opción para finalizar la compra. La tienda mostrará una página con el contenido actual del carrito y un formulario para solicituar al usuario los siguientes datos adicionales: dirección de envío y número de tarjeta para realizar el pago. Una vez introducidos, la tienda confirmará que el pedido se ha realizado y almacenará este pedido en la base de datos (fichero tienda.json)

### Búsqueda de autocompletado
* La página principal debe ofrecer la opción de buscar un producto mediante una caja de búsqueda. Al escribir 3 ó más caracteres, aparecerá un menú desplegable con las opciones posibles. Al apretar el botón de buscar se enviará esta inforamción, y el servidor devolverá una página con información sobre el producto (o ir directamente a la página del producto)

## Manual de usuario

### Paso 1: Descargamos los archivos de la práctica
Descargaremos de la tienda que se encuentra en el siguiente enlace [https://github.com/LourdesLozano/LTAW-Practicas/tree/main/P2](https://github.com/LourdesLozano/LTAW-Practicas/tree/main/P2)

### Paso 2: Lanzamos servidor web
Abrimos un terminal y nos metemos en la carpeta donde se encuentren los archivos de la tienda que previamente hemos descargado. Ahora ejecutamos el siguiente comando: **node tienda.js**

### Paso 3: Abrimos el navegador
Abrimos un navegador e introducimos la siguiente url con el puerto **9090**, que es el puerto donde está escuchando el servidor: [localhost:9090](http://localhost:9090)

### Paso 4: ¡¡Disfruta de las compras!!
