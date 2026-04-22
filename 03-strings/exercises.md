# Strings — Exercises

## Exercise 1: Valid Anagram [Easy]

Given two strings, return `true` if one is an anagram of the other.

`"anagram", "nagaram"` → `true`  
`"rat", "car"` → `false`

---

## Exercise 2: Valid Palindrome [Easy]

A phrase is a palindrome if, after converting all uppercase letters to lowercase and removing all non-alphanumeric characters, it reads the same forward and backward.

`"A man, a plan, a canal: Panama"` → `true`

---

## Exercise 3: Reverse Words in a String [Medium]

Given a string, reverse the order of words. Remove extra spaces.

`"  the sky   is blue  "` → `"blue is sky the"`

---

## Exercise 4: Longest Substring Without Repeating Characters [Medium]

`"abcabcbb"` → `3` (substring "abc")  
`"pwwkew"` → `3` (substring "wke")

---

## Exercise 5: Group Anagrams [Medium]

Given a list of strings, group the anagrams together.

`["eat","tea","tan","ate","nat","bat"]`  
→ `[["bat"],["nat","tan"],["ate","eat","tea"]]`

<details>
<summary>Hint</summary>

Sort each string as a key for the hash map. Anagrams have the same sorted form.

</details>

---

## Exercise 6: Longest Palindromic Substring [Medium]

`"babad"` → `"bab"` or `"aba"`  
`"cbbd"` → `"bb"`

<details>
<summary>Hint</summary>

Expand Around Center: for each index (and between each pair), expand outward while characters match. O(n²) time, O(1) space.

</details>

---

## Exercise 7: Encode and Decode Strings [Medium]

Design an algorithm to encode a list of strings to a single string, and decode it back.

```
encode(["hello","world"]) → some encoded string
decode(encoded) → ["hello","world"]
```

Must handle strings with any characters including delimiters.

<details>
<summary>Hint</summary>

Prefix each string with its length + a delimiter: `"5#hello5#world"`.

</details>

---

## Exercise 8: Find All Anagrams in a String [Medium]

Find all start indices of anagram substrings of pattern `p` in string `s`.

`s = "cbaebabacd", p = "abc"` → `[0, 6]`

<details>
<summary>Hint</summary>

Sliding window of size p.length() with character frequency comparison.

</details>

---

## Exercise 9: Minimum Window Substring [Hard]

Find the minimum window in `s` that contains all characters of `t`.

`s = "ADOBECODEBANC", t = "ABC"` → `"BANC"`

---

## Exercise 10: Longest Repeating Character Replacement [Medium]

You can replace at most k characters. Find the longest substring with all same characters after replacements.

`s = "AABABBA", k = 1` → `4`

<details>
<summary>Hint</summary>

Sliding window. The window is valid if `(windowLength - maxCharFreq) <= k`.

</details>

---

## Exercise 11: String to Integer (atoi) [Medium]

Implement `atoi`. Handle leading spaces, +/- signs, non-digit characters, and overflow.

`"   -42"` → `-42`  
`"4193 with words"` → `4193`

---

## Exercise 12: Interleaving String [Hard]

Given `s1`, `s2`, `s3`, check if `s3` is formed by an interleaving of `s1` and `s2`.

`s1 = "aabcc", s2 = "dbbca", s3 = "aadbbcbcac"` → `true`

<details>
<summary>Hint</summary>

2D DP: `dp[i][j]` = can we form `s3[0..i+j-1]` using `s1[0..i-1]` and `s2[0..j-1]`.

</details>
