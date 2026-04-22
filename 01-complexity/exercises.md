# Complexity — Exercises

For each code snippet, determine the **time** and **space** complexity.

---

## Exercise 1 [Easy]

```cpp
void mystery(int n) {
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            for (int k = 0; k < n; k++)
                std::cout << i + j + k;
}
```

<details>
<summary>Answer</summary>

Time: O(n³) — three nested loops each running n times.  
Space: O(1) — no extra memory.

</details>

---

## Exercise 2 [Easy]

```cpp
void mystery(vector<int>& a) {
    int n = a.size();
    for (int i = 0; i < n; i++)
        for (int j = i; j < n; j++)
            process(a[i], a[j]);
}
```

<details>
<summary>Answer</summary>

Time: O(n²) — inner loop runs n + (n-1) + ... + 1 = n(n+1)/2 times → O(n²).  
Space: O(1).

</details>

---

## Exercise 3 [Easy]

```cpp
int mystery(int n) {
    if (n <= 1) return n;
    return mystery(n/2) + mystery(n/2);
}
```

<details>
<summary>Answer</summary>

Recurrence: T(n) = 2T(n/2) + O(1) → O(n) by Master Theorem.  
Space: O(log n) call stack.

</details>

---

## Exercise 4 [Medium]

```cpp
void mystery(int n) {
    for (int i = 0; i < n; i++) {
        for (int j = 1; j < n; j *= 2) {
            std::cout << i + j;
        }
    }
}
```

<details>
<summary>Answer</summary>

Outer loop: O(n). Inner loop: O(log n) — j doubles each time.  
Total: O(n log n).  
Space: O(1).

</details>

---

## Exercise 5 [Medium]

```cpp
vector<vector<int>> mystery(int n) {
    vector<vector<int>> result;
    for (int i = 0; i < n; i++) {
        vector<int> row(i + 1, 0);
        result.push_back(row);
    }
    return result;
}
```

<details>
<summary>Answer</summary>

Time: O(n²) — builds rows of size 1, 2, ..., n.  
Space: O(n²) — total elements = 1 + 2 + ... + n = n(n+1)/2.

</details>

---

## Exercise 6 [Medium]

Analyze the space complexity of this recursive function:

```cpp
vector<vector<int>> subsets(vector<int>& nums) {
    if (nums.empty()) return {{}};
    int last = nums.back();
    nums.pop_back();
    auto prev = subsets(nums);
    int sz = prev.size();
    for (int i = 0; i < sz; i++) {
        prev.push_back(prev[i]);
        prev.back().push_back(last);
    }
    return prev;
}
```

<details>
<summary>Answer</summary>

Time: O(n × 2ⁿ) — 2ⁿ subsets, each up to size n.  
Space: O(n × 2ⁿ) for the output + O(n) call stack.

</details>

---

## Exercise 7 [Hard]

What is the time complexity of this BFS?

```cpp
void bfs(unordered_map<int, vector<int>>& graph, int start) {
    unordered_set<int> visited;
    queue<int> q;
    q.push(start);
    visited.insert(start);
    while (!q.empty()) {
        int node = q.front(); q.pop();
        for (int neighbor : graph[node]) {
            if (!visited.count(neighbor)) {
                visited.insert(neighbor);
                q.push(neighbor);
            }
        }
    }
}
```

<details>
<summary>Answer</summary>

Time: O(V + E) — each vertex and edge is visited once.  
Space: O(V) — visited set and queue hold at most V nodes.

</details>

---

## Exercise 8 [Hard]

Given three separate algorithm choices for a problem of size n = 1,000,000, rank them fastest to slowest:

- Algorithm A: O(n log n), runs 5 operations per step
- Algorithm B: O(n), runs 100 operations per step
- Algorithm C: O(n²), runs 1 operation per step

<details>
<summary>Answer</summary>

At n = 1,000,000:
- B: 100 × 10⁶ = 10⁸ ops
- A: 5 × 10⁶ × 20 = 10⁸ ops (similar to B at this scale)
- C: 1 × 10¹² ops — astronomically slower

Fastest to slowest: **B ≈ A >> C**  
Note: at smaller n, A's constant factor matters more. Big-O is asymptotic.

</details>
