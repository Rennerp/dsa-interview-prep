# Dynamic Programming — Exercises

## Exercise 1: Climbing Stairs [Easy]

How many distinct ways to climb n stairs taking 1 or 2 steps?

`n=3` → `3` (1+1+1, 1+2, 2+1)

---

## Exercise 2: House Robber [Medium]

Rob non-adjacent houses for maximum value.

`[2,7,9,3,1]` → `12` (rob houses 0, 2, 4: 2+9+1=12)

---

## Exercise 3: Coin Change [Medium]

Minimum number of coins to make amount.

`coins=[1,5,11], amount=15` → `3` (5+5+5)  
`coins=[2], amount=3` → `-1`

---

## Exercise 4: Longest Increasing Subsequence [Medium]

Find the length of the longest strictly increasing subsequence.

`[10,9,2,5,3,7,101,18]` → `4` (2,3,7,101)

---

## Exercise 5: Unique Paths [Medium]

Count paths from top-left to bottom-right of an m×n grid (only right or down).

`m=3, n=7` → `28`

---

## Exercise 6: Jump Game [Medium]

Each element is the max jump length. Can you reach the last index?

`[2,3,1,1,4]` → `true`  
`[3,2,1,0,4]` → `false`

---

## Exercise 7: Longest Common Subsequence [Medium]

`text1="abcde", text2="ace"` → `3` ("ace")

---

## Exercise 8: Word Break [Medium]

Given a string and a dictionary, can the string be segmented into dictionary words?

`s="leetcode", wordDict=["leet","code"]` → `true`

<details>
<summary>Hint</summary>

`dp[i]` = can `s[0..i-1]` be segmented. Transition: for each j < i, if `dp[j]` and `s[j..i-1]` in dict, then `dp[i] = true`.

</details>

---

## Exercise 9: Coin Change II (Number of Ways) [Medium]

Count distinct combinations of coins that sum to amount.

`amount=5, coins=[1,2,5]` → `4`

---

## Exercise 10: Edit Distance [Hard]

Minimum operations (insert, delete, replace) to convert word1 to word2.

`"horse" → "ros"` → `3`

---

## Exercise 11: Burst Balloons [Hard]

You have n balloons. Burst balloon i to earn `nums[i-1]*nums[i]*nums[i+1]`. Find max coins.

`nums = [3,1,5,8]` → `167`

<details>
<summary>Hint</summary>

Think in reverse: interval DP. `dp[i][j]` = max coins from bursting all balloons in `(i,j)`.

</details>

---

## Exercise 12: Regular Expression Matching [Hard]

Implement regex matching with `.` (any char) and `*` (zero or more of preceding).

`s="aab", p="c*a*b"` → `true`

---

## Exercise 13: Distinct Subsequences [Hard]

Count distinct ways to form `t` as a subsequence of `s`.

`s="rabbbit", t="rabbit"` → `3`

---

## Exercise 14: Partition Equal Subset Sum [Medium]

Can the array be partitioned into two subsets with equal sum?

`[1,5,11,5]` → `true` (subsets [1,5,5] and [11])

<details>
<summary>Hint</summary>

0/1 knapsack. `dp[i]` = can we make sum i from the array elements.

</details>
