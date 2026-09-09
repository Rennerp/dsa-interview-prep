# Two Sum

## Problema

Dado un array `nums` y un `target`, devuelve dos indices cuyos valores sumen `target`.

```text
nums[i] + nums[j] = target
```

## Como reconocer el patron

Palabras importantes:

| Senal | Significado |
|---|---|
| two numbers | pares |
| add up to target | complemento |
| return indices | guardar valor -> indice |

Patron:

```text
hash map de complementos
```

## Fuerza bruta

```text
for i from 0 to n - 1:
    for j from i + 1 to n - 1:
        if nums[i] + nums[j] == target:
            return [i, j]
```

Tiempo: O(n^2)

## Idea optimizada

Para cada numero:

```text
complement = target - num
```

Si ya viste el complemento, encontraste la respuesta.

Pseudocodigo:

```text
seen = empty map  // value -> index

for i from 0 to length(nums) - 1:
    num = nums[i]
    complement = target - num

    if complement exists in seen:
        return [seen[complement], i]

    seen[num] = i
```

## Por que revisar antes de insertar

Si insertas primero, podrias usar el mismo elemento dos veces.

Ejemplo:

```text
nums = [3]
target = 6
```

No puedes usar el unico `3` como ambos indices.

## Complejidad

```text
Tiempo: O(n)
Espacio: O(n)
```

## Error comun

Usar set cuando necesitas indices. Para devolver indices, necesitas map.
