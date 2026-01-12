# Ejercicios prácticos de sets (con soluciones)

Esta página reúne **ejercicios prácticos** para dominar el uso de **sets en Python**.  
Cada ejercicio incluye **solución** y **salida esperada**.

Nivel recomendado: **principiante → intermedio**.

---

## Ejercicio 1: Eliminar duplicados de una lista

**Enunciado:**  
Dada una lista con duplicados, elimina los valores repetidos.

```python
valores = [1, 2, 2, 3, 3, 4]
```

Solución:

```python
resultado = set(valores)
print(resultado)
```

Salida:

```python
{1, 2, 3, 4}
```

## Ejercicio 2: Comprobar pertenencia rápidamente

Enunciado:
Verifica si el valor 5 existe en el conjunto.

```python
numeros = {1, 3, 5, 7}
```

Solución:

```python
resultado = 5 in numeros
print(resultado)
```


Salida:

```python
True
```

Ejercicio 3: Crear un set vacío correctamente

Enunciado:
Crea un set vacío y muestra su tipo.

Solución:

```python
vacio = set()
print(type(vacio))
```


Salida:

```python
<class 'set'>
```

## Ejercicio 4: Unión de dos conjuntos

Enunciado:
Obtén la unión de los siguientes sets.

```python
a = {1, 2, 3}
b = {3, 4, 5}
```

Solución:

```python
resultado = a | b
print(resultado)
```


Salida:

```python
{1, 2, 3, 4, 5}
```

## Ejercicio 5: Intersección de dos conjuntos

Enunciado:
Obtén los elementos comunes entre ambos sets.

```python
a = {1, 2, 3}
b = {2, 3, 4}
```


Solución:

```python
resultado = a & b
print(resultado)
```


Salida:

```python
{2, 3}
```

## Ejercicio 6: Diferencia entre conjuntos

Enunciado:
Obtén los elementos que están en a pero no en b.

```python
a = {1, 2, 3}
b = {2, 3, 4}
```

Solución:

```python
resultado = a - b
print(resultado)
```


Salida:

```python
{1}
```

## Ejercicio 7: Añadir y eliminar elementos

Enunciado:
Añade el valor 4 y elimina el valor 2.

```python
numeros = {1, 2, 3}
```

Solución:

```python
numeros.add(4)
numeros.discard(2)
print(numeros)
```

Salida:

```python
{1, 3, 4}
```

## Ejercicio 8: Evitar errores al eliminar elementos inexistentes

Enunciado:
Elimina el valor 10 sin generar error.

```python
numeros = {1, 2, 3}
```


Solución:

```python
numeros.discard(10)
print(numeros)
```


Salida:


```python
{1, 2, 3}
```

## Ejercicio 9: Convertir un set en una lista ordenada

Enunciado:
Convierte el set en una lista ordenada ascendentemente.

```python
datos = {5, 1, 3}
```


Solución:

```python
resultado = sorted(datos)
print(resultado)
```


Salida:

```python
[1, 3, 5]
```

## Ejercicio 10: Validar valores permitidos

Enunciado:
Comprueba si el rol es válido usando un set.

```python
roles_validos = {"admin", "editor", "usuario"}
rol = "editor"
```


Solución:

```python
if rol in roles_validos:
    print("Rol permitido")
else:
    print("Rol no permitido")
```


Salida:

```python
Rol permitido
```

## Conclusión

Estos ejercicios refuerzan el uso correcto de sets para:

* Eliminar duplicados
* Validar pertenencia
* Aplicar operaciones de conjuntos
* Escribir código más eficiente y expresivo

Dominar los sets completa el bloque de estructuras de datos básicas en Python.