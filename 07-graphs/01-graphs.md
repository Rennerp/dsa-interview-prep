# Graphs

## Representations

```cpp
int V = 5;  // vertices 0..4

// Adjacency list (most common for sparse graphs)
vector<vector<int>> adj(V);
adj[0] = {1, 2};
adj[1] = {0, 3};

// Weighted adjacency list
vector<vector<pair<int,int>>> wadj(V);  // {neighbor, weight}
wadj[0].push_back({1, 5});

// Adjacency matrix (dense graphs, O(V²) space)
vector<vector<int>> matrix(V, vector<int>(V, 0));
matrix[0][1] = 1;

// Edge list
vector<tuple<int,int,int>> edges;  // {u, v, weight}
edges.push_back({0, 1, 5});
```

## BFS — Breadth-First Search

Explores level by level. Finds **shortest path** (unweighted).

```cpp
// Returns shortest distances from src
vector<int> bfs(vector<vector<int>>& adj, int src) {
    int V = adj.size();
    vector<int> dist(V, -1);
    queue<int> q;
    dist[src] = 0;
    q.push(src);

    while (!q.empty()) {
        int u = q.front(); q.pop();
        for (int v : adj[u]) {
            if (dist[v] == -1) {
                dist[v] = dist[u] + 1;
                q.push(v);
            }
        }
    }
    return dist;
}
```

## DFS — Depth-First Search

```cpp
// Recursive DFS
void dfs(vector<vector<int>>& adj, int u, vector<bool>& visited) {
    visited[u] = true;
    for (int v : adj[u]) {
        if (!visited[v]) dfs(adj, v, visited);
    }
}

// Iterative DFS
void dfsIter(vector<vector<int>>& adj, int src) {
    vector<bool> visited(adj.size(), false);
    stack<int> stk;
    stk.push(src);

    while (!stk.empty()) {
        int u = stk.top(); stk.pop();
        if (visited[u]) continue;
        visited[u] = true;
        for (int v : adj[u]) stk.push(v);
    }
}
```

## Topological Sort (DAG)

```cpp
// Kahn's Algorithm (BFS-based)
vector<int> topoSort(int V, vector<vector<int>>& adj) {
    vector<int> inDegree(V, 0);
    for (int u = 0; u < V; u++)
        for (int v : adj[u]) inDegree[v]++;

    queue<int> q;
    for (int i = 0; i < V; i++) if (inDegree[i] == 0) q.push(i);

    vector<int> order;
    while (!q.empty()) {
        int u = q.front(); q.pop();
        order.push_back(u);
        for (int v : adj[u]) if (--inDegree[v] == 0) q.push(v);
    }
    return order;  // size < V if cycle exists
}
```

## Dijkstra's — Shortest Path (non-negative weights)

```cpp
vector<int> dijkstra(int V, vector<vector<pair<int,int>>>& adj, int src) {
    vector<int> dist(V, INT_MAX);
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
    dist[src] = 0;
    pq.push({0, src});

    while (!pq.empty()) {
        auto [d, u] = pq.top(); pq.pop();
        if (d > dist[u]) continue;   // stale entry

        for (auto [v, w] : adj[u]) {
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }
    return dist;
}
```

## Union-Find (Disjoint Set Union)

```cpp
struct DSU {
    vector<int> parent, rank;

    DSU(int n) : parent(n), rank(n, 0) {
        iota(parent.begin(), parent.end(), 0);
    }

    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);  // path compression
        return parent[x];
    }

    bool unite(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false;  // already connected
        if (rank[px] < rank[py]) swap(px, py);
        parent[py] = px;
        if (rank[px] == rank[py]) rank[px]++;
        return true;
    }

    bool connected(int x, int y) { return find(x) == find(y); }
};
```

## Grid BFS/DFS

Many graph problems are given as 2D grids.

```cpp
// Number of Islands
int numIslands(vector<vector<char>>& grid) {
    int m = grid.size(), n = grid[0].size(), count = 0;
    vector<pair<int,int>> dirs = {{0,1},{0,-1},{1,0},{-1,0}};

    function<void(int,int)> dfs = [&](int r, int c) {
        if (r < 0 || r >= m || c < 0 || c >= n || grid[r][c] != '1') return;
        grid[r][c] = '0';   // mark visited
        for (auto [dr, dc] : dirs) dfs(r+dr, c+dc);
    };

    for (int r = 0; r < m; r++)
        for (int c = 0; c < n; c++)
            if (grid[r][c] == '1') { dfs(r, c); count++; }

    return count;
}
```

## Bellman-Ford — Handles Negative Weights

```cpp
vector<int> bellmanFord(int V, vector<tuple<int,int,int>>& edges, int src) {
    vector<int> dist(V, INT_MAX);
    dist[src] = 0;

    for (int i = 0; i < V - 1; i++) {
        for (auto [u, v, w] : edges) {
            if (dist[u] != INT_MAX && dist[u] + w < dist[v])
                dist[v] = dist[u] + w;
        }
    }
    // Check for negative cycles: run one more iteration
    for (auto [u, v, w] : edges)
        if (dist[u] != INT_MAX && dist[u] + w < dist[v])
            dist[v] = INT_MIN;  // negative cycle reachable

    return dist;
}
```
