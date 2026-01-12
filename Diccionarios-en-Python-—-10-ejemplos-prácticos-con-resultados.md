# Diccionarios en Python — 10 ejemplos prácticos con resultados

Los **diccionarios** (`dict`) en Python almacenan datos en formato **clave → valor**.  
Son ideales para representar información estructurada (usuarios, configuraciones, inventarios, etc.).

Se utilizan para:
- Búsquedas rápidas por clave
- Modelar objetos simples (atributos)
- Contar ocurrencias y agrupar datos
- Configuración y mapeos

## Sintaxis básica

```python
dic = {"clave": "valor"}
```

## Ejemplo 1: Crear un diccionario simple

```python
usuario = {"nombre": "Ana", "edad": 30}
print(usuario)
```

Salida:

```python
{'nombre': 'Ana', 'edad': 30}
```

## Ejemplo 2: Acceder a un valor por clave

```python
usuario = {"nombre": "Ana", "edad": 30}
print(usuario["nombre"])
```

Salida:

```python
Ana
```

## Ejemplo 3: Usar get() para evitar errores

```python
usuario = {"nombre": "Ana", "edad": 30}
print(usuario.get("ciudad"))
```

Salida:

```python
None
```

# Ejemplo 4: get() con valor por defecto

```python
usuario = {"nombre": "Ana", "edad": 30}
print(usuario.get("ciudad", "Desconocida"))
```

Salida:

```python
Desconocida
```

## Ejemplo 5: Añadir o actualizar una clave

```python
usuario = {"nombre": "Ana", "edad": 30}
usuario["ciudad"] = "Madrid"
usuario["edad"] = 31
print(usuario)
```


Salida:

```python
{'nombre': 'Ana', 'edad': 31, 'ciudad': 'Madrid'}
```

## Ejemplo 6: Eliminar una clave con del

```python
usuario = {"nombre": "Ana", "edad": 30, "ciudad": "Madrid"}
del usuario["ciudad"]
print(usuario)
```

Salida:

```python
{'nombre': 'Ana', 'edad': 30}
```

## Ejemplo 7: Eliminar y obtener un valor con pop()

```python
usuario = {"nombre": "Ana", "edad": 30, "ciudad": "Madrid"}
ciudad = usuario.pop("ciudad")
print(ciudad)
print(usuario)
``

Salida:

```python
Madrid
{'nombre': 'Ana', 'edad': 30}
```python

## Ejemplo 8: Recorrer claves y valores
usuario = {"nombre": "Ana", "edad": 30}

for clave, valor in usuario.items():
    print(clave, "=>", valor)


Salida:

```python
nombre => Ana
edad => 30
```

## Ejemplo 9: Comprobar si una clave existe con in

```python
usuario = {"nombre": "Ana", "edad": 30}
resultado = "edad" in usuario
print(resultado)
```

Salida:

```python
True
2```

## Ejemplo 10: Contar ocurrencias (caso real típico)

```python
texto = "python es genial y python es útil"
palabras = texto.split()

conteo = {}
for p in palabras:
    conteo[p] = conteo.get(p, 0) + 1
print(conteo)
```python

Salida:

{'python': 2, 'es': 2, 'genial': 1, 'y': 1, 'útil': 1}

## Conclusión

Los diccionarios son esenciales para:

* Mapear claves a valores
* Modelar datos estructurados
* Contar y agrupar información
* Hacer búsquedas rápidas

Dominar dict te abre la puerta a patrones muy usados en Python real.