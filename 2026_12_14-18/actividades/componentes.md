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

En `boton_contador.py`, crear `BotonContador`: un botón que empieza en `Clics: 0` y suma 1 con cada clic.

**Comprueba que…** en la ventana, en lugar de los dos `BotonLuz`, un `BotonContador` pasa de `Clics: 0` a `Clics: 1`, `Clics: 2`…

## Paso 3 · Tres botones iguales

Poner tres `BotonContador` en la ventana, sin cambiar `boton_contador.py`.

**Comprueba que…** cada botón lleva su propia cuenta.

## Lo nuevo: avisar a la ventana con una señal

El botón de Qt avisa con `clicked`. Un componente puede tener sus propias señales. Se hace en tres partes, aquí con `BotonLuz`:

| Dónde | Qué se escribe | Para qué |
|---|---|---|
| En la clase, antes de `__init__` | `cambiado = Signal(bool)` | **Declararla**, con el tipo del dato que lleva |
| En `cambiar`, al final | `self.cambiado.emit(self.encendido)` | **Emitirla**: avisar, con el dato |
| En la ventana | `luz.cambiado.connect(self.mostrar)` | **Conectarla** con el método que la recibe |

`Signal` se importa de `PySide6.QtCore`. En `ventana.py`, el botón se guarda en una variable, `luz`, para conectar su señal, y el método `mostrar` recibe el dato:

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

El componente no sabe quién lo escucha. Por eso sirve en cualquier ventana.

## Paso 4 · El total

En `ventana.py`, volver a poner los tres `BotonContador` en lugar de `luz`, sin `mostrar`. Debajo, una etiqueta: `Total: 0`.

1. Añadir a `BotonContador` una señal, `contado`, que avise con cada clic y lleve la cuenta de ese botón.
2. En la ventana, conectar la señal de los tres botones con el mismo método, que pone en la etiqueta la suma de los tres.

**Pista.** Para sumar, la ventana tiene que poder preguntar a cada botón por su cuenta: se guardan los tres en una lista, `self.botones`.

**Comprueba que…** con 2 clics en el primero y 3 en el segundo, sale `Total: 5`.

## Ejercicio final · La cuenta atrás

En `cuenta_atras.py`, crear `CuentaAtras`: un botón que empieza en `Quedan: 5` y resta 1 con cada clic.

1. Al llegar a 0, el botón se desactiva con `self.setEnabled(False)` y avisa con una señal propia, `terminado`. La señal no lleva ningún dato: se declara con `Signal()` y se emite con `emit()`.
2. En la ventana, debajo del total, poner dos `CuentaAtras` y una etiqueta: `En marcha`.
3. Conectar la señal de los dos con un mismo método, que cambia la etiqueta a `Una cuenta ha terminado`.

**Comprueba que…** la etiqueta cambia con el quinto clic de un botón, no antes, y que el otro sigue en `Quedan: 5`.

## Para explicar con la ventana delante

- Qué tiene `BotonContador` que no se ha escrito, y de dónde sale.
- Por qué cada botón lleva su propia cuenta si la clase es la misma.
- Por qué el botón avisa con una señal en vez de cambiar él la etiqueta de la ventana.
