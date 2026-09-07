# 1768 - Merge Strings Alternately

## Problema

Dado `word1` y `word2`, devuelve un nuevo string alternando caracteres:

```text
word1[0], word2[0], word1[1], word2[1], ...
```

Si uno de los strings es mas largo, agrega las letras sobrantes al final.

## Como reconocer el patron

Palabras importantes del enunciado:

| Palabra | Que significa para resolver |
|---|---|
| merge | construir una respuesta nueva |
| alternating order | tomar de un input, luego del otro |
| starting with word1 | intentar `word1` primero en cada vuelta |
| longer than the other | revisar limites |
| append additional letters | agregar sobrantes |

Patron:

```text
simulacion con indices
```

No necesitas:

- hash map;
- sliding window;
- sorting;
- recursion;
- DP.

## Idea

Mantener:

- `i`: posicion actual en `word1`;
- `j`: posicion actual en `word2`;
- `result`: string que estas construyendo.

En cada vuelta:

1. Si queda una letra en `word1`, agregarla.
2. Si queda una letra en `word2`, agregarla.
3. Repetir mientras alguno de los dos strings tenga letras pendientes.

## Pseudocodigo

```text
i = 0
j = 0
result = empty string

while i < length(word1) or j < length(word2):
    if i < length(word1):
        append word1[i] to result
        i = i + 1

    if j < length(word2):
        append word2[j] to result
        j = j + 1

return result
```

## Walkthrough

Ejemplo:

```text
word1 = "ab"
word2 = "pqrs"
```

Paso a paso:

```text
i = 0, j = 0, result = ""

word1 has word1[0] = "a" -> result = "a", i = 1
word2 has word2[0] = "p" -> result = "ap", j = 1

word1 has word1[1] = "b" -> result = "apb", i = 2
word2 has word2[1] = "q" -> result = "apbq", j = 2

word1 ended, skip word1
word2 has word2[2] = "r" -> result = "apbqr", j = 3

word1 ended, skip word1
word2 has word2[3] = "s" -> result = "apbqrs", j = 4

both ended -> return "apbqrs"
```

## Por que el loop usa `or`

Usamos:

```text
while i < length(word1) or j < length(word2)
```

Porque queremos seguir mientras al menos uno tenga caracteres pendientes.

Si usaras `and`, el loop se detendria cuando el primer string termine y perderias los sobrantes del otro.

## Complejidad

Sea:

- `n = length(word1)`;
- `m = length(word2)`.

```text
Tiempo: O(n + m)
Espacio: O(n + m)
```

Tiempo O(n + m), porque visitas cada caracter una vez.

Espacio O(n + m), porque el resultado contiene todos los caracteres de ambos strings.

## Errores comunes

- Usar `and` en el `while` y olvidar sobrantes.
- Leer `word1[i]` sin revisar `i < length(word1)`.
- Leer `word2[j]` sin revisar `j < length(word2)`.
- Pensar que necesita un algoritmo avanzado cuando solo es simulacion.
