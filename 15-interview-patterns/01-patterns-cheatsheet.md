# Interview Patterns Cheatsheet

## Pattern Recognition Guide

When you see a problem, use this table to identify the right approach before coding.

---

### Array / String Patterns

| Signal | Pattern | Example Problems |
|--------|---------|-----------------|
| "Find pair/triplet summing to X" | Two pointers or hash map | Two Sum, 3Sum |
| "Subarray with condition" | Sliding window | Longest substring, Min window |
| "Range sum queries" | Prefix sums | Subarray sum = K |
| "Contiguous subarray max/min" | Kadane's / DP | Max subarray |
| "Array contains 1..n" | Cyclic sort / index-as-hash | Missing number, duplicates |
| "Sorted array, find target" | Binary search | Search rotated array |
| "Distinct previous/next smaller/larger" | Monotonic stack | Daily temperatures |
| "Frequency count" | Hash map | Group anagrams, top K |

---

### Linked List Patterns

| Signal | Pattern | Example Problems |
|--------|---------|-----------------|
| "Detect cycle" | Fast & slow pointers | Cycle detection |
| "Find middle" | Fast & slow pointers | Middle of list |
| "Reverse sublist" | Pointer manipulation | Reverse k-groups |
| "Merge sorted lists" | Dummy head | Merge two sorted lists |
| "K from end" | Two pointers (gap k) | Remove nth from end |

---

### Tree Patterns

| Signal | Pattern | Example Problems |
|--------|---------|-----------------|
| "Level by level" | BFS | Level order traversal |
| "Path sum" | DFS preorder | Path sum, max path |
| "Validate BST" | DFS with bounds | Validate BST |
| "Lowest common ancestor" | Postorder DFS | LCA |
| "Serialize/deserialize" | BFS or preorder | Serialize tree |
| "Kth smallest in BST" | Inorder (sorted) | Kth smallest |

---

### Graph Patterns

| Signal | Pattern | Example Problems |
|--------|---------|-----------------|
| "Shortest path, unweighted" | BFS | Word ladder, rotten oranges |
| "Shortest path, weighted" | Dijkstra | Network delay |
| "All paths / connectivity" | DFS | Number of islands, clone graph |
| "Can we schedule / order tasks?" | Topological sort | Course schedule |
| "Connected components / union" | Union-Find | Redundant connection |
| "Grid traversal" | BFS/DFS on 4 directions | Pacific Atlantic |

---

### DP Patterns

| Signal | Pattern | Type |
|--------|---------|------|
| "Climb n stairs in 1 or 2 steps" | Fibonacci-style | 1D DP |
| "Max profit from non-adjacent" | House robber | 1D DP |
| "Minimum cost path in grid" | Grid DP | 2D DP |
| "Longest common/increasing subsequence" | LCS/LIS | 2D DP / 1D DP |
| "Can we make target from elements?" | Subset sum / knapsack | DP |
| "Minimum coins/operations" | Unbounded knapsack | DP |
| "Counting paths / ways" | Combinatorial DP | DP |
| "Partition into optimal parts" | Interval DP | DP |

---

### Other Patterns

| Signal | Pattern | Example |
|--------|---------|---------|
| "Find kth largest" | Heap (size k) | Kth largest element |
| "Median of stream" | Two heaps | Find median from stream |
| "Top K frequent" | Heap + hash | Top K frequent |
| "Prefix search / autocomplete" | Trie | Autocomplete, word search II |
| "Generate all / count all subsets/permutations" | Backtracking | Subsets, permutations |
| "Minimize max / maximize min" | Binary search on answer | Ship packages, Koko bananas |
| "Interval problems" | Sort + greedy | Merge intervals, meeting rooms |

---

## Time Complexity Quick Reference

| Target complexity | Hints |
|-------------------|-------|
| O(1) | Math formula, hash table lookup |
| O(log n) | Binary search, balanced BST, heap |
| O(n) | Single pass, sliding window, BFS/DFS |
| O(n log n) | Sort, merge sort, heap-based |
| O(n²) | Two nested loops, simple DP |
| O(n³) | Triple nested, interval DP |
| O(2ⁿ) | All subsets, backtracking |
| O(n!) | All permutations |

---

## Space Optimization Tips

| Situation | Optimization |
|-----------|-------------|
| 2D DP where only prev row matters | Use 1D rolling array |
| Storing all subsets | Use bitmask |
| Graph visited array | Modify input in place (if allowed) |
| Recursive DFS | Convert to iterative with explicit stack |
| Prefix sums | Can often compute on the fly |
