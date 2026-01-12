# Diccionarios en Python — métodos `keys()`, `values()` y `items()` (en profundidad)

Los métodos `keys()`, `values()` e `items()` permiten **acceder y recorrer el contenido de un diccionario** de forma clara y eficiente.

- `keys()` → devuelve las **claves**
- `values()` → devuelve los **valores**
- `items()` → devuelve **pares (clave, valor)**

Todos devuelven **vistas dinámicas** del diccionario (no copias).

## Sintaxis

```python
diccionario.keys()
diccionario.values()
diccionario.items()
```

## Ejemplo 1: Obtener todas las claves con keys()

```python
usuario = {"nombre": "Ana", "edad": 30, "ciudad": "Madrid"}
print(usuario.keys())
```

Salida:

```python
dict_keys(['nombre', 'edad', 'ciudad'])
```

## Ejemplo 2: Convertir las claves en una lista

```python
claves = list(usuario.keys())
print(claves)
```

Salida:

```python
['nombre', 'edad', 'ciudad']
```

## Ejemplo 3: Obtener todos los valores con values()

```python
print(usuario.values())
```

Salida:

```python
dict_values(['Ana', 30, 'Madrid'])
```

## Ejemplo 4: Convertir los valores en una lista
```python
valores = list(usuario.values())
print(valores)
```

Salida:

```python
['Ana', 30, 'Madrid']
```

## Ejemplo 5: Obtener pares clave-valor con items()

```python
print(usuario.items())
```

Salida:

```python
dict_items([('nombre', 'Ana'), ('edad', 30), ('ciudad', 'Madrid')])
```

## Ejemplo 6: Recorrer un diccionario correctamente con items()

```python
for clave, valor in usuario.items():
    print(clave, "=>", valor)
```

Salida:

```python
nombre => Ana
edad => 30
ciudad => Madrid
```

✔ Forma recomendada para recorrer diccionarios.

## Ejemplo 7: Usar keys() para validar existencia de claves

```python
if "edad" in usuario.keys():
    print("La clave existe")
```

Salida:

```python
La clave existe
```

ℹ️ Nota: if "edad" in usuario: es equivalente y más común.

## Ejemplo 8: Filtrar un diccionario usando items()

```python
mayores = {
    k: v for k, v in usuario.items() if isinstance(v, int)
}
print(mayores)
```

Salida:

```python
{'edad': 30}
```

## Ejemplo 9: Entender que son vistas dinámicas

```python
claves = usuario.keys()
usuario["pais"] = "España"
print(claves)
```


Salida:

```python
dict_keys(['nombre', 'edad', 'ciudad', 'pais'])
```

⚠ Las vistas reflejan cambios automáticamente.


## Ejemplo 10: Error común a evitar

```python
for clave, valor in usuario:
    print(clave, valor)
```

Salida:

```python
ValueError: too many values to unpack
```

❌ Iterar directamente sobre un diccionario devuelve solo las claves.

Cómo evitarlo:

```python
for clave, valor in usuario.items():
    print(clave, valor)
```

Cuándo usar cada método

* Usa keys() cuando trabajes con claves explícitamente
* Usa values() cuando solo importen los valores
* Usa items() cuando necesites clave y valor juntos

## Conclusión

Dominar keys(), values() e items() es esencial para:

* Recorrer diccionarios correctamente
* Filtrar y transformar datos
* Evitar errores comunes
* Escribir código Python más claro y profesional