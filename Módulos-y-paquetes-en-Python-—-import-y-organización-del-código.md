# Módulos y paquetes en Python — import y organización del código

A medida que los programas crecen, es fundamental **organizar el código**.  
Python lo hace mediante **módulos** y **paquetes**, que permiten dividir la lógica en archivos reutilizables.

Dominar este concepto es clave para escribir código:
- Escalable
- Reutilizable
- Profesional

---

## Qué es un módulo

Un **módulo** es simplemente un archivo `.py` que contiene:
- Funciones
- Variables
- Clases
- Código reutilizable

### Ejemplo de módulo

Archivo `math_utils.py`:
```python
def sumar(a, b):
    return a + b
```

Importar un módulo completo

```python
import math_utils

print(math_utils.sumar(2, 3))
```

Salida:

```python
5
```

✔ Se accede usando nombre_modulo.funcion.

Importar funciones específicas

```python
from math_utils import sumar

print(sumar(2, 3))
```

Salida:

```python
5
```

✔ Código más limpio cuando solo necesitas algunas funciones.

Importar con alias

```python
import math_utils as mu

print(mu.sumar(2, 3))
```

Salida:

```python
5
```

✔ Útil para nombres largos o evitar conflictos.

Importar todo (NO recomendado)
```python
from math_utils import *
```

⚠ Puede causar conflictos y dificulta la lectura del código.

Qué es un paquete

Un paquete es una carpeta que contiene múltiples módulos relacionados.

Estructura típica:

mi_paquete/
│
├── __init__.py
├── operaciones.py
└── validaciones.py

Importar desde un paquete
from mi_paquete.operaciones import sumar

Ejemplo completo de paquete

Archivo mi_paquete/operaciones.py:

```python
def multiplicar(a, b):
    return a * b
```

Archivo principal:

from mi_paquete.operaciones import multiplicar

```python
print(multiplicar(3, 4))
```

Salida:

```python
12
```

El archivo __init__.py
mi_paquete/
├── __init__.py
└── operaciones.py


Indica que la carpeta es un paquete

Puede estar vacío

Puede inicializar el paquete

Ejemplo:

```python
from .operaciones import multiplicar
```

Organización recomendada del código
proyecto/
│
├── main.py
├── utils/
│   ├── __init__.py
│   ├── strings.py
│   └── numeros.py
└── models/
    ├── __init__.py
    └── usuario.py


✔ Separación clara por responsabilidad.

Importaciones relativas (avanzado)
from .operaciones import sumar


✔ Usado dentro de paquetes.

⚠ No funciona en scripts ejecutados directamente.

## Buenas prácticas con imports

* Un import por línea
* Imports al inicio del archivo
* Evita import *
* Usa alias claros
* Agrupa imports: estándar → terceros → propios

Ejemplo recomendado:

import os
import sys
import requests

from mi_paquete.operaciones import sumar

## Cuándo usar módulos y paquetes

Usa módulos cuando:

* Reutilizas funciones
* El archivo crece demasiado

## Usa paquetes cuando

* El proyecto tiene múltiples áreas
* Quieres escalar el código
* Trabajas en equipo

## Conclusión

Módulos y paquetes permiten que el código Python:

* Crezca sin volverse caótico
* Sea reutilizable y mantenible
* Siga estándares profesionales

Aprender a organizar bien el código es tan importante como aprender a escribirlo.