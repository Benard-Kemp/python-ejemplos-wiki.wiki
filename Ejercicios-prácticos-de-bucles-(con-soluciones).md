# Ejercicios prácticos de bucles (con soluciones)

Esta página reúne **ejercicios prácticos** para dominar el uso de **bucles `for` y `while` en Python**.  
Cada ejercicio incluye **enunciado**, **solución** y **salida esperada**.

Nivel recomendado: **principiante → intermedio**.

---

## Ejercicio 1: Imprimir números del 1 al 5

**Enunciado:**  
Imprime los números del 1 al 5 usando un bucle `for`.

**Solución:**
```python
for i in range(1, 6):
    print(i)
```

Salida:

```python
1
2
3
4
5
```

## Ejercicio 2: Recorrer una lista de strings

Enunciado:
Imprime cada fruta de la lista.

```python
frutas = ["manzana", "banana", "naranja"]
```

Solución:

```python
for fruta in frutas:
    print(fruta)
```

Salida:

```python
manzana
banana
naranja
```

## Ejercicio 3: Sumar números con for

Enunciado:
Calcula la suma de los números del 1 al 10.

Solución:

```python
suma = 0

for i in range(1, 11):
    suma += i

print(suma)
```

Salida:

```python
55
```

## Ejercicio 4: Contar caracteres en un string

Enunciado:
Cuenta cuántas letras tiene la palabra "Python".

Solución:

```python
contador = 0

for letra in "Python":
    contador += 1

print(contador)
```

Salida:

```python
6
```

## Ejercicio 5: Bucle while básico

Enunciado:
Imprime los números del 0 al 2 usando while.

Solución:

```python
contador = 0

while contador < 3:
    print(contador)
    contador += 1
```

Salida:

```python
0
1
2
```

## Ejercicio 6: Filtrar números pares con continue

Enunciado:
Imprime solo los números impares del 1 al 5.

Solución:

```python
for i in range(1, 6):
    if i % 2 == 0:
        continue
    print(i)
```

Salida:

```python
1
3
5
```

## Ejercicio 7: Detener un bucle con break

Enunciado:
Imprime números del 0 en adelante y detén el bucle al llegar a 3.

Solución:

```python
for i in range(10):
    if i == 3:
        break
    print(i)
```

Salida:

```python
0
1
2
```

## Ejercicio 8: Recorrer una lista con índice usando enumerate()

Enunciado:
Imprime el índice y el valor de cada fruta.

```python
frutas = ["manzana", "banana", "naranja"]
```

Solución:

```python
for i, fruta in enumerate(frutas):
    print(i, fruta)
```

Salida:

```python
0 manzana
1 banana
2 naranja
```

## Ejercicio 9: Validar datos con un bucle

Enunciado:
Imprime solo los números positivos.

```python
numeros = [3, -1, 5, -2, 0]
```

Solución:

```python
for n in numeros:
    if n <= 0:
        continue
    print(n)
```

Salida:

```python
3
5
```

Ejercicio 10: Usar else en un bucle

Enunciado:
Imprime números del 0 al 2 y muestra un mensaje al finalizar.

Solución:

```python
for i in range(3):
    print(i)
else:
    print("Bucle finalizado")
```

Salida:

```python
0
1
2
Bucle finalizado
```

## Conclusión

Estos ejercicios cubren los patrones más importantes con bucles:

* Iteración con for
* Repetición con while
* Control con break y continue
* Uso de enumerate() y else
* Evitar errores comunes

Dominar estos patrones es clave para escribir código Python claro y eficiente.
