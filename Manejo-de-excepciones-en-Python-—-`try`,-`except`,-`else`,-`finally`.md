# Manejo de excepciones en Python — `try`, `except`, `else`, `finally`

Las **excepciones** permiten manejar errores de forma controlada sin que el programa se detenga abruptamente.  
En Python, el manejo de errores se realiza principalmente con los bloques:

- `try`
- `except`
- `else`
- `finally`

Dominar estas estructuras es clave para escribir código:
- Robusto
- Seguro
- Fácil de depurar

---

## Qué es una excepción

Una **excepción** es un error que ocurre durante la ejecución del programa.

Ejemplo:
```python
print(10 / 0)
```

Salida:

```python
ZeroDivisionError: division by zero
```
Sin manejo de excepciones, el programa se detiene.

Sintaxis básica
try:
    # código que puede fallar
except TipoDeError:
    # código si ocurre el error
else:
    # código si NO ocurre ningún error
finally:
    # código que se ejecuta siempre

## Ejemplo 1: Manejo básico con try y except

```python
try:
    resultado = 10 / 0
except ZeroDivisionError:
    print("No se puede dividir entre cero")
```

Salida:

No se puede dividir entre cero

## Ejemplo 2: Capturar cualquier excepción (no recomendado)

```python
try:
    x = int("abc")
except:
    print("Ocurrió un error")
```

⚠ Captura cualquier error, incluso los inesperados.

## Ejemplo 3: Capturar excepciones específicas (buena práctica)

```python
try:
    x = int("abc")
except ValueError:
    print("Error al convertir a entero")
```

Salida:

```python
Error al convertir a entero
```

## Ejemplo 4: Múltiples bloques except

```python
try:
    x = int("abc")
    y = 10 / 0
except ValueError:
    print("Error de valor")
except ZeroDivisionError:
    print("División entre cero")
```

Salida:

```python
Error de valor
```

✔ Se ejecuta el primer except que coincide.

```python
Ejemplo 5: Capturar múltiples errores en un solo except
try:
    x = int("abc")
except (ValueError, TypeError):
    print("Error de tipo o valor")
```

## Ejemplo 6: Uso de else

```python
try:
    x = int("5")
except ValueError:
    print("Error")
else:
    print("Conversión correcta:", x)
```

Salida:

```python
Conversión correcta: 5
```

✔ else solo se ejecuta si no hubo error.


## Ejemplo 7: Uso de finally

```python
try:
    archivo = open("datos.txt")
except FileNotFoundError:
    print("Archivo no encontrado")
finally:
    print("Fin del intento de lectura")
```

Salida:

```python
Archivo no encontrado
Fin del intento de lectura
```

✔ finally se ejecuta siempre, ocurra o no un error.

## Ejemplo 8: else + finally juntos

```python
try:
    numero = int("10")
except ValueError:
    print("Error")
else:
    print("Número válido")
finally:
    print("Proceso terminado")
```

Salida:

```python
Número válido
Proceso terminado
```

## Ejemplo 9: Guardar la excepción en una variable

```python
try:
    int("abc")
except ValueError as e:
    print("Detalle del error:", e)
```

Salida:

```python
Detalle del error: invalid literal for int() with base 10: 'abc'
```

## Ejemplo 10: Regla práctica rápida

¿Puede fallar el código? → try  
¿Error esperado y manejable? → except  
¿Código solo si todo va bien? → else  
¿Limpieza final (cerrar archivos, logs)? → finally

## Buenas prácticas con excepciones

* Captura errores específicos
* Evita except: genérico
* Usa else para separar lógica correcta
* Usa finally para limpieza
* No ocultes errores silenciosamente
* Maneja solo lo que sabes manejar

## Errores comunes a evitar

* Capturar todas las excepciones sin saber por qué
* Usar excepciones para control de flujo normal
* Ignorar el mensaje del error
* Meter demasiada lógica dentro del try

## Conclusión

El manejo correcto de excepciones hace que tu código Python sea:

* Más confiable
* Más fácil de mantener
* Más profesional

Aprender a usar bien try, except, else y finally es esencial en cualquier proyecto real.