# Errores comunes con diccionarios en Python (y cómo evitarlos)

Los **diccionarios** son extremadamente útiles, pero también generan errores frecuentes,
especialmente al acceder a claves, modificar datos y recorrer su contenido.

Esta página recoge **errores reales**, explica **por qué ocurren** y muestra **cómo evitarlos correctamente**.

---

## Error 1: Acceder a una clave que no existe

```python
usuario = {"nombre": "Ana", "edad": 30}
print(usuario["ciudad"])
```python

Salida:

```python
KeyError: 'ciudad'
```

Cómo evitarlo:

```python
print(usuario.get("ciudad"))
```

O con valor por defecto:

```python
print(usuario.get("ciudad", "Desconocida"))
```

## Error 2: Usar in para buscar valores en lugar de claves

```python
usuario = {"nombre": "Ana", "edad": 30}
print("Ana" in usuario)
```

Salida:

```python
False
```

❌ in verifica claves, no valores.

Cómo evitarlo:

```python
print("Ana" in usuario.values())
```

## Error 3: Modificar un diccionario mientras se recorre

```python
datos = {"a": 1, "b": 2, "c": 3}

for k in datos:
    if datos[k] > 1:
        del datos[k]
```

Salida:

```python
RuntimeError: dictionary changed size during iteration
```

Cómo evitarlo:

```python
for k in list(datos.keys()):
    if datos[k] > 1:
        del datos[k]
```

## Error 4: Confundir keys(), values() e items()

```python
for k, v in usuario:
    print(k, v)
```

Salida:

```python
ValueError: too many values to unpack
```

Cómo evitarlo:

```python
for k, v in usuario.items():
    print(k, v)
```

## Error 5: Usar listas como claves de diccionario

```python
datos = {[1, 2]: "valor"}
```

Salida:

```python
TypeError: unhashable type: 'list'
```

Cómo evitarlo:

```python
datos = {(1, 2): "valor"}
```

✔ Usa tuplas (inmutables) como claves.

## Error 6: Asumir que el orden no importa (en versiones modernas)

```python
dic = {"a": 1, "b": 2, "c": 3}
print(dic)
```

Salida (Python 3.7+):

```python
{'a': 1, 'b': 2, 'c': 3}
```

ℹ️ El orden de inserción sí se conserva en Python moderno.

Cómo evitar confusión:
No dependas del orden si no es necesario.

## Error 7: Copiar diccionarios por referencia sin querer

```python
a = {"x": 1}
b = a
b["y"] = 2
print(a)
```

Salida:

```python
{'x': 1, 'y': 2}
```

❌ Ambas variables apuntan al mismo diccionario.

Cómo evitarlo:

```python
b = a.copy()
```

## Error 8: No usar setdefault() cuando corresponde

```python
conteo = {}
palabras = ["python", "python", "java"]

for p in palabras:
    if p not in conteo:
        conteo[p] = 0
    conteo[p] += 1

print(conteo)
```


✔ Funciona, pero es verboso.

Cómo evitarlo:

```python
conteo = {}
for p in palabras:
    conteo.setdefault(p, 0)
    conteo[p] += 1
```

## Error 9: Asumir que values() devuelve una lista

```python
valores = usuario.values()
valores.append(40)
```

Salida:

```python
AttributeError: 'dict_values' object has no attribute 'append'
```

Cómo evitarlo:

```python
valores = list(usuario.values())
```

## Error 10: Usar diccionarios cuando una estructura simple basta

```python
config = {"modo": "debug"}
```

⚠ A veces una variable simple o constante es suficiente.

Cómo evitarlo:

## Usa diccionarios cuando:

* Hay múltiples atributos
* Se accede por clave
* El modelo de datos lo justifica

## Reglas prácticas para evitar errores con diccionarios

* Usa get() en lugar de acceso directo cuando la clave puede no existir
* Recuerda que in busca claves
* No modifiques el diccionario mientras lo recorres
* Copia con .copy() cuando sea necesario
* Usa tuplas como claves si necesitas compuestos

## Conclusión

Los diccionarios son una de las herramientas más poderosas de Python, pero requieren cuidado.
Aplicar estas buenas prácticas hará tu código:

* Más robusto
* Más legible
* Menos propenso a errores en tiempo de ejecución