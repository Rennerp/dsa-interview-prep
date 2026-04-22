# Hashing — Exercises

## Exercise 1: Two Sum [Easy]

Return indices of two numbers that sum to target.

`[2,7,11,15], target=9` → `[0,1]`

---

## Exercise 2: Valid Anagram [Easy]

Check if two strings are anagrams using a character frequency hash map.

---

## Exercise 3: Group Anagrams [Medium]

Group words that are anagrams of each other.

`["eat","tea","tan","ate","nat","bat"]` → `[["bat"],["nat","tan"],["ate","eat","tea"]]`

---

## Exercise 4: Longest Consecutive Sequence [Medium]

Find the length of the longest consecutive integer sequence. O(n) time.

`[100,4,200,1,3,2]` → `4`

---

## Exercise 5: Top K Frequent Elements [Medium]

Return the k most frequent elements.

`nums=[1,1,1,2,2,3], k=2` → `[1,2]`

---

## Exercise 6: Subarray Sum Equals K [Medium]

Count subarrays with sum equal to k.

`nums=[1,1,1], k=2` → `2`

---

## Exercise 7: 4Sum II [Medium]

Given four arrays, count tuples `(i,j,k,l)` such that `A[i]+B[j]+C[k]+D[l] == 0`.

<details>
<summary>Hint</summary>

Hash map: count all sums A[i]+B[j]. Then check if -(C[k]+D[l]) exists in the map.  
O(n²) time and space.

</details>

---

## Exercise 8: First Missing Positive [Hard]

Find the smallest positive integer not in the array. O(n) time, O(1) space.

`[3,4,-1,1]` → `2`  
`[1,2,0]` → `3`

<details>
<summary>Hint</summary>

The array itself can be used as the hash. Place each number x at index x-1 if 1 ≤ x ≤ n.

</details>

---

## Exercise 9: Longest Substring with At Most K Distinct Characters [Medium]

`s = "eceba", k = 2` → `3` (substring "ece")

<details>
<summary>Hint</summary>

Sliding window + hash map tracking character frequencies in the window.

</details>

---

## Exercise 10: Design HashMap [Easy]

Implement a hash map from scratch without built-in hash tables. Support `put`, `get`, `remove`.

<details>
<summary>Hint</summary>

Use an array of linked lists (chaining) or linear probing.

</details>

---

## Exercise 11: Find All Duplicates in an Array [Medium]

Find all elements that appear **twice** in an array of integers 1..n. O(n) time, O(1) space.

`[4,3,2,7,8,2,3,1]` → `[2,3]`

<details>
<summary>Hint</summary>

Use the sign of `nums[abs(nums[i])-1]` as a visited marker.

</details>

---

## Exercise 12: Random Pick Index [Medium]

Given an array with possible duplicates, implement `pick(target)` — return a random index of target with equal probability. O(1) space.

<details>
<summary>Hint</summary>

Reservoir sampling: iterate through all occurrences, keep each with probability 1/count.

</details>
