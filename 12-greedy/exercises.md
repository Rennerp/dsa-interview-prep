# Greedy — Exercises

## Exercise 1: Jump Game [Medium]

Can you reach the last index? Each element is the max jump length.

`[2,3,1,1,4]` → `true`  
`[3,2,1,0,4]` → `false`

---

## Exercise 2: Jump Game II [Medium]

Find the minimum number of jumps to reach the last index.

`[2,3,1,1,4]` → `2`

---

## Exercise 3: Merge Intervals [Medium]

Merge all overlapping intervals.

`[[1,3],[2,6],[8,10],[15,18]]` → `[[1,6],[8,10],[15,18]]`

---

## Exercise 4: Non-overlapping Intervals [Medium]

Minimum intervals to remove to make all non-overlapping.

`[[1,2],[2,3],[3,4],[1,3]]` → `1`

---

## Exercise 5: Meeting Rooms II [Medium]

Minimum conference rooms needed to schedule all meetings.

`[[0,30],[5,10],[15,20]]` → `2`

---

## Exercise 6: Gas Station [Medium]

Find the starting gas station for a circular route, or -1 if impossible.

`gas=[1,2,3,4,5], cost=[3,4,5,1,2]` → `3`

---

## Exercise 7: Assign Cookies [Easy]

Greedily assign cookies to children. Maximize satisfied children.

`greed=[1,2,3], size=[1,1]` → `1`

---

## Exercise 8: Partition Labels [Medium]

Partition a string into maximum number of parts such that each letter appears in at most one part.

`"ababcbacadefegdehijhklij"` → `[9,7,8]`

<details>
<summary>Hint</summary>

Track last occurrence of each character. Greedily extend current partition to include all occurrences of seen characters.

</details>

---

## Exercise 9: Task Scheduler [Medium]

Given tasks with a cooldown n between same tasks, find minimum time to complete all.

`tasks=["A","A","A","B","B","B"], n=2` → `8`

---

## Exercise 10: Minimum Number of Arrows to Burst Balloons [Medium]

Balloons are `[xstart, xend]`. An arrow at position x bursts all balloons containing x. Find minimum arrows.

`[[10,16],[2,8],[1,6],[7,12]]` → `2`

---

## Exercise 11: Candy [Hard]

Each child has a rating. Each child must have ≥ 1 candy. Children with higher ratings than neighbors get more candies. Minimize total candies.

`ratings = [1,0,2]` → `5` (2,1,2)

<details>
<summary>Hint</summary>

Two passes: left-to-right ensuring right neighbor is larger, right-to-left for left neighbor.

</details>

---

## Exercise 12: Reorganize String [Medium]

Rearrange a string so no two adjacent characters are the same, or return "" if impossible.

`"aab"` → `"aba"`  
`"aaab"` → `""`
