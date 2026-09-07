# Sorting — Exercises

## Exercise 1: Sort Colors (Dutch Flag) [Medium]

Sort an array of 0s, 1s, and 2s in-place in O(n) with one pass.

`[2,0,2,1,1,0]` → `[0,0,1,1,2,2]`

<details>
<summary>Hint</summary>

Three pointers: low (next 0 position), mid (current), high (next 2 position). Dutch National Flag algorithm.

</details>

---

## Exercise 2: Merge Sorted Array [Easy]

Merge two sorted arrays `nums1` (has extra space) and `nums2` in-place into `nums1`.

`nums1=[1,2,3,0,0,0], m=3, nums2=[2,5,6], n=3` → `[1,2,2,3,5,6]`

<details>
<summary>Hint</summary>

Fill from the back to avoid overwriting.

</details>

---

## Exercise 3: Sort Array by Parity [Easy]

Move all even integers to the beginning, odd to the end.

---

## Exercise 4: Kth Largest Element [Medium]

Find the kth largest element in an unsorted array. Better than O(n log n)?

<details>
<summary>Hint</summary>

Quickselect: partition like quicksort but only recurse into one half. O(n) average.

</details>

---

## Exercise 5: Meeting Rooms II [Medium]

Given intervals, find the minimum number of conference rooms required.

`[[0,30],[5,10],[15,20]]` → `2`

<details>
<summary>Hint</summary>

Sort by start time. Use a min-heap of end times. If the earliest end < current start, reuse that room.

</details>

---

## Exercise 6: Largest Number [Medium]

Given numbers, arrange them to form the largest possible number.

`[3,30,34,5,9]` → `"9534330"`

<details>
<summary>Hint</summary>

Custom comparator: compare `a+b` vs `b+a` as strings.

</details>

---

## Exercise 7: Count Inversions [Medium]

Count pairs `(i,j)` where `i < j` but `arr[i] > arr[j]`. O(n log n) required.

`[5,4,3,2,1]` → `10`

---

## Exercise 8: Merge Intervals [Medium]

Merge all overlapping intervals.

`[[1,3],[2,6],[8,10],[15,18]]` → `[[1,6],[8,10],[15,18]]`

---

## Exercise 9: Non-overlapping Intervals [Medium]

Find the minimum number of intervals to remove to make the rest non-overlapping.

`[[1,2],[2,3],[3,4],[1,3]]` → `1`

<details>
<summary>Hint</summary>

Greedy: sort by end time, greedily keep intervals with earliest end.

</details>

---

## Exercise 10: Wiggle Sort II [Medium]

Reorder array so `nums[0] < nums[1] > nums[2] < nums[3] ...`

`[1,5,1,1,6,4]` → `[1,6,1,5,1,4]`

---

## Exercise 11: Maximum Gap [Hard]

After sorting, find the maximum difference between successive elements. O(n) time and space.

<details>
<summary>Hint</summary>

Bucket sort / pigeonhole principle: if n elements span range [min,max], at least one gap ≥ ceil((max-min)/(n-1)). Place elements in n-1 buckets, gaps can only occur between buckets.

</details>

---

## Exercise 12: Implement Merge Sort [Medium]

Implement merge sort from scratch. Verify it produces the same result as your language's built-in sort on 10 random arrays.
