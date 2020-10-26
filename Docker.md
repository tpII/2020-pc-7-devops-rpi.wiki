# Docker

Docker permite construir las imágenes con un archivo de texto, lo cuál permite
ejecutarlo en cualquier dispositivo que tenga instalado Docker. El problema es
que utiliza la arquitectura del host, y dado que la Raspberry Pi tiene una CPU
ARM, y la mayoría de las plataformas de CI/CD tienen soporte solo para x86, hay
dos opciones:

- Utilizar la RPi como constructor self-hosted (poco viable, tiene mil problemas
  de seguridad, requiere que la Raspberry esté constantemente conectada lista
  para testear)
- Utilizar una versión experimental de `docker build` llamada `buildx`, la cual
  permite especificar la arquitectura, permitiendo construir en x86 para ARM.

## Docker compose

Permite configurar los contenedores en un archivo de texto en lugar de usar
comandos, lo cual facilita bastante ya que pasar 10 parámetros y manejar varios
contenedores es bastante asqueroso. Para información básica del uso ver:

- <https://docs.docker.com/compose/>

Docker-compose viene aparte, se puede instalar con

```
pip3 install docker-compose
```
