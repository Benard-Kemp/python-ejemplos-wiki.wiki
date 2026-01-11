# Python `replace()` vs `strip()` — cuándo usar cada uno

Los métodos `replace()` y `strip()` se utilizan para **limpiar y transformar strings**, pero cumplen **funciones diferentes**.

- `replace()` → **sustituye** texto por otro en cualquier parte del string  
- `strip()` → **elimina** caracteres solo **al inicio y al final**

Elegir el método correcto evita errores comunes y mejora la claridad del código.

---

## Diferencia clave (resumen rápido)

| Método      | Qué hace                         | Dónde actúa            |
|-------------|----------------------------------|------------------------|
| `replace()` | Reemplaza texto por otro          | En todo el string      |
| `strip()`   | Elimina caracteres               | Inicio y final         |

---

## Ejemplo 1: Limpiar espacios externos → `strip()`

```python
texto = "   Python   "
resultado = texto.strip()
print(resultado)
```

Salida:

```python
Python
```

✔ Usa strip() para limpiar bordes.

## Ejemplo 2: strip() no elimina espacios internos

```python
texto = "Python es genial"
resultado = texto.strip()
print(resultado)
```

Salida:

```python
Python es genial
```

✖ No elimina espacios internos.

## Ejemplo 3: Eliminar espacios internos → replace()

```python
texto = "Python es genial"
resultado = texto.replace(" ", "")
print(resultado)
```

Salida:

```python
Pythonesgenial
```

✔ replace() actúa en todo el string.

## Ejemplo 4: Eliminar delimitadores externos → strip()

```pyton
texto = "---Python---"
resultado = texto.strip("-")
print(resultado)
```


Salida:

```python
Python
```

✔ Ideal para limpiar símbolos externos.

## Ejemplo 5: Eliminar todos los guiones → replace()

```python
texto = "---Py-thon---"
resultado = texto.replace("-", "")
print(resultado)
```

Salida:

```python
Python
```


✔ Elimina todas las apariciones.

## Ejemplo 6: Limpiar saltos de línea al leer archivos → strip()

```python
linea = "dato_importante\n"
resultado = linea.strip()
print(resultado)
```

Salida:

```python
dato_importante
```

✔ Caso clásico para strip().

## Ejemplo 7: Reemplazar saltos de línea por espacios → replace()

```python
texto = "Linea1\nLinea2\nLinea3"
resultado = texto.replace("\n", " ")
print(resultado)
```

Salida:

```python
Linea1 Linea2 Linea3
```

✔ Transformación interna → replace().

## Ejemplo 8: Limpieza correcta de entrada de usuario

```python
entrada = "  Admin "
resultado = entrada.strip().lower()
print(resultado)
```

Salida:

```python
admin
```


✔ strip() para limpiar, otros métodos para normalizar.

## Ejemplo 9: Anonimizar datos sensibles → replace()

```python
mensaje = "Usuario: admin"
resultado = mensaje.replace("admin", "***")
print(resultado)
```

Salida:

```python
Usuario: ***
```

✔ Uso correcto de replace().

## Ejemplo 10: Orden correcto al encadenar métodos

```python
texto = "  Python es genial  "
resultado = texto.strip().replace(" ", "")
print(resultado)
```

Salida:

```python
Pythonesgenial
```

⚠ El orden importa: primero strip(), luego replace().

## Cuándo usar cada uno (regla práctica)

Usa strip() cuando:

* Limpias entradas de usuario
* Lees archivos línea por línea
* Eliminas espacios o símbolos externos

Usa replace() cuando:

* Sustituyes texto interno
* Normalizas formatos
* Anonimizas información

Conclusión

Aunque ambos métodos “limpian” texto, no son intercambiables.
Elegir correctamente mejora la legibilidad, evita bugs y hace tu código más profesional.





