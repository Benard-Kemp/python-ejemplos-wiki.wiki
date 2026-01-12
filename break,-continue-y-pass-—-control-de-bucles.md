# `break`, `continue` y `pass` — control de bucles

Las sentencias `break`, `continue` y `pass` permiten **controlar el flujo de ejecución dentro de bucles** (`for` y `while`).

Cada una cumple una función distinta:
- `break` → **rompe** el bucle por completo
- `continue` → **salta** a la siguiente iteración
- `pass` → **no hace nada** (marcador de posición)

---

## Resumen rápido

| Sentencia | Qué hace                                  |
|-----------|--------------------------------------------|
| `break`   | Sale del bucle inmediatamente              |
| `continue`| Salta el resto del bloque y continúa       |
| `pass`    | No ejecuta ninguna acción                  |

---

## Ejemplo 1: Usar `break` para detener un bucle

```python
for n in range(10):
    if n == 5:
        break
    print(n)
```

Salida:

```python
0
1
2
3
4
```


✔ El bucle se detiene cuando se cumple la condición.

## Ejemplo 2: break en un bucle while

```python
contador = 0

while True:
    if contador == 3:
        break
    print(contador)
    contador += 1
```

Salida:

```python
0
1
2
```

✔ Muy común para bucles con salida condicional.

## Ejemplo 3: Usar continue para saltar una iteración

```python
for n in range(5):
    if n == 2:
        continue
    print(n)
```

Salida:

```python
0
1
3
4
```

✔ El valor 2 se omite.

## Ejemplo 4: continue con validaciones

```python
numeros = [1, -1, 2, -2, 3]

for n in numeros:
    if n < 0:
        continue
    print(n)
```

Salida:

```python
1
2
3
```

✔ Útil para filtrar valores no deseados.


## Ejemplo 5: Diferencia entre break y continue

```python
for n in range(5):
    if n == 2:
        continue
    if n == 4:
        break
    print(n)
```

Salida:

```python
0
1
3
```

✔ continue salta, break termina.

## Ejemplo 6: Uso básico de pass

```python
for n in range(3):
    pass
```

Salida:

(No ocurre nada)

✔ El bucle existe, pero no ejecuta acciones.

## Ejemplo 7: pass como marcador de posición

```python
for n in range(5):
    if n < 3:
        pass
    else:
        print(n)
```

Salida:

```python
3
4
```

✔ Útil durante desarrollo o diseño de código.

## Ejemplo 8: pass en estructuras condicionales

```python
edad = 17

if edad >= 18:
    pass
else:
    print("Menor de edad")
```

Salida:

```python
Menor de edad
```

## Ejemplo 9: Error común con continue en while

```python
contador = 0

while contador < 3:
    if contador == 1:
        continue
    print(contador)
    contador += 1
```

❌ Bucle infinito.

Cómo evitarlo:

```python
contador = 0

while contador < 3:
    if contador == 1:
        contador += 1
        continue
    print(contador)
    contador += 1
```

## Ejemplo 10: Regla práctica rápida

¿Necesitas salir del bucle? → break  
¿Solo saltar esta vuelta? → continue  
¿Aún no hay lógica? → pass

## Buenas prácticas

* Usa break solo cuando la salida anticipada sea clara
* Usa continue para simplificar condiciones
* Usa pass solo como marcador temporal
* Evita abusar de estas sentencias para no ocultar lógica

Conclusión

break, continue y pass son herramientas pequeñas pero muy poderosas.
Usarlas correctamente permite escribir bucles:

* Más claros
* Más controlados
* Más fáciles de mantener