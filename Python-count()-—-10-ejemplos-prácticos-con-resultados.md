# Python `count()` — 10 ejemplos prácticos con resultados

El método `count()` en Python se utiliza para **contar cuántas veces aparece un valor dentro de un string**.  
Devuelve siempre un **número entero**.

Es muy útil para análisis de texto, validaciones y conteo de ocurrencias.

## Sintaxis

```python
texto.count(valor, start, end)
valor: texto o carácter a contar
```python

start (opcional): posición inicial
end (opcional): posición final

## Ejemplo 1: Contar una palabra en un texto

```python
texto = "Python es poderoso. Python es simple."
resultado = texto.count("Python")
print(resultado)
```

Salida:

```python
2
```

## Ejemplo 2: Contar un carácter

```python
texto = "banana"
resultado = texto.count("a")
print(resultado)
```

Salida:

```python
3
```

## Ejemplo 3: Diferenciar mayúsculas y minúsculas

```python
texto = "Python python PYTHON"
resultado = texto.count("python")
print(resultado)
```

Salida:

```python
1
```

## Ejemplo 4: Normalizar texto antes de contar

```python
texto = "Python python PYTHON"
resultado = texto.lower().count("python")
print(resultado)
```

Salida:

```python
3
```

## Ejemplo 5: Contar en un rango específico

```python
texto = "uno dos dos dos tres"
resultado = texto.count("dos", 4)
print(resultado)
```

Salida:

```python
3
```

## Ejemplo 6: Contar solo en una parte del texto

```python
texto = "uno dos dos dos tres"
resultado = texto.count("dos", 4, 11)
print(resultado)
```

Salida:

```python
2
```

## Ejemplo 7: Contar saltos de línea

```python
texto = "Linea 1\nLinea 2\nLinea 3\n"
resultado = texto.count("\n")
print(resultado)
```

Salida:

```python
3
```

## Ejemplo 8: Contar caracteres especiales

```python
texto = "precio $$$"
resultado = texto.count("$")
print(resultado)
```

Salida:

```python
3
```

## Ejemplo 9: Contar palabras usando split()

```python
texto = "Aprender Python es muy útil"
resultado = len(texto.split())
print(resultado)
```

Salida:

```python
5
```

## Ejemplo 10: Contar coincidencias en una lista de textos

```python
frases = ["Python es genial", "Me gusta Python", "Java no"]
resultado = sum(f.count("Python") for f in frases)
print(resultado)
```

Salida:

```python
2
```

## Conclusión

El método count() es ideal para:

* Análisis básico de texto
* Estadísticas simples
* Validaciones de contenido
* Procesamiento de strings

Es rápido, claro y muy útil cuando se necesita contar ocurrencias exactas.