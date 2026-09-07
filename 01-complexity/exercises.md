# Complexity - Exercises

Para cada ejercicio, determina:

- complejidad de tiempo;
- complejidad de espacio;
- una frase corta explicando por que.

No necesitas ningun lenguaje de programacion para resolverlos. Lee el pseudocodigo y cuenta como crece el trabajo.

---

## Exercise 1 [Easy]

```text
repeat n times:
    repeat n times:
        repeat n times:
            do constant work
```

<details>
<summary>Answer</summary>

Time: O(n^3), porque hay tres loops anidados y cada uno corre `n` veces.

Space: O(1), porque no se crea memoria que crezca con `n`.

</details>

---

## Exercise 2 [Easy]

```text
for i from 0 to n - 1:
    for j from i to n - 1:
        process pair (i, j)
```

<details>
<summary>Answer</summary>

Time: O(n^2). El loop interno corre `n + (n - 1) + ... + 1` veces, que se simplifica a O(n^2).

Space: O(1).

</details>

---

## Exercise 3 [Easy]

```text
function mystery(n):
    if n <= 1:
        return n

    return mystery(n / 2) + mystery(n / 2)
```

<details>
<summary>Answer</summary>

Time: O(n). Hay dos llamadas con mitad del input: `T(n) = 2T(n/2) + O(1)`.

Space: O(log n), porque la profundidad de recursion baja dividiendo entre 2.

</details>

---

## Exercise 4 [Medium]

```text
repeat n times:
    value = 1

    while value < n:
        do constant work
        value = value * 2
```

<details>
<summary>Answer</summary>

Time: O(n log n). El loop externo corre `n` veces. El while interno duplica `value`, entonces corre O(log n).

Space: O(1).

</details>

---

## Exercise 5 [Medium]

```text
result = empty list

for i from 1 to n:
    row = list with i elements
    append row to result

return result
```

<details>
<summary>Answer</summary>

Time: O(n^2), porque crea filas de tamano `1 + 2 + ... + n`.

Space: O(n^2), porque guarda todas esas filas.

</details>

---

## Exercise 6 [Medium]

Analiza esta funcion que genera todos los subconjuntos:

```text
function subsets(index):
    if index == n:
        save current subset
        return

    subsets(index + 1) with current element skipped
    subsets(index + 1) with current element included
```

<details>
<summary>Answer</summary>

Time: O(n * 2^n), porque hay `2^n` subconjuntos y copiar/guardar cada uno puede costar hasta O(n).

Space: O(n * 2^n) si cuentas la salida completa. El call stack extra es O(n).

</details>

---

## Exercise 7 [Hard]

Analiza este BFS sobre un grafo:

```text
visited = empty set
queue = empty queue

add start to queue
add start to visited

while queue is not empty:
    node = remove front of queue

    for each neighbor of node:
        if neighbor is not in visited:
            add neighbor to visited
            add neighbor to queue
```

Usa:

- `V` = numero de vertices;
- `E` = numero de aristas.

<details>
<summary>Answer</summary>

Time: O(V + E), porque cada vertice se visita una vez y cada arista se revisa una vez.

Space: O(V), porque `visited` y `queue` pueden guardar vertices.

</details>

---

## Exercise 8 [Hard]

Para un problema con `n = 1,000,000`, ordena estos algoritmos de mas rapido a mas lento:

- Algorithm A: O(n log n), hace 5 operaciones por paso
- Algorithm B: O(n), hace 100 operaciones por paso
- Algorithm C: O(n^2), hace 1 operacion por paso

<details>
<summary>Answer</summary>

Con `n = 1,000,000`:

- B: `100 * 1,000,000 = 100,000,000`
- A: `5 * 1,000,000 * log2(1,000,000)`, aproximadamente `100,000,000`
- C: `1,000,000 * 1,000,000 = 1,000,000,000,000`

Orden: **B aproximadamente A, y ambos son muchisimo mejores que C**.

Nota: Big-O describe crecimiento. Las constantes pueden importar en inputs pequenos.

</details>
