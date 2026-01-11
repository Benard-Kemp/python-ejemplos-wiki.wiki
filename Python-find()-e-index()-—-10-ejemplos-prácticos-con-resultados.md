# Python `find()` e `index()` — 10 ejemplos prácticos con resultados

Los métodos `find()` e `index()` en Python se utilizan para **buscar la posición de un texto dentro de un string**.  
Ambos devuelven el **índice de la primera coincidencia**, pero se comportan de forma distinta cuando el valor no existe.

- `find()` devuelve `-1`
- `index()` lanza un `ValueError`

## Sintaxis

```python
texto.find(valor, start, end)
texto.index(valor, start, end)
```

## Ejemplo 1: Buscar una palabra con find()

```python
texto = "Aprender Python es útil"
resultado = texto.find("Python")
print(resultado)
```

Salida:

```python
9
```

## Ejemplo 2: Buscar una palabra con index()

```python
texto = "Aprender Python es útil"
resultado = texto.index("Python")
print(resultado)
```

Salida:

```python
9
```

## Ejemplo 3: Valor no encontrado con find()

```python
texto = "Hola mundo"
resultado = texto.find("Python")
print(resultado)
```

Salida:

```python
-1
```

## Ejemplo 4: Valor no encontrado con index()

```python
texto = "Hola mundo"
resultado = texto.index("Python")
print(resultado)
```

Salida:

```python
ValueError: substring not found
```

## Ejemplo 5: Evitar errores usando find()

```python
texto = "Hola mundo"
if texto.find("Python") != -1:
    print("Encontrado")
else:
    print("No encontrado")
```

Salida:

```python
No encontrado
```

## Ejemplo 6: Buscar desde una posición específica

```python
texto = "Python es poderoso"
resultado = texto.find("o", 10)
print(resultado)
```

Salida:

```python
11
```

## Ejemplo 7: Buscar dentro de un rango

```python
texto = "Python es poderoso"
resultado = texto.find("o", 0, 6)
print(resultado)
```

Salida:

```python
-1
```

## Ejemplo 8: Buscar múltiples ocurrencias

```python
texto = "banana"
posiciones = []
indice = texto.find("a")

while indice != -1:
    posiciones.append(indice)
    indice = texto.find("a", indice + 1)

print(posiciones)
```

Salida:

```python
[1, 3, 5]
```

## Ejemplo 9: Comparar find() e index() de forma segura

```python
texto = "Python"

if "Py" in texto:
    print(texto.index("Py"))
```

Salida:

```python
0
```

## Ejemplo 10: Buscar texto en una lista de strings

```python
frases = ["Hola mundo", "Aprender Python", "Código limpio"]

resultado = [f for f in frases if f.find("Python") != -1]
print(resultado)
```

Salida:

```python
['Aprender Python']
```

## Conclusión

Usa find() cuando no estés seguro de que el texto exista

Usa index() cuando debe existir y un error sea aceptable

Ambos métodos son fundamentales para análisis de texto y validaciones en Python.