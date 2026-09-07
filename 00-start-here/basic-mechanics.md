# Basic Mechanics

Antes de estudiar patrones como sliding window, DP o graphs, necesitas dominar estas mecanicas.

Estas son las piezas que aparecen en muchos problemas Easy.

## 1. Leer el enunciado como acciones

Subraya verbos:

```text
merge
alternate
append
count
reverse
remove
replace
find
```

Luego traduce:

| Verbo | Normalmente significa |
|---|---|
| merge | combinar inputs |
| alternate | tomar uno de A, luego uno de B |
| append | agregar al resultado |
| count | mantener contador |
| reverse | recorrer al reves o usar dos indices |
| remove | construir resultado sin ciertos elementos |
| replace | transformar caracteres/valores |
| find | buscar condicion |

## 2. Crear un resultado

Muchos problemas piden devolver algo nuevo.

```text
result = empty string/list

for each item in input:
    append something to result

return result
```

Preguntas:

- Que tipo de resultado devuelvo?
- Que agrego en cada paso?
- En que orden lo agrego?

## 3. Recorrer con un indice

Usa un indice cuando necesitas la posicion.

```text
i = 0

while i < length(input):
    current = input[i]
    do something
    i = i + 1
```

Antes de leer `input[i]`, siempre revisa:

```text
i < length(input)
```

## 4. Recorrer dos inputs

Usa dos indices cuando hay dos strings o dos arrays.

```text
i = 0
j = 0
result = empty result

while i < length(a) or j < length(b):
    if i < length(a):
        use a[i]
        i = i + 1

    if j < length(b):
        use b[j]
        j = j + 1

return result
```

Esto cubre problemas como:

- merge alternately;
- comparar dos strings;
- mezclar dos listas;
- agregar sobrantes.

## 5. Manejar sobrantes

Si dos inputs pueden tener diferente longitud, necesitas una regla para cuando uno se acaba.

Forma segura:

```text
if i < length(a):
    use a[i]

if j < length(b):
    use b[j]
```

No hagas esto sin revisar limites:

```text
use a[i]
use b[j]
```

Porque si uno se acaba primero, lees fuera del input.

## 6. Contar mientras recorres

```text
count = 0

for each item in input:
    if item matches condition:
        count = count + 1

return count
```

## 7. Mantener el mejor valor

```text
best = initial value

for each item in input:
    candidate = compute something
    best = max(best, candidate)

return best
```

## 8. Checklist para LeetCode Easy

Antes de buscar un patron avanzado, pregunta:

1. Puedo hacerlo con un solo recorrido?
2. Necesito construir un `result`?
3. Necesito uno o dos indices?
4. Hay que revisar limites?
5. Hay sobrantes?
6. Solo necesito contar?
7. Solo necesito guardar el mejor valor?

Si la respuesta a alguna de esas preguntas es "si", empieza con simulacion simple.
