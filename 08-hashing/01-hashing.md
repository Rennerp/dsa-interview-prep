# Hashing

Hashing te permite guardar informacion para consultarla rapido.

La idea principal:

```text
En vez de buscar muchas veces recorriendo todo,
guardo lo que ya vi en una estructura con busqueda rapida.
```

## Hash Set vs Hash Map

### Hash set

Usa un set cuando solo necesitas saber si algo existe.

```text
seen = empty set

for each value in nums:
    if value is in seen:
        return true

    add value to seen

return false
```

Ejemplos:

- detectar duplicados;
- saber si ya visitaste un nodo;
- verificar si un complemento existe.

### Hash map

Usa un map cuando necesitas asociar una clave con un valor.

```text
frequency = empty map

for each value in nums:
    frequency[value] = frequency[value] + 1
```

Ejemplos:

- contar frecuencias;
- guardar indice de un numero;
- agrupar palabras;
- contar prefijos.

## Complejidad

| Operacion | Promedio |
|---|---:|
| Insertar | O(1) |
| Buscar | O(1) |
| Borrar | O(1) |

En peor caso puede ser O(n), pero para entrevistas normalmente se usa O(1) promedio salvo que el problema diga otra cosa.

## Patron 1: Frequency Count

Sirve cuando el problema pregunta por repeticiones, anagramas o cantidades.

```text
count = empty map

for each item in collection:
    count[item] = count[item] + 1

return count
```

Ejemplo mental:

```text
["apple", "banana", "apple"]

count:
apple -> 2
banana -> 1
```

## Patron 2: Two Sum con complementos

Problema:

```text
Dado nums y target, encontrar dos indices i, j tal que nums[i] + nums[j] = target.
```

Fuerza bruta:

```text
probar todos los pares -> O(n^2)
```

Mejora con hash map:

```text
seen = empty map  // value -> index

for i from 0 to length(nums) - 1:
    current = nums[i]
    complement = target - current

    if complement is in seen:
        return [seen[complement], i]

    seen[current] = i
```

Idea clave:

- para cada numero, no buscas todos los demas;
- preguntas si ya viste el numero que falta.

Tiempo: O(n)

Espacio: O(n)

## Patron 3: Prefix Sum + Map

Sirve para contar subarrays con suma exacta.

Problema:

```text
Contar cuantos subarrays suman k.
```

Idea:

```text
current_sum - old_prefix = k
old_prefix = current_sum - k
```

Pseudocodigo:

```text
prefix_count = empty map
prefix_count[0] = 1

current_sum = 0
answer = 0

for each number in nums:
    current_sum = current_sum + number

    needed = current_sum - k
    answer = answer + prefix_count[needed]

    prefix_count[current_sum] = prefix_count[current_sum] + 1

return answer
```

Idea clave:

- guardas cuantas veces has visto cada suma acumulada;
- cuando aparece `current_sum - k`, encontraste subarrays que terminan aqui.

## Patron 4: Grouping

Sirve cuando varios elementos deben caer en el mismo grupo.

Ejemplo: agrupar anagramas.

```text
groups = empty map  // key -> list of words

for each word in words:
    key = sorted letters of word
    add word to groups[key]

return all groups
```

Idea clave:

- conviertes cada elemento en una clave normalizada;
- elementos con la misma clave pertenecen al mismo grupo.

## Patron 5: Visited

Sirve en grafos, arboles o busquedas para no procesar algo dos veces.

```text
visited = empty set

function explore(node):
    if node is in visited:
        return

    add node to visited

    for each neighbor of node:
        explore(neighbor)
```

Idea clave:

- evita ciclos infinitos;
- evita trabajo repetido.

## Como reconocer hashing

| Pista del problema | Usa |
|---|---|
| "duplicado" | set |
| "frecuencia", "cuantas veces" | map |
| "anagrama" | map o clave normalizada |
| "ya visto" | set |
| "complemento" | map |
| "subarray sum equals k" | prefix sum + map |
| "agrupar por propiedad" | map |

## Errores comunes

- Guardar el valor cuando necesitabas guardar el indice.
- Insertar antes de revisar y usar el mismo elemento dos veces.
- Olvidar inicializar `prefix_count[0] = 1`.
- Confundir set con map.
- No pensar en memoria: casi siempre pagas O(n) espacio.
