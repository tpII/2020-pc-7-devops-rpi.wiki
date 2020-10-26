# Github Actions

En esencia una plataforma de CI/CD es un servidor en la nube que está limitado a
tareas de compilación y testeo. Github Actions posee dos ventajas:

- Está en Github
- Tiene muchas "acciones" existentes para no tener que programar a mano las etapas.

Información usada para armar la acción:

- <https://www.youtube.com/watch?v=MNBf-ylhtK0>
- https://github.com/marketplace/actions/build-and-push-docker-images

Hay que utilizar una acción que soporte `buildx`, ver [Docker][Docker.md].

Básicamente hay que crear un archivo `yaml` con los pasos necesarios para
construir, en este caso, el contenedor de Docker en ARMv7 (la arquitectura
utilizada por la RPi 3B).

Lo más sencillo es tomar los ejemplos que da la Action de Docker para
"multi-platform builds" y "Push to multi-registers", ya que se va a guardar el
contenedor en el Github Registry en lugar del default que es Docker Hub.

- El primer ejemplo permite generar el contendor para Arm
- Y el segundo guardarlo en Github

Es tan sencillo como combinar ambos `yaml`, y acomodar algunos nombres:

```yaml
name: ci

on:
  push:
    branches: master

jobs:
  multi:
    runs-on: ubuntu-latest
    steps:
      -
        name: Checkout
        uses: actions/checkout@v2
      -
        name: Set up QEMU
        uses: docker/setup-qemu-action@v1
      -
        name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v1
      -
        name: Login to GitHub Container Registry
        uses: docker/login-action@v1 
        with:
          registry: ghcr.io
          username: ${{ github.repository_owner }}
          # Hay que agregar como secret el PAT para esta aplicación, necesita permisos para 
          # pushear al container registry
          password: ${{ secrets.CR_PAT }}
      -
        name: Build and push
        uses: docker/build-push-action@v2
        with:
          # Acá hay que cambiar el context a la carpeta desde donde ejecutar docker build,
          # para que los path relativos que se encuentran en el Dockerfile funcionen
          context: .
          # Y esto tiene que ser el path absoluto al Dockerfile, ignorando el context anterior
          file: ./Dockerfile

          # Acá las plataformas, se pueden elegir varias, pero se dejó solamente la que nos sirve
          platforms: linux/arm/v7

          push: true

          # Acá hay que cambiar los tags por lo que se quiera usar, los dos primeros NO VAN, ya que son
          # para Docker hub, los segundos si, y es NECESARIO especificar el dominio del registry alternativo
          tags: | 
            user/app:latest
            user/app:1.0.0
            ghcr.io/user/app:latest
            ghcr.io/user/app:1.0.0
```

El archivo va en el mismo repositorio, en:

```
.github/workflows/<accion>.yaml
```

Ni bien se hace el push Github detecta que hay una acción, la agrega y la ejecuta.
