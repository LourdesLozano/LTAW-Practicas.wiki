![](https://github.com/LourdesLozano/LTAW-Practicas/blob/main/P0/wiki/p3.png)

## Documentación técnica

* Hacer una aplicación Web de Chat, en el que múltiples usuarios puedan hablar entre sí a través del Navegador. La aplicación consiste en un programa servidor hecho en node.js, al que se conectan los clientes desde los navegadores. Cada vez que un usuario se conecte al servidor se le enviará un mensaje de bienvenida, que sólo él verá, y aunciará al resto de participantes que se ha conectado alguien nuevo

* Para el intercambio de datos entre los clientes y el servidor se utilizará la biblioteca socket.io. Además, la aplicación web se desarrollará utilizando el paquete express de Node

* Cada mensaje enviado por uno de los participantes será visible para el resto. El servidor se encargará de esta tarea. Además, el servidor responderá a estos comandos especiales. La respuesta sólo la verá el cliente que haya enviado el comando (El resto NO lo verán)

       /help: Mostrará una lista con todos los comandos soportados
       /list: Devolverá el número de usuarios conectados
       /hello: El servidor nos devolverá el saludo
       /date: Nos devolverá la fecha

* Cuando el servidor detecta que llega un mensaje que empieza por el carácter '/', lo interpretará como un comando y lo procesará (pero no lo enviará al resto de usuarios del chat). El resto de mensjaes que no sean comandos sí los re-enviará a los participantes del chat


## Mejoras

* Se ha añadido sonido cada vez que llega un mensaje.
* Los usuarios tienen la opción de ponerse se propio nickname.
* Se ha añadido que aparezca " X usuario está escribiendo..." cuando un usuario escribe.

## Manual de usuario

### Paso 1: Descargamos los archivos de la práctica
Descargaremos de la tienda que se encuentra en el siguiente enlace [https://github.com/LourdesLozano/LTAW-Practicas/tree/main/P3](https://github.com/LourdesLozano/LTAW-Practicas/tree/main/P3)

### Paso 2: Descargamos los módulos que necesitamos para que funcione el chat.
Mediante los siguientes comandos instalaremos los módulos:

       npm i websocket
       npm i socket.io
       npm i express
       npm i colors

### Paso 3: Lanzamos servidor web
Abrimos un terminal y nos metemos en la carpeta donde se encuentren los archivos del chat que previamente hemos descargado. Ahora ejecutamos el siguiente comando: **node chat-server.js**

### Paso 4: Abrimos el navegador
Abrimos un navegador e introducimos la siguiente url con el puerto **9090**, que es el puerto donde está escuchando el servidor: [localhost:9090](http://localhost:9090)

### Paso 5: ¡¡Disfruta del chat!!





