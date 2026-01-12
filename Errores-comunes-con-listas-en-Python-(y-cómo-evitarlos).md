# Errores comunes con listas en Python (y cómo evitarlos)

Las listas son una de las estructuras más usadas en Python, pero también una fuente frecuente de errores,
especialmente al modificar datos, recorrer listas y trabajar con referencias.

Esta página muestra **errores reales**, explica **por qué ocurren** y cómo **evitarlos correctamente**.

---

## Error 1: Modificar una lista mientras se recorre

```python
numeros = [1, 2, 3, 4]

for n in numeros:
    if n % 2 == 0:
        numeros.remove(n)

print(numeros)
```


Salida:

```python
[1, 3]
```

⚠ El resultado puede ser incorrecto en otros casos.

Cómo evitarlo:

```python
numeros = [n for n in numeros if n % 2 != 0]
```


## Error 2: Usar append() cuando se necesita extend()

```python
lista = [1, 2]
lista.append([3, 4])
print(lista)
```

Salida:

```python
[1, 2, [3, 4]]
```

❌ Lista anidada no deseada.

Cómo evitarlo:

```python
lista.extend([3, 4])
```

## Error 3: Usar extend() con un valor no iterable

```python
lista = [1, 2]
lista.extend(3)
```

Salida:

```python
TypeError: 'int' object is not iterable
```

Cómo evitarlo:

```python
lista.append(3)
```

## Error 4: Acceder a un índice fuera de rango

```python
lista = [10, 20, 30]
print(lista[3])
```

Salida:

```python
IndexError: list index out of range
```

Cómo evitarlo:

```python
if len(lista) > 3:
    print(lista[3])
```

## Error 5: Usar pop() en una lista vacía

```python
lista = []
lista.pop()
```

Salida:

```python
IndexError: pop from empty list
```

Cómo evitarlo:

```python
if lista:
    lista.pop()
```

## Error 6: Pensar que remove() elimina todas las coincidencias

```python
numeros = [1, 2, 2, 3]
numeros.remove(2)
print(numeros)
```python

Salida:

```python
[1, 2, 3]
```

❌ Solo elimina la primera coincidencia.

Cómo evitarlo:

```python
numeros = [n for n in numeros if n != 2]
```

## Error 7: Copiar listas por referencia sin querer

```python
a = [1, 2, 3]
b = a
b.append(4)

print(a)
```

Salida:

```python
[1, 2, 3, 4]
```

❌ Ambas variables apuntan a la misma lista.

Cómo evitarlo:

```python
b = a.copy()
```

## Error 8: Usar = en lugar de copiar una lista

```python
original = [1, 2, 3]
copia = original
copia.clear()

print(original)
```

Salida:

```python
[]
```

Cómo evitarlo:

```python
copia = original[:]
```

## Error 9: Crear listas vacías dentro de un bucle incorrectamente

```python
resultado = []

for i in range(3):
    resultado.append([])
    resultado[i].append(i)

print(resultado)
```

Salida:

```python
[[0], [1], [2]]
```

✔ Correcto, pero cuidado con este error común:

```python
resultado = [[]] * 3
resultado[0].append(1)
print(resultado)
```

Salida:

```python
[[1], [1], [1]]
```

❌ Referencias compartidas.

## Error 10: Usar listas cuando un set sería mejor

```python
valores = [1, 2, 2, 3, 3]
print(valores)
```

Salida:

```python
[1, 2, 2, 3, 3]
```

⚠ Duplicados no deseados.

Cómo evitarlo:

```python
valores = list(set(valores))
```

Reglas prácticas para evitar errores con listas

* No modifiques listas mientras las recorres
* Usa append() y extend() correctamente
* Copia listas cuando sea necesario
* Verifica índices antes de acceder
* Evita referencias compartidas sin intención

## Conclusión

La mayoría de los errores con listas en Python no son complejos, pero sí frecuentes.
Aplicar estas buenas prácticas hará tu código:

* Más seguro
* Más predecible
* Más fácil de mantener