# Listas en Python — métodos `append()`, `extend()` e `insert()`

Los métodos `append()`, `extend()` e `insert()` se utilizan para **añadir elementos a una lista**, pero **no hacen lo mismo**.

Entender sus diferencias es clave para evitar errores comunes y escribir código más claro.

---

## Resumen rápido

| Método     | Qué hace                                  |
|------------|--------------------------------------------|
| `append()` | Añade **un solo elemento** al final        |
| `extend()` | Añade **múltiples elementos** al final     |
| `insert()` | Inserta un elemento en una posición concreta |

---

## Ejemplo 1: Añadir un elemento con `append()`

```python
numeros = [1, 2, 3]
numeros.append(4)
print(numeros)
```

Salida:

```python
[1, 2, 3, 4]
```

## Ejemplo 2: append() añade el elemento como uno solo

```python
numeros = [1, 2]
numeros.append([3, 4])
print(numeros)
```

Salida:

```python
[1, 2, [3, 4]]
```

⚠ append() no aplana listas.

## Ejemplo 3: Añadir múltiples elementos con extend()

```python
numeros = [1, 2]
numeros.extend([3, 4])
print(numeros)
```

Salida:

```python
[1, 2, 3, 4]
```

✔ extend() añade cada elemento por separado.

## Ejemplo 4: extend() con otro iterable

```python
letras = ["a", "b"]
letras.extend("cd")
print(letras)
```

Salida:

```python
['a', 'b', 'c', 'd']
```

⚠ extend() itera sobre el valor recibido.

## Ejemplo 5: Insertar en una posición específica con insert()

```python
frutas = ["manzana", "naranja"]
frutas.insert(1, "banana")
print(frutas)
```

Salida:

```python
['manzana', 'banana', 'naranja']
```

## Ejemplo 6: Insertar al inicio de la lista

```python
frutas = ["banana", "naranja"]
frutas.insert(0, "manzana")
print(frutas)
```

Salida:

```python
['manzana', 'banana', 'naranja']
```

Ejemplo 7: Insertar fuera del rango

```python
numeros = [1, 2, 3]
numeros.insert(10, 4)
print(numeros)
```

Salida:

```python
[1, 2, 3, 4]
```

✔ Python inserta al final.

## Ejemplo 8: Comparación directa append() vs extend()

```python
lista1 = [1, 2]
lista2 = [1, 2]

lista1.append([3, 4])
lista2.extend([3, 4])

print(lista1)
print(lista2)
```

Salida:

```python
[1, 2, [3, 4]]
[1, 2, 3, 4]
```

## Ejemplo 9: Construir una lista paso a paso

```python
resultado = []
resultado.append("inicio")
resultado.append("proceso")
resultado.append("fin")
print(resultado)
```

Salida:

```python
['inicio', 'proceso', 'fin']
```

## Ejemplo 10: Error común a evitar

```python
numeros = [1, 2]
numeros.extend(3)
```

Salida:

```python
TypeError: 'int' object is not iterable
```

❌ extend() necesita un iterable.

Cuándo usar cada método

* Usa append() cuando añadas un solo elemento
* Usa extend() cuando añadas varios elementos
* Usa insert() cuando el orden sea importante

## Conclusión

Estos tres métodos cubren la mayoría de los casos al construir y modificar listas.

Elegir el correcto hace el código:

* Más claro
* Más eficiente
* Menos propenso a errores
