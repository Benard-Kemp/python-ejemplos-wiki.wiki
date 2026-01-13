# Errores comunes con módulos e imports en Python (y cómo evitarlos)

A medida que los proyectos crecen, los **imports** se convierten en una fuente frecuente de errores.
Muchos de ellos no tienen que ver con Python en sí, sino con **estructura, contexto de ejecución y malas prácticas**.

Esta página recoge **errores reales**, explica **por qué ocurren** y muestra **cómo evitarlos correctamente**.

---

## Error 1: Importar un módulo que no existe

```python
import mi_modulo
```

Salida:

```python
ModuleNotFoundError: No module named 'mi_modulo'
```

Causas comunes:

El archivo no existe

Error tipográfico

El módulo no está en el path

Cómo evitarlo:

Verifica el nombre del archivo

Asegúrate de estar en el directorio correcto

Usa imports relativos si aplica

## Error 2: Confundir archivos y carpetas

utils.py

```python
from utils.operaciones import sumar
```

❌ utils no es un paquete, es un archivo.

Cómo evitarlo:

utils/
├── __init__.py
└── operaciones.py

## Error 3: Olvidar __init__.py en paquetes

mi_paquete/
└── operaciones.py

```python
from mi_paquete import operaciones
```

⚠ En versiones antiguas de Python esto falla.

Cómo evitarlo:

mi_paquete/
├── __init__.py
└── operaciones.py

## Error 4: Ejecutar archivos desde el contexto incorrecto

python utils/operaciones.py

```python
from .validaciones import validar
```

Salida:

ImportError: attempted relative import with no known parent package


Cómo evitarlo:
Ejecuta desde el archivo principal:

```python
python main.py
```

O usa imports absolutos.

## Error 5: Abusar de from modulo import *

```python
from math_utils import *
```

⚠ Dificulta la lectura y puede sobrescribir nombres.

Cómo evitarlo:

```python
from math_utils import sumar, restar
```

## Error 6: Imports circulares

```python
# a.py
import b
```

```python
# b.py
import a
```

Salida:

ImportError: cannot import name ...


Cómo evitarlo:

Reestructura el código

Extrae lógica común a un tercer módulo

Importa dentro de funciones si es necesario

## Error 7: Importar módulos estándar con nombres propios

```python
import json
```

```python
json.py
```

❌ El archivo local sobrescribe el módulo estándar.

Cómo evitarlo:
No nombres archivos como:

json.py

sys.py

random.py

## Error 8: Colocar imports en cualquier parte del archivo

```python
def funcion():
    import math
    return math.sqrt(4)
```

⚠ Funciona, pero es confuso.

Cómo evitarlo:

```python
import math

def funcion():
    return math.sqrt(4)
```

✔ Imports al inicio del archivo (salvo casos justificados).

## Error 9: No agrupar imports correctamente

```python
import requests
import os
from mi_paquete import utils
```

Cómo evitarlo (buena práctica):

```python
import os
import sys

import requests

from mi_paquete import utils
```

✔ Orden recomendado:

Librería estándar

Librerías externas

Módulos propios

## Error 10: Asumir que el entorno tiene todo instalado

```python
import requests
```

Salida:

```python
ModuleNotFoundError: No module named 'requests'
```

Cómo evitarlo:

Usa entornos virtuales

Documenta dependencias

Usa requirements.txt

## Reglas prácticas para evitar errores con imports

* Imports siempre claros y explícitos
* Evita import *
* No ejecutes módulos internos directamente
* Usa nombres de archivo no conflictivos
* Organiza bien la estructura del proyecto
* Agrupa imports de forma consistente

## Conclusión

La mayoría de los problemas con módulos e imports no son complejos,
pero sí frustrantes si no se entienden bien.

Una buena organización del código y imports claros hacen tus proyectos:

* Más mantenibles
* Más escalables
* Más profesionales