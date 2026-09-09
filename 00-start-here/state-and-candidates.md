# State and Candidates

Muchos problemas no requieren guardar todo. Requieren guardar poca informacion mientras recorres el input.

Esa informacion se llama **estado**.

## Que es estado

Estado es lo que recuerdas entre una iteracion y la siguiente.

Ejemplos:

```text
count = cuantos he visto
best = mejor respuesta hasta ahora
min_value = menor valor visto
first = mejor candidato pequeno
second = mejor candidato mediano
```

## Candidatos

Un candidato no siempre es la respuesta final. Es una posibilidad que puede ayudar a formar la respuesta despues.

Ejemplo:

```text
first = mejor valor pequeno visto hasta ahora
```

Eso no significa que `first` sea la respuesta. Significa:

```text
si luego encuentro algo mayor, first puede servir como inicio
```

## Variables vacias

Cuando todavia no has visto ningun valor valido, la variable debe empezar vacia.

```text
best = empty
```

Luego la condicion suele tener esta forma:

```text
if best is empty OR current is better than best:
    best = current
```

Ese `OR` aparece porque hay dos casos:

1. No tengo candidato todavia.
2. Tengo candidato, pero encontre uno mejor.

## Ejemplos de `empty OR better`

### Minimo

```text
min_value = empty

for each num:
    if min_value is empty OR num < min_value:
        min_value = num
```

### Maximo

```text
max_value = empty

for each num:
    if max_value is empty OR num > max_value:
        max_value = num
```

### Palabra mas corta

```text
shortest = empty

for each word:
    if shortest is empty OR length(word) < length(shortest):
        shortest = word
```

## Ramas excluyentes

Cuando usas:

```text
if condition_a:
    do A
else if condition_b:
    do B
else:
    do C
```

Solo se ejecuta una rama por iteracion.

Esto sirve para clasificar cada elemento:

```text
current cae en una categoria:
1. mejora el primer candidato
2. mejora el segundo candidato
3. completa la respuesta
```

## Patron: mejorar candidatos

Forma general:

```text
candidate = empty

for each item:
    if candidate is empty OR item is better:
        candidate = item
```

Con dos candidatos:

```text
first = empty
second = empty

for each item:
    if item belongs in first category:
        update first
    else if item belongs in second category:
        update second
    else:
        item belongs in final category
```

La parte importante es que el segundo `else if` solo corre cuando el primer `if` fallo.

## Como disenar condiciones

Usa esta plantilla:

```text
Variable:
Que significa:
Valor inicial:
Cuando se actualiza:
Que debe ser cierto despues de actualizar:
```

Ejemplo:

```text
Variable: first
Que significa: mejor candidato pequeno visto hasta ahora
Valor inicial: empty
Cuando se actualiza: cuando no existe o encuentro un valor menor/igual
Que debe ser cierto: first es lo mas facil posible de superar
```

## Checklist

Cuando un problema te pida existencia de una secuencia o mejor opcion:

1. Que necesito recordar?
2. Esa variable es respuesta final o candidato?
3. Con que valor empieza?
4. Como manejo el primer elemento?
5. Que significa "mejor" para esta variable?
6. Las condiciones deben ser independientes o excluyentes?
7. Si llego al `else`, que puedo concluir?
