# Bucles en Python — `for` y `while` (10 ejemplos prácticos)

Los **bucles** permiten repetir una acción varias veces sin duplicar código.  
En Python, los dos bucles principales son:

- `for` → recorrer iterables (listas, strings, rangos, diccionarios)
- `while` → repetir mientras una condición sea verdadera

Son esenciales para:
- Procesar colecciones
- Automatizar tareas repetitivas
- Implementar lógica iterativa

---

## Sintaxis básica

### Bucle `for`
```python
for elemento in iterable:
    # bloque de código
```

Bucle while
```python
while condicion:
    # bloque de código
```


## Ejemplo 1: Bucle for con una lista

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

## Ejemplo 2: Bucle for con range()

```python
for i in range(5):
    print(i)
```

Salida:

```python
0
1
2
3
4
```

## Ejemplo 3: range() con inicio y fin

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

## Ejemplo 4: Recorrer un string

```python
texto = "Python"

for letra in texto:
    print(letra)
```

Salida:

```python
P
y
t
h
o
n
```

## Ejemplo 5: Bucle for con diccionario

```python
usuario = {"nombre": "Ana", "edad": 30}

for clave, valor in usuario.items():
    print(clave, valor)
```

Salida:

```python
nombre Ana
edad 30
```

## Ejemplo 6: Bucle while básico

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

## Ejemplo 7: Bucle while con condición de salida

```python
numero = 5

while numero > 0:
    print(numero)
    numero -= 1
```

Salida:

```python
5
4
3
2
1
```

## Ejemplo 8: Usar for en lugar de while (mejor práctica)

```python
for i in range(3):
    print(i)
```

Salida:

```python
0
1
2
```

✔ Preferible a while cuando el rango es conocido.

## Ejemplo 9: Bucle infinito (error común)

```python
contador = 0

while contador < 3:
    print(contador)
```

❌ Nunca se incrementa el contador.

Cómo evitarlo:

```python
contador += 1
```

## Ejemplo 10: Usar else con bucles

```python
for i in range(3):
    print(i)
else:
    print("Bucle terminado")
```

Salida:

```python
0
1
2
Bucle terminado
```

✔ else se ejecuta si el bucle termina normalmente.

## Cuándo usar for y cuándo while

Usa for cuando:

* Recorres una colección
* Conoces el número de iteraciones
* Trabajas con listas, strings o rangos

Usa while cuando:

* La condición es dinámica
* No sabes cuántas iteraciones habrá
* Dependes de una condición externa

## Conclusión

Los bucles son fundamentales para cualquier programa real en Python.
Elegir correctamente entre for y while hace el código:

* Más claro
* Más seguro
* Más fácil de mantener