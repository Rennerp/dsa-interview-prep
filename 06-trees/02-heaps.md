# Heaps

Un heap es una estructura que permite obtener rapido el minimo o maximo.

## Tipos

| Tipo | Te da rapido |
|---|---|
| Min-heap | elemento mas pequeno |
| Max-heap | elemento mas grande |

Operaciones comunes:

```text
push(value)      -> O(log n)
peek()           -> O(1)
pop()            -> O(log n)
```

## Top K

Para encontrar los `k` elementos mas grandes, puedes mantener un min-heap de tamano `k`.

```text
heap = empty min_heap

for each value in nums:
    push value into heap

    if heap size > k:
        pop smallest

return values in heap
```

Idea: si el heap tiene mas de `k`, eliminas el peor candidato.

## Merge K Sorted Lists

```text
heap = empty min_heap

for each list:
    push first element with list id

while heap is not empty:
    value, list_id = pop minimum
    append value to result

    if that list has next element:
        push next element
```

## Median From Stream

Usa dos heaps:

- max-heap para la mitad pequena;
- min-heap para la mitad grande.

```text
add number to one heap
rebalance so sizes differ by at most 1

if both heaps have same size:
    median = average of both tops
else:
    median = top of bigger heap
```

## Como reconocer heap

| Pista | Usa |
|---|---|
| top K | heap |
| kth largest/smallest | heap |
| siempre sacar minimo/maximo | heap |
| combinar listas ordenadas | heap |
| stream con prioridad | heap |
