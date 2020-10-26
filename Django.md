Django es un framework de desarrollo web de código abierto, escrito en Python, que respeta el patrón de diseño conocido como MVC.  Se caracteriza por permitir a los desarrolladores el diseño de sitios web complejos de manera sencilla. 
Primeros pasos
Para su utilización se procedió, a seguir las recomendaciones dadas por la página oficial de docker. 
https://docs.docker.com/compose/django/
Como primera medida se debe generar el archivo DockerFile, el cual define el contenido de la imagen a utilizar.

Se especifica versión de python a utilizar, se setea PYTHONBUFFERED = 1 con el fin de que las salidas sean mostradas por consola, se referencia el archivo requirements.txt para su posterior utilización en la instalación de las herramientas requeridas.
El paso siguiente es generar el archivo requirements.txt con el siguiente contenido:

Por último es necesario generar el archivo docker-compose.yml donde se describen los servicios ejecutados por la aplicación,puertos, volúmenes utilizados  y las dependencias entre los servicios. En este caso se establece que el servicio web depende del servicio de postgres, por lo cual deberá a esperar a este último para su correcta ejecución.

Por último, mediante terminal:

sudo docker-compose run web django-admin startproject composeexample .

A partir de dicho comando se solicita la ejecución del proyecto Django dentro de un contenedor. Como la imagen web aún no existe, esta es creada. Por último, Django crea el conjunto de archivos pertenecientes al proyecto.
Luego se deben editar archivos del proyecto, por lo cual se deben generar los permisos correspondientes.

sudo chown -R $USER:$USER .

Una vez ejecutado dicho comando, es necesario acceder al archivo del proyecto settings.py y configurarlo , donde se vincula la conexión Django con la BD.

Finalmente es necesario situarse en el directorio superior al proyecto y ejecutar el siguiente comando para levantar el servidor.

Ingresando al localhost ( 127.0.0.1:8000 ) se deberia mostrar una vista por defecto de Django, lo cual indica el correcto funcionamiento del servicio. 
