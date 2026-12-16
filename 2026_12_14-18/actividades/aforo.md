# `aforo` · El contador de la puerta

Un programa para quien controla la entrada de una tienda, un gimnasio o una sala: cuenta las personas que hay dentro y avisa cuando está completo. Se abre a pantalla completa y se reparte como un `.exe`.

El contador es un **componente** propio: hereda de `QLabel`, recuerda la cuenta y avisa con una señal.

**¿Por qué un `.exe` y no una web?** Una web vive dentro del navegador, que la aísla del equipo. Un `.exe` es un programa más del equipo: puede controlar aparatos de entrada (un sensor) y de salida (una impresora, un torno) de forma automática, sin que nadie tenga que intervenir. Es una ventaja en un puesto fijo como la puerta de un local:

| Situación | Con una web | Con Qt y un `.exe` |
|---|---|---|
| Un&nbsp;sensor&nbsp;cuenta&nbsp;a&nbsp;quien&nbsp;entra | Depende del navegador y hay que dar permiso | Se lee directamente, con `pyserial` |
| Cada&nbsp;entrada&nbsp;imprime&nbsp;un&nbsp;tique | Se abre la ventana de impresión y hay que confirmar cada vez | Al pulsar «Entra», el papel sale sin confirmar nada, con `python-escpos` |
| Se&nbsp;corta&nbsp;internet | No carga, si no se ha preparado para ello | Sigue contando |
| Se&nbsp;borran&nbsp;los&nbsp;datos&nbsp;del&nbsp;navegador | Se pierde la cuenta guardada en él | La cuenta está en un archivo, `aforo.ini` |

Al final de la guía está el ejemplo del sensor.

## Paso 1 · Crear el proyecto

En la terminal:

```
mkdir C:\dam2627\di\aforo
cd /d C:\dam2627\di\aforo
code .
```

En `requirements.txt`:

```
PySide6-Essentials==6.12.*
pyinstaller
```

En la terminal de VS Code:

```
python -m venv .venv
.venv\Scripts\activate.bat
pip install -r requirements.txt
```

## Lo nuevo: recordar un dato con `QSettings`

Si el programa se cierra por error con 18 personas dentro, no puede volver a empezar en 0. **`QSettings`** guarda datos en un archivo, cada uno con su nombre, la **clave**. Es lo mismo que DataStore en Android.

| Código | Qué hace |
|---|---|
| `QSettings("aforo.ini", QSettings.Format.IniFormat)` | El archivo: `aforo.ini`, en la carpeta desde la que se abre el programa |
| `datos.setValue("personas", 18)` | Guarda el valor de esa clave |
| `datos.value("personas", 0, int)` | Lee la clave. Si no existe, devuelve 0. El `int` es el tipo: en el archivo todo es texto |

## Paso 2 · Contar y recordar

1. El componente, en `contador.py`:

```python
from PySide6.QtCore import QSettings, Qt, Signal
from PySide6.QtWidgets import QLabel


class Contador(QLabel):
    cambiado = Signal(int)

    def __init__(self):
        super().__init__()
        self.datos = QSettings("aforo.ini", QSettings.Format.IniFormat)
        self.personas = self.datos.value("personas", 0, int)
        self.setText(str(self.personas))
        self.setAlignment(Qt.AlignmentFlag.AlignCenter)

    def sumar(self, cantidad):
        self.personas += cantidad
        self.setText(str(self.personas))
        self.datos.setValue("personas", self.personas)
        self.cambiado.emit(self.personas)
```

`sumar` sirve para entrar y para salir: con 1 suma una persona y con -1 la resta.

2. La ventana, en `ventana.py`:

```python
from PySide6.QtWidgets import QHBoxLayout, QPushButton, QVBoxLayout, QWidget

from contador import Contador


class Ventana(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("Aforo")
        self.contador = Contador()
        self.entra = QPushButton("Entra")
        self.sale = QPushButton("Sale")
        self.entra.clicked.connect(self.entrar)
        self.sale.clicked.connect(self.salir)

        fila = QHBoxLayout()
        fila.addWidget(self.entra, 1)
        fila.addWidget(self.sale, 1)

        capa = QVBoxLayout(self)
        capa.addWidget(self.contador)
        capa.addLayout(fila)

    def entrar(self):
        self.contador.sumar(1)

    def salir(self):
        self.contador.sumar(-1)
```

3. En `main.py`:

```python
from PySide6.QtWidgets import QApplication

from ventana import Ventana

app = QApplication()
ventana = Ventana()
ventana.show()
app.exec()
```

**Comprueba que…**

- con `python main.py`, los botones suman y restan;
- aparece `aforo.ini` en VS Code, con `personas=` y la cuenta;
- al cerrar y arrancar, la cuenta sigue donde estaba.

Hay dos fallos: se puede bajar de 0 y no hay máximo. Se arreglan en el paso siguiente.

## Paso 3 · El máximo

`contador.py` no cambia. `ventana.py` queda así:

```python
from PySide6.QtCore import Qt
from PySide6.QtWidgets import QHBoxLayout, QLabel, QPushButton, QVBoxLayout, QWidget

from contador import Contador

LOCAL = "Mi local"
MAXIMO = 5
COLOR_LIBRE = "#1B5E20"      # verde
COLOR_COMPLETO = "#B00020"   # rojo


class Ventana(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle(LOCAL)
        self.resize(420, 360)
        self.contador = Contador()
        self.estado = QLabel()
        self.estado.setAlignment(Qt.AlignmentFlag.AlignCenter)
        self.entra = QPushButton("Entra")
        self.sale = QPushButton("Sale")
        self.entra.clicked.connect(self.entrar)
        self.sale.clicked.connect(self.salir)
        self.contador.cambiado.connect(self.actualizar)

        fila = QHBoxLayout()
        fila.addWidget(self.entra, 1)
        fila.addWidget(self.estado, 1)
        fila.addWidget(self.sale, 1)

        capa = QVBoxLayout(self)
        capa.addWidget(self.contador)
        capa.addLayout(fila)

        self.actualizar(self.contador.personas)

    def entrar(self):
        self.contador.sumar(1)

    def salir(self):
        self.contador.sumar(-1)

    def actualizar(self, personas):
        completo = personas >= MAXIMO
        self.entra.setEnabled(not completo)
        self.sale.setEnabled(personas > 0)
        self.estado.setText("Completo" if completo else f"Plazas libres: {MAXIMO - personas}")
        color = COLOR_COMPLETO if completo else COLOR_LIBRE
        self.contador.setStyleSheet(f"background: {color}; color: white; font-size: 120px")
```

| Línea | Qué hace |
|---|---|
| `self.contador.cambiado.connect(self.actualizar)` | Con cada cambio, el contador avisa a la ventana y le envía cuántas personas hay |
| `fila.addWidget(self.estado, 1)` | El texto va entre los dos botones. El `1` es el mismo en los tres: se reparten el ancho a partes iguales |
| `setEnabled(not completo)` | «Entra» solo se puede pulsar si queda sitio |
| `self.actualizar(self.contador.personas)` | Al abrir todavía no ha llegado ninguna señal: se actualiza una vez con la cuenta recordada |

El máximo es 5 para probarlo rápido.

**Comprueba que…** con 5 personas el fondo se pone rojo, sale `Completo` y «Entra» no se puede pulsar; y con 0, «Sale» tampoco.

## Paso 4 · A pantalla completa

En la puerta no hace falta ver el escritorio: el programa ocupa toda la pantalla, con el número y los botones grandes.

1. En `main.py`, `show()` pasa a ser `showFullScreen()`:

```python
from PySide6.QtWidgets import QApplication

from ventana import Ventana

app = QApplication()
ventana = Ventana()
ventana.showFullScreen()
app.exec()
```

2. Los estilos van en un archivo nuevo, `estilos.py`. La ventana dice qué hay y este archivo, cómo se ve, igual que HTML y CSS:

```python
COLOR_LIBRE = "#1B5E20"      # verde
COLOR_COMPLETO = "#B00020"   # rojo

VENTANA = """
    * { font-size: 48px; padding: 12px }
    QPushButton { color: white; border-radius: 12px }
    QPushButton:disabled { background: #BDBDBD; color: #616161 }
    #entra:enabled { background: #0D47A1 }
    #sale:enabled { background: #E65100 }
"""
```

3. `ventana.py` queda así:

```python
from PySide6.QtCore import Qt
from PySide6.QtGui import QShortcut
from PySide6.QtWidgets import QHBoxLayout, QLabel, QPushButton, QVBoxLayout, QWidget

import estilos
from contador import Contador

LOCAL = "Mi local"
MAXIMO = 5


class Ventana(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle(LOCAL)
        self.contador = Contador()
        self.contador.setMinimumSize(1, 1)
        self.estado = QLabel()
        self.estado.setAlignment(Qt.AlignmentFlag.AlignCenter)
        self.entra = QPushButton("Entra")
        self.entra.setObjectName("entra")
        self.sale = QPushButton("Sale")
        self.sale.setObjectName("sale")
        self.entra.clicked.connect(self.entrar)
        self.sale.clicked.connect(self.salir)
        self.contador.cambiado.connect(self.actualizar)

        self.setStyleSheet(estilos.VENTANA)
        QShortcut("Esc", self, self.close)

        fila = QHBoxLayout()
        fila.addWidget(self.entra, 1)
        fila.addWidget(self.estado, 1)
        fila.addWidget(self.sale, 1)

        capa = QVBoxLayout(self)
        capa.addWidget(self.contador, 1)
        capa.addLayout(fila)

        self.actualizar(self.contador.personas)

    def entrar(self):
        self.contador.sumar(1)

    def salir(self):
        self.contador.sumar(-1)

    def resizeEvent(self, evento):
        self.actualizar(self.contador.personas)

    def actualizar(self, personas):
        completo = personas >= MAXIMO
        self.entra.setEnabled(not completo)
        self.sale.setEnabled(personas > 0)
        self.estado.setText("Completo" if completo else f"Plazas libres: {MAXIMO - personas}")
        color = estilos.COLOR_COMPLETO if completo else estilos.COLOR_LIBRE
        letra = self.contador.height()
        self.contador.setStyleSheet(f"background: {color}; color: white; font: {letra}px Arial")
```

| Línea | Qué hace |
|---|---|
| `resizeEvent` | Qt lo llama cada vez que la ventana cambia de tamaño: se vuelve a calcular la letra |
| `letra = self.contador.height()` | La letra mide lo mismo que el panel: el número lo llena en cualquier pantalla |
| `font: {letra}px Arial` | El tamaño y el tipo de letra. Con Arial, el número queda centrado |
| `self.contador.setMinimumSize(1, 1)` | Sin esto, el hueco que pide una letra tan grande sacaría los botones de la pantalla |
| `setObjectName("entra")` | Le pone nombre al botón, como el `id` de HTML |
| `#entra:enabled { … }` | En `estilos.py`: el color del botón con ese nombre, solo mientras se puede pulsar |
| `self.setStyleSheet(estilos.VENTANA)` | Aplica los estilos a la ventana y a todo lo que contiene |
| `estilos.COLOR_LIBRE` | El color y el tamaño del número se ponen en `actualizar`, porque cambian con el programa en marcha |
| `QShortcut("Esc", self, self.close)` | A pantalla completa no hay botón de cerrar: se sale con la tecla `Esc` |
| `capa.addWidget(self.contador, 1)` | El contador se queda con todo el espacio que sobra |

**Comprueba que…** ocupa toda la pantalla, se ve desde lejos y se cierra con `Esc`.

## Paso 5 · El ejecutable

1. En la terminal, con el programa cerrado:

```
pyinstaller --onefile --windowed --name aforo main.py
```

2. Tarda un poco. El resultado está en `dist\aforo.exe`.
3. Copiar `aforo.exe` a una carpeta vacía, fuera del proyecto, y abrirlo con doble clic. La primera vez tarda unos segundos.

**Comprueba que…** funciona sin VS Code, y que `aforo.ini` aparece al lado del `.exe`.

## Paso 6 · El mismo código en Linux

El código sirve para Windows, Linux y Mac, pero el `.exe` solo funciona en Windows. `pyinstaller` mete dentro el Python y el Qt del sistema donde se ejecuta, así que el ejecutable se crea una vez en cada sistema. Aquí se crea el de Linux, con WSL.

1. Abrir la terminal de Ubuntu e instalar `venv`, para poder crear el entorno de Python:

```bash
sudo apt update
sudo apt install python3-venv
```

2. Copiar el proyecto, sin cambiar ni una línea:

```bash
mkdir -p ~/dam2627/di/aforo
cd ~/dam2627/di/aforo
cp /mnt/c/dam2627/di/aforo/*.py /mnt/c/dam2627/di/aforo/requirements.txt .
```

3. Crear el entorno y abrir el programa. Se cierra con `Esc`:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

4. Crear el ejecutable y abrirlo:

```bash
pyinstaller --onefile --windowed --name aforo main.py
./dist/aforo
```

**Comprueba que…** la ventana es la misma que en Windows y que en `dist` hay un archivo `aforo`, sin `.exe`.

### ¿Dónde se guarda la cuenta?

En `contador.py`, el archivo se indica solo con su nombre, `"aforo.ini"`. Como no dice en qué carpeta, se usa la **carpeta actual**: la que tiene abierta la terminal al arrancar el programa, la que muestra `pwd`. No es la carpeta donde está el ejecutable.

| Carpeta actual | Se abre con | La cuenta se guarda en |
|---|---|---|
| `~/dam2627/di/aforo` | `./dist/aforo` | `~/dam2627/di/aforo/aforo.ini` |
| `~/dam2627/di/aforo/dist` | `./aforo` | `~/dam2627/di/aforo/dist/aforo.ini` |

Son dos archivos distintos, cada uno con su cuenta. Para verlo:

```bash
cd ~/dam2627/di/aforo
./dist/aforo
cat aforo.ini
cd dist
./aforo
```

La primera vez se cuentan 3 personas y se cierra con `Esc`: `cat` muestra `personas=3`. La segunda empieza en 0, porque en `dist` todavía no hay ningún `aforo.ini`.

En Windows, con doble clic, la carpeta actual es la del propio `.exe`: por eso `aforo.ini` aparece a su lado.

## Con un sensor en la puerta

Un sensor conectado a una placa Arduino envía una línea de texto por el puerto serie cada vez que pasa alguien. La biblioteca se instala con `pip install pyserial`:

```python
import serial

puerto = serial.Serial("COM3", 9600)
while True:
    puerto.readline()
    print("Ha entrado una persona")
```

| Línea | Qué hace |
|---|---|
| `serial.Serial("COM3", 9600)` | Abre el puerto donde está la placa, a la velocidad que usa la placa |
| `puerto.readline()` | Espera hasta que llega una línea |

Este ejemplo necesita la placa conectada. En el contador, en lugar del `print` se llamaría a `sumar(1)`, el mismo método que usa el botón «Entra»: el componente no cambia, solo quién lo avisa.

## Dónde y cuándo se usa Qt

Qt se usa sobre todo en equipos con aparatos conectados y en programas que exigen mucho al equipo: paneles de máquinas, equipos médicos, pantallas de coches y programas como VLC (vídeo), OBS Studio (grabación y directos) o Telegram Desktop. Calibre (libros electrónicos) y Anki (tarjetas de estudio) están hechos con Python y Qt, como este contador.

Conviene cuando el programa está en un puesto fijo, controla aparatos, tiene que seguir sin internet o necesita rendimiento. El código se escribe una vez y se empaqueta en cada sistema:

| Se empaqueta en | Resultado |
|---|---|
| Windows | `aforo.exe` |
| Linux | `aforo` |
| Mac | `aforo.app` |
