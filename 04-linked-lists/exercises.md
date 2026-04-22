# Linked Lists — Exercises

## Exercise 1: Reverse Linked List [Easy]

Reverse a singly linked list. Return the new head.

`1 → 2 → 3 → 4 → 5` → `5 → 4 → 3 → 2 → 1`

Implement both iteratively and recursively.

---

## Exercise 2: Merge Two Sorted Lists [Easy]

Merge two sorted linked lists into one sorted list.

`1→2→4` and `1→3→4` → `1→1→2→3→4→4`

---

## Exercise 3: Linked List Cycle [Easy]

Detect if a linked list has a cycle. Return `true` or `false`.

---

## Exercise 4: Middle of Linked List [Easy]

Return the middle node. If two middles, return the second.

`1→2→3→4→5` → node `3`  
`1→2→3→4` → node `3`

---

## Exercise 5: Remove Nth Node from End [Medium]

Remove the nth node from the end of the list.

`1→2→3→4→5, n=2` → `1→2→3→5`

<details>
<summary>Hint</summary>

Two pointers: advance fast pointer n steps first, then move both until fast reaches end.

</details>

---

## Exercise 6: Reorder List [Medium]

Reorder: `L0 → L1 → ... → Ln-1 → Ln` becomes `L0 → Ln → L1 → Ln-1 → L2 → Ln-2 ...`

`1→2→3→4→5` → `1→5→2→4→3`

<details>
<summary>Hint</summary>

1. Find middle. 2. Reverse second half. 3. Merge the two halves.

</details>

---

## Exercise 7: Linked List Cycle II [Medium]

Find the node where the cycle begins. Return `nullptr` if no cycle.

<details>
<summary>Hint</summary>

Floyd's algorithm: after slow and fast meet, reset slow to head. Move both one step at a time — they meet at the cycle start.

</details>

---

## Exercise 8: Palindrome Linked List [Medium]

Check if a linked list is a palindrome. O(n) time, O(1) space.

`1→2→2→1` → `true`  
`1→2` → `false`

<details>
<summary>Hint</summary>

Find middle, reverse second half, compare front and back halves.

</details>

---

## Exercise 9: Copy List with Random Pointer [Medium]

Each node has `val`, `next`, and `random` (points to any node or null). Deep copy the list.

<details>
<summary>Hint</summary>

Use a hash map from original node → copy. Two passes: first create all copies, then wire next and random.

</details>

---

## Exercise 10: Merge K Sorted Lists [Hard]

Merge k sorted linked lists into one sorted list.

<details>
<summary>Hint</summary>

Use a min-heap (priority_queue) seeded with all k heads. Pop min, add to result, push its next.  
O(N log k) where N = total nodes.

</details>

---

## Exercise 11: Reverse Nodes in k-Group [Hard]

Reverse nodes in groups of k. Leave remaining nodes as is.

`1→2→3→4→5, k=2` → `2→1→4→3→5`

---

## Exercise 12: LRU Cache [Medium]

Design a data structure that follows Least Recently Used eviction:
- `get(key)` — return value or -1 if not found
- `put(key, value)` — insert/update. If at capacity, evict LRU.

Both operations must be O(1).
