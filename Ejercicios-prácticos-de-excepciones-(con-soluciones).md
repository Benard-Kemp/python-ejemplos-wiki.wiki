# Ejercicios prácticos de excepciones (con soluciones)

Esta página reúne **ejercicios prácticos** para dominar el manejo de excepciones en Python con:
- `try`
- `except`
- `else`
- `finally`

Cada ejercicio incluye **enunciado**, **solución** y **salida esperada** (cuando aplica).

Nivel recomendado: **principiante → intermedio**.

---

## Ejercicio 1: Evitar división entre cero

**Enunciado:**  
Divide `10` entre `0` y maneja el error mostrando un mensaje.

**Solución:**

```python
try:
    resultado = 10 / 0
except ZeroDivisionError:
    print("No se puede dividir entre cero")
```

Salida:

```python
No se puede dividir entre cero
```

## Ejercicio 2: Convertir texto a número con manejo de error

Enunciado:
Convierte "abc" a entero. Si falla, muestra un mensaje.

Solución:

```python
try:
    numero = int("abc")
except ValueError:
    print("Error: no se puede convertir a entero")
```

Salida:

```python
Error: no se puede convertir a entero
```

## Ejercicio 3: Capturar el detalle de la excepción

Enunciado:
Convierte "abc" a entero y muestra el detalle del error.

Solución:

```python
try:
    numero = int("abc")
except ValueError as e:
    print("Detalle del error:", e)
```

Salida:

```python
Detalle del error: invalid literal for int() with base 10: 'abc'
```

## Ejercicio 4: Manejar archivo inexistente

Enunciado:
Intenta abrir datos.txt. Si no existe, muestra "Archivo no encontrado".

Solución:

```python
try:
    f = open("datos.txt", "r")
except FileNotFoundError:
    print("Archivo no encontrado")
```

Salida:

```python
Archivo no encontrado
```

## Ejercicio 5: Usar finally para cerrar un recurso

Enunciado:
Abre un archivo y asegúrate de cerrarlo usando finally.

Solución:

```python
f = None

try:
    f = open("datos.txt", "r")
    contenido = f.read()
except FileNotFoundError:
    print("Archivo no encontrado")
finally:
    if f is not None:
        f.close()
        print("Archivo cerrado")
```

Salida (si no existe el archivo):

```python
Archivo no encontrado
```

Salida (si existe el archivo):

```python
Archivo cerrado
```

## Ejercicio 6: Usar else cuando todo va bien

Enunciado:
Convierte "25" a entero. Si no hay error, imprime el número en else.

Solución:

```python
try:
    numero = int("25")
except ValueError:
    print("Error de conversión")
else:
    print("Conversión correcta:", numero)
```

Salida:

```python
Conversión correcta: 25
```

## Ejercicio 7: Manejar múltiples excepciones

Enunciado:
Convierte un valor a entero y luego divide 10 por ese valor. Maneja:

ValueError

ZeroDivisionError

Solución:

```python
valor = "0"

try:
    n = int(valor)
    resultado = 10 / n
except ValueError:
    print("Error: valor inválido")
except ZeroDivisionError:
    print("Error: división entre cero")
```

Salida:

Error: división entre cero

Ejercicio 8: Capturar varias excepciones en una sola línea

Enunciado:
Convierte un valor y maneja ValueError y TypeError en un mismo except.

Solución:

```python
valor = None

try:
    n = int(valor)
except (ValueError, TypeError):
    print("Error: no se puede convertir")
```

Salida:

```python
Error: no se puede convertir
```

## Ejercicio 9: Evitar KeyError al acceder a diccionarios

Enunciado:
Accede a una clave que puede no existir sin romper el programa.

Solución (recomendada):

```python
usuario = {"nombre": "Ana"}
print(usuario.get("edad"))
```


Salida:

None


Solución (con excepción):

```python
try:
    print(usuario["edad"])
except KeyError:
    print("Clave no encontrada")
```

Salida:

Clave no encontrada

Ejercicio 10: Crear un manejo de error con mensaje final

Enunciado:
Convierte "abc" a entero, muestra un mensaje si falla y siempre imprime "Proceso terminado".

Solución:

```python
try:
    n = int("abc")
except ValueError:
    print("Error: conversión fallida")
finally:
    print("Proceso terminado")
```

Salida:

Error: conversión fallida
Proceso terminado

## Conclusión

Estos ejercicios cubren los patrones esenciales del manejo de excepciones:

* Capturar errores específicos
* Usar else para lógica correcta
* Usar finally para limpieza
* Manejar múltiples excepciones
* Evitar errores comunes con estructuras alternativas (get(), with)

Dominar excepciones es clave para escribir código Python robusto y profesional.
