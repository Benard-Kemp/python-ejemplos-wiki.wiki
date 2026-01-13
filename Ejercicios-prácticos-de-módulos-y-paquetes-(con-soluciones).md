# Ejercicios prácticos de módulos y paquetes (con soluciones)

Esta página reúne **ejercicios prácticos** para dominar **módulos y paquetes en Python**: `import`, estructura de carpetas y organización del código.  
Cada ejercicio incluye **enunciado**, **solución** y **salida esperada**.

Nivel recomendado: **principiante → intermedio**.

---

## Ejercicio 1: Crear e importar un módulo propio

**Enunciado:**  
Crea un módulo llamado `math_utils.py` con una función `sumar(a, b)`. Luego impórtalo y úsalo.

**Solución:**

Archivo `math_utils.py`:

```python
def sumar(a, b):
    return a + b
```

Archivo main.py:

```python
import math_utils

print(math_utils.sumar(2, 3))
```

Salida:

```python
5
```

## Ejercicio 2: Importar una función específica

Enunciado:
Importa solo la función sumar desde math_utils.py.

Solución:

main.py:

```python
from math_utils import sumar

print(sumar(10, 5))
```

Salida:

```python
15
```

## Ejercicio 3: Importar con alias

Enunciado:
Importa el módulo math_utils usando un alias corto.

Solución:

main.py:

```python
import math_utils as mu

print(mu.sumar(7, 8))
```

Salida:

```python
15
```

## Ejercicio 4: Crear un paquete con estructura correcta

Enunciado:
Crea un paquete utils con un módulo strings.py que tenga una función mayusculas(texto).

Solución (estructura):

proyecto/
├── main.py
└── utils/
    ├── __init__.py
    └── strings.py


Archivo utils/strings.py:

```python
def mayusculas(texto):
    return texto.upper()
```

Archivo main.py:

```python
from utils.strings import mayusculas

print(mayusculas("python"))
```

Salida:

PYTHON

## Ejercicio 5: Importar desde un submódulo dentro de un paquete

Enunciado:
Dentro del paquete utils, crea numeros.py con es_par(n) y úsalo desde main.py.

Solución:

utils/numeros.py:

```python
def es_par(n):
    return n % 2 == 0
```

main.py:

```python
from utils.numeros import es_par

print(es_par(4))
print(es_par(7))
```

Salida:

```python
True
False
```

## Ejercicio 6: Exponer funciones en __init__.py

Enunciado:
Permite importar es_par directamente desde utils (sin mencionar numeros).

Solución:

utils/__init__.py:

```python
from .numeros import es_par
```

main.py:

from utils import es_par

```python
print(es_par(10))
```

Salida:

```python
True
```

## Ejercicio 7: Evitar import * y hacerlo explícito

Enunciado:
Reemplaza un from utils import * por imports explícitos.

Solución (recomendado):

```python
from utils import es_par
from utils.strings import mayusculas

print(es_par(3))
print(mayusculas("hola"))
```

Salida:

```python
False
HOLA
```

## Ejercicio 8: Detectar un import circular (caso típico)

Enunciado:
Simula un import circular entre dos módulos y luego corrígelo moviendo lógica común.

Solución (problema):

a.py:

```python
import b

def fa():
    return "A"
```







b.py:

```python
import a

def fb():
    return "B"
```


⚠ Esto puede fallar en proyectos reales.

Corrección (recomendada):
Crea un tercer módulo common.py con lo compartido, o reestructura para que uno no dependa del otro.

## Ejercicio 9: Evitar conflictos con módulos estándar

Enunciado:
Explica por qué no deberías llamar un archivo json.py o random.py.

Solución:
Si tienes un archivo local llamado json.py, al hacer:

```python
import json
```

Python puede importar tu archivo local en lugar del módulo estándar, causando errores inesperados.

Regla práctica:
No nombres archivos como módulos estándar (json.py, sys.py, random.py, etc.).

## Ejercicio 10: Buenas prácticas de organización de imports

Enunciado:
Ordena los imports correctamente (estándar → terceros → propios).

Solución:

```python
import os
import sys

import requests

from utils.strings import mayusculas
from utils.numeros import es_par
```

Salida:
(No imprime nada, pero es la estructura recomendada)

## Conclusión

Estos ejercicios cubren los patrones esenciales para trabajar con módulos y paquetes:

* 1. Crear módulos reutilizables
* 1. Importar de forma clara y segura
* 1. Organizar un proyecto con paquetes
* 1. Evitar errores comunes (circular imports, conflictos, import *)
* 1. Mantener imports ordenados y profesionales