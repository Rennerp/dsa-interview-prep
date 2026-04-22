# Trees & Heaps — Exercises

## Exercise 1: Invert Binary Tree [Easy]

Swap left and right children of every node.

```
    4              4
   / \    →       / \
  2   7          7   2
 / \ / \        / \ / \
1  3 6  9      9  6 3  1
```

---

## Exercise 2: Maximum Depth of Binary Tree [Easy]

Return the height of the tree.

---

## Exercise 3: Same Tree [Easy]

Check if two binary trees are identical (same structure and values).

---

## Exercise 4: Path Sum [Easy]

Does a root-to-leaf path sum to target?

---

## Exercise 5: Level Order Traversal [Medium]

Return values level by level (BFS).

---

## Exercise 6: Validate Binary Search Tree [Medium]

Check if a binary tree is a valid BST.

<details>
<summary>Hint</summary>

Pass min/max bounds down the recursion. Each node's value must be strictly within bounds.

</details>

---

## Exercise 7: Kth Smallest in BST [Medium]

Find the kth smallest element in a BST.

<details>
<summary>Hint</summary>

Inorder traversal gives sorted order. Count nodes as you go.

</details>

---

## Exercise 8: Binary Tree Right Side View [Medium]

Return the rightmost node value at each level.

`[1,2,3,null,5,null,4]` → `[1, 3, 4]`

<details>
<summary>Hint</summary>

BFS, take the last element at each level. Or DFS tracking max depth seen at each level.

</details>

---

## Exercise 9: Lowest Common Ancestor [Medium]

Find the LCA of two nodes in a binary tree (not necessarily a BST).

---

## Exercise 10: Binary Tree Maximum Path Sum [Hard]

Find the path (any node to any node) with the maximum sum.

`[-10, 9, 20, null, null, 15, 7]` → `42` (path: 15→20→7)

---

## Exercise 11: Serialize and Deserialize Binary Tree [Hard]

Design encode/decode functions so a tree can be stored as a string and rebuilt exactly.

<details>
<summary>Hint</summary>

BFS or preorder with null markers. Use a delimiter between values.

</details>

---

## Exercise 12: Kth Largest Element in a Stream [Easy]

Design a class that finds the kth largest element in a stream of numbers.

---

## Exercise 13: Find Median from Data Stream [Hard]

Support `addNum` and `findMedian` on a live stream.

---

## Exercise 14: Construct BST from Preorder Traversal [Medium]

Given preorder traversal of a BST, reconstruct the tree.

`[8, 5, 1, 7, 10, 12]` →
```
    8
   / \
  5  10
 / \   \
1   7  12
```
