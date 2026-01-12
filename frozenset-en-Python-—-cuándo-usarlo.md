# `frozenset` en Python — cuándo usarlo

Un **`frozenset`** es la versión **inmutable** de un `set`.  
Comparte las mismas propiedades que un set (no duplicados, operaciones de conjuntos),
pero **no puede modificarse** una vez creado.

Se utiliza cuando necesitas:
- Un conjunto **que no cambie**
- Usarlo como **clave de diccionario**
- Mayor seguridad frente a modificaciones accidentales

---

## Diferencia clave: set vs frozenset

| Característica        | set            | frozenset       |
|----------------------|----------------|-----------------|
| Mutabilidad          | Mutable        | Inmutable       |
| Permite `add()`      | Sí             | No              |
| Permite `remove()`   | Sí             | No              |
| Puede ser clave dict | No             | Sí              |
| Operaciones de set   | Sí             | Sí              |

---

## Sintaxis básica

```python
fs = frozenset([1, 2, 3])
```

## Ejemplo 1: Crear un frozenset

```python
fs = frozenset([1, 2, 3, 3])
print(fs)
```

Salida:

```python
frozenset({1, 2, 3})
```

✔ Los duplicados se eliminan, igual que en set.

## Ejemplo 2: Intentar modificar un frozenset (error)

```python
fs = frozenset([1, 2, 3])
fs.add(4)
```

Salida:

```python
AttributeError: 'frozenset' object has no attribute 'add'
```

❌ No se puede modificar.

## Ejemplo 3: Operaciones de conjuntos permitidas

```python
a = frozenset([1, 2, 3])
b = frozenset([3, 4, 5])

print(a | b)
print(a & b)
```

Salida:

```python
frozenset({1, 2, 3, 4, 5})
frozenset({3})
```

✔ Las operaciones de conjuntos siguen funcionando.


## Ejemplo 4: Usar frozenset como clave de diccionario

```python
config = {
    frozenset(["debug", "test"]): "modo_desarrollo",
    frozenset(["prod"]): "modo_produccion"
}

print(config[frozenset(["debug", "test"])])
```

Salida:

```python
modo_desarrollo
```

✔ Caso de uso clásico.

## Ejemplo 5: frozenset dentro de un set

```python
conjuntos = {
    frozenset([1, 2]),
    frozenset([3, 4])
}

print(conjuntos)
```

Salida:

```python
{frozenset({1, 2}), frozenset({3, 4})}
```

✔ Un set puede contener frozenset.

## Ejemplo 6: Eliminar duplicados complejos

```python
pares = [(1, 2), (2, 1), (1, 2)]
resultado = {frozenset(p) for p in pares}
print(resultado)
```

Salida:

```python
{frozenset({1, 2})}
```

✔ Muy útil para combinaciones sin orden.

## Ejemplo 7: Comparación entre set y frozenset

```python
s = set([1, 2])
fs = frozenset([1, 2])

print(s == fs)
```

Salida:

```python
True
```

✔ Son equivalentes en contenido.

## Ejemplo 8: Cuándo NO usar frozenset

```python
usuarios = frozenset(["Ana", "Luis"])
usuarios.add("Marta")
```

❌ Si necesitas modificar, usa set.

## Ejemplo 9: Uso como constante semántica

```python
ROLES_ADMIN = frozenset(["admin", "superuser"])
```

✔ Expresa claramente que no debe cambiar.

## Ejemplo 10: Regla práctica rápida

¿Necesita cambiar? → set  
¿Debe ser inmutable o clave? → frozenset

## Cuándo usar frozenset

Usa frozenset cuando:

* El conjunto no debe modificarse
* Necesitas usarlo como clave de diccionario
* Quieres proteger datos críticos
* Representas combinaciones únicas sin orden

Usa set cuando:

* Necesitas añadir o eliminar elementos
* El conjunto es dinámico

Conclusión

frozenset es una herramienta menos conocida pero muy poderosa.
Usarlo correctamente:

* Mejora la seguridad del código
* Evita errores accidentales
* Expresa claramente la intención de inmutabilidad