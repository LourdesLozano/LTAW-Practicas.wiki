
![](https://github.com/LourdesLozano/LTAW-Practicas/blob/main/P0/wiki/p1.png)

## Documentación técnica

* Crear una aplicación web que sea una tienda on-line. Deberás crear tanto el servidor web (back-end) como la presentación al usuario (front-end). Debes hacer una documentación técnica y un manual de usuario, ambos en markdown en la wiki de la práctica P1. La documentación no tiene que ser muy extensa, pero debe permitir que otro ingeniero entieda la parte técnica del proyecto para poder modificarlo, así como su puesta en marcha y la realización de pruebas.

### Servidor web

* El servidor web se debe implementar utilizando nodejs. Se deben utilizar explícitamente los módulos http y fs, además de todos aquellos que te resulten de interés (pero ninguno de alto nivel como Express). El servidor debe estar en la carpeta P1 con el nombre tienda.js. Las imágenes, css, javascript y resto de ficheros se pueden organizar como se quieran (Tú decides en qué carpetas deben estar). El servidor debe eschucar en el puerto 9090. El servidor debe ser capaz de servir correctamente archivos html, css, javascript e imágenes. En caso de solicitarse algún recurso no disponible, debe generar una página html de error.

### Front-end

*La tienda estará hecha con páginas estáticas, en HTML y css (y javascript como mejora). Deberá haber al menos una página principal donde se muestren al menos 3 productos diferentes, cada uno con su imagen y un enlace a una página propia. Desde la página de cada artículo se debe poder volver a la principal.



## Manual de usuario

### Paso 1: Descargamos los archivos de la práctica

Descargaremos de la tienda que se encuentra en el siguiente enlace [https://github.com/LourdesLozano/LTAW-Practicas/tree/main/P1](https://github.com/LourdesLozano/LTAW-Practicas/tree/main/P1)

### Paso 2: Lanzamos servidor web
Abrimos un terminal y nos metemos en la carpeta donde se encuentren los archivos de la tienda que previamente hemos descargado. Ahora ejecutamos el siguiente comando: **node tienda.js**

### Paso 3: Abrimos el navegador
Abrimos un navegador e introducimos la siguiente url con el puerto **9090**, que es el puerto donde está escuchando el servidor: [localhost:9090](http://localhost:9090)

### Paso 4: ¡¡Disfruta de las compras!!
