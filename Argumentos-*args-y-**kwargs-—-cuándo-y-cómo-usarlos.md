# Argumentos `*args` y `**kwargs` — cuándo y cómo usarlos

En Python, `*args` y `**kwargs` permiten definir funciones **flexibles**, capaces de recibir
un número **variable de argumentos**.

- `*args` → argumentos **posicionales** variables (tupla)
- `**kwargs` → argumentos **nombrados** variables (diccionario)

Son muy usados en:
- APIs
- Librerías
- Funciones genéricas
- Código reutilizable

---

## Sintaxis básica

```python
def funcion(*args, **kwargs):
    pass
```

## Ejemplo 1: Uso básico de *args

```python
def sumar(*args):
    total = 0
    for n in args:
        total += n
    return total

print(sumar(1, 2, 3))
```

Salida:

```python
6
```

## Ejemplo 2: *args es una tupla

```python
def mostrar(*args):
    print(type(args))
    print(args)

mostrar(10, 20, 30)
```

Salida:

```python
<class 'tuple'>
(10, 20, 30)
```

## Ejemplo 3: Uso básico de **kwargs

```python
def mostrar_datos(**kwargs):
    print(kwargs)

mostrar_datos(nombre="Ana", edad=30)
```

Salida:

```python
{'nombre': 'Ana', 'edad': 30}
```

## Ejemplo 4: **kwargs es un diccionario

```python
def mostrar_datos(**kwargs):
    print(type(kwargs))

mostrar_datos(a=1, b=2)
```

Salida:

```python
<class 'dict'>
```

## Ejemplo 5: Combinar parámetros normales y *args

```python
def saludar(mensaje, *nombres):
    for nombre in nombres:
        print(mensaje, nombre)

saludar("Hola", "Ana", "Luis", "Marta")
```

Salida:

```python
Hola Ana
Hola Luis
Hola Marta
```


Ejemplo 6: Combinar *args y **kwargs

```python
def funcion(*args, **kwargs):
    print("Args:", args)
    print("Kwargs:", kwargs)

funcion(1, 2, a=3, b=4)
```

Salida:

```python
Args: (1, 2)
Kwargs: {'a': 3, 'b': 4}
```

## Ejemplo 7: Orden correcto de parámetros

```python
def ejemplo(a, b, *args, **kwargs):
    print(a, b, args, kwargs)
```

✔ Orden obligatorio:

Parámetros normales

*args

**kwargs

## Ejemplo 8: Desempaquetar argumentos al llamar funciones

```python
valores = [1, 2, 3]
datos = {"a": 10, "b": 20}

def demo(x, y, z):
    print(x, y, z)

demo(*valores)
```

Salida:

```python
1 2 3
```

```python
def demo_kwargs(a, b):
    print(a, b)

demo_kwargs(**datos)
```

Salida:

```python
10 20
```

## Ejemplo 9: Caso real — función flexible

```python
def crear_usuario(**datos):
    datos.setdefault("rol", "usuario")
    return datos

print(crear_usuario(nombre="Ana"))
```

Salida:

```python
{'nombre': 'Ana', 'rol': 'usuario'}
```

## Ejemplo 10: Cuándo NO usar *args y **kwargs

```python
def suma(a, b):
    return a + b
```

✔ Mejor que:

```python
def suma(*args):
    pass
```

⚠ No uses flexibilidad innecesaria.

## Cuándo usar *args y **kwargs

Usa *args cuando:

* No sabes cuántos argumentos posicionales recibirás
* Quieres aceptar una lista variable de valores

Usa **kwargs cuando:

* Quieres argumentos opcionales con nombre
* Construyes funciones extensibles
* Manejas configuraciones o datos dinámicos

Buenas prácticas

* No abuses de *args y **kwargs
* Mantén la firma de la función clara
* Documenta qué argumentos esperas
* Prefiere parámetros explícitos cuando sea posible

## Conclusión

*args y **kwargs son herramientas poderosas para escribir funciones flexibles,
pero deben usarse con criterio.

Usados correctamente:

* Aumentan la reutilización
* Facilitan la extensión del código
* Mejoran APIs y librerías