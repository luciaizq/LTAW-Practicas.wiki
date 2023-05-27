![](https://github.com/luciaizq/LTAW-Practicas/blob/main/wiki3.jpeg)
# Índice
* [Servidor Web](https://github.com/luciaizq/LTAW-Practicas/wiki/Pr%C3%A1ctica-3/_edit#servidor-web)
* [Cliente](https://github.com/luciaizq/LTAW-Practicas/wiki/Pr%C3%A1ctica-3/_edit#cliente)
* [Front-End](https://github.com/luciaizq/LTAW-Practicas/wiki/Pr%C3%A1ctica-3/_edit#front-end)
* [Manual de usuario](https://github.com/luciaizq/LTAW-Practicas/wiki/Pr%C3%A1ctica-3/_edit#manual-de-usuario)
* [Mejoras](https://github.com/luciaizq/LTAW-Practicas/wiki/Pr%C3%A1ctica-3/_edit#mejoras)
* [Autor](https://github.com/luciaizq/LTAW-Practicas/wiki/Pr%C3%A1ctica-3/_edit#autor)
* [Licencia](https://github.com/luciaizq/LTAW-Practicas/wiki/Pr%C3%A1ctica-3/_edit#licencia)
# Documentación técnica
# Back-end
## Servidor Web
Importamos las siguientes dependencias dentro del servidor: http, express, colors, socket.io.
Declaramos el puerto donde el servidor (9000). 
El servidor responderá a los siguientes comandos enviados por los clientes: /help, /list, /hello, /date, /hour.

## Cliente
En el fichero del cliente declaramos distintas variables como el nombre de los usuarios que se conectan.
También declaramos la función de audio de manera que al recibir un mensaje suene un tono.
También he declarado la constante de msg_entry, que son los mensajes que se envían.
## Front-End
El front-end consiste una página de chat en la que aparecen los mensajes enviados por los usuarios.
## Manual de usuario
* El primer paso será [instalar](https://nodejs.org/en) nodejs en el ordenador si no lo tiene previamente instalado.
* Después deberá descargar la carpeta P3.
* Abrirá el un terminal en la carpeta chat(dentro de la P3) y tendrá que introducir los siguientes comandos: 
> npm install

> npm i colors

> npm i express

> npm i http

> npm i socket.io

* Tiene que escribir en la terminal: **_chat-server.js_**
![](https://github.com/luciaizq/LTAW-Practicas/blob/main/paso2.jpeg)
* Por úlimo deberá escribir en el navegador _**localhost: 9000**_.
![](https://github.com/luciaizq/LTAW-Practicas/blob/main/paso3.jpeg)
## Mejoras
He añadido un tono de mensaje, que suena cada vez que se recibe un mensaje enviado por un usuario. Se pueden conectar varios usuarios y escribir el nombre que ellos deseen.
## Autor
* [_Lucía Izquierdo Riolobos_](https://github.com/luciaizq)
# Licencia
![](https://github.com/luciaizq/LTAW-Practicas/blob/main/attribution-share-alike-creative-commons-license.png)
