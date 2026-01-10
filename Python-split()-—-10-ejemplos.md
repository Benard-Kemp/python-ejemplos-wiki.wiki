# Python `split()` — 10 ejemplos prácticos con resultados

El método `split()` en Python se utiliza para **dividir una cadena de texto en partes más pequeñas**, basándose en un separador específico.  
Siempre devuelve una **lista de strings**.

## Sintaxis

```python
texto.split(separador, maxsplit)
```

## Ejemplo 1: Dividir una frase por espacios (caso por defecto)

```python
texto = "Aprender Python es muy útil"
resultado = texto.split()
print(resultado)
```

Salida:

```python
['Aprender', 'Python', 'es', 'muy', 'útil']
```

## Ejemplo 2: Dividir usando una coma como separador

```python
datos = "rojo,verde,azul"
resultado = datos.split(",")
print(resultado)
```

## Ejemplo 3: Dividir una fecha

```python
fecha = "2026-01-10"
resultado = fecha.split("-")
print(resultado)
```

Salida:

```python
['2026', '01', '10']
```