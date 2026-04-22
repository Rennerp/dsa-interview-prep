# Recursion & Backtracking — Exercises

## Exercise 1: Subsets [Medium]

Return all possible subsets of a distinct integer set.

`[1,2,3]` → `[[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]`

---

## Exercise 2: Permutations [Medium]

Return all permutations of a distinct integer array.

`[1,2,3]` → `[[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]`

---

## Exercise 3: Combination Sum [Medium]

Find all combinations of candidates that sum to target (can reuse elements).

`candidates=[2,3,6,7], target=7` → `[[2,2,3],[7]]`

---

## Exercise 4: Letter Combinations of a Phone Number [Medium]

Given a string of digits 2-9, return all possible letter combinations.

`"23"` → `["ad","ae","af","bd","be","bf","cd","ce","cf"]`

---

## Exercise 5: Palindrome Partitioning [Medium]

Partition a string so that every substring is a palindrome. Return all ways.

`"aab"` → `[["a","a","b"],["aa","b"]]`

---

## Exercise 6: N-Queens [Hard]

Place n queens on an n×n board so no two attack each other. Return all configurations.

---

## Exercise 7: Word Search [Medium]

Find if a word exists in a 2D board by sequentially adjacent cells (no reuse).

---

## Exercise 8: Generate Parentheses [Medium]

Generate all combinations of n pairs of valid parentheses.

`n=3` → `["((()))","(()())","(())()","()(())","()()()"]`

---

## Exercise 9: Sudoku Solver [Hard]

Fill a partially-completed 9×9 sudoku board. Each row, column, and 3×3 box must contain 1-9 exactly once.

<details>
<summary>Hint</summary>

Backtrack on each empty cell. Try digits 1-9, check row/col/box validity, recurse, undo if stuck.

</details>

---

## Exercise 10: Expression Add Operators [Hard]

Given a string of digits and a target, return all ways to add `+`, `-`, or `*` between digits to reach target.

`num = "123", target = 6` → `["1+2+3", "1*2*3"]`

<details>
<summary>Hint</summary>

Backtracking with current value and previous operand (for multiplication: undo previous multiply and redo).

</details>

---

## Exercise 11: Restore IP Addresses [Medium]

Given a string of digits, return all valid IP addresses that can be formed.

`"25525511135"` → `["255.255.11.135","255.255.111.35"]`

---

## Exercise 12: Beautiful Arrangement [Medium]

Count arrangements of 1..n where each position i satisfies: `perm[i] % i == 0` or `i % perm[i] == 0`.
