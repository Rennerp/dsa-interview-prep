# Stacks & Queues — Exercises

## Exercise 1: Valid Parentheses [Easy]

Check if a string of `()[]{}` is valid (properly opened and closed).

`"()[]{}"` → `true`  
`"(]"` → `false`  
`"{[]}"` → `true`

---

## Exercise 2: Min Stack [Medium]

Design a stack with `push`, `pop`, `top`, and `getMin` — all O(1).

---

## Exercise 3: Evaluate Reverse Polish Notation [Medium]

Evaluate an expression in RPN (postfix).

`["2","1","+","3","*"]` → `9` (= (2+1)*3)  
`["4","13","5","/","+"]` → `6` (= 4 + 13/5)

---

## Exercise 4: Daily Temperatures [Medium]

For each day, find how many days until a warmer temperature. If none, use 0.

`[73,74,75,71,69,72,76,73]` → `[1,1,4,2,1,1,0,0]`

<details>
<summary>Hint</summary>

Monotonic stack of indices. When you find a warmer day, pop and fill answers.

</details>

---

## Exercise 5: Generate Parentheses [Medium]

Generate all combinations of well-formed parentheses with n pairs.

`n=3` → `["((()))","(()())","(())()","()(())","()()()"]`

<details>
<summary>Hint</summary>

Backtracking or stack-based DFS. Add `(` if open < n, add `)` if close < open.

</details>

---

## Exercise 6: Largest Rectangle in Histogram [Hard]

Find the largest rectangle area in a histogram.

`[2,1,5,6,2,3]` → `10`

<details>
<summary>Hint</summary>

Monotonic stack. For each bar, find how far it can extend left/right.

</details>

---

## Exercise 7: Sliding Window Maximum [Hard]

Find the maximum in each window of size k.

`nums = [1,3,-1,-3,5,3,6,7], k = 3` → `[3,3,5,5,6,7]`

<details>
<summary>Hint</summary>

Monotonic deque: front holds index of max for current window.

</details>

---

## Exercise 8: Implement Queue Using Stacks [Easy]

Implement a queue using two stacks. Amortized O(1) per operation.

---

## Exercise 9: Decode String [Medium]

Decode `k[encoded_string]` recursively.

`"3[a]2[bc]"` → `"aaabcbc"`  
`"3[a2[c]]"` → `"accaccacc"`

<details>
<summary>Hint</summary>

Two stacks: one for counts, one for strings. Push when you see `[`, pop and expand when you see `]`.

</details>

---

## Exercise 10: Task Scheduler [Medium]

Given tasks and a cooldown `n`, find minimum time to execute all tasks.

`tasks = ["A","A","A","B","B","B"], n = 2` → `8`

<details>
<summary>Hint</summary>

Greedy + max-heap. Always schedule the most frequent remaining task, or idle if cooling down.

</details>

---

## Exercise 11: Basic Calculator [Hard]

Implement a basic calculator to evaluate a string expression with `+`, `-`, `(`, `)`.

`"1 + 1"` → `2`  
`" 2-1 + 2 "` → `3`  
`"(1+(4+5+2)-3)+(6+8)"` → `23`

---

## Exercise 12: Next Greater Element II [Medium]

Given a circular array, find the next greater element for each position.

`[1,2,1]` → `[2,-1,2]`

<details>
<summary>Hint</summary>

Iterate twice through the array (simulate circular). Use monotonic stack of indices.

</details>
