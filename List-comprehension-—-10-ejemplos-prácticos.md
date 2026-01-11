# List comprehension — 10 ejemplos prácticos con resultados

La *list comprehension* es una forma **concisa y legible** de crear listas en Python a partir de otras listas o iterables.

Permite escribir código más corto, claro y expresivo que los bucles tradicionales.

## Sintaxis básica

```python
[nueva_expresion for elemento in iterable if condicion]
```

## Ejemplo 1: Crear una lista de números

```python
numeros = [n for n in range(5)]
print(numeros)
```

Salida:

```python
[0, 1, 2, 3, 4]
```

## Ejemplo 2: Elevar números al cuadrado

```python
numeros = [1, 2, 3, 4]
resultado = [n**2 for n in numeros]
print(resultado)
```

Salida:

```python
[1, 4, 9, 16]
```

## Ejemplo 3: Filtrar números pares

```python
numeros = [1, 2, 3, 4, 5, 6]
resultado = [n for n in numeros if n % 2 == 0]
print(resultado)
```

Salida:

```python
[2, 4, 6]
```

## Ejemplo 4: Convertir strings a mayúsculas

```python
palabras = ["python", "es", "genial"]
resultado = [p.upper() for p in palabras]
print(resultado)
```

Salida:

```python
['PYTHON', 'ES', 'GENIAL']
```

## Ejemplo 5: Limpiar espacios en strings

```python
datos = ["  a ", " b", "c  "]
resultado = [d.strip() for d in datos]
print(resultado)
```

Salida:

```python
['a', 'b', 'c']
```

## Ejemplo 6: Convertir strings a números

```python
valores = ["10", "20", "30"]
resultado = [int(v) for v in valores]
print(resultado)
```

Salida:

```python
[10, 20, 30]
```

## Ejemplo 7: Reemplazar valores condicionalmente

```python
numeros = [1, 2, 3, 4]
resultado = [n if n % 2 == 0 else 0 for n in numeros]
print(resultado)
```

Salida:

```python
[0, 2, 0, 4]
```

## Ejemplo 8: Filtrar palabras por longitud

```python
palabras = ["sol", "python", "codigo", "ai"]
resultado = [p for p in palabras if len(p) > 3]
print(resultado)
```

Salida:

```python
['python', 'codigo']
```

## Ejemplo 9: Aplanar una lista de listas

```python
matriz = [[1, 2], [3, 4], [5, 6]]
resultado = [n for fila in matriz for n in fila]
print(resultado)
```

Salida:

```python
[1, 2, 3, 4, 5, 6]
```

## Ejemplo 10: Alternativa clara a un bucle for

```python
resultado = []
for n in range(5):
    resultado.append(n * 2)

print(resultado)
```


Versión con list comprehension:

```python
resultado = [n * 2 for n in range(5)]
print(resultado)
```

Salida:

```python
[0, 2, 4, 6, 8]
```

## Conclusión

La list comprehension permite:

* Escribir menos código
* Mejorar la legibilidad
* Expresar transformaciones de datos claramente

Es una herramienta esencial para trabajar eficientemente con listas en Python.