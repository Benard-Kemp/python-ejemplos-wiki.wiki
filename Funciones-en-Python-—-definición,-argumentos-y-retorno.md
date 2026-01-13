# Funciones en Python — definición, argumentos y retorno

Las **funciones** permiten **encapsular lógica**, **reutilizar código** y **mejorar la legibilidad** de los programas en Python.

Una función:
- Recibe **argumentos** (opcional)
- Ejecuta una tarea
- Puede **retornar un valor**

Son fundamentales para escribir código limpio, mantenible y profesional.

---

## Sintaxis básica

```python
def nombre_funcion(parametros):
    # bloque de código
    return resultado
```


## Ejemplo 1: Función simple sin parámetros

```python
def saludar():
    print("Hola mundo")

saludar()
```

Salida:

```python
Hola mundo
```

## Ejemplo 2: Función con un parámetro

```python
def saludar(nombre):
    print("Hola", nombre)

saludar("Ana")
```

Salida:

```python
Hola Ana
```

## Ejemplo 3: Función con múltiples parámetros

```python
def sumar(a, b):
    print(a + b)

sumar(3, 5)
```

Salida:

```python
8
```

## Ejemplo 4: Función que retorna un valor

```python
def sumar(a, b):
    return a + b

resultado = sumar(3, 5)
print(resultado)
```

Salida:

```python
8
``

✔ return devuelve el resultado al llamador.

## Ejemplo 5: Función sin return explícito

```python
def mostrar_mensaje():
    print("Python es genial")

resultado = mostrar_mensaje()
print(resultado)
```

Salida:

```python
Python es genial
None
```

ℹ️ Las funciones sin return devuelven None.

## Ejemplo 6: Parámetros con valores por defecto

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


## Ejemplo 7: Argumentos nombrados (keyword arguments)

```python
def presentar(nombre, edad):
    print(nombre, edad)

presentar(edad=30, nombre="Ana")
```

Salida:

```python
Ana 30
```

✔ Mejora la claridad y evita errores de orden.

## Ejemplo 8: Retornar múltiples valores

```python
def operaciones(a, b):
    return a + b, a * b

resultado = operaciones(2, 3)
print(resultado)
```

Salida:

```python
(5, 6)
```

## Ejemplo 9: Desempaquetar valores retornados

```python
suma, producto = operaciones(2, 3)
print(suma)
print(producto)
```

Salida:

```python
5
6
```


## Ejemplo 10: Función como bloque reutilizable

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

## Buenas prácticas con funciones

* Usa nombres claros y descriptivos
* Una función debe hacer una sola cosa
* Devuelve valores en lugar de imprimirlos cuando sea posible
* Usa parámetros por defecto con cuidado
* Documenta funciones complejas

## Cuándo usar funciones

Usa funciones cuando:

* Repites lógica
* Necesitas abstraer complejidad
* Quieres probar código fácilmente
* Buscas claridad y reutilización

## Conclusión

Las funciones son el corazón de cualquier programa bien estructurado en Python.
Dominarlas te permite escribir código:

* Modular
* Reutilizable
* Fácil de mantener y probar