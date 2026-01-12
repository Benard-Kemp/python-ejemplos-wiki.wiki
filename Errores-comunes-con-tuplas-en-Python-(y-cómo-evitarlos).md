# Errores comunes con tuplas en Python (y cómo evitarlos)

Las **tuplas** son estructuras simples y seguras, pero precisamente por su **inmutabilidad**
pueden generar errores comunes cuando se confunden con listas o se usan incorrectamente.

Esta página recoge **errores reales**, explica **por qué ocurren** y muestra **cómo evitarlos**.

---

## Error 1: Olvidar que las tuplas son inmutables

```python
tupla = (1, 2, 3)
tupla[0] = 10

Salida:

```python
TypeError: 'tuple' object does not support item assignment
```

❌ No se pueden modificar elementos de una tupla.

Cómo evitarlo:

```python
lista = list(tupla)
lista[0] = 10
tupla = tuple(lista)
```

## Error 2: Crear una “tupla” sin coma

```python
tupla = (5)
print(type(tupla))
```

Salida:

```python
<class 'int'>
```

❌ No es una tupla.

Cómo evitarlo:

```python
tupla = (5,)
```

## Error 3: Intentar usar métodos de lista en una tupla

```python
tupla = (1, 2, 3)
tupla.append(4)
```python

Salida:

```python
AttributeError: 'tuple' object has no attribute 'append'
```

Cómo evitarlo:

```python
lista = list(tupla)
lista.append(4)
tupla = tuple(lista)
```

## Error 4: Confundir desempaquetado con acceso por índice

```python
tupla = (1, 2, 3)
a, b = tupla
```

Salida:

```python
ValueError: too many values to unpack
```

Cómo evitarlo:

```python
a, b, c = tupla
```

O usar:

```python
a, b, *resto = tupla
```

## Error 5: Usar una tupla cuando los datos cambian

```python
tareas = ("leer", "programar")
tareas += ("descansar",)
print(tareas)
```


⚠ Funciona, pero crea una nueva tupla.

Cómo evitarlo:
Usa una lista si los datos cambian frecuentemente.

## Error 6: Pensar que las tuplas siempre son más rápidas

```python
lista = [1, 2, 3]
tupla = (1, 2, 3)
```

⚠ La diferencia de rendimiento suele ser irrelevante.

Cómo evitarlo:
Elige por intención semántica, no por micro-optimización.

## Error 7: Anidar tuplas sin claridad

```python
datos = ((1, 2), (3, 4), (5, 6))
print(datos[1][0])
```

Salida:

```python
3
```

⚠ Funciona, pero puede ser poco legible.

Cómo evitarlo:
Usa nombres claros o namedtuple si el significado importa.

## Error 8: Usar tuplas sin documentar su estructura

```python
persona = ("Ana", 30, "Madrid")
```

❌ No es claro qué representa cada valor.

Cómo evitarlo:

```python
nombre, edad, ciudad = persona
```

O usar una estructura más explícita.

## Error 9: Asumir que una tupla evita todos los cambios

```python
tupla = ([1, 2], [3, 4])
tupla[0].append(3)
print(tupla)
```

Salida:

```python
([1, 2, 3], [3, 4])
```

⚠ La tupla es inmutable, pero sus elementos no necesariamente.

## Error 10: Usar tuplas cuando un diccionario sería mejor

```python
usuario = ("Ana", 30, "Madrid")
```

⚠ Acceso poco claro por índice.

Cómo evitarlo:

```python
usuario = {
    "nombre": "Ana",
    "edad": 30,
    "ciudad": "Madrid"
}
```

## Reglas prácticas para evitar errores con tuplas

* Usa tuplas para datos fijos
* No intentes modificarlas
* Recuerda la coma en tuplas de un elemento
* Documenta o desempaqueta siempre
* No abuses de índices mágicos

## Conclusión

Las tuplas son simples, seguras y muy útiles, pero solo cuando se usan con la intención correcta.
Elegir bien entre lista, tupla o diccionario evita confusión y errores a largo plazo.