# Python `strip()` — 10 ejemplos prácticos con resultados

El método `strip()` en Python se utiliza para **eliminar caracteres al inicio y al final de un string**.  
Por defecto, elimina **espacios en blanco**, aunque también puede eliminar caracteres específicos.

## Sintaxis

```python
texto.strip(caracteres)
```
caracteres (opcional): conjunto de caracteres a eliminar

## Ejemplo 1: Eliminar espacios al inicio y al final
```python
texto = "   Hola Python   "
resultado = texto.strip()
print(resultado)
```

Salida:
```python
Hola Python
```

## Ejemplo 2: Eliminar solo espacios al inicio (lstrip())

```python
texto = "   Python"
resultado = texto.lstrip()
print(resultado)
```

Salida:

```python
Python
```

## Ejemplo 3: Eliminar solo espacios al final (rstrip())

```python
texto = "Python   "
resultado = texto.rstrip()
print(resultado)
```

Salida:

```python
text
```

## Ejemplo 4: Eliminar saltos de línea

```python
texto = "\nPython es poderoso\n"
resultado = texto.strip()
print(resultado)
```

Salida:

```python
Python es poderoso
```

## Ejemplo 5: Eliminar caracteres específicos

```python
texto = "---Python---"
resultado = texto.strip("-")
print(resultado)
```

Salida:

```python
Python
```

## Ejemplo 6: Limpiar comillas

```python
texto = "\"Python\""
resultado = texto.strip("\"")
print(resultado)
```

Salida:

```python
Python
```

## Ejemplo 7: Limpiar múltiples caracteres

```python
texto = "***Python!!!"
resultado = texto.strip("*!")
print(resultado)
```

Salida:

```python
Python
```

## Ejemplo 8: Limpiar entradas de usuario
```python
entrada = "   usuario123   "
resultado = entrada.strip()
print(resultado)
```

Salida:

```python
usuario123
```

## Ejemplo 9: Limpiar líneas leídas desde un archivo

```python
linea = "dato_importante\n"
resultado = linea.strip()
print(resultado)
```

Salida:

```python
dato_importante
```

## Ejemplo 10: Encadenar strip() con otros métodos

```python
texto = "   PYTHON   "
resultado = texto.strip().lower()
print(resultado)
```

Salida:

```python
python
```

## Conclusión

El método strip() es fundamental para:

Limpieza de texto
Procesamiento de entradas de usuario
Lectura de archivos
Normalización de datos
Usarlo correctamente evita errores comunes y mejora la calidad del código.