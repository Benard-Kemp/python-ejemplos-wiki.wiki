# Sets vs listas vs diccionarios — comparativa práctica

Las **listas**, **sets** y **diccionarios** son las tres estructuras de datos más usadas en Python.  
Cada una está optimizada para **un tipo distinto de problema**.

Elegir correctamente:
- Mejora la claridad del código
- Evita errores comunes
- Hace el programa más eficiente y expresivo

---

## Resumen rápido

| Estructura     | Permite duplicados | Mantiene orden | Acceso principal | Caso típico |
|----------------|--------------------|----------------|------------------|-------------|
| Lista (`list`) | Sí                 | Sí             | Por índice       | Colecciones ordenadas |
| Set (`set`)    | No                 | No             | Por pertenencia  | Validaciones / conjuntos |
| Diccionario (`dict`) | Claves únicas | Sí (Py 3.7+)   | Por clave        | Datos estructurados |

---

## Ejemplo 1: Lista — colección simple y ordenada

```python
frutas = ["manzana", "banana", "naranja"]
print(frutas[1])
```

Salida:

```python
banana
```

✔ Ideal cuando el orden importa.

## Ejemplo 2: Set — eliminar duplicados

```python
valores = [1, 2, 2, 3, 3]
resultado = set(valores)
print(resultado)
```

Salida:

```python
{1, 2, 3}
```

✔ Ideal para eliminar duplicados automáticamente.

## Ejemplo 3: Diccionario — datos con significado

```python
usuario = {"nombre": "Ana", "edad": 30}
print(usuario["edad"])
```

Salida:

```python
30
```

✔ Acceso claro por nombre, no por posición.

## Ejemplo 4: Error común usando lista para datos estructurados

```python
usuario = ["Ana", 30, "Madrid"]
print(usuario[1])
```

❌ ¿Qué representa el índice 1?

## Ejemplo 5: Diccionario evita índices mágicos

```python
usuario = {"nombre": "Ana", "edad": 30, "ciudad": "Madrid"}
print(usuario["edad"])
```

✔ Intención clara y legible.

## Ejemplo 6: Validación rápida con set

```python
roles_permitidos = {"admin", "editor", "usuario"}
rol = "admin"

print(rol in roles_permitidos)
```

Salida:

```python
True
```

✔ Mucho más eficiente que una lista grande.

## Ejemplo 7: Búsqueda en lista vs set

```python
numeros_lista = list(range(100000))
numeros_set = set(numeros_lista)

print(99999 in numeros_lista)
print(99999 in numeros_set)
```

Salida:

```python
True
True
```

ℹ️ El set es mucho más rápido para pertenencia.

## Ejemplo 8: Agrupar datos — diccionario + listas

```python
datos = [("fruta", "manzana"), ("fruta", "banana"), ("bebida", "agua")]

grupos = {}
for categoria, item in datos:
    grupos.setdefault(categoria, []).append(item)

print(grupos)
```

Salida:

```python
{'fruta': ['manzana', 'banana'], 'bebida': ['agua']}
```

✔ Combinación correcta de estructuras.

## Ejemplo 9: Cuándo NO usar un set

```python
dias = {"lunes", "martes", "miércoles"}
```

⚠ El orden no está garantizado.

Mejor:

```python
dias = ["lunes", "martes", "miércoles"]
```

## Ejemplo 10: Regla práctica rápida
¿Necesitas orden? → lista  
¿Necesitas unicidad y validación rápida? → set  
¿Necesitas clave → valor? → diccionario

## Cuándo usar cada estructura

Usa listas cuando:

* El orden importa
* Permites duplicados
* Accedes por índice
* Iteras secuencialmente

Usa sets cuando:

* No quieres duplicados
* Validar p
* El orden no importa
* Necesitas operaciones de conjuntos

Usa diccionarios cuando:

* Los datos tienen significado
* Accedes por clave
* Representas entidades reales
* Necesitas búsquedas rápidas por nombre

## Conclusión

No hay una estructura “mejor” en general.
Hay una estructura correcta para cada problema.

Elegir bien entre listas, sets y diccionarios es una de las habilidades más importantes al programar en Python.