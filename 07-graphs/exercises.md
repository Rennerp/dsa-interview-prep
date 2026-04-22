# Graphs — Exercises

## Exercise 1: Number of Islands [Medium]

Given a 2D grid of `'1'` (land) and `'0'` (water), count the number of islands.

```
11110      4 islands → 1
11010
11000
00000
```

---

## Exercise 2: Clone Graph [Medium]

Deep copy a connected undirected graph. Each node has a value and a list of neighbors.

<details>
<summary>Hint</summary>

BFS/DFS + hash map from original node → cloned node.

</details>

---

## Exercise 3: Course Schedule [Medium]

There are n courses with prerequisites. Can you finish all courses? (Cycle detection in a directed graph)

`numCourses=2, prerequisites=[[1,0]]` → `true`  
`numCourses=2, prerequisites=[[1,0],[0,1]]` → `false`

<details>
<summary>Hint</summary>

Topological sort (Kahn's). If all nodes appear in the order, no cycle.

</details>

---

## Exercise 4: Number of Connected Components [Medium]

Given n nodes (0..n-1) and a list of edges, count connected components.

<details>
<summary>Hint</summary>

Union-Find or DFS. Increment count when you visit an unvisited node.

</details>

---

## Exercise 5: Rotting Oranges [Medium]

Grid has `0` (empty), `1` (fresh), `2` (rotten). Each minute, fresh oranges adjacent to rotten ones become rotten. Return minutes until no fresh remain, or -1.

<details>
<summary>Hint</summary>

Multi-source BFS starting from all rotten oranges simultaneously.

</details>

---

## Exercise 6: Pacific Atlantic Water Flow [Medium]

Given heights, water can flow to adjacent cells with equal or lower height. Find cells where water can reach both the Pacific and Atlantic oceans.

<details>
<summary>Hint</summary>

Reverse BFS/DFS from each ocean's border (going uphill). Find intersection.

</details>

---

## Exercise 7: Alien Dictionary [Hard]

Given a sorted list of words in an alien language, determine the order of characters.

`["wrt","wrf","er","ett","rftt"]` → `"wertf"`

<details>
<summary>Hint</summary>

Build a directed graph from ordering constraints between adjacent words. Topological sort.

</details>

---

## Exercise 8: Network Delay Time [Medium]

There are n nodes, edges with weights. Find minimum time for a signal from `k` to reach all nodes. Return -1 if impossible.

→ Dijkstra's from source `k`.

---

## Exercise 9: Minimum Spanning Tree [Medium]

Given a weighted undirected graph, find the minimum spanning tree weight.

<details>
<summary>Hint</summary>

Kruskal's: sort edges by weight, add edge if it doesn't form a cycle (Union-Find).  
Prim's: greedy min-heap from any node.

</details>

---

## Exercise 10: Word Ladder [Hard]

Transform `beginWord` to `endWord` by changing one letter at a time (each intermediate must be in the word list). Return the length of the shortest path.

`beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log","cog"]` → `5`

<details>
<summary>Hint</summary>

BFS where each state is a word. For each word, try all single-character mutations.  
Use bidirectional BFS for better performance.

</details>

---

## Exercise 11: Cheapest Flights Within K Stops [Medium]

Find the cheapest flight from src to dst with at most k stops.

<details>
<summary>Hint</summary>

Modified Dijkstra or Bellman-Ford for k iterations.

</details>

---

## Exercise 12: Critical Connections in a Network [Hard]

Find all edges whose removal increases the number of connected components (bridges).

<details>
<summary>Hint</summary>

Tarjan's bridge-finding algorithm. Track discovery times and low values.

</details>
