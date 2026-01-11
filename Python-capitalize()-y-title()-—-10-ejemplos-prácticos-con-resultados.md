# Python `capitalize()` y `title()` — 10 ejemplos prácticos con resultados

Los métodos `capitalize()` y `title()` en Python se utilizan para **formatear texto cambiando el uso de mayúsculas**.

- `capitalize()` convierte **la primera letra del string en mayúscula** y el resto en minúsculas.
- `title()` convierte **la primera letra de cada palabra en mayúscula**.

Son muy útiles para presentación de texto, nombres y títulos.

## Sintaxis

```python
texto.capitalize()
texto.title()
```

## Ejemplo 1: Usar capitalize() en una frase

```python
texto = "python es genial"
resultado = texto.capitalize()
print(resultado)
```

Salida:

```python
Python es genial
```

## Ejemplo 2: capitalize() fuerza el resto a minúsculas

```python
texto = "pYTHON ES PODEROSO"
resultado = texto.capitalize()
print(resultado)
```

Salida:

```python
Python es poderoso
```

## Ejemplo 3: Usar title() en una frase completa

```python
texto = "python es muy util"
resultado = texto.title()
print(resultado)
```

Salida:

```python
Python Es Muy Util
```

## Ejemplo 4: Formatear un nombre propio

```python
nombre = "juan"
resultado = nombre.capitalize()
print(resultado)
```

Salida:

```python
Juan
```

## Ejemplo 5: Formatear nombre y apellido

```python
nombre_completo = "ana lopez"
resultado = nombre_completo.title()
print(resultado)
```

Salida:

```python
Ana Lopez
```

## Ejemplo 6: Normalizar títulos antes de mostrarlos

```python
titulo = "introduccion a python"
resultado = titulo.title()
print(resultado)
```

Salida:

```python
Introduccion A Python
```

## Ejemplo 7: Combinar con strip()

```python
texto = "   python avanzado   "
resultado = texto.strip().capitalize()
print(resultado)
```

Salida:

```python
Python avanzado
```

## Ejemplo 8: Usar title() con separadores

```python
texto = "python-programacion-basica"
resultado = texto.replace("-", " ").title()
print(resultado)
```

Salida:

```python
Python Programacion Basica
```

## Ejemplo 9: Capitalizar entradas de usuario

```python
entrada = "madrid"
resultado = entrada.capitalize()
print(resultado)
```

Salida:

```python
Madrid
```

## Ejemplo 10: Diferencia clave entre capitalize() y title()

```python
texto = "bienvenido a python"
print(texto.capitalize())
print(texto.title())
```

Salida:

```python
Bienvenido a python
Bienvenido A Python
```

## Conclusión

Usa capitalize() cuando solo necesitas la primera letra del texto en mayúscula.

Usa title() cuando quieras formatear títulos o nombres completos.

Ambos métodos son ideales para mejorar la legibilidad y presentación del texto.