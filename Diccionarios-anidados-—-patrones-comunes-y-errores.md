# Diccionarios anidados — patrones comunes y errores

Un **diccionario anidado** es un diccionario que contiene otros diccionarios (o listas) como valores.  
Son muy comunes al trabajar con:
- Datos JSON
- Configuraciones
- APIs
- Modelos de datos estructurados

Bien usados, son muy potentes; mal usados, generan errores difíciles de detectar.

---

## Patrón 1: Diccionario dentro de diccionario (estructura básica)

```python
usuario = {
    "nombre": "Ana",
    "direccion": {
        "ciudad": "Madrid",
        "pais": "España"
    }
}

print(usuario["direccion"]["ciudad"])
```

Salida:

```python
Madrid
```

## Patrón 2: Acceso seguro a claves anidadas

```python
ciudad = usuario.get("direccion", {}).get("ciudad")
print(ciudad)
```

Salida:

```python
Madrid
```

✔ Evita KeyError si falta alguna clave.

## Patrón 3: Diccionario con listas como valores

```python
grupo = {
    "frutas": ["manzana", "banana"],
    "bebidas": ["agua", "café"]
}

print(grupo["frutas"])
```

Salida:

```python
['manzana', 'banana']
```

## Patrón 4: Agrupar datos dinámicamente (patrón común)

```python
datos = [
    ("fruta", "manzana"),
    ("fruta", "banana"),
    ("bebida", "agua")
]

resultado = {}

for categoria, item in datos:
    resultado.setdefault(categoria, []).append(item)

print(resultado)
```

Salida:

```python
{'fruta': ['manzana', 'banana'], 'bebida': ['agua']}
```

## Error 1: Asumir que todas las claves existen

```python
print(usuario["contacto"]["email"])
```

Salida:

```python
KeyError: 'contacto'
```

Cómo evitarlo:

```python
email = usuario.get("contacto", {}).get("email")
```

## Error 2: Modificar estructuras internas sin control

```python
config = {
    "features": {
        "beta": True
    }
}

config["features"]["beta"] = False
print(config)
```

✔ Funciona, pero puede romper lógica si no se valida.

Buena práctica: validar antes de modificar.

## Error 3: Copiar diccionarios anidados superficialmente

```python
original = {"a": {"b": 1}}
copia = original.copy()
copia["a"]["b"] = 2

print(original)
```

Salida:

```python
{'a': {'b': 2}}
```

❌ La copia comparte referencias internas.

Cómo evitarlo:

```python
import copy
copia = copy.deepcopy(original)
```

## Error 4: Iterar mal estructuras anidadas

```python
for clave in usuario:
    print(clave)
```

✔ Solo imprime claves de primer nivel.

Cómo recorrer todo:

```python
for clave, valor in usuario.items():
    print(clave, valor)
```

## Error 5: Anidar demasiado sin estructura clara

```python
datos = {"a": {"b": {"c": {"d": 1}}}}
```

⚠ Difícil de leer y mantener.

Buena práctica:
Considera separar en funciones o usar clases si la profundidad crece.

Patrón recomendado: Acceso progresivo y claro

```python
direccion = usuario.get("direccion")
if direccion:
    print(direccion.get("ciudad"))
```

✔ Más legible y seguro.

# Reglas prácticas para diccionarios anidados

* Usa get() con valores por defecto
* Evita profundidades excesivas
* Usa setdefault() para inicializar estructuras
* Copia con deepcopy() si hay anidación
* Documenta la estructura esperada

## Conclusión

Los diccionarios anidados son esenciales para datos reales, pero requieren disciplina.
Aplicar estos patrones evita:

* Errores de clave
* Efectos secundarios inesperados
* Código difícil de mantener