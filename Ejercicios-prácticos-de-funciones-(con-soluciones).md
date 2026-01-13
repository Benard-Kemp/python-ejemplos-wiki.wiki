# Ejercicios prácticos de funciones (con soluciones)

Esta página reúne **ejercicios prácticos** para dominar el uso de **funciones en Python**.  
Cada ejercicio incluye **enunciado**, **solución** y **salida esperada**.

Nivel recomendado: **principiante → intermedio**.

---

## Ejercicio 1: Función que saluda

**Enunciado:**  
Crea una función que imprima `"Hola Python"`.

**Solución:**
```python
def saludar():
    print("Hola Python")

saludar()
```

Salida:

```python
Hola Python
```

## Ejercicio 2: Función con un parámetro

Enunciado:
Crea una función que reciba un nombre y lo muestre por pantalla.

Solución:

```python
def saludar(nombre):
    print("Hola", nombre)

saludar("Ana")
```

Salida:

```python
Hola Ana
```

## Ejercicio 3: Función que retorna un valor

Enunciado:
Crea una función que sume dos números y retorne el resultado.

Solución:

```python
def sumar(a, b):
    return a + b

resultado = sumar(4, 6)
print(resultado)
```

Salida:

```python
10
```

## Ejercicio 4: Función con valor por defecto

Enunciado:
Crea una función que salude a un usuario. Si no se pasa nombre, debe usar "Usuario".

Solución:

```python
def saludar(nombre="Usuario"):
    print("Hola", nombre)

saludar()
saludar("Luis")
```

Salida:

```python
Hola Usuario
Hola Luis
```

Ejercicio 5: Retornar múltiples valores

Enunciado:
Crea una función que devuelva la suma y la resta de dos números.

Solución:

```python
def operaciones(a, b):
    return a + b, a - b

resultado = operaciones(8, 3)
print(resultado)
```

Salida:

```python
(11, 5)
```

## Ejercicio 6: Desempaquetar valores retornados

Enunciado:
Desempaqueta los valores devueltos por la función anterior.

Solución:

```python
suma, resta = operaciones(8, 3)
print(suma)
print(resta)
```

Salida:

```python
11
5
```


## Ejercicio 7: Función que valida números pares

Enunciado:
Crea una función que retorne True si un número es par.

Solución:

```python
def es_par(numero):
    return numero % 2 == 0

print(es_par(4))
print(es_par(7))
```

Salida:

```python
True
False
```

## Ejercicio 8: Función que trabaja con listas

Enunciado:
Crea una función que reciba una lista y retorne su suma.

Solución:

```python
def sumar_lista(lista):
    total = 0
    for n in lista:
        total += n
    return total

print(sumar_lista([1, 2, 3, 4]))
```

Salida:

```python
10
```

## Ejercicio 9: Evitar argumentos mutables como valor por defecto

Enunciado:
Corrige la función para que no comparta la lista entre llamadas.

Solución:

```python
def agregar(valor, lista=None):
    if lista is None:
        lista = []
    lista.append(valor)
    return lista

print(agregar(1))
print(agregar(2))
```

Salida:

```python
[1]
[2]
```

## Ejercicio 10: Función reutilizable en un bucle

Enunciado:
Usa una función para imprimir si los números del 1 al 5 son pares o impares.

Solución:

```python
def es_par(numero):
    return numero % 2 == 0

for i in range(1, 6):
    if es_par(i):
        print(i, "es par")
    else:
        print(i, "es impar")
```

Salida:

```python
1 es impar
2 es par
3 es impar
4 es par
5 es impar
```

## Conclusión

Estos ejercicios cubren los patrones esenciales al trabajar con funciones:

* Definición y llamada
* Argumentos y valores por defecto
* Retornos simples y múltiples
* Reutilización de lógica
* Buenas prácticas básicas

Dominar las funciones es clave para escribir código Python limpio, modular y profesional.