![](https://github.com/LourdesLozano/LTAW-Practicas/blob/main/P0/wiki/p4.png)

## Documentación técnica

* Convertir el servidor de Chat de la práctica 3 en una aplición Electron nativa. Debe tener una interfaz gráfica que muestre la siguiente información:
 
  * Versión de node
  * Versión de Electron
  * Versión de Chrome
  * URL a la que se deben conectar los clientes para chatear
  * Mostrar los mensajes que llegan al servidor, del resto de usuarios
  * Botón de pruebas para enviar un mensaje a todos los clientes conectados

* La URL a la que se conectan los clientes deberá obtener la dirección IP de la máquina en la que se está ejecutando (no valdría dejar la url "cableada" en una cadena)

* En la versión básica de la aplicación no hace falta que esté empaquetada. Basta con que arranque al ejecutar npm start

## Mejoras
* Añadir información de la **arquitectura** y el **directorio**.
* Añadir **imagen de QR** que lleva a la página.


## Manual de usuario

### Paso 1: Descargamos los archivos de la práctica
Descargaremos de la tienda que se encuentra en el siguiente enlace [https://github.com/LourdesLozano/LTAW-Practicas/tree/main/P3](https://github.com/LourdesLozano/LTAW-Practicas/tree/main/P4) 

### Paso 2: Descargamos los módulos que necesitamos para que funcione el chat.
Mediante los siguientes comandos instalaremos los módulos:

       npm i websocket
       npm i socket.io
       npm i express
       npm i colors
       npm i electron
       npm I process
       npm i ip
       npm i qrcode
       npm i qrcode-terminal

### Paso 3: Lanzamos servidor web
Abrimos un terminal y nos metemos en la carpeta donde se encuentren los archivos del chat electrón que previamente hemos descargado. Ahora ejecutamos el siguiente comando: **npm start** y se nos abrirá electrón.

### Paso 4: Abrimos el navegador
Abrimos un navegador e introducimos la url que nos aparecerá en electrón.

### Paso 5: ¡¡Disfruta del chat!!


