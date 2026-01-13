# Funciones lambda en Python — usos comunes y límites

Las **funciones lambda** son funciones **anónimas**, **pequeñas** y **de una sola expresión**.  
Se usan para definir lógica simple de forma compacta, sin necesidad de `def`.

Son comunes en:
- Operaciones rápidas
- `map()`, `filter()`, `sorted()`
- Código funcional
- Callbacks simples

---

## Sintaxis básica

```python
lambda argumentos: expresión

## Ejemplo 1: Lambda más simple

```python
suma = lambda a, b: a + b
print(suma(3, 5))
```

Salida:

```python
8
```

## Ejemplo 2: Lambda sin asignar a variable

```python
print((lambda x: x * 2)(4))
```

Salida:

```python
8
```

✔ Uso inmediato.

## Ejemplo 3: Lambda con map()

```python
numeros = [1, 2, 3, 4]
resultado = list(map(lambda x: x * 2, numeros))
print(resultado)
```

Salida:

```python
[2, 4, 6, 8]
```

## Ejemplo 4: Lambda con filter()

```python
numeros = [1, 2, 3, 4, 5]
pares = list(filter(lambda x: x % 2 == 0, numeros))
print(pares)
```

Salida:

```python
[2, 4]
```

## Ejemplo 5: Lambda con sorted()

```python
usuarios = [
    {"nombre": "Ana", "edad": 30},
    {"nombre": "Luis", "edad": 25}
]

ordenados = sorted(usuarios, key=lambda u: u["edad"])
print(ordenados)
```

Salida:

```python
[{'nombre': 'Luis', 'edad': 25}, {'nombre': 'Ana', 'edad': 30}]
```

## Ejemplo 6: Lambda como clave de ordenación

```python
palabras = ["python", "es", "genial"]
ordenadas = sorted(palabras, key=lambda x: len(x))
print(ordenadas)
```

Salida:

```python
['es', 'python', 'genial']
```

## Ejemplo 7: Lambda vs función normal

```python
def es_par(x):
    return x % 2 == 0

lambda_par = lambda x: x % 2 == 0

print(es_par(4))
print(lambda_par(4))
```

Salida:

```python
True
True
```

✔ Ambas funcionan igual.

## Ejemplo 8: Límite — lógica compleja (mala práctica)

```python
lambda x:
    if x > 0:
        return x
```

❌ Sintaxis inválida.

Cómo evitarlo:

```python
def validar(x):
    if x > 0:
        return x
```

## Ejemplo 9: Límite — legibilidad reducida

```python
resultado = list(map(lambda x: x**2 if x > 0 else 0, numeros))
```

⚠ Difícil de leer.

Mejor:

```python
def transformar(x):
    return x**2 if x > 0 else 0
```

Ejemplo 10: Regla práctica rápida
¿Una sola expresión simple? → lambda  
¿Lógica compleja o reutilizable? → def

## Cuándo usar funciones lambda

Usa lambda cuando:

* La función es corta
* La lógica es obvia
* Se usa en el mismo lugar

## Es una sola expresión

Evita lambda cuando:

* Hay múltiples pasos
* Necesitas reutilización
* La legibilidad se ve afectada
* Requieres documentación

## Conclusión

Las funciones lambda son una herramienta útil, pero no reemplazan a las funciones normales.
Usarlas correctamente mejora la expresividad del código; abusar de ellas lo empeora.