# Python `upper()` y `lower()` — 10 ejemplos prácticos con resultados

Los métodos `upper()` y `lower()` en Python se utilizan para **convertir un string a mayúsculas o minúsculas**, respectivamente.  
Son fundamentales para **normalizar texto**, comparar cadenas y limpiar datos de entrada.

## Sintaxis

```python
texto.upper()
texto.lower()
```

# Ejemplo 1: Convertir texto a mayúsculas

```python
texto = "python es genial"
resultado = texto.upper()
print(resultado)
```

Salida:

```python
PYTHON ES GENIAL
```

## Ejemplo 2: Convertir texto a minúsculas

```python
texto = "PYTHON ES GENIAL"
resultado = texto.lower()
print(resultado)
```

Salida:

```python
python es genial
```

## Ejemplo 3: Normalizar texto para comparación

```python
entrada = "Python"
comparacion = "python"
resultado = entrada.lower() == comparacion.lower()
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 4: Convertir nombres a formato consistente

```python
nombre = "aNa"
resultado = nombre.upper()
print(resultado)
```

Salida:

```python
ANA
```

## Ejemplo 5: Limpiar datos de usuario (emails)

```python
email = "USUARIO@EJEMPLO.COM"
resultado = email.lower()
print(resultado)
```

Salida:

```python
usuario@ejemplo.com
```

## Ejemplo 6: Encadenar con strip()

```python
texto = "   Python   "
resultado = texto.strip().upper()
print(resultado)
```

Salida:

```python
PYTHON
```


## Ejemplo 7: Procesar una lista de palabras

```python
palabras = ["Python", "ES", "PoDeRoSo"]
resultado = [p.lower() for p in palabras]
print(resultado)
```

Salida:

```python
['python', 'es', 'poderoso']
```

## Ejemplo 8: Comparar entradas sin distinguir mayúsculas

```python
respuesta = "Si"
resultado = respuesta.lower() == "si"
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 9: Convertir texto para visualización uniforme

```python
mensaje = "bienvenido al sistema"
resultado = mensaje.upper()
print(resultado)
```

Salida:

```python
BIENVENIDO AL SISTEMA
```

## Ejemplo 10: Normalizar texto antes de guardarlo

```python
ciudad = "MaDrId"
resultado = ciudad.lower()
print(resultado)
```

Salida:

```python
madrid
```

## Conclusión

Los métodos upper() y lower() son esenciales para:

* Normalizar texto
* Comparar strings de forma segura
* Limpiar entradas de usuario
* Evitar errores por mayúsculas/minúsculas
* Su uso mejora la robustez y claridad del código en Python.