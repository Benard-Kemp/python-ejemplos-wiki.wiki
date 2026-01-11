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

## Ejemplo 4: Limitar el número de divisiones (maxsplit)

```python
texto = "uno dos tres cuatro"
resultado = texto.split(" ", 2)
print(resultado)
```

Salida:

```python
['uno', 'dos', 'tres cuatro']
```

## Ejemplo 5: Dividir texto separado por punto y coma

```python
config = "host=localhost;port=5432;user=admin"
resultado = config.split(";")
print(resultado)
```

Salida:

```python
['host=localhost', 'port=5432', 'user=admin']
```

## Ejemplo 6: Procesar una línea CSV simple

```python
linea = "Juan,25,Madrid"
resultado = linea.split(",")
print(resultado)
```

Salida:

```python
['Juan', '25', 'Madrid']
```

## Ejemplo 7: Manejar múltiples espacios automáticamente

```python
texto = "Python   es    poderoso"
resultado = texto.split()
print(resultado)
```

Salida:

```python
['Python', 'es', 'poderoso']
```

Cuando split() se usa sin separador, ignora espacios múltiples.

## Ejemplo 8: Dividir una ruta de archivo

```python
ruta = "/usr/local/bin/python"
resultado = ruta.split("/")
print(resultado)
```

Salida:

```python
['', 'usr', 'local', 'bin', 'python']
```

## Ejemplo 9: Separar usuario y dominio de un email

```python
email = "usuario@ejemplo.com"
resultado = email.split("@")
print(resultado)
```

Salida:

```python
['usuario', 'ejemplo.com']
```

## Ejemplo 10: Convertir un string en una lista de números

```python
numeros = "10 20 30 40"
resultado = numeros.split()
resultado = [int(n) for n in resultado]
print(resultado)
```

Salida:

```python
[10, 20, 30, 40]
```

## Conclusión

El método split() es esencial para:

* Procesar texto
* Leer datos estructurados
* Analizar entradas de usuario
* Preparar datos para cálculos

Dominar split() facilita escribir código Python más claro y eficiente.