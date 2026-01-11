# Listas en Python — 10 ejemplos prácticos con resultados

Las listas en Python permiten **almacenar múltiples valores en una sola variable**.  
Son mutables, ordenadas y extremadamente versátiles.

Se utilizan para:
- Colecciones de datos
- Procesamiento de información
- Iteraciones y filtros
- Preparación de datos

## Sintaxis básica

```python
lista = [elemento1, elemento2, elemento3]
```

## Ejemplo 1: Crear una lista simple

```python
numeros = [1, 2, 3, 4, 5]
print(numeros)
```

Salida:

```python
[1, 2, 3, 4, 5]
```

## Ejemplo 2: Acceder a un elemento por índice

```python
frutas = ["manzana", "banana", "naranja"]
print(frutas[0])
```

Salida:

```python
manzana
```

## Ejemplo 3: Índices negativos

```python
frutas = ["manzana", "banana", "naranja"]
print(frutas[-1])
```

Salida:

```python
naranja
```

## Ejemplo 4: Modificar un elemento

```python
frutas = ["manzana", "banana", "naranja"]
frutas[1] = "pera"
print(frutas)
```

Salida:

```python
['manzana', 'pera', 'naranja']
```

## Ejemplo 5: Añadir un elemento con append()

```python
frutas = ["manzana", "banana"]
frutas.append("naranja")
print(frutas)
```

Salida:

```python
['manzana', 'banana', 'naranja']
```

## Ejemplo 6: Insertar en una posición específica

```python
frutas = ["manzana", "naranja"]
frutas.insert(1, "banana")
print(frutas)
```

Salida:

```pythoN
['manzana', 'banana', 'naranja']
```

## Ejemplo 7: Eliminar un elemento con remove()

```python
frutas = ["manzana", "banana", "naranja"]
frutas.remove("banana")
print(frutas)
```


Salida:

```python
['manzana', 'naranja']
```


## Ejemplo 8: Eliminar por índice con pop()

```python
frutas = ["manzana", "banana", "naranja"]
resultado = frutas.pop(1)
print(resultado)
print(frutas)
```

Salida:

```python
banana
['manzana', 'naranja']
```

## Ejemplo 9: Recorrer una lista con for

```python
frutas = ["manzana", "banana", "naranja"]

for fruta in frutas:
    print(fruta)
```

Salida:

```python
manzana
banana
naranja
```

## Ejemplo 10: Comprobar existencia con in

```python
frutas = ["manzana", "banana", "naranja"]
resultado = "banana" in frutas
print(resultado)
```


Salida:

```python
True
```

## Conclusión

Las listas son una de las estructuras más importantes de Python.
Dominar su uso es clave para avanzar hacia:

* * Comprensiones de listas
* * Manipulación de datos
* * Algoritmos básicos