# `componentes` · Un control propio

Qt trae botones, cajas de texto y listas. Cuando hace falta algo que no trae, se crea un **componente**: un control propio, que se hace una vez y se usa en cualquier ventana.

Se crea uno de ejemplo, un botón que se enciende y se apaga, y después uno propio, un botón que cuenta sus clics.

## Paso 1 · Crear el proyecto

En la terminal:

```
mkdir C:\dam2627\di\componentes
cd /d C:\dam2627\di\componentes
code .
```

En `requirements.txt`:

```
PySide6-Essentials==6.12.*
```

En la terminal de VS Code:

```
python -m venv .venv
.venv\Scripts\activate.bat
pip install -r requirements.txt
```

## Lo nuevo: un control propio por herencia

`BotonLuz` **es** un `QPushButton`: tiene todo lo de un botón de Qt sin escribirlo. Solo se añade lo que cambia, un dato y qué pasa al pulsarlo.

En `boton_luz.py`:

```python
from PySide6.QtWidgets import QPushButton


class BotonLuz(QPushButton):
    def __init__(self):
        super().__init__("Apagado")
        self.encendido = False
        self.clicked.connect(self.cambiar)

    def cambiar(self):
        self.encendido = not self.encendido
        self.setText("Encendido" if self.encendido else "Apagado")
```

| Línea | Qué hace |
|---|---|
| `class BotonLuz(QPushButton)` | Crea un tipo de botón nuevo a partir del de Qt |
| `super().__init__("Apagado")` | Construye primero el botón normal, con su texto |
| `self.encendido = False` | El dato propio. Cada botón tiene el suyo |
| `self.clicked.connect(self.cambiar)` | El botón reacciona a sus propios clics |

Se usa como cualquier control de Qt. En `ventana.py`:

```python
from PySide6.QtWidgets import QVBoxLayout, QWidget

from boton_luz import BotonLuz


class Ventana(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("Componentes")
        capa = QVBoxLayout(self)
        capa.addWidget(BotonLuz())
        capa.addWidget(BotonLuz())
```

En `main.py`:

```python
from PySide6.QtWidgets import QApplication

from ventana import Ventana

app = QApplication()
ventana = Ventana()
ventana.show()
app.exec()
```

**Comprueba que…** con `python main.py` salen dos botones, y al pulsar uno cambia solo ese.

## Paso 2 · El botón que cuenta

Un botón que empieza en `Clics: 0` y suma 1 con cada clic. Tiene la misma forma que `BotonLuz`: cambian el dato y lo que pasa al pulsar.

En `boton_contador.py`:

```python
from PySide6.QtWidgets import QPushButton


class BotonContador(QPushButton):
    def __init__(self):
        super().__init__("Clics: 0")
        self.clics = 0
        self.clicked.connect(self.contar)

    def contar(self):
        self.clics += 1
        self.setText(f"Clics: {self.clics}")
```

`ventana.py` queda así:

```python
from PySide6.QtWidgets import QVBoxLayout, QWidget

from boton_contador import BotonContador


class Ventana(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("Componentes")
        capa = QVBoxLayout(self)
        capa.addWidget(BotonContador())
```

**Comprueba que…** el botón pasa de `Clics: 0` a `Clics: 1`, `Clics: 2`…

## Paso 3 · Tres botones iguales

`boton_contador.py` no cambia. `ventana.py` queda así:

```python
from PySide6.QtWidgets import QVBoxLayout, QWidget

from boton_contador import BotonContador


class Ventana(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("Componentes")
        capa = QVBoxLayout(self)
        capa.addWidget(BotonContador())
        capa.addWidget(BotonContador())
        capa.addWidget(BotonContador())
```

**Comprueba que…** cada botón lleva su propia cuenta.

## Lo nuevo: avisar a la ventana con una señal

El botón de Qt avisa con `clicked`. Un componente puede tener sus propias señales. Se hace en tres partes, aquí con `BotonLuz`:

| Dónde | Qué se escribe | Para qué |
|---|---|---|
| En la clase, antes de `__init__` | `cambiado = Signal(bool)` | **Declararla**, con el tipo del dato que lleva |
| En `cambiar`, al final | `self.cambiado.emit(self.encendido)` | **Emitirla**: avisar, con el dato |
| En la ventana | `luz.cambiado.connect(self.mostrar)` | **Conectarla** con el método que la recibe |

`Signal` se importa de `PySide6.QtCore`. `boton_luz.py` queda así:

```python
from PySide6.QtCore import Signal
from PySide6.QtWidgets import QPushButton


class BotonLuz(QPushButton):
    cambiado = Signal(bool)

    def __init__(self):
        super().__init__("Apagado")
        self.encendido = False
        self.clicked.connect(self.cambiar)

    def cambiar(self):
        self.encendido = not self.encendido
        self.setText("Encendido" if self.encendido else "Apagado")
        self.cambiado.emit(self.encendido)
```

En `ventana.py`, el botón se guarda en una variable, `luz`, para conectar su señal, y el método `mostrar` recibe el dato:

```python
from PySide6.QtWidgets import QVBoxLayout, QWidget

from boton_luz import BotonLuz


class Ventana(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("Componentes")
        capa = QVBoxLayout(self)
        luz = BotonLuz()
        luz.cambiado.connect(self.mostrar)
        capa.addWidget(luz)

    def mostrar(self, encendido):
        print(encendido)
```

**Comprueba que…** al pulsar el botón, en la terminal sale `True`, `False`, `True`…

El componente no sabe quién lo escucha. Por eso sirve en cualquier ventana.

## Paso 4 · El total

Ahora el botón que cuenta avisa con cada clic, y la ventana muestra la suma de los tres.

1. `boton_contador.py` lleva una señal, `contado`:

```python
from PySide6.QtCore import Signal
from PySide6.QtWidgets import QPushButton


class BotonContador(QPushButton):
    contado = Signal(int)

    def __init__(self):
        super().__init__("Clics: 0")
        self.clics = 0
        self.clicked.connect(self.contar)

    def contar(self):
        self.clics += 1
        self.setText(f"Clics: {self.clics}")
        self.contado.emit(self.clics)
```

2. `ventana.py` vuelve a tener los tres `BotonContador`, en lugar de `luz`, y una etiqueta debajo:

```python
from PySide6.QtWidgets import QLabel, QVBoxLayout, QWidget

from boton_contador import BotonContador


class Ventana(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("Componentes")
        capa = QVBoxLayout(self)
        self.botones = [BotonContador(), BotonContador(), BotonContador()]
        for boton in self.botones:
            capa.addWidget(boton)
            boton.contado.connect(self.sumar)
        self.total = QLabel("Total: 0")
        capa.addWidget(self.total)

    def sumar(self, clics):
        suma = sum(boton.clics for boton in self.botones)
        self.total.setText(f"Total: {suma}")
```

Los tres botones se guardan en una lista, `self.botones`, para poder preguntar a cada uno por su cuenta. `sumar` recibe `clics`, la cuenta del botón pulsado, pero no le basta: para el total hacen falta las tres.

**Comprueba que…** con 2 clics en el primero y 3 en el segundo, sale `Total: 5`.

## La cuenta atrás

Un botón que empieza en `Quedan: 5` y resta 1 con cada clic. Al llegar a 0, se desactiva y avisa.

1. En `cuenta_atras.py`:

```python
from PySide6.QtCore import Signal
from PySide6.QtWidgets import QPushButton


class CuentaAtras(QPushButton):
    terminado = Signal()

    def __init__(self):
        super().__init__("Quedan: 5")
        self.quedan = 5
        self.clicked.connect(self.restar)

    def restar(self):
        self.quedan -= 1
        self.setText(f"Quedan: {self.quedan}")
        if self.quedan == 0:
            self.setEnabled(False)
            self.terminado.emit()
```

`Signal()` va vacío porque no hay ningún dato que enviar. `emit` está dentro del `if`: avisa una sola vez, al llegar a 0.

2. `ventana.py` lleva, debajo del total, dos `CuentaAtras` y una etiqueta:

```python
from PySide6.QtWidgets import QLabel, QVBoxLayout, QWidget

from boton_contador import BotonContador
from cuenta_atras import CuentaAtras


class Ventana(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("Componentes")
        capa = QVBoxLayout(self)
        self.botones = [BotonContador(), BotonContador(), BotonContador()]
        for boton in self.botones:
            capa.addWidget(boton)
            boton.contado.connect(self.sumar)
        self.total = QLabel("Total: 0")
        capa.addWidget(self.total)

        for cuenta in [CuentaAtras(), CuentaAtras()]:
            capa.addWidget(cuenta)
            cuenta.terminado.connect(self.avisar)
        self.estado = QLabel("En marcha")
        capa.addWidget(self.estado)

    def sumar(self, clics):
        suma = sum(boton.clics for boton in self.botones)
        self.total.setText(f"Total: {suma}")

    def avisar(self):
        self.estado.setText("Una cuenta ha terminado")
```

**Comprueba que…** la etiqueta cambia con el quinto clic de un botón, no antes, y que el otro sigue en `Quedan: 5`.

## Para explicar con la ventana delante

- Qué tiene `BotonContador` que no se ha escrito, y de dónde sale.
- Por qué cada botón lleva su propia cuenta si la clase es la misma.
- Por qué el botón avisa con una señal en vez de cambiar él la etiqueta de la ventana.
