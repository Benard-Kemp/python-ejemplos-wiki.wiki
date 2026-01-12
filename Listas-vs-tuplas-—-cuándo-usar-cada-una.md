# Listas vs tuplas — cuándo usar cada una

Las **listas** y las **tuplas** son estructuras de datos muy similares en Python, pero tienen **diferencias clave** que determinan cuándo usar cada una.

Elegir correctamente mejora la claridad del código, evita errores y puede incluso impactar en el rendimiento.

---

## Diferencia clave (resumen rápido)

| Característica | Listas (`list`) | Tuplas (`tuple`) |
|---------------|------------------|------------------|
| Mutabilidad  | Mutables         | Inmutables       |
| Sintaxis     | `[]`             | `()`             |
| Rendimiento  | Más flexible     | Ligeramente más rápido |
| Uso típico   | Datos que cambian| Datos fijos      |

---

## Ejemplo 1: Crear una lista

```python
lista = [1, 2, 3]
print(lista)
```

Salida:

```python
[1, 2, 3]
```

## Ejemplo 2: Crear una tupla

```python
tupla = (1, 2, 3)
print(tupla)
```

Salida:

```python
(1, 2, 3)
```

## Ejemplo 3: Modificar una lista (permitido)

```python
lista = [1, 2, 3]
lista[0] = 10
print(lista)
```

Salida:

```python
[10, 2, 3]
```

## Ejemplo 4: Modificar una tupla (error)

```python
tupla = (1, 2, 3)
tupla[0] = 10
```

Salida:

```python
TypeError: 'tuple' object does not support item assignment
```

❌ Las tuplas no se pueden modificar.

## Ejemplo 5: Usar listas para datos dinámicos

```python
tareas = ["leer", "programar"]
tareas.append("descansar")
print(tareas)
```

Salida:

```python
['leer', 'programar', 'descansar']
```

✔ Ideal para datos que cambian.


## Ejemplo 6: Usar tuplas para datos fijos

```python
coordenadas = (40.4168, -3.7038)
print(coordenadas)
```


Salida:

```python
(40.4168, -3.7038)
```

✔ Ideal para valores constantes.

## Ejemplo 7: Desempaquetado funciona igual en ambos

```python
a, b, c = [1, 2, 3]
x, y, z = (4, 5, 6)

print(a, b, c)
print(x, y, z)
```

Salida:

```python
1 2 3
4 5 6
```

## Ejemplo 8: Usar tuplas como claves de diccionario

```python
ubicaciones = {
    (40.4, -3.7): "Madrid",
    (48.8, 2.3): "París"
}

print(ubicaciones[(40.4, -3.7)])
```

Salida:

```python
Madrid
```

✔ Las listas no pueden usarse como claves.

```python
Ejemplo 9: Convertir entre listas y tuplas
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

## Ejemplo 10: Regla práctica rápida

```python
datos_cambiantes = []
datos_fijos = ()
```

✔ Si necesitas modificar → lista
✔ Si no debe cambiar → tupla

## Cuándo usar cada una

Usa listas cuando:

* Los datos cambian
* Necesitas añadir o eliminar elementos
* Procesas colecciones dinámicas

Usa tuplas cuando:

* Los datos son constantes
* Quieres evitar modificaciones accidentales
* Necesitas claves para diccionarios
* Quieres dejar clara la intención del código

Conclusión

Listas y tuplas no compiten, se complementan.
Elegir la estructura correcta:

Hace el código más claro

Reduce errores

Comunica mejor la intención del programador