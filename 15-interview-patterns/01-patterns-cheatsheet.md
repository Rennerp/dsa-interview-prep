# Interview Patterns Cheatsheet

Usa esta tabla como referencia rapida despues de leer el [Pattern Decision Tree](./pattern-decision-tree.md).

## Pattern Recognition Guide

Cuando veas un problema, intenta identificar la forma antes de escribir codigo.

---

### Array / String Patterns

| Senal | Patron | Ejemplos |
|---|---|---|
| construir resultado paso a paso | simulacion | Merge Strings Alternately |
| mantener mejor posibilidad | estado/candidatos | Increasing Triplet |
| pair/triplet sum | two pointers o hash map | Two Sum, 3Sum |
| subarray/substring con condicion | sliding window | Longest Substring |
| range sum | prefix sums | Subarray Sum = K |
| subarray max/min contiguo | Kadane / DP | Maximum Subarray |
| array contiene 1..n | cyclic sort / index-as-hash | Missing Number |
| sorted array, find target | binary search | Search Rotated Array |
| next greater/smaller | monotonic stack | Daily Temperatures |
| frequency count | hash map | Group Anagrams |

---

### Linked List Patterns

| Senal | Patron | Ejemplos |
|---|---|---|
| detectar ciclo | fast/slow pointers | Linked List Cycle |
| encontrar middle | fast/slow pointers | Middle of List |
| invertir sublista | pointer manipulation | Reverse k-Group |
| merge sorted lists | dummy head | Merge Two Sorted Lists |
| k desde final | gap pointers | Remove Nth from End |

---

### Tree Patterns

| Senal | Patron | Ejemplos |
|---|---|---|
| level by level | BFS | Level Order Traversal |
| path sum | DFS | Path Sum |
| validate BST | DFS con limites | Validate BST |
| lowest common ancestor | postorder DFS | LCA |
| serialize/deserialize | BFS o preorder | Serialize Tree |
| kth smallest in BST | inorder | Kth Smallest |

---

### Graph Patterns

| Senal | Patron | Ejemplos |
|---|---|---|
| shortest path sin pesos | BFS | Word Ladder, Rotting Oranges |
| shortest path con pesos no negativos | Dijkstra | Network Delay |
| connectivity/components | DFS/BFS | Number of Islands |
| schedule/order tasks | topological sort | Course Schedule |
| connected components/union | Union-Find | Redundant Connection |
| grid traversal | BFS/DFS 4 direcciones | Pacific Atlantic |

---

### DP Patterns

| Senal | Patron | Tipo |
|---|---|---|
| climb stairs | Fibonacci-style | 1D DP |
| max profit non-adjacent | House Robber | 1D DP |
| minimum cost path in grid | Grid DP | 2D DP |
| longest common/increasing subsequence | LCS/LIS | 2D/1D DP |
| make target from elements | subset sum / knapsack | DP |
| minimum coins/operations | unbounded knapsack | DP |
| counting paths/ways | combinatorial DP | DP |
| partition optimal parts | interval DP | DP |

---

### Other Patterns

| Senal | Patron | Ejemplo |
|---|---|---|
| kth largest/smallest | heap de tamano k | Kth Largest |
| median of stream | two heaps | Find Median from Stream |
| top K frequent | heap + hash | Top K Frequent |
| prefix search/autocomplete | trie | Word Search II |
| generate all subsets/permutations | backtracking | Subsets |
| minimize max / maximize min | binary search on answer | Koko Bananas |
| interval problems | sort + greedy | Merge Intervals |

---

## Time Complexity Quick Reference

| Complejidad | Pistas |
|---|---|
| O(1) | formula, lookup |
| O(log n) | binary search, heap operation |
| O(n) | single pass, sliding window, BFS/DFS |
| O(n log n) | sort, merge sort, heap-based |
| O(n^2) | two nested loops, simple DP |
| O(n^3) | triple nested, interval DP |
| O(2^n) | all subsets, backtracking |
| O(n!) | all permutations |

---

## Space Optimization Tips

| Situacion | Optimizacion |
|---|---|
| 2D DP donde solo importa fila previa | usar rolling array |
| guardar todos los subsets | generar bajo demanda si se puede |
| visited en grid | modificar input si esta permitido |
| DFS recursivo profundo | usar stack explicito |
| prefix sums | calcular on the fly si solo necesitas una pasada |
