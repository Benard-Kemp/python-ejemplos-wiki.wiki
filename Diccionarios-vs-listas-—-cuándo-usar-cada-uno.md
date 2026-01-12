# Diccionarios vs listas — cuándo usar cada uno

Las **listas** y los **diccionarios** son estructuras fundamentales en Python, pero resuelven **problemas diferentes**.

Elegir la estructura correcta:
- Hace el código más claro
- Mejora el rendimiento lógico
- Evita errores innecesarios

---

## Diferencia clave (resumen rápido)

| Característica        | Listas (`list`)          | Diccionarios (`dict`)     |
|-----------------------|--------------------------|---------------------------|
| Acceso                | Por índice               | Por clave                 |
| Orden                  | Mantienen orden          | Mantienen orden (Py 3.7+) |
| Búsqueda               | Lineal                   | Muy rápida (hash)         |
| Caso típico             | Colecciones simples      | Datos estructurados       |

---

## Ejemplo 1: Usar lista para datos simples

```python
frutas = ["manzana", "banana", "naranja"]
print(frutas[1])
```

Salida:

```python
banana
```

✔ Adecuado cuando el orden importa y los datos son simples.

## Ejemplo 2: Usar diccionario para datos estructurados

```python
usuario = {"nombre": "Ana", "edad": 30, "ciudad": "Madrid"}
print(usuario["edad"])
```

Salida:

```python
30
```

✔ Más claro que usar índices.

## Ejemplo 3: Problema con listas mal usadas

```python
usuario = ["Ana", 30, "Madrid"]
print(usuario[1])
```

❌ ¿Qué representa el índice 1?

## Ejemplo 4: Diccionarios evitan índices mágicos

```python
usuario = {"nombre": "Ana", "edad": 30, "ciudad": "Madrid"}
print(usuario["edad"])
```

✔ Intención clara.

## Ejemplo 5: Búsqueda eficiente

```python
numeros = list(range(100000))
resultado = 99999 in numeros
print(resultado)
```

Salida:

```python
True
```

⚠ Búsqueda lineal.

```python
numeros = {n: True for n in range(100000)}
resultado = 99999 in numeros
print(resultado)
```

Salida:

```python
True
```

✔ Búsqueda por clave (más eficiente).

## Ejemplo 6: Contar ocurrencias

```python
palabras = ["python", "python", "java"]
Lista (poco práctico):
conteo = []
Diccionario (correcto):

conteo = {}
for p in palabras:
    conteo[p] = conteo.get(p, 0) + 1
print(conteo)
```

Salida:

```python
{'python': 2, 'java': 1}
```

## Ejemplo 7: Agrupar datos

```python
datos = [("fruta", "manzana"), ("fruta", "banana"), ("bebida", "agua")]
```

Diccionario recomendado:

```python
grupos = {}
for categoria, item in datos:
    grupos.setdefault(categoria, []).append(item)
print(grupos)
```

Salida:

```python
{'fruta': ['manzana', 'banana'], 'bebida': ['agua']}
```

## Ejemplo 8: Iteración típica

```python
for fruta in frutas:
    print(fruta)
```

✔ Listas → iteración simple.

```python
for clave, valor in usuario.items():
    print(clave, valor)
```

✔ Diccionarios → relaciones clave-valor.

## Ejemplo 9: Cuándo una lista es suficiente

```python
dias = ["lunes", "martes", "miércoles"]
```

✔ No hay relación clave-valor.

# Ejemplo 10: Regla práctica rápida

¿Necesitas acceder por nombre? → diccionario  
¿Solo una colección ordenada? → lista

## Cuándo usar cada uno

Usa listas cuando:

* Los datos son homogéneos
* El orden importa
* Accedes por posición
* Iteras secuencialmente

Usa diccionarios cuando:

* Los datos tienen significado (clave)
* Accedes por nombre
* Necesitas búsquedas rápidas
* Representas entidades reales

## Conclusión

Listas y diccionarios no compiten, se complementan.
Elegir bien la estructura adecuada hace el código:

* Más expresivo
* Más seguro
* Más fácil de mantener