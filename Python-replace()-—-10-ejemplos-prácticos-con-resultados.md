# Python `replace()` — 10 ejemplos prácticos con resultados

El método `replace()` en Python se utiliza para **reemplazar una parte de un string por otra**.  
Devuelve siempre un **nuevo string**, ya que las cadenas en Python son inmutables.

## Sintaxis

```python
texto.replace(valor_antiguo, valor_nuevo, count)
```

* valor_antiguo: texto que se desea reemplazar
* valor_nuevo: texto nuevo
* count (opcional): número máximo de reemplazos

## Ejemplo 1: Reemplazar una palabra simple

```python
texto = "Hola mundo"
resultado = texto.replace("mundo", "Python")
print(resultado)
```

Salida:

```python
Hola Python
```

## Ejemplo 2: Reemplazar todas las apariciones de un carácter

```python
texto = "banana"
resultado = texto.replace("a", "o")
print(resultado)
```

Salida:

```python
bonono
```

## Ejemplo 3: Reemplazar solo la primera coincidencia (count)

```python
texto = "uno dos dos dos"
resultado = texto.replace("dos", "tres", 1)
print(resultado)
```

Salida:

```python
uno tres dos dos
```

## Ejemplo 4: Limpiar guiones de una fecha

```python
fecha = "2026-01-10"
resultado = fecha.replace("-", "/")
print(resultado)
```

Salida:

```python
2026/01/10
```

## Ejemplo 5: Eliminar espacios de un string

```python
texto = "Python es genial"
resultado = texto.replace(" ", "")
print(resultado)
```

Salida:

```python
Pythonesgenial
``` 

## Ejemplo 6: Reemplazar saltos de línea

```python
texto = "Linea1\nLinea2\nLinea3"
resultado = texto.replace("\n", " ")
print(resultado)
```

Salida:

```python
Linea1 Linea2 Linea3
```

## Ejemplo 7: Normalizar texto (minúsculas)

```python
texto = "PYTHON ES PODEROSO"
resultado = texto.replace("PYTHON", "python")
print(resultado)
```

Salida:

```python
python ES PODEROSO
```

## Ejemplo 8: Reemplazar múltiples caracteres (en cadena)

```python
texto = "10,20,30"
resultado = texto.replace(",", ";").replace(";", " | ")
print(resultado)
```

Salida:

```python
10 | 20 | 30
```

## Ejemplo 9: Limpiar símbolos de un precio

```python
precio = "$1,200"
resultado = precio.replace("$", "").replace(",", "")
print(resultado)
```

Salida:

```python
1200
```

## Ejemplo 10: Reemplazar texto sensible (anonimización)

```python
mensaje = "Usuario: admin"
resultado = mensaje.replace("admin", "***")
print(resultado)
```

Salida:

```python
Usuario: ***


## Conclusión

El método replace() es especialmente útil para:

* Limpieza de texto
* Normalización de datos
* Procesamiento de archivos
* Anonimización básica
* Preparación de strings para análisis

Es una herramienta fundamental en cualquier flujo de trabajo con texto en Python.
