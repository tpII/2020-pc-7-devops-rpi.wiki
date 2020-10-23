# Flask

Para instalar el framework:

```sh
sudo apt install python3-pip -y
pip3 install flask
```

Ahora para ver si está andando se puede hacer una aplicación de ejemplo:

```py3
# app.py
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello, World!'
```

Y ejecutarla con:

```sh
FLASK_APP=app.py python3 -m flask run --host=0.0.0.0
```

en el directorio donde está el archivo. El paráemtro host es para que pueda ser
accedido desde afuera. Lo cuál es necesario si se está trabajando con SSH. Nota:
según el propio flask este modo es solo para desarrollo, y no para producción. 
