# Tries — Exercises

## Exercise 1: Implement Trie [Medium]

Implement a trie with `insert`, `search`, and `startsWith`.

---

## Exercise 2: Design Add and Search Words [Medium]

Support `addWord` and `search` where search supports `.` as a wildcard for any character.

---

## Exercise 3: Word Search II [Hard]

Given a board and a list of words, find all words that can be constructed from adjacent cells.

<details>
<summary>Hint</summary>

Build a trie from the word list. DFS on the board while walking the trie simultaneously.

</details>

---

## Exercise 4: Longest Common Prefix [Easy]

Find the longest common prefix string among an array of strings.

`["flower","flow","flight"]` → `"fl"`

<details>
<summary>Hint</summary>

Insert all strings, walk the trie until you hit a branch or end marker.

</details>

---

## Exercise 5: Replace Words [Medium]

Given a dictionary of roots, replace words in a sentence with their shortest root.

`dict=["cat","bat","rat"], sentence="the cattle was rattled by the battery"`  
→ `"the cat was rat by the bat"`

---

## Exercise 6: Map Sum Pairs [Medium]

Implement:
- `insert(key, val)` — insert key with integer value
- `sum(prefix)` — return sum of all values whose key starts with prefix

---

## Exercise 7: Implement Autocomplete [Medium]

Design an autocomplete system. Given typed characters one by one, return the top 3 most frequent historical sentences that start with the current input.

---

## Exercise 8: Maximum XOR of Two Numbers [Medium]

Find the maximum XOR of any two numbers in an array.

`[3,10,5,25,2,8]` → `28` (5 XOR 25)

<details>
<summary>Hint</summary>

Build a binary trie of all numbers. For each number, greedily go to the opposite bit.

</details>

---

## Exercise 9: Count Pairs With XOR in Range [Hard]

Count pairs `(i,j)` where `low <= nums[i] XOR nums[j] <= high`.

<details>
<summary>Hint</summary>

Binary trie. For each number, count values in the trie that XOR to a value within range.

</details>

---

## Exercise 10: Word Break II [Hard]

Return all ways to segment a string using dictionary words.

`s="catsanddog", wordDict=["cat","cats","and","sand","dog"]`  
→ `["cats and dog","cat sand dog"]`

<details>
<summary>Hint</summary>

Trie for fast prefix lookup + DFS/backtracking with memoization.

</details>
