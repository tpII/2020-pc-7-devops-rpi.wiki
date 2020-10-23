# Instalaciones

## Sistema Operativo

Para instalar Raspberry Pi OS hay que bajar la imagen del sistema operativo
directamente en la MicroSD. Se baja de la página de Raspberry:

<https://www.raspberrypi.org/downloads/raspberry-pi-os/>

Para bajar la imagen a la MicroSD (desde) Linux:

```sh
# Buscar cuál es el dev del pendrive, listar los dispositivos y distinguirlo por
# el tamaño
lsblk
# ...

# Copiar la imagen a la MicroSD, suponiendo que:
#   - /dev/sdX es la memoria
#   - 2020-08-20-raspios-buster-armhf-lite.zip es el archivo
sudo dd if=2020-08-20-raspios-buster-armhf-lite.zip \
        of=/dev/sdX \
        bs=4M \
        status=progress
```

Después de un ratazo debería terminar de bajar, y debería haber dos particiones:
el `boot` y el `/`.

### SSH

Para no tener que estar enchufando cosas a la Raspberry, optamos por controlarla
mediante SSH, para que esté andando el daemon de SSH desde el primer inicio se
puede agregar un archivo `ssh` en el directorio `/boot`.

Montando la partición de boot (la más chica, de 256MB), se puede crear el archivo
con:

```sh
# Suponiendo que la partición está booteada en /tmp/rpi_boot
touch /tmp/rpi_boot/ssh
```

Ahora para conectarse hay que hacer magia y averiguar cuál es la IP, se puede
escanear la subred entera con `nmap` y ver qué host tiene abierto el puerto 22

```sh
nmap 192.168.0.0/24 -p 22
```

Y empezar a probar los hosts que aparezcan con el puerto 22 abierto, el usuario
que viene precargado de la raspberry es:

```
user:       pi
password:   raspberry
```

Para conectarse entonces es:

```sh
# Suponiendo que la IP de la raspberry es 192.168.0.10
ssh pi@192.168.0.10
```

Ahora deberías estar parado adentro de la Raspberry Pi,

## Docker

Para instalar docker lo más sencillo es hacer lo siguiente:

```sh
sudo apt update -y && sudo apt upgrade -y # Actualizar por las dudas
curl -sSL https://get.docker.com | sh
sudo usermod -aG docker pi
```

Después reiniciar para que termine de instalar. Para verificar que anda todo:

```
docker run hello-world
```
