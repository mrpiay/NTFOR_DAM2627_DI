# Desarrollo de interfaces · 2º DAM · Examen parcial (P1) · Simulacro

- **Duración:** 1 hora y 30 minutos.
- **Verdadero o falso** (1 punto): se marca V o F. Cada acierto suma 1 punto, cada error resta 0,5 y una pregunta en blanco vale 0. Los errores solo restan dentro de esta parte, que nunca baja de 0: no quitan puntos de unir pares.
- **Unir pares** (1 punto): cada elemento de la izquierda va con uno de la derecha. La derecha tiene una opción de más, que no va con ninguno. Cada pareja bien unida vale 0,25, y las mal unidas no restan.
- En total, 25 preguntas de 1 punto. **Con 20 puntos se obtiene un 10**: la nota, de 0 a 10, es puntos obtenidos × 10 / 20, y no pasa de 10.
- **Datos con SQLite:** las preguntas 9 a 11 son los contenidos de la tarea «SQLite». Para quien entregó esa tarea, en esos contenidos cuenta la nota más alta entre la tarea y estas tres preguntas.
- Debajo de cada pregunta, la respuesta correcta marcada y su porqué.
- Para practicar más, el [banco de preguntas](banco-preguntas.md) tiene más preguntas del mismo tipo.

---

## UD1 · Diseño de interfaces, experiencia de usuario y accesibilidad

### Estándares de usabilidad y accesibilidad

**1.** Une cada situación con el estándar o el nivel que corresponde.

| | Situación | | Estándar o nivel |
|---|---|---|---|
| 1 | La web de un ayuntamiento español tiene que ser accesible por ley | a | Nivel AAA de las WCAG |
| 2 | Se mide si la gente consigue dar de alta un registro, cuánto le cuesta y si se frustra | b | WCAG |
| 3 | El texto normal de los botones tiene que llegar al menos a un contraste de 4,5:1 | c | ISO 9241 |
| 4 | Se revisa la interfaz con cuatro principios: perceptible, operable, comprensible y robusto | d | EN 301 549 |
| | | e | Nivel AA de las WCAG |

1 → **d** &nbsp;&nbsp;&nbsp; 2 → **c** &nbsp;&nbsp;&nbsp; 3 → **e** &nbsp;&nbsp;&nbsp; 4 → **b**

*Por qué:* La **EN 301 549** es la norma europea con la que se exigen las WCAG, que en España se exigen al sector público por el Real Decreto 1112/2018. La **ISO 9241** define la usabilidad como eficacia, eficiencia y satisfacción. El 4,5:1 es el del **AA**, el nivel que se suele exigir; el AAA pide más.

**2.** Un comprobador da 4,3:1 para el texto blanco de un botón verde. Como está muy cerca de 4,5:1, el botón cumple el nivel AA de las WCAG para el texto normal.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* 4,5:1 es un **mínimo**, y 4,3 no llega a él aunque esté cerca. Hay que oscurecer el verde hasta superarlo.

## UD2 · Desarrollo de interfaces gráficas con PySide6 y Qt Designer

### Herramientas y librerías; importancia de los estándares

**3.** Une cada librería o herramienta con lo que la describe.

| | Librería o herramienta | | Qué es |
|---|---|---|---|
| 1 | Qt | a | Una versión de Qt para Python, de otra empresa, con licencia GPL o comercial |
| 2 | PySide6 | b | Viene ya con Python y es sencilla, pero no tiene un editor visual oficial |
| 3 | PyQt6 | c | Un framework, escrito en C++, para crear interfaces gráficas multiplataforma |
| 4 | Tkinter | d | La versión oficial de Qt para Python, de The Qt Company, con licencia LGPL |
| | | e | El editor visual que guarda el diseño de la ventana en un archivo `.ui` |

1 → **c** &nbsp;&nbsp;&nbsp; 2 → **d** &nbsp;&nbsp;&nbsp; 3 → **a** &nbsp;&nbsp;&nbsp; 4 → **b**

*Por qué:* **PySide6** y **PyQt6** dan acceso a las mismas clases de **Qt**; lo que más las distingue es la **licencia**: LGPL la oficial, GPL o comercial la otra. **Tkinter** es la más sencilla, pero sin editor visual oficial. La e es **Qt Designer**, que no está a la izquierda.

### Qt Designer, propiedades, código generado, datos y la aplicación completa

**4.** Esta línea está en el `__init__` de la ventana, y `anadir_fila` no devuelve nada. Con ella, `anadir_fila` se ejecuta cada vez que se pulsa el botón.

```python
self.boton.clicked.connect(self.anadir_fila())
```

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Con paréntesis, el método **se ejecuta una vez, al conectar**, y se intenta conectar lo que devuelve, `None`: `connect` da un `TypeError` y el programa termina antes de abrir la ventana. Se pasa **sin paréntesis**.

**5.** Un botón que se añade a mano en el archivo generado por `pyside6-uic` se conserva al regenerarlo tras cambiar el diseño en Qt Designer.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* `pyside6-uic` **regenera el archivo entero** a partir del `.ui`, y lo escrito a mano se pierde. Los controles se añaden en Qt Designer, y la lógica va en la **clase propia** de la ventana.

**6.** Con este código, `eliminar_tarea`, el slot del botón «Eliminar», puede usar `self.lista.selectedItems()[0]` sin comprobar antes si hay alguna fila seleccionada, y nunca da un `IndexError`. Al cargar la lista, también se llama a `actualizar_boton_eliminar()`.

```python
self.lista.itemSelectionChanged.connect(self.actualizar_boton_eliminar)

def actualizar_boton_eliminar(self):
    hay_seleccion = len(self.lista.selectedItems()) > 0
    self.boton_eliminar.setEnabled(hay_seleccion)
```

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* La lista emite **`itemSelectionChanged`** cada vez que cambia la selección, y el botón se activa solo si hay alguna fila seleccionada. Como un botón desactivado no se puede pulsar, `eliminar_tarea` solo se ejecuta cuando la hay. Es **prevención de errores**: desactivar lo que no se puede hacer, en lugar de dejarlo pulsar y mostrar un error.

**7.** El ejecutable que crea `pyinstaller --onefile --windowed main.py` en Windows se puede abrir en otro equipo con Windows que no tiene Python instalado.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* **PyInstaller** reúne el código, las librerías que usa (PySide6 y Qt) y una **copia del intérprete de Python**: quien usa la aplicación no necesita tener Python. `--onefile` lo junta todo en un solo `.exe`, y `--windowed` evita que se abra una consola detrás de la ventana.

**8.** La hoja de estilo tiene la regla `#boton_eliminar { background-color: red; }` y se aplica con `self.setStyleSheet(estilos.ESTILO)` en la ventana. Aunque nunca se llame a `setObjectName("boton_eliminar")`, el botón sale rojo, porque la variable se llama `self.boton_eliminar`.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* El `#` de la regla busca el **nombre de objeto** (`objectName`), que es para Qt y se pone con `setObjectName`. El nombre de la variable es para Python, y Qt no lo conoce. Sin `setObjectName`, la regla no encuentra ningún control y el botón sale con su color de siempre.

### Datos con SQLite

**9.** Una aplicación hace todas sus consultas con esta función. Une cada síntoma con su causa.

```python
def ejecutar_sql(sql, valores=()):
    conexion = sqlite3.connect(RUTA)
    cursor = conexion.execute(sql, valores)
    filas = cursor.fetchall()
    conexion.commit()
    conexion.close()
    return filas
```

| | Síntoma | | Causa |
|---|---|---|---|
| 1 | Lo añadido se ve en la lista, pero al volver a abrir la aplicación no está | a | Al buscar, el valor se pasa como `(texto)`, sin coma |
| 2 | Buscar «Error» da «Incorrect number of bindings supplied… there are 5 supplied» | b | El texto se pega en el SQL con `+`, en lugar de usar `?` |
| 3 | Buscar «O'Brien» da un error de sintaxis de SQL | c | Falta `AUTOINCREMENT` en la clave primaria |
| 4 | Con la tabla ordenada por título, «Eliminar» borra otro registro, sin ningún error | d | Alguien ha quitado `conexion.commit()` de la función |
| | | e | La fila de la vista se usa en el modelo sin `mapToSource` |

1 → **d** &nbsp;&nbsp;&nbsp; 2 → **a** &nbsp;&nbsp;&nbsp; 3 → **b** &nbsp;&nbsp;&nbsp; 4 → **e**

*Por qué:* Sin **`commit`**, los cambios se descartan al cerrar la conexión. `(texto)` sin coma no es una tupla, y `sqlite3` toma cada una de las 5 letras de «Error» como un valor. El apóstrofo de O'Brien **cierra la comilla** del SQL pegado: es el mismo hueco por el que entra la inyección SQL. Y la vista y el modelo numeran sus filas por separado.

**10.** La tabla `registros` tiene estas filas. Une cada consulta con su resultado.

| prioridad | estado |
|---|---|
| Alta | Pendiente |
| Baja | Pendiente |
| Alta | Resuelta |
| Media | En proceso |
| Alta | Pendiente |

| | Consulta | | Resultado (en cualquier orden) |
|---|---|---|---|
| 1 | `SELECT prioridad, COUNT(*) FROM registros GROUP BY prioridad` | a | Una sola fila: 3 |
| 2 | `SELECT prioridad, COUNT(*) FROM registros WHERE estado = 'Pendiente' GROUP BY prioridad` | b | Alta 3 · Baja 1 · Media 1 |
| 3 | `SELECT estado, COUNT(*) FROM registros GROUP BY estado` | c | Alta 2 · Baja 1 · Media 0 |
| 4 | `SELECT COUNT(*) FROM registros WHERE estado = 'Pendiente'` | d | En proceso 1 · Pendiente 3 · Resuelta 1 |
| | | e | Alta 2 · Baja 1 |

1 → **b** &nbsp;&nbsp;&nbsp; 2 → **e** &nbsp;&nbsp;&nbsp; 3 → **d** &nbsp;&nbsp;&nbsp; 4 → **a**

*Por qué:* `WHERE` se aplica **antes** de agrupar. En la 2, ninguna Media está pendiente, así que Media **no aparece**; no sale con un 0, y por eso la c no vale. Sin `GROUP BY`, `COUNT(*)` da una sola fila con el total.

**11.** Una aplicación guarda lo que se escribe con `conexion.execute("INSERT INTO registros (texto) VALUES (?)", (texto,))`. Alguien escribe `x'); DELETE FROM registros; --`. Ese texto se guarda tal cual, como un registro más, y no se borra nada.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* En una **consulta parametrizada**, la orden y el dato viajan **por separado**: el texto se guarda como texto, con sus comillas y su punto y coma, y **nunca se ejecuta como SQL**. Si se pegara con `+` y se ejecutara con `executescript`, se borrarían todos los registros.

## UD3 · Creación de componentes visuales reutilizables

### Componente reutilizable: propiedades, señales, pruebas, persistencia, documentación y empaquetado

**12.** `self.buscador` es un componente propio, `Buscador`, con la señal `busquedaCambiada`, una `Signal(str)`, y `_caja` es el `QLineEdit` que tiene dentro; `self.filtrar` es un método de la ventana que recibe el texto, un `str`. Para saber cuándo cambia la búsqueda, la ventana usa `self.buscador._caja.textChanged.connect(self.filtrar)` en lugar de `self.buscador.busquedaCambiada.connect(self.filtrar)`. Las dos funcionan igual, así que el `Buscador` se puede cambiar por dentro sin que la ventana deje de funcionar.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Hoy funcionan igual, pero `_caja` es una parte **interna**: la ventana se salta la **API pública** y rompe la **encapsulación**. Si una versión nueva del componente cambia o renombra `_caja`, la ventana da un `AttributeError`; con `busquedaCambiada`, no notaría nada.

**13.** El selector empieza con la nota a 0. Con este setter, `selector.nota = 8` emite `notaCambiada` con el valor 8.

```python
def _set_nota(self, valor):
    valor = max(0, min(5, valor))
    if valor == self._nota:
        return
    self._nota = valor
    self._dibujar()
    self.notaCambiada.emit(valor)

nota = Property(int, _get_nota, _set_nota, notify=notaCambiada)
```

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Escribir en la **propiedad** ejecuta el **setter**, que **recorta** el valor antes que nada: `max(0, min(5, 8))` da 5. La nota queda en 5 y se emite **5**, no 8, así que quien escucha nunca recibe un valor fuera de 0 a 5.

**14.** Con el setter de la pregunta 13 y la nota ya en 5, `selector.nota = 9` no emite `notaCambiada`.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* El 9 se recorta a 5, que es **el valor que ya tenía**, y el setter termina con `return` antes de emitir. Solo se avisa cuando la nota **cambia de verdad**.

**15.** Une cada ejemplo con el concepto que muestra.

| | Ejemplo | | Concepto |
|---|---|---|---|
| 1 | `SelectorNota` hereda de `QFrame` para aprovechar su marco | a | `notify` |
| 2 | El `Buscador` junta una etiqueta, una caja de texto y un botón | b | Encapsulación |
| 3 | `selector.nota = 4` ejecuta `_set_nota(4)` | c | Herencia |
| 4 | La señal que se indica en `Property(…, notify=…)` avisa de que la propiedad ha cambiado | d | Composición |
| | | e | `Property` |

1 → **c** &nbsp;&nbsp;&nbsp; 2 → **d** &nbsp;&nbsp;&nbsp; 3 → **e** &nbsp;&nbsp;&nbsp; 4 → **a**

*Por qué:* La herencia es **ser** un widget que ya existe y añadirle cosas; la composición, **juntar** varios. Una `Property` se usa como un atributo, pero ejecuta su getter y su setter, y `notify` dice qué señal avisa de sus cambios.

**16.** Une cada tarea con lo que hay que hacer.

| | Tarea | | Qué se hace |
|---|---|---|---|
| 1 | Indicar que el paquete pasa a ser la versión 0.2.0 | a | `python -m build` |
| 2 | Generar el archivo que se reparte | b | Añadir PySide6 a `requirements.txt` |
| 3 | Usar el componente en otro proyecto | c | Cambiar `version` en `pyproject.toml` |
| 4 | Que al instalar el paquete se instale también PySide6 | d | `pip install` con la ruta del `.whl` |
| | | e | Añadir PySide6 a `dependencies`, en `pyproject.toml` |

1 → **c** &nbsp;&nbsp;&nbsp; 2 → **a** &nbsp;&nbsp;&nbsp; 3 → **d** &nbsp;&nbsp;&nbsp; 4 → **e**

*Por qué:* `pyproject.toml` describe el paquete, `python -m build` crea el `.whl` en `dist/` y `pip install` lo instala con sus **dependencias**. `requirements.txt` es de una **aplicación**, no del paquete: `pip` no lo lee al instalar el `.whl`.

**17.** Une cada comprobación con la herramienta que hace falta para ella.

| | Comprobación | | Herramienta |
|---|---|---|---|
| 1 | Que `error_titulo("")` devuelve un mensaje de error | a | `pytest.approx` |
| 2 | Que guardar una nota de 6 hace que la base de datos lance un `IntegrityError` | b | Una *fixture* con `tmp_path` |
| 3 | Que la media ponderada de unas notas da 3,7 | c | `assert`, sin nada más |
| 4 | Que al escribir en el buscador se emite `busquedaCambiada` | d | `pytest.raises` |
| | | e | `qtbot.waitSignal` |

1 → **c** &nbsp;&nbsp;&nbsp; 2 → **d** &nbsp;&nbsp;&nbsp; 3 → **a** &nbsp;&nbsp;&nbsp; 4 → **e**

*Por qué:* Los decimales se comparan con un margen (`approx`). Un error que **tiene que** producirse se espera con `raises`, y una señal, con `waitSignal`, que falla si no llega a tiempo. La *fixture* con `tmp_path` no comprueba nada: prepara una base de datos aparte para cada prueba.

**18.** Una ventana restaura con `QSettings` la última búsqueda, «Error», que coincide con 3 de sus 8 registros. `busquedaCambiada` está conectada primero con el filtro y después con `mostrar_resultados`, que cuenta las filas del proxy. Si `restaurar_estado()` se llama antes de cargar los registros, la barra de estado dice «0 registros» y la tabla también se queda vacía.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* La barra sí dice 0, porque se contó con el modelo aún vacío y nadie vuelve a contar. Pero la tabla muestra **3**: el proxy **guarda el filtro** y lo aplica a las filas que llegan después. El filtro es un estado y el recuento, una foto. Por eso el estado se restaura al final de `__init__`.

## UD4 · Interfaces naturales y multimodales

### Tipos de interfaces naturales y herramientas de aprendizaje automático

**19.** Para dictar las notas de los pacientes de un hospital, el reconocimiento de voz en el propio equipo protege más la privacidad que en la nube.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* La voz, con **datos de salud**, **no sale del ordenador**, y funciona sin conexión. En la nube puede acertar más, pero envía la voz fuera.

### Reconocimiento de voz y gestos de la mano

**20.** El detector acepta un gesto con una confianza mayor que 0,6. Une cada situación con el concepto que la describe.

| | Situación | | Concepto |
|---|---|---|---|
| 1 | El modelo da «Thumb_Up» con 0,58 | a | Modelo propio, con Teachable Machine |
| 2 | El 0,6 a partir del cual se acepta un gesto | b | Falso positivo |
| 3 | Mientras la mano pasa del puño a la victoria, el modelo ve un instante «Thumb_Up» | c | Confirmación durante varias imágenes seguidas |
| 4 | Hay que reconocer tres signos que el modelo no conoce | d | Umbral |
| | | e | Confianza |

1 → **e** &nbsp;&nbsp;&nbsp; 2 → **d** &nbsp;&nbsp;&nbsp; 3 → **b** &nbsp;&nbsp;&nbsp; 4 → **a**

*Por qué:* El 0,58 es la **confianza** del modelo, que no llega al **umbral**. Ver un gesto que nadie ha hecho es un **falso positivo**; la **confirmación** lo evita, pero no lo describe. Para signos nuevos hace falta un modelo **propio**.

**21.** Con este código y `CONFIRMAR = 5`, la secuencia de imágenes 5 pulgares arriba, 6 sin gesto y 5 pulgares arriba emite `gestoDetectado` dos veces.

```python
def _procesar(self, gesto):
    if gesto == self._candidato:
        self._repeticiones += 1
    else:
        self._candidato, self._repeticiones = gesto, 1
    if self._repeticiones == self.CONFIRMAR:
        if gesto is not None and gesto != self._ultimo:
            self.gestoDetectado.emit(gesto)
        self._ultimo = gesto
```

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* Las 6 imágenes sin gesto llegan a 5 y **confirman «sin gesto»**: `_ultimo` pasa a `None`, aunque no se emite nada. Así, el segundo pulgar es distinto del último y se emite. Con solo 2 imágenes sin gesto, `_ultimo` seguiría siendo el pulgar y se emitiría una sola vez.

**22.** Con el código de la pregunta 21, la secuencia 6 pulgares arriba, 1 victoria y 6 pulgares arriba emite `gestoDetectado` dos veces.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* El primer pulgar se confirma y se emite, y `_ultimo` pasa a ser el pulgar. La victoria **reinicia la cuenta**, pero dura una sola imagen y no se confirma: `_ultimo` sigue siendo el pulgar. El segundo pulgar llega a 5, pero es igual que el último y no se emite. Se emite una vez.

### Detección del cuerpo y realidad aumentada

**23.** Una aplicación de rehabilitación tiene que contar cuántas veces una persona levanta el brazo por encima del hombro. Basta con el reconocedor de gestos de la mano, porque la mano sube con el brazo.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* El reconocedor de gestos dice **qué forma tiene la mano** a partir de sus 21 puntos, pero no sabe dónde está el **hombro**. Para saber si la muñeca está por encima del hombro hace falta el **modelo de postura**, con los 33 puntos del cuerpo.

**24.** Une cada pregunta que se hace una aplicación con lo que necesita para responderla.

| | Pregunta | | Lo que necesita |
|---|---|---|---|
| 1 | ¿Tiene la persona los brazos levantados? | a | Un marcador o una superficie reconocida en la imagen |
| 2 | ¿Es un pulgar arriba? | b | El ángulo entre la cadera, la rodilla y el tobillo |
| 3 | ¿Dónde se dibuja la etiqueta del objeto? | c | El texto que ha reconocido el modelo de voz |
| 4 | ¿Está la rodilla doblada? | d | La posición de las muñecas respecto a los hombros, con el modelo de postura |
| | | e | La forma de la mano, con sus 21 puntos |

1 → **d** &nbsp;&nbsp;&nbsp; 2 → **e** &nbsp;&nbsp;&nbsp; 3 → **a** &nbsp;&nbsp;&nbsp; 4 → **b**

*Por qué:* El modelo de postura da 33 puntos del cuerpo, con los que se comparan posiciones, como la muñeca y el hombro, o se calculan ángulos, como el de la rodilla. La forma de la mano la da el reconocedor de gestos. La realidad aumentada necesita una referencia en la imagen para dibujar en el sitio correcto.

### Información persistente, manual de usuario, pruebas de integración y de regresión

**25.** Une cada prueba con su tipo.

| | Prueba | | Tipo |
|---|---|---|---|
| 1 | Tras cambiar el orden de los parámetros del `Buscador`, se vuelven a pasar todas las pruebas | a | Unitaria |
| 2 | Se comprueba que `media([4, 2])` da 3, sin ventana ni base de datos | b | De integración |
| 3 | Se escribe un registro en la ventana y se comprueba que queda en la base de datos | c | De usabilidad |
| 4 | Una persona que no conoce la aplicación intenta añadir y eliminar un registro sin ayuda | d | De humo |
| | | e | De regresión |

1 → **e** &nbsp;&nbsp;&nbsp; 2 → **a** &nbsp;&nbsp;&nbsp; 3 → **b** &nbsp;&nbsp;&nbsp; 4 → **c**

*Por qué:* El tipo depende de **qué** se comprueba: una pieza sola (unitaria), varias piezas juntas (integración), que lo que funcionaba sigue funcionando tras un cambio (regresión) o que las personas consiguen usarla (usabilidad).
