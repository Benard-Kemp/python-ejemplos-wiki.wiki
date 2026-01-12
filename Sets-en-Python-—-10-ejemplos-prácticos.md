# Sets en Python — 10 ejemplos prácticos con resultados

Los **sets** (`set`) en Python son colecciones **no ordenadas**, **sin elementos duplicados** y optimizadas para **operaciones de pertenencia y conjuntos**.

Son ideales para:
- Eliminar duplicados
- Comprobar pertenencia rápidamente
- Operaciones matemáticas de conjuntos (unión, intersección, diferencia)

## Sintaxis básica

```python
conjunto = {1, 2, 3}
```

## Ejemplo 1: Crear un set simple

```python
numeros = {1, 2, 3}
print(numeros)
```

Salida (orden no garantizado):

```python
{1, 2, 3}
```

## Ejemplo 2: Eliminar duplicados automáticamente

```python
valores = [1, 2, 2, 3, 3, 4]
resultado = set(valores)
print(resultado)
```python

Salida:

```python
{1, 2, 3, 4}
```

## Ejemplo 3: Crear un set vacío (detalle importante)

```python
vacio = set()
print(type(vacio))
```

Salida:

```python
<class 'set'>
```

⚠ {} crea un diccionario, no un set.

## Ejemplo 4: Comprobar pertenencia con in

```python
frutas = {"manzana", "banana", "naranja"}
print("banana" in frutas)
```

Salida:

```python
True
```

## Ejemplo 5: Añadir elementos con add()

```python
frutas = {"manzana", "banana"}
frutas.add("naranja")
print(frutas)
```

Salida:

```python
{'manzana', 'banana', 'naranja'}
```

## Ejemplo 6: Eliminar elementos con remove() y discard()

```python
numeros = {1, 2, 3}
numeros.remove(2)
numeros.discard(4)
print(numeros)
```

Salida:

```python
{1, 3}
```

✔ discard() no lanza error si el elemento no existe.

## Ejemplo 7: Unión de sets

```python
a = {1, 2, 3}
b = {3, 4, 5}
resultado = a | b
print(resultado)
```

Salida:

```python
{1, 2, 3, 4, 5}
```

## Ejemplo 8: Intersección de sets

```python
a = {1, 2, 3}
b = {2, 3, 4}
resultado = a & b
print(resultado)
```

Salida:

```python
{2, 3}
```

## Ejemplo 9: Diferencia entre sets

```python
a = {1, 2, 3}
b = {2, 3, 4}
resultado = a - b
print(resultado)
```


Salida:

```python
{1}
```

## Ejemplo 10: Usar sets para validaciones rápidas

```python
permitidos = {"admin", "editor", "usuario"}
rol = "admin"

if rol in permitidos:
    print("Acceso permitido")
```

Salida:

```python
Acceso permitido
```

## Conclusión

Los sets son especialmente útiles cuando:

* No quieres duplicados
* El orden no importa
* Necesitas operaciones de conjuntos
* Buscas validaciones rápidas y claras

Son una herramienta clave para escribir código más limpio y eficiente.