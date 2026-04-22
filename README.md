# DSA Interview Prep

A complete data structures and algorithms curriculum oriented toward technical interviews (FAANG/top-tier).

## How to Use

- Each module has a concept file and an `exercises.md` with real interview-style problems.
- Problems are tagged with difficulty: `[Easy]`, `[Medium]`, `[Hard]`.
- All code examples are in C++17.

## Modules

| # | Module | Key Topics |
|---|--------|-----------|
| 01 | [Complexity](./01-complexity/) | Big-O, time/space analysis |
| 02 | [Arrays](./02-arrays/) | Two pointers, sliding window, prefix sums |
| 03 | [Strings](./03-strings/) | Pattern matching, manipulation |
| 04 | [Linked Lists](./04-linked-lists/) | Singly/doubly, Floyd's cycle, merge |
| 05 | [Stacks & Queues](./05-stacks-and-queues/) | Monotonic stack, deque tricks |
| 06 | [Trees](./06-trees/) | BST, traversals, heaps |
| 07 | [Graphs](./07-graphs/) | BFS, DFS, Dijkstra, Union-Find |
| 08 | [Hashing](./08-hashing/) | Hash maps, sets, collision |
| 09 | [Sorting](./09-sorting/) | Merge sort, quick sort, counting sort |
| 10 | [Recursion & Backtracking](./10-recursion-and-backtracking/) | Subsets, permutations, N-Queens |
| 11 | [Dynamic Programming](./11-dynamic-programming/) | Memoization, tabulation, patterns |
| 12 | [Greedy](./12-greedy/) | Intervals, activity selection |
| 13 | [Binary Search](./13-binary-search/) | Classic and on-answer variations |
| 14 | [Tries](./14-tries/) | Prefix trees, autocomplete |
| 15 | [Interview Patterns](./15-interview-patterns/) | Cheatsheet, problem-solving framework |

## Recommended Study Order

**Week 1–2:** 01 → 02 → 03 → 08  
**Week 3–4:** 04 → 05 → 13 → 09  
**Week 5–6:** 06 → 07  
**Week 7–8:** 10 → 11  
**Week 9+:** 12 → 14 → 15 (review all patterns)

## Complexity Cheatsheet

| Structure | Access | Search | Insert | Delete |
|-----------|--------|--------|--------|--------|
| Array | O(1) | O(n) | O(n) | O(n) |
| Linked List | O(n) | O(n) | O(1) | O(1) |
| Hash Table | — | O(1)* | O(1)* | O(1)* |
| BST (balanced) | — | O(log n) | O(log n) | O(log n) |
| Heap | — | O(n) | O(log n) | O(log n) |
| Stack/Queue | — | O(n) | O(1) | O(1) |

*average case

## Compile Your Solutions

```bash
g++ -std=c++17 -Wall -O2 -o solution solution.cpp
./solution
```
