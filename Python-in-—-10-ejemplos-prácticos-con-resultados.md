# Python `in` — 10 ejemplos prácticos con resultados

El operador `in` en Python se utiliza para **comprobar si un valor existe dentro de una colección**, como un string, lista, tupla, conjunto o diccionario.  
Devuelve siempre un **valor booleano (`True` o `False`)**.

Es una herramienta fundamental para validaciones, búsquedas y control de flujo.

## Sintaxis

```python
valor in coleccion
```

## Ejemplo 1: Comprobar si una palabra existe en un string

```python
texto = "Aprender Python es útil"
resultado = "Python" in texto
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 2: Búsqueda sensible a mayúsculas

```python
texto = "Aprender Python"
resultado = "python" in texto
print(resultado)
```

Salida:

```python
False
```

## Ejemplo 3: Ignorar mayúsculas usando lower()

```python
texto = "Aprender Python"
resultado = "python" in texto.lower()
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 4: Comprobar si un elemento está en una lista

```python
numeros = [1, 2, 3, 4, 5]
resultado = 3 in numeros
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 5: Comprobar ausencia usando not in

```python
numeros = [1, 2, 3]
resultado = 10 not in numeros
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 6: Verificar una clave en un diccionario

```python
usuario = {"nombre": "Ana", "edad": 30}
resultado = "edad" in usuario
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 7: Verificar un valor en un diccionario

```python
usuario = {"nombre": "Ana", "edad": 30}
resultado = 30 in usuario.values()
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 8: Filtrar una lista usando in

```python
palabras = ["python", "java", "c++", "javascript"]
resultado = [p for p in palabras if "py" in p]
print(resultado)
```

Salida:

```python
['python']
```

## Ejemplo 9: Validar extensión de archivo

```python
archivo = "reporte.pdf"
resultado = archivo.endswith(".pdf") and "." in archivo
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 10: Validar múltiples opciones

```python
respuesta = "si"
resultado = respuesta in ["si", "sí", "yes"]
print(resultado)
```

Salida:

```python
True
```

## Conclusión

El operador in es esencial para:

Validar contenido
Buscar elementos rápidamente
Escribir condiciones claras y legibles
Filtrar datos de forma eficiente

Su uso hace el código más expresivo y fácil de mantener.