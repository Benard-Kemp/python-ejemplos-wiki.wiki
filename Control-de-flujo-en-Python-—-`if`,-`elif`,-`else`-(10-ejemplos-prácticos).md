# Control de flujo en Python — `if`, `elif`, `else` (10 ejemplos prácticos)

El **control de flujo** permite que un programa tome decisiones según condiciones.  
En Python, esto se realiza principalmente con las estructuras `if`, `elif` y `else`.

Son fundamentales para:
- Validaciones
- Lógica condicional
- Flujos de negocio
- Programas interactivos

## Sintaxis básica

```python
if condicion:
    # bloque si se cumple
elif otra_condicion:
    # bloque alternativo
else:
    # bloque por defecto
```python

## Ejemplo 1: Condición simple con if

```python
edad = 18

if edad >= 18:
    print("Eres mayor de edad")
```

Salida:

```python
Eres mayor de edad
```

## Ejemplo 2: if con condición falsa

```python
edad = 16

if edad >= 18:
    print("Eres mayor de edad")
```

Salida:
(No se imprime nada)

## Ejemplo 3: if y else

```python
edad = 16

if edad >= 18:
    print("Mayor de edad")
else:
    print("Menor de edad")
```

Salida:

```python
Menor de edad
```

## Ejemplo 4: Usar elif para múltiples condiciones

```python
nota = 7

if nota >= 9:
    print("Sobresaliente")
elif nota >= 7:
    print("Notable")
else:
    print("Aprobado")
```

Salida:

```python
Notable
```

## Ejemplo 5: Comparaciones con strings

```python
usuario = "admin"

if usuario == "admin":
    print("Acceso total")
else:
    print("Acceso limitado")
```

Salida:

```python
Acceso total
```

## Ejemplo 6: Condiciones compuestas (and, or)

```python
edad = 25
tiene_permiso = True

if edad >= 18 and tiene_permiso:
    print("Puede entrar")
```

Salida:

```python
Puede entrar
```

## Ejemplo 7: Validación con in

```python
rol = "editor"
roles_permitidos = {"admin", "editor"}

if rol in roles_permitidos:
    print("Rol válido")
else:
    print("Rol no permitido")
```

Salida:

```python
Rol válido
```

## Ejemplo 8: if anidado (con precaución)

```python
edad = 20

if edad >= 18:
    if edad < 65:
        print("Adulto en edad laboral")
```

Salida:

```python
Adulto en edad laboral
```


⚠ Evita anidaciones profundas.

## Ejemplo 9: Uso de elif en lugar de múltiples if

```python
numero = 0

if numero > 0:
    print("Positivo")
elif numero < 0:
    print("Negativo")
else:
    print("Cero")
```

Salida:

```python
Cero
```

## Ejemplo 10: Operador ternario (forma compacta)

```python
edad = 17
resultado = "Mayor" if edad >= 18 else "Menor"
print(resultado)
```


Salida:

```python
Menor
```

Buenas prácticas con if, elif, else

* Usa elif en lugar de múltiples if
* Mantén las condiciones simples
* Evita anidaciones profundas
* Usa in para validaciones
* Prefiere claridad sobre brevedad

## Conclusión

El control de flujo es la base de cualquier programa con lógica real.
Dominar if, elif y else te permite escribir código:

* Claro
* Correcto
* Fácil de mantener