# Errores comunes con bucles en Python (y cómo evitarlos)

Los **bucles** (`for` y `while`) son fundamentales en Python, pero también una fuente frecuente de errores,
especialmente cuando se combinan con condiciones, listas mutables y control de flujo.

Esta página muestra **errores reales**, explica **por qué ocurren** y cómo **evitarlos correctamente**.

---

## Error 1: Bucle infinito por olvidar actualizar la condición

```python
contador = 0

while contador < 3:
    print(contador)
```

❌ El valor de contador nunca cambia.

Cómo evitarlo:

```python
contador = 0

while contador < 3:
    print(contador)
    contador += 1
```

## Error 2: Usar while cuando for es más adecuado

```python
i = 0
while i < 5:
    print(i)
    i += 1
```

⚠ Funciona, pero es innecesariamente verboso.

Cómo evitarlo:

```python
for i in range(5):
    print(i)
```

## Error 3: Modificar una lista mientras se recorre

```python
numeros = [1, 2, 3, 4]

for n in numeros:
    if n % 2 == 0:
        numeros.remove(n)

print(numeros)
```


⚠ Resultado impredecible.

Cómo evitarlo:

```python
numeros = [n for n in numeros if n % 2 != 0]
```

## Error 4: Usar continue sin avanzar la condición en while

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

## Error 5: Confundir break con continue

```python
for n in range(5):
    if n == 2:
        continue
    if n == 4:
        break
    print(n)
```

⚠ Puede ser confuso si no se documenta.

Cómo evitarlo:
Usa comentarios o separa la lógica en funciones.

## Error 6: Anidar bucles sin control

```python
for i in range(3):
    for j in range(3):
        for k in range(3):
            print(i, j, k)
```

⚠ Crecimiento exponencial de iteraciones.

Cómo evitarlo:
Evalúa la complejidad o replantea el enfoque.

## Error 7: Usar índices cuando no son necesarios

```python
frutas = ["manzana", "banana", "naranja"]

for i in range(len(frutas)):
    print(frutas[i])
```

✔ Funciona, pero no es idiomático.

Cómo evitarlo:

```python
for fruta in frutas:
    print(fruta)
```

## Error 8: Asumir que else siempre se ejecuta en un bucle

```python
for n in range(3):
    if n == 1:
        break
else:
    print("Bucle terminado")
```

❌ else no se ejecuta si hay break.

Cómo evitar confusión:
Documenta o evita else si no es claro.

## Error 9: No usar enumerate() cuando se necesita índice y valor

```python
frutas = ["manzana", "banana", "naranja"]

for i in range(len(frutas)):
    print(i, frutas[i])
```

Cómo evitarlo:

```python
for i, fruta in enumerate(frutas):
    print(i, fruta)
```

## Error 10: Bucles demasiado largos y con demasiada lógica

```python
for item in datos:
    # muchas condiciones
    # muchas operaciones
    pass
```

⚠ Difícil de leer y mantener.

Cómo evitarlo:
Extrae lógica en funciones pequeñas.

## Reglas prácticas para evitar errores con bucles

* Prefiere for cuando el rango es conocido
* Ten cuidado con while y condiciones de salida
* No modifiques colecciones mientras las recorres
* Usa break y continue con moderación
* Mantén los bucles simples y legibles

## Conclusión

La mayoría de los errores con bucles no son complejos, pero sí frecuentes.
Aplicar estas buenas prácticas hace el código:

* Más seguro
* Más predecible
* Más fácil de entender