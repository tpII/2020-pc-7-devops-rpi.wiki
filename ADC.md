# ADC

La RPi no tiene ADC, hay que usar uno externo, se optó por usar el ADS1115, el
cual por suerte tiene una wrapper de Adafruit para usarlo. El repo de la
librería es:

<https://github.com/adafruit/Adafruit_CircuitPython_ADS1x15>

Primero hay que habilitar I2C desde la configuración de la RPi, ejecutando
`raspi-config`, hay que ir a:

* `5 Interfacing Options`
* `P5 I2C`
* `Enable`

```sh
sudo apt-get install build-essential python-dev python-smbus python-pip
sudo pip3 install adafruit-circuitpython-ads1x15 RPIi.GPIO
```

Se puede probar con el script de Python de ejemplo que probee adafruit:

<https://github.com/adafruit/Adafruit_CircuitPython_ADS1x15/blob/master/examples/ads1x15_ads1115_simpletest.py>

```sh
wget https://raw.githubusercontent.com/adafruit/Adafruit_CircuitPython_ADS1x15/master/examples/ads1x15_ads1115_simpletest.py
```

Esto debería imprimir la tensión recibida. El LM35 emite 10mV / °C, por lo que
la temperatura medida en la captura es de 22°C:

```sh
pi@raspberrypi:~ $ python3 -s ads1x15_ads1115_simpletest.py 
  raw       v
 1774   0.221
 1771   0.222
 1773   0.222
 1772   0.222
 1771   0.221
 1771   0.221
 1770   0.221
 1768   0.221
 1768   0.221
 1767   0.221
```
