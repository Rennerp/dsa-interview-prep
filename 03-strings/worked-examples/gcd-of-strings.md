# 1071 - Greatest Common Divisor of Strings

## Problema

Un string `t` divide a un string `s` si puedes formar `s` repitiendo `t`.

Ejemplo:

```text
t = "ABC"
s = "ABCABC"

s = "ABC" + "ABC"
```

Entonces `"ABC"` divide `"ABCABC"`.

Debes devolver el string mas grande `x` que divide tanto `str1` como `str2`.

## Como reconocer el patron

Palabras importantes:

| Palabra | Que significa |
|---|---|
| divides | repetir una pieza para formar el string |
| concatenated with itself | patron repetido |
| largest string x | buscar el candidato mas largo |
| both str1 and str2 | debe funcionar para ambos |

Patron:

```text
strings repetidos + candidato prefijo
```

La version optimizada usa:

```text
gcd de longitudes
```

## Primero: solucion facil de entender

Antes de pensar en matematica, piensa asi:

```text
La respuesta tiene que ser un prefijo.
Voy a probar prefijos desde el mas largo hasta el mas corto.
El primero que divida ambos strings es la respuesta.
```

Pseudocodigo:

```text
max_len = min(length(str1), length(str2))

for size from max_len down to 1:
    candidate = first size characters of str1

    if divides(candidate, str1) and divides(candidate, str2):
        return candidate

return ""
```

Helper:

```text
function divides(candidate, text):
    if length(text) is not divisible by length(candidate):
        return false

    built = empty string

    repeat length(text) / length(candidate) times:
        built = built + candidate

    return built == text
```

Esta solucion es suficiente para entender el problema.

## Segundo: idea optimizada

Si `str1` y `str2` estan hechos del mismo bloque base, entonces el orden de concatenarlos no importa.

Ejemplo:

```text
str1 = "ABCABC"
str2 = "ABC"

str1 + str2 = "ABCABCABC"
str2 + str1 = "ABCABCABC"
```

Son iguales, entonces existe un divisor comun.

Contraejemplo:

```text
str1 = "LEET"
str2 = "CODE"

str1 + str2 = "LEETCODE"
str2 + str1 = "CODELEET"
```

No son iguales, entonces no hay divisor comun.

## Por que entra `gcd`

Si la respuesta divide ambos strings, su longitud debe dividir ambas longitudes.

Ejemplo:

```text
str1 = "ABABAB" length 6
str2 = "ABAB"   length 4
```

Las longitudes que dividen a 6 son:

```text
1, 2, 3, 6
```

Las longitudes que dividen a 4 son:

```text
1, 2, 4
```

La mayor longitud comun es:

```text
gcd(6, 4) = 2
```

Entonces la respuesta, si existe, tiene largo `2`:

```text
first 2 chars of str1 = "AB"
```

## Solucion optimizada

```text
if str1 + str2 != str2 + str1:
    return ""

size = gcd(length(str1), length(str2))
return first size characters of str1
```

## Walkthrough

```text
str1 = "ABABAB"
str2 = "ABAB"

str1 + str2 = "ABABABABAB"
str2 + str1 = "ABABABABAB"

Son iguales, entonces comparten patron base.

gcd(6, 4) = 2
answer = first 2 chars of str1 = "AB"
```

## Complejidad

Sea:

- `n = length(str1)`;
- `m = length(str2)`.

```text
Tiempo: O(n + m)
Espacio: O(n + m)
```

El espacio O(n + m) viene de crear `str1 + str2` y `str2 + str1`. Algunos lenguajes pueden optimizar partes, pero para aprender es razonable contarlo asi.

## Errores comunes

- Pensar que basta con que ambos empiecen igual.
- Devolver el prefijo de largo `gcd` sin revisar `str1 + str2 == str2 + str1`.
- Confundir gcd de strings con gcd numerico: el gcd numerico se aplica a las longitudes.
- Probar substrings que no son prefijos. Si un string divide a otro, necesariamente es prefijo.
