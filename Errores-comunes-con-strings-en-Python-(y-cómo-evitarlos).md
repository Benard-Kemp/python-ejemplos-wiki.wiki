# Errores comunes con strings en Python (y cómo evitarlos)

Los strings en Python parecen simples, pero son una de las **fuentes más comunes de errores**, especialmente al limpiar datos, validar entradas de usuario y comparar texto.

Esta página recoge **errores reales**, explica **por qué ocurren** y muestra **cómo evitarlos correctamente**.


## Error 1: Olvidar que los strings son inmutables

```python
texto = "python"
texto.upper()
print(texto)
```

Salida:

```python
python
```

❌ El string no cambia.

Cómo evitarlo:

```python
texto = texto.upper()
```

## Error 2: Comparar strings sin normalizar mayúsculas

```python
respuesta = "Si"

if respuesta == "si":
    print("Correcto")
```

Salida:

Nada se imprime.

Cómo evitarlo:

```python
if respuesta.lower() == "si":
    print("Correcto")
```

Error 3: Pensar que strip() elimina espacios internos

```python
texto = "Python es genial"
resultado = texto.strip()
print(resultado)
```

Salida:

```python
Python es genial
```

❌ strip() solo actúa en los extremos.

Cómo evitarlo:

```python
texto.replace(" ", "")
```

## Error 4: Usar index() sin comprobar si existe el texto

```python
texto = "Hola mundo"
pos = texto.index("Python")
```

Salida:

```python
ValueError: substring not found
```

Cómo evitarlo:

```python
if "Python" in texto:
    pos = texto.index("Python")
O usar find().
```

###
Error 5: No tener en cuenta espacios ocultos (\n, \t)

```python
texto = "Python\n"
print(texto == "Python")
```

Salida:

```python
False
```

Cómo evitarlo:

python


## Error 6: Concatenar strings con números sin conversión

```python
texto = "Edad: " + edad
```

Salida

```python
TypeError: can only concatenate str (not "int")
```

Cómo evitarlo:

```python
f"Edad: {edad}"
```

## Error 7: Usar split(" ") en lugar de split()

```python
texto = "Python   es   genial"
resultado = texto.split(" ")
print(resultado)
```

Salida:

```python
['Python', '', '', 'es', '', '', 'genial']
```

Cómo evitarlo:

```python
texto.split()
```

## Error 8: Usar replace() cuando solo se necesita strip()

```python
texto = "   Python   "
resultado = texto.replace(" ", "")
print(resultado)
```

Salida:

```python
Python
⚠ Funciona, pero es mala práctica.
```

Cómo evitarlo:

```python
texto.strip()
```

## Error 9: Pensar que count() detecta palabras completas

```python
texto = "banana"
print(texto.count("an"))
```

Salida:

```python
2
⚠ Cuenta coincidencias, no palabras.
```

Cómo evitarlo:

Usar split() o expresiones regulares si se necesitan palabras completas.

## Error 10: Comparar strings sin limpiar entrada de usuario

```python
entrada = " admin "
print(entrada == "admin")
```

Salida:

```python
False
```

Cómo evitarlo:

```python
entrada.strip().lower() == "admin"
```

Reglas prácticas para evitar errores con strings

* Normaliza siempre (strip(), lower())
* Usa in antes de index()
* Recuerda que los strings son inmutables
* Prefiere f-strings para concatenar
* Limpia siempre las entradas de usuario

## Conclusión

La mayoría de los errores con strings en Python no son complejos, pero sí frecuentes.
Aplicar estas buenas prácticas hace el código:

* Más robusto
* Más legible
* Menos propenso a fallos silenciosos