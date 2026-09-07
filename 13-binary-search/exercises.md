# Binary Search — Exercises

## Exercise 1: Binary Search [Easy]

Given a sorted array and a target, return the index or -1.

---

## Exercise 2: First Bad Version [Easy]

Given n versions, find the first bad one (you have an `isBadVersion(n)` API). Minimize API calls.

<details>
<summary>Hint</summary>

Binary search for first true value of `isBadVersion`.

</details>

---

## Exercise 3: Search in Rotated Sorted Array [Medium]

Find target in a sorted array that was rotated at some pivot.

`[4,5,6,7,0,1,2], target=0` → `4`

---

## Exercise 4: Find Minimum in Rotated Sorted Array [Medium]

`[3,4,5,1,2]` → `1`

---

## Exercise 5: Koko Eating Bananas [Medium]

Koko can eat k bananas/hour. She has h hours. Find minimum k to finish all piles.

`piles=[3,6,7,11], h=8` → `4`

<details>
<summary>Hint</summary>

Binary search on k. For each k, check if total hours ≤ h.

</details>

---

## Exercise 6: Time-Based Key-Value Store [Medium]

Design a store that supports:
- `set(key, value, timestamp)`
- `get(key, timestamp)` — return value with largest timestamp ≤ given

<details>
<summary>Hint</summary>

Use a map from key to a list of timestamped values. Binary search on timestamps.

</details>

---

## Exercise 7: Find Peak Element [Medium]

A peak element is greater than its neighbors. Find any peak in O(log n).

`[1,2,3,1]` → `2` (index of 3)

<details>
<summary>Hint</summary>

If `nums[mid] < nums[mid+1]`, the peak must be to the right.

</details>

---

## Exercise 8: Median of Two Sorted Arrays [Hard]

Find the median of two sorted arrays. O(log(m+n)) required.

`nums1=[1,3], nums2=[2]` → `2.0`

<details>
<summary>Hint</summary>

Binary search on the partition point in the smaller array.

</details>

---

## Exercise 9: Capacity to Ship Packages [Medium]

Find minimum ship capacity to ship all weights within D days (order must be preserved).

`weights=[1,2,3,4,5,6,7,8,9,10], days=5` → `15`

---

## Exercise 10: Split Array Largest Sum [Hard]

Split array into m parts to minimize the largest sum among the parts.

`nums=[7,2,5,10,8], m=2` → `18`

---

## Exercise 11: Find K Closest Elements [Medium]

Return k closest integers to x in a sorted array.

`arr=[1,2,3,4,5], k=4, x=3` → `[1,2,3,4]`

---

## Exercise 12: Count of Range Sum [Hard]

Count the number of range sums that lie in `[lower, upper]`.

`nums=[-2,5,-1], lower=-2, upper=2` → `3`
