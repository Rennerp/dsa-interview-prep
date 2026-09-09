# Pattern Decision Tree

Usa este archivo antes de escribir codigo.

La pregunta no es "que algoritmo me se". La pregunta es:

```text
Que forma tiene el problema?
```

## Paso 1: Que pide devolver

| Devuelve | Empieza pensando en |
|---|---|
| nuevo array/string | construir resultado |
| true/false | existencia, validacion, candidatos o visited |
| numero max/min | estado, greedy, DP o binary search |
| indices | hash map, two pointers o busqueda |
| lista de todas las respuestas | backtracking o BFS |
| orden valido | topological sort |
| distancia minima | BFS o Dijkstra |

## Paso 2: Que palabras aparecen

| Palabra/senal | Patron probable |
|---|---|
| merge, append, alternate, replace | simulacion |
| count, frequency, anagram | hashing |
| already seen, duplicate, exists | set/map |
| sorted array | binary search o two pointers |
| pair, triplet sum | hash map o sort + two pointers |
| subarray/substring contiguous | sliding window, prefix sums o Kadane |
| range sum | prefix sums |
| next greater/smaller | monotonic stack |
| top k, kth largest | heap |
| level order, shortest path unweighted | BFS |
| connected, island, component | DFS/BFS/Union-Find |
| prerequisites, dependencies | topological sort |
| prefix, autocomplete | trie |
| all subsets/permutations | backtracking |
| min/max ways with repeated subproblems | DP |
| minimum possible max / maximum possible min | binary search on answer |

## Paso 3: Que operacion se repite

| Operacion repetida | Herramienta |
|---|---|
| buscar si existe un valor | hash set |
| buscar valor -> indice | hash map |
| contar apariciones | hash map |
| mantener una ventana valida | sliding window |
| sumar rangos | prefix sums |
| sacar minimo/maximo repetidamente | heap |
| visitar vecinos | BFS/DFS |
| saber si dos nodos estan conectados | Union-Find |
| recalcular estados | DP |

## Paso 4: Puedes resolver con fuerza bruta?

Escribe la fuerza bruta aunque sea mala.

Ejemplos:

```text
probar todos los pares -> O(n^2)
probar todos los subarrays -> O(n^2) o O(n^3)
probar todas las combinaciones -> O(2^n)
buscar en cada paso recorriendo todo -> O(n^2)
```

Luego pregunta:

```text
Que parte repito demasiado?
```

## Paso 5: Limites que descartan ideas

| Situacion | Cuidado |
|---|---|
| El array no esta ordenado | two pointers desde extremos probablemente no aplica |
| No puedes cambiar orden original | no ordenes sin pensar |
| Indices deben cumplir i < j < k | recorre de izquierda a derecha |
| Hay negativos | sliding window de suma puede no aplicar |
| Necesitas todos los resultados | greedy probablemente no basta |
| Hay pesos negativos | Dijkstra no aplica |
| Input pequeno | fuerza bruta puede ser aceptable |

## Paso 6: Frase final antes de codigo

Antes de programar, escribe:

```text
Voy a usar ____ porque el problema pide ____ y la operacion repetida es ____.
```

Ejemplo:

```text
Voy a usar estado/candidatos porque el problema pide saber si existe una tripleta creciente y necesito recordar los mejores candidatos mientras avanzo.
```
