# Sorting Algorithms

Ordenar cuesta, pero muchas veces simplifica el problema.

## Complejidad comun

| Algoritmo | Tiempo | Espacio | Uso |
|---|---:|---:|---|
| Bubble/Selection | O(n^2) | O(1) | aprender, casi nunca en entrevistas |
| Insertion sort | O(n^2) | O(1) | arrays pequenos o casi ordenados |
| Merge sort | O(n log n) | O(n) | ordenamiento estable |
| Quick sort | O(n log n) promedio | O(log n) | general purpose |
| Counting sort | O(n + k) | O(k) | enteros en rango pequeno |

## Merge Sort

Divide y combina.

```text
function mergeSort(array):
    if length(array) <= 1:
        return array

    left = mergeSort(first half)
    right = mergeSort(second half)

    return merge(left, right)
```

Merge:

```text
while both halves have elements:
    take smaller front element

append remaining elements
```

## Quick Sort

Escoge un pivot y separa menores/mayores.

```text
function quickSort(array):
    if length(array) <= 1:
        return array

    pivot = choose element
    less = elements < pivot
    equal = elements == pivot
    greater = elements > pivot

    return quickSort(less) + equal + quickSort(greater)
```

## Counting Sort

Sirve cuando los valores son enteros en un rango pequeno.

```text
count = array of zeros with size max_value + 1

for each value in nums:
    count[value] = count[value] + 1

result = empty list

for value from 0 to max_value:
    repeat count[value] times:
        append value to result
```

## Cuando ordenar ayuda

| Pista | Por que ordenar ayuda |
|---|---|
| pares/triples | permite two pointers |
| intervalos | permite procesar por inicio/fin |
| duplicados | quedan juntos |
| kth element | permite seleccionar por posicion |
| comparar strings/numeros | normaliza el orden |

## Tradeoff

Ordenar normalmente cuesta O(n log n). Vale la pena si despues puedes evitar una busqueda O(n^2).
