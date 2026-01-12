# Ejercicios prácticos de listas y tuplas (con soluciones)

Esta página reúne **ejercicios prácticos** para consolidar el uso de **listas y tuplas en Python**.  
Cada ejercicio incluye su **solución explicada** y **salida esperada**.

Nivel recomendado: **principiante → intermedio**.

---

## Ejercicio 1: Sumar todos los números de una lista

**Enunciado:**  
Dada una lista de números, calcula la suma total.

```python
numeros = [10, 20, 30, 40]
```

Solución:

```python
resultado = sum(numeros)
print(resultado)
```

Salida:

```python
100
```

## Ejercicio 2: Obtener el último elemento sin usar índices negativos

Enunciado:
Obtén el último elemento de una lista sin usar [-1].

```python
frutas = ["manzana", "banana", "naranja"]
```

Solución:

```python
resultado = frutas[len(frutas) - 1]
print(resultado)
```

Salida:

```python
naranja
```

## Ejercicio 3: Eliminar duplicados usando una tupla

Enunciado:
Convierte una lista con duplicados en una tupla sin duplicados.

```python
valores = [1, 2, 2, 3, 3, 4]
```

Solución:

```python
resultado = tuple(set(valores))
print(resultado)
```

Salida (orden no garantizado):

```python
(1, 2, 3, 4)
```

## Ejercicio 4: Desempaquetar una tupla

Enunciado:
Desempaqueta la siguiente tupla en tres variables.

```python
datos = ("Ana", 30, "Madrid")
```

Solución:

```python
nombre, edad, ciudad = datos
print(nombre, edad, ciudad)
```

Salida:

```python
Ana 30 Madrid
```

## Ejercicio 5: Filtrar números pares usando list comprehension

Enunciado:
Crea una nueva lista solo con números pares.

```python
numeros = [1, 2, 3, 4, 5, 6]
```

Solución:

```python
resultado = [n for n in numeros if n % 2 == 0]
print(resultado)
```

Salida:

```python
[2, 4, 6]
```

## Ejercicio 6: Convertir una lista en una tupla inmutable

Enunciado:
Convierte una lista de coordenadas en una tupla.

```python
coordenadas = [40.4, -3.7]
```

Solución:

```python
resultado = tuple(coordenadas)
print(resultado)
```

Salida:

```python
(40.4, -3.7)
```

## Ejercicio 7: Vaciar una lista correctamente

Enunciado:
Vacía una lista sin eliminar la referencia.

```python
datos = [1, 2, 3]
```

Solución:

```python
datos.clear()
print(datos)
```

Salida:

```python
[]
```

## Ejercicio 8: Aplanar una lista de tuplas

Enunciado:
Convierte una lista de tuplas en una lista simple.

```python
pares = [(1, 2), (3, 4), (5, 6)]
```

Solución:

```python
resultado = [n for tupla in pares for n in tupla]
print(resultado)
```


Salida:

```python
[1, 2, 3, 4, 5, 6]
```

## Ejercicio 9: Comprobar si un valor existe en una tupla

Enunciado:
Verifica si el valor "Python" existe en la tupla.

```python
lenguajes = ("Python", "Java", "C++")
```


Solución:

```python
resultado = "Python" in lenguajes
print(resultado)
```

Salida:

```python
True
```

## Ejercicio 10: Elegir la estructura correcta

Enunciado:
Elige entre lista o tupla para cada caso.

a) Lista de tareas que cambia constantemente
b) Coordenadas GPS fijas


Solución:

a) Lista
b) Tupla

## Conclusión

Estos ejercicios refuerzan conceptos clave como:

* Mutabilidad vs inmutabilidad
* Uso correcto de métodos de listas
* Desempaquetado de tuplas
* List comprehension
* Elección correcta de estructuras

Dominar estos patrones es esencial para avanzar en Python.