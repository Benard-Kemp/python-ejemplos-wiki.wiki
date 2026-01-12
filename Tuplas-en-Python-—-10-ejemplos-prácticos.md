# Tuplas en Python — 10 ejemplos prácticos con resultados

Las **tuplas** en Python son estructuras de datos **ordenadas e inmutables**.  
Se utilizan para almacenar colecciones de valores que **no deben cambiar**.

Son ideales para:
- Datos constantes
- Retornos múltiples de funciones
- Claves de diccionarios
- Mayor seguridad frente a modificaciones accidentales

## Sintaxis básica

```python
tupla = (elemento1, elemento2, elemento3)
```

## Ejemplo 1: Crear una tupla simple

```python
numeros = (1, 2, 3)
print(numeros)
```

Salida:

```python
(1, 2, 3)
```

## Ejemplo 2: Tupla con diferentes tipos de datos

```python
datos = ("Python", 3.12, True)
print(datos)
```

Salida:

```python
('Python', 3.12, True)
```

## Ejemplo 3: Tupla de un solo elemento (detalle importante)

```python
tupla = (5,)
print(type(tupla))
```

Salida:

```python
<class 'tuple'>
```

⚠ Sin la coma no sería una tupla.

## Ejemplo 4: Acceder a elementos por índice

```python
frutas = ("manzana", "banana", "naranja")
print(frutas[1])
```

Salida:

```python
banana
```

## Ejemplo 5: Índices negativos

```python
frutas = ("manzana", "banana", "naranja")
print(frutas[-1])
```

Salida:

```python
naranja
```

## Ejemplo 6: Intentar modificar una tupla (error)

```python
numeros = (1, 2, 3)
numeros[0] = 10
```

Salida:

```python
TypeError: 'tuple' object does not support item assignment
```

❌ Las tuplas son inmutables.

## Ejemplo 7: Desempaquetado de tuplas

```python
coordenadas = (40.4, -3.7)
lat, lon = coordenadas
print(lat, lon)
```

Salida:

```python
40.4 -3.7
```

## Ejemplo 8: Retornar múltiples valores desde una función

```python
def min_max(valores):
    return min(valores), max(valores)

resultado = min_max([3, 1, 5])
print(resultado)
```

Salida:

```python
(1, 5)
```

## Ejemplo 9: Usar tuplas como claves de diccionario
ciudades = {
    (40.4, -3.7): "Madrid",
    (48.8, 2.3): "París"
}

print(ciudades[(40.4, -3.7)])
```

Salida:

```python
Madrid
```

✔ Las listas no pueden usarse como claves.

## Ejemplo 10: Convertir entre listas y tuplas

```python
lista = [1, 2, 3]
tupla = tuple(lista)

lista_nueva = list(tupla)
print(tupla)
print(lista_nueva)
```

Salida:

```python
(1, 2, 3)
[1, 2, 3]
```

## Conclusión

Las tuplas son ideales cuando:

* Los datos no deben cambiar
* Quieres mayor seguridad
* Necesitas claves para diccionarios
* Quieres expresar intención de inmutabilidad

Usarlas correctamente mejora la claridad y robustez del código.