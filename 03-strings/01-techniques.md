# String Techniques

Los strings se resuelven con los mismos patrones de arrays, pero pensando caracter por caracter.

## Antes de algoritmos: leer, agregar, avanzar

Muchos problemas de strings en LeetCode no buscan un algoritmo famoso. Buscan que sepas hacer esto:

```text
leer caracteres
agregarlos a un resultado
avanzar indices
no salirte del string
```

Si el problema tiene constraints pequenas, como longitud hasta `100`, casi siempre puedes empezar con una simulacion directa.

## Operaciones basicas

```text
length(s)          -> cantidad de caracteres
s[i]               -> caracter en posicion i
substring(l, r)    -> parte del string
lowercase(s)       -> normalizar mayusculas/minusculas
```

## Simulacion con indices

Usa este patron cuando el problema te pide construir una respuesta siguiendo reglas simples paso a paso.

Pistas del enunciado:

- "merge";
- "alternating order";
- "append remaining";
- "simulate";
- "build the result".

La idea es usar uno o mas indices para recorrer los inputs.

Forma base:

```text
index = 0
result = empty string

while index < length(s):
    append something based on s[index] to result
    index = index + 1

return result
```

Con dos strings:

```text
i = 0
j = 0
result = empty string

while i < length(word1) or j < length(word2):
    decide whether to use word1[i]
    decide whether to use word2[j]
```

## Merge Alternately

Problema:

```text
word1 = "abc"
word2 = "pqr"
answer = "apbqcr"
```

Idea:

```text
Tomo una letra de word1.
Luego tomo una letra de word2.
Repito.
Si una palabra se acaba, agrego lo que queda de la otra.
```

Pseudocodigo:

```text
i = 0
j = 0
result = empty string

while i < length(word1) or j < length(word2):
    if i < length(word1):
        result = result + word1[i]
        i = i + 1

    if j < length(word2):
        result = result + word2[j]
        j = j + 1

return result
```

Traza con el ejemplo 2:

```text
word1 = "ab"
word2 = "pqrs"

i=0, j=0 -> add "a", add "p" -> result = "ap"
i=1, j=1 -> add "b", add "q" -> result = "apbq"
i=2, j=2 -> word1 ended, add "r" -> result = "apbqr"
i=2, j=3 -> word1 ended, add "s" -> result = "apbqrs"
```

Por que funciona:

- el loop sigue mientras exista al menos una letra pendiente;
- el primer `if` agrega una letra de `word1` si todavia hay;
- el segundo `if` agrega una letra de `word2` si todavia hay;
- si una palabra es mas larga, sus letras restantes se agregan solas al final.

Complejidad:

```text
Tiempo: O(n + m)
Espacio: O(n + m)
```

Donde `n = length(word1)` y `m = length(word2)`.

## Strings repetidos y divisibilidad

Usa este patron cuando el problema habla de un string que se repite para formar otro.

Pistas del enunciado:

- "divides";
- "concatenated with itself";
- "repeated string";
- "largest string x";
- "common divisor".

## Greatest Common Divisor of Strings

Problema:

```text
str1 = "ABABAB"
str2 = "ABAB"
answer = "AB"
```

La frase importante es:

```text
t divides s if s = t + t + t + ...
```

Eso significa que `t` debe ser un prefijo de `s`, y al repetirlo debe reconstruir todo `s`.

### Forma facil de pensarlo

Prueba candidatos desde el mas largo posible hasta el mas corto.

```text
max_len = min(length(str1), length(str2))

for size from max_len down to 1:
    candidate = first size characters of str1

    if candidate divides str1 and candidate divides str2:
        return candidate

return ""
```

Funcion `divides`:

```text
function divides(candidate, text):
    if length(text) is not divisible by length(candidate):
        return false

    repeated = candidate repeated length(text) / length(candidate) times
    return repeated == text
```

Esta version es buena para aprender porque se parece mucho al enunciado.

### Forma optimizada

Si existe un string base comun, entonces concatenar en ambos ordenes debe dar lo mismo:

```text
str1 + str2 == str2 + str1
```

Ejemplo valido:

```text
"ABCABC" + "ABC" == "ABC" + "ABCABC"
"ABCABCABC" == "ABCABCABC"
```

Ejemplo invalido:

```text
"LEET" + "CODE" != "CODE" + "LEET"
```

Si esa condicion se cumple, el largo de la respuesta es:

```text
gcd(length(str1), length(str2))
```

Pseudocodigo:

```text
if str1 + str2 != str2 + str1:
    return ""

answer_length = gcd(length(str1), length(str2))
return first answer_length characters of str1
```

Complejidad:

```text
Tiempo: O(n + m)
Espacio: O(n + m)
```

## Frequency Count

Sirve para anagramas, duplicados y conteos.

```text
count = empty map

for each char in s:
    count[char] = count[char] + 1
```

## Valid Anagram

```text
if length(a) != length(b):
    return false

count = empty map

for each char in a:
    count[char] = count[char] + 1

for each char in b:
    count[char] = count[char] - 1

for each value in count:
    if value != 0:
        return false

return true
```

## Palindrome

Usa two pointers.

```text
left = 0
right = length(s) - 1

while left < right:
    if s[left] should be ignored:
        left = left + 1
    else if s[right] should be ignored:
        right = right - 1
    else if normalize(s[left]) != normalize(s[right]):
        return false
    else:
        left = left + 1
        right = right - 1

return true
```

## Sliding Window en strings

Sirve para substrings contiguos.

```text
left = 0
state = empty map
best = 0

for right from 0 to length(s) - 1:
    add s[right] to state

    while window is invalid:
        remove s[left] from state
        left = left + 1

    best = max(best, right - left + 1)
```

## Group Anagrams

```text
groups = empty map

for each word in words:
    key = sorted characters of word
    add word to groups[key]

return all groups
```

## Pattern Matching

Para buscar un patron dentro de un texto:

- fuerza bruta compara desde cada posicion: O(n * m);
- algoritmos como KMP evitan recomparar caracteres: O(n + m).

Idea de KMP:

```text
precompute how much of the pattern can be reused
scan text once
when mismatch happens, jump within pattern instead of restarting from zero
```

No memorices KMP al principio. Aprende primero frequency count, palindrome y sliding window.

## Como escoger patron

| Pista | Patron |
|---|---|
| merge, alternar, append remaining | simulacion con indices |
| construir respuesta paso a paso | recorrido + result |
| divides, repeated string, common divisor | strings repetidos + gcd |
| anagrama, frecuencia, conteo | hash map |
| palindrome | two pointers |
| substring mas largo/corto | sliding window |
| agrupar palabras similares | clave normalizada + map |
| buscar patron exacto | KMP o busqueda directa |
