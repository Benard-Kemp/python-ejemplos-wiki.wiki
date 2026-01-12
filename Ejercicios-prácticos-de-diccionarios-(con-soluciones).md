# Ejercicios prácticos de diccionarios (con soluciones)

Esta página reúne **ejercicios prácticos** para dominar **diccionarios en Python**.  
Cada ejercicio incluye **solución** y **salida esperada**.

Nivel recomendado: **principiante → intermedio**.

---

## Ejercicio 1: Acceder a una clave de forma segura

**Enunciado:**  
Dado un diccionario `usuario`, imprime `ciudad`. Si no existe, imprime `"Desconocida"`.

```python
usuario = {"nombre": "Ana", "edad": 30}
```

Solución:

```python
resultado = usuario.get("ciudad", "Desconocida")
print(resultado)
```

Salida:

```python
Desconocida
```

## Ejercicio 2: Contar ocurrencias de palabras

Enunciado:
Cuenta cuántas veces aparece cada palabra en el texto.

```python
texto = "python es genial y python es útil"
```

Solución:

```python
palabras = texto.split()
conteo = {}

for p in palabras:
    conteo[p] = conteo.get(p, 0) + 1

print(conteo)
```

Salida:

```python
{'python': 2, 'es': 2, 'genial': 1, 'y': 1, 'útil': 1}
```

## Ejercicio 3: Invertir un diccionario (valores → claves)

Enunciado:
Invierte el diccionario, asumiendo que los valores son únicos.

```python
dic = {"a": 1, "b": 2, "c": 3}
```

Solución:

```python
invertido = {v: k for k, v in dic.items()}
print(invertido)
```

Salida:

```python
{1: 'a', 2: 'b', 3: 'c'}
```

## Ejercicio 4: Actualizar múltiples claves con update()

Enunciado:
Actualiza el diccionario con nuevos datos.

```python
usuario = {"nombre": "Ana", "edad": 30}
nuevo = {"edad": 31, "ciudad": "Madrid"}
```

Solución:

```python
usuario.update(nuevo)
print(usuario)
```

Salida:

```python
{'nombre': 'Ana', 'edad': 31, 'ciudad': 'Madrid'}
```

## Ejercicio 5: Filtrar un diccionario por condición

Enunciado:
Crea un nuevo diccionario solo con valores mayores a 10.

```python
precios = {"a": 5, "b": 12, "c": 20, "d": 9}
```

Solución:

```python
resultado = {k: v for k, v in precios.items() if v > 10}
print(resultado)
```

Salida:

```python
{'b': 12, 'c': 20}
```

## Ejercicio 6: Obtener la clave con el valor máximo

Enunciado:
Obtén la clave con el valor más alto.

```python
puntos = {"Ana": 10, "Luis": 25, "Marta": 18}
```

Solución:

```python
ganador = max(puntos, key=puntos.get)
print(ganador)
```

Salida:

```python
Luis
```

## Ejercicio 7: Agrupar elementos por categoría

Enunciado:
Agrupa productos por categoría en un diccionario de listas.

```python
productos = [
    ("fruta", "manzana"),
    ("fruta", "banana"),
    ("bebida", "agua"),
    ("bebida", "café")
]
```

Solución:

```python
grupos = {}

for categoria, item in productos:
    grupos.setdefault(categoria, [])
    grupos[categoria].append(item)

print(grupos)
```

Salida:

```python
{'fruta': ['manzana', 'banana'], 'bebida': ['agua', 'café']}
```

## Ejercicio 8: Eliminar claves de forma segura

Enunciado:
Elimina la clave "token" si existe.

```python
config = {"modo": "debug", "token": "ABC123"}
```

Solución:

```python
config.pop("token", None)
print(config)
```


Salida:

```python
{'modo': 'debug'}
```

Ejercicio 9: Comprobar si un valor existe en el diccionario

Enunciado:
Verifica si "Ana" existe como valor.

```python
usuario = {"nombre": "Ana", "edad": 30}
```

Solución:

```python
resultado = "Ana" in usuario.values()
print(resultado)
```

Salida:

True

Ejercicio 10: Convertir una lista de pares en diccionario

Enunciado:
Convierte una lista de tuplas (clave, valor) en un diccionario.

pares = [("a", 1), ("b", 2), ("c", 3)]


Solución:

```python
resultado = dict(pares)
print(resultado)
```

Salida:

```python
{'a': 1, 'b': 2, 'c': 3}
```

# Conclusión

Estos ejercicios refuerzan patrones esenciales con diccionarios:

* Acceso seguro (get, pop con default)
* Contadores y acumuladores
* Comprensiones y filtros
* Agrupación por claves
* Transformaciones comunes

Dominar estos patrones te prepara para estructuras más avanzadas, como diccionarios anidados.