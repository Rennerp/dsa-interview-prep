# Strings — Exercises

## Beginner 1: Merge Strings Alternately [Easy]

Worked example: [1768 - Merge Strings Alternately](./worked-examples/merge-strings-alternately.md)

Dado `word1` y `word2`, crea un string nuevo alternando letras:

```text
una letra de word1
una letra de word2
una letra de word1
una letra de word2
...
```

Si un string es mas largo, agrega las letras que sobren al final.

```text
word1 = "abc", word2 = "pqr" -> "apbqcr"
word1 = "ab", word2 = "pqrs" -> "apbqrs"
word1 = "abcd", word2 = "pq" -> "apbqcd"
```

### Como pensarlo

Este problema no pide un algoritmo avanzado. Pide simular una regla.

Necesitas:

- un indice para `word1`;
- un indice para `word2`;
- un `result` donde vas agregando letras;
- revisar limites antes de leer cada letra.

<details>
<summary>Hint 1</summary>

Usa dos indices: `i` para `word1` y `j` para `word2`.

</details>

<details>
<summary>Hint 2</summary>

Usa un loop que continue mientras alguno de los dos strings todavia tenga letras.

</details>

<details>
<summary>Pseudocode</summary>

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

</details>

<details>
<summary>Walkthrough</summary>

```text
word1 = "ab"
word2 = "pqrs"

start:
i = 0, j = 0, result = ""

take word1[0] = "a" -> result = "a"
take word2[0] = "p" -> result = "ap"

take word1[1] = "b" -> result = "apb"
take word2[1] = "q" -> result = "apbq"

word1 ended
take word2[2] = "r" -> result = "apbqr"
take word2[3] = "s" -> result = "apbqrs"
```

</details>

---

## Beginner 2: Defanging an IP Address [Easy]

Dado un string con una direccion IP, reemplaza cada `"."` por `"[.]"`.

```text
address = "1.1.1.1"
answer = "1[.]1[.]1[.]1"
```

### Como pensarlo

Este problema es de construir resultado caracter por caracter.

```text
result = empty string

for each char in address:
    if char == ".":
        append "[.]" to result
    else:
        append char to result

return result
```

Patron: recorrer + reemplazar + construir resultado.

---

## Beginner 3: Goal Parser Interpretation [Easy]

Dado un string `command`, interpreta:

```text
"G" -> "G"
"()" -> "o"
"(al)" -> "al"
```

Ejemplo:

```text
command = "G()(al)"
answer = "Goal"
```

Pseudocodigo:

```text
i = 0
result = empty string

while i < length(command):
    if command[i] == "G":
        append "G"
        i = i + 1
    else if command starting at i is "()":
        append "o"
        i = i + 2
    else:
        append "al"
        i = i + 4

return result
```

Patron: recorrer con indice + reconocer tokens.

---

## Beginner 4: Shuffle String [Easy]

Dado un string `s` y un array `indices`, reconstruye el string poniendo cada caracter en su posicion final.

```text
s = "codeleet"
indices = [4,5,6,7,0,2,1,3]
answer = "leetcode"
```

Pseudocodigo:

```text
result = string/list with same length as s

for i from 0 to length(s) - 1:
    final_position = indices[i]
    result[final_position] = s[i]

return result as string
```

Patron: recorrer por indice + colocar en posicion.

---

## Beginner 5: Greatest Common Divisor of Strings [Easy]

Worked example: [1071 - Greatest Common Divisor of Strings](./worked-examples/gcd-of-strings.md)

Dado `str1` y `str2`, devuelve el string mas grande que puede repetirse para formar ambos.

```text
str1 = "ABCABC", str2 = "ABC" -> "ABC"
str1 = "ABABAB", str2 = "ABAB" -> "AB"
str1 = "LEET", str2 = "CODE" -> ""
str1 = "AAAAAB", str2 = "AAA" -> ""
```

### Como pensarlo

La respuesta debe ser:

- un prefijo;
- repetible hasta formar `str1`;
- repetible hasta formar `str2`;
- lo mas larga posible.

<details>
<summary>Hint 1</summary>

Prueba prefijos de `str1` desde el mas largo posible hasta el mas corto.

</details>

<details>
<summary>Hint 2</summary>

Un candidato solo puede servir si su longitud divide las longitudes de ambos strings.

</details>

<details>
<summary>Optimized idea</summary>

Si existe un divisor comun, entonces:

```text
str1 + str2 == str2 + str1
```

Si eso se cumple, la respuesta tiene longitud:

```text
gcd(length(str1), length(str2))
```

</details>

---

## Exercise 1: Valid Anagram [Easy]

Given two strings, return `true` if one is an anagram of the other.

`"anagram", "nagaram"` → `true`  
`"rat", "car"` → `false`

---

## Exercise 2: Valid Palindrome [Easy]

A phrase is a palindrome if, after converting all uppercase letters to lowercase and removing all non-alphanumeric characters, it reads the same forward and backward.

`"A man, a plan, a canal: Panama"` → `true`

---

## Exercise 3: Reverse Words in a String [Medium]

Given a string, reverse the order of words. Remove extra spaces.

`"  the sky   is blue  "` → `"blue is sky the"`

---

## Exercise 4: Longest Substring Without Repeating Characters [Medium]

`"abcabcbb"` → `3` (substring "abc")  
`"pwwkew"` → `3` (substring "wke")

---

## Exercise 5: Group Anagrams [Medium]

Given a list of strings, group the anagrams together.

`["eat","tea","tan","ate","nat","bat"]`  
→ `[["bat"],["nat","tan"],["ate","eat","tea"]]`

<details>
<summary>Hint</summary>

Sort each string as a key for the hash map. Anagrams have the same sorted form.

</details>

---

## Exercise 6: Longest Palindromic Substring [Medium]

`"babad"` → `"bab"` or `"aba"`  
`"cbbd"` → `"bb"`

<details>
<summary>Hint</summary>

Expand Around Center: for each index (and between each pair), expand outward while characters match. O(n²) time, O(1) space.

</details>

---

## Exercise 7: Encode and Decode Strings [Medium]

Design an algorithm to encode a list of strings to a single string, and decode it back.

```
encode(["hello","world"]) → some encoded string
decode(encoded) → ["hello","world"]
```

Must handle strings with any characters including delimiters.

<details>
<summary>Hint</summary>

Prefix each string with its length + a delimiter: `"5#hello5#world"`.

</details>

---

## Exercise 8: Find All Anagrams in a String [Medium]

Find all start indices of anagram substrings of pattern `p` in string `s`.

`s = "cbaebabacd", p = "abc"` → `[0, 6]`

<details>
<summary>Hint</summary>

Sliding window of size p.length() with character frequency comparison.

</details>

---

## Exercise 9: Minimum Window Substring [Hard]

Find the minimum window in `s` that contains all characters of `t`.

`s = "ADOBECODEBANC", t = "ABC"` → `"BANC"`

---

## Exercise 10: Longest Repeating Character Replacement [Medium]

You can replace at most k characters. Find the longest substring with all same characters after replacements.

`s = "AABABBA", k = 1` → `4`

<details>
<summary>Hint</summary>

Sliding window. The window is valid if `(windowLength - maxCharFreq) <= k`.

</details>

---

## Exercise 11: String to Integer (atoi) [Medium]

Implement `atoi`. Handle leading spaces, +/- signs, non-digit characters, and overflow.

`"   -42"` → `-42`  
`"4193 with words"` → `4193`

---

## Exercise 12: Interleaving String [Hard]

Given `s1`, `s2`, `s3`, check if `s3` is formed by an interleaving of `s1` and `s2`.

`s1 = "aabcc", s2 = "dbbca", s3 = "aadbbcbcac"` → `true`

<details>
<summary>Hint</summary>

2D DP: `dp[i][j]` = can we form `s3[0..i+j-1]` using `s1[0..i-1]` and `s2[0..j-1]`.

</details>
