# Python `startswith()` y `endswith()` — 10 ejemplos prácticos con resultados

Los métodos `startswith()` y `endswith()` en Python se utilizan para **comprobar si un string comienza o termina con un valor específico**.  
Devuelven siempre un **valor booleano (`True` o `False`)**.

Son muy útiles para validaciones, filtrado de datos y lógica condicional.

## Sintaxis

```python
texto.startswith(valor)
texto.endswith(valor)
```

También aceptan:

* Tuplas de valores
* Rangos (start, end)

# Ejemplo 1: Comprobar si un texto empieza con una palabra

```python
texto = "Python es poderoso"
resultado = texto.startswith("Python")
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 2: Comprobar si un texto termina con una palabra

```python
texto = "Aprender Python"
resultado = texto.endswith("Python")
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 3: Validar una extensión de archivo

```python
archivo = "script.py"
resultado = archivo.endswith(".py")
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 4: Validar un prefijo específico

```python
codigo = "USR_1024"
resultado = codigo.startswith("USR_")
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 5: Usar una tupla de valores permitidos

```python
archivo = "imagen.png"
resultado = archivo.endswith((".png", ".jpg", ".jpeg"))
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 6: Ignorar mayúsculas usando lower()

```python
email = "USUARIO@EJEMPLO.COM"
resultado = email.lower().endswith("@ejemplo.com")
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 7: Comprobar solo una parte del string (rango)

```python
texto = "PythonProgramacion"
resultado = texto.startswith("Programacion", 6)
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 8: Filtrar una lista con startswith()

```python
palabras = ["preparar", "probar", "crear", "programar"]
resultado = [p for p in palabras if p.startswith("pr")]
print(resultado)
```

Salida:

```python
['preparar', 'probar', 'programar']
```

## Ejemplo 9: Validar URL segura (https)

```python
url = "https://python.org"
resultado = url.startswith("https://")
print(resultado)
```

Salida:

```python
True
```

## Ejemplo 10: Comprobar terminación de línea

```python
linea = "resultado final\n"
resultado = linea.endswith("\n")
print(resultado)
```

Salida:

```python
True
```

## Conclusión

Los métodos startswith() y endswith() son ideales para:

* Validar formatos
* Comprobar extensiones
* Filtrar datos
* Aplicar reglas simples y claras
* Ayudan a escribir código más legible y menos propenso a errores.