# Graphs

Un grafo modela relaciones.

```text
vertex = elemento
edge = conexion entre elementos
```

## Representaciones

### Adjacency List

```text
graph[node] = list of neighbors
```

Es la representacion mas comun.

### Edge List

```text
edges = [(from, to), ...]
```

Util para Union-Find, Kruskal y algunos problemas de pesos.

### Matrix

```text
matrix[i][j] = true if i connects to j
```

Usa mas memoria: O(V^2).

## BFS

Breadth-first search explora por niveles.

```text
queue = [start]
visited = set with start

while queue is not empty:
    node = dequeue

    for each neighbor in graph[node]:
        if neighbor is not visited:
            add neighbor to visited
            enqueue neighbor
```

Usalo para:

- shortest path sin pesos;
- niveles;
- grids con distancia minima.

## DFS

Depth-first search explora hasta el fondo antes de volver.

```text
function dfs(node):
    if node is visited:
        return

    add node to visited

    for each neighbor in graph[node]:
        dfs(neighbor)
```

Usalo para:

- componentes conectados;
- detectar ciclos;
- explorar islas;
- backtracking sobre grafos.

## Topological Sort

Sirve para dependencias en grafos dirigidos sin ciclos.

Ejemplo: cursos con prerequisitos.

```text
in_degree = count incoming edges for each node
queue = all nodes with in_degree 0
order = empty list

while queue is not empty:
    node = dequeue
    add node to order

    for each neighbor:
        in_degree[neighbor] = in_degree[neighbor] - 1
        if in_degree[neighbor] == 0:
            enqueue neighbor

if length(order) == number of nodes:
    return order
else:
    cycle exists
```

## Union-Find

Sirve para mantener grupos conectados.

```text
parent[x] = x for every x

function find(x):
    if parent[x] != x:
        parent[x] = find(parent[x])
    return parent[x]

function union(a, b):
    root_a = find(a)
    root_b = find(b)

    if root_a != root_b:
        connect one root to the other
```

## Dijkstra

Sirve para shortest path con pesos no negativos.

```text
distance[start] = 0
heap = [(0, start)]

while heap is not empty:
    current_distance, node = pop minimum

    if current_distance is outdated:
        continue

    for each neighbor with weight:
        new_distance = current_distance + weight
        if new_distance < distance[neighbor]:
            distance[neighbor] = new_distance
            push (new_distance, neighbor)
```

## Como escoger

| Pista | Patron |
|---|---|
| distancia minima sin pesos | BFS |
| explorar todo un componente | DFS |
| prerequisitos/dependencias | topological sort |
| conectar grupos | Union-Find |
| shortest path con pesos no negativos | Dijkstra |
| grid de islas/caminos | BFS o DFS |
