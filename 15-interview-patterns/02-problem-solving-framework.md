# Problem-Solving Framework

## The 5-Step Interview Process

### Step 1: Understand (3–5 min)

Before writing any code, clarify the problem completely.

**Questions to ask:**
- What is the input type, size, and constraints?
- Can the input be empty? Negative? Have duplicates?
- Is the array sorted?
- What should I return on edge cases?
- Are there memory constraints?

**Example:** For "Two Sum":
- Are all numbers distinct? (Affects approach)
- Is there always exactly one solution?
- Can I use O(n) extra space?

---

### Step 2: Examples (2–3 min)

Work through 2–3 examples manually. Include an edge case.

```
Input: [2, 7, 11, 15], target = 9
Walk through: 2 → need 7 → found at index 1 → return [0, 1]

Edge: [3, 3], target = 6 → [0, 1] (same value, different indices)
```

---

### Step 3: Brute Force First

State the naive solution and its complexity out loud. This shows your thought process even if you don't code it.

"Brute force: try all pairs → O(n²) time, O(1) space."

Then ask: "Can I do better?"

---

### Step 4: Optimize

Apply the pattern that fits. State the approach before coding.

"I'll use a hash map to store seen values. For each number, I check if `target - num` exists. This is O(n) time and O(n) space."

**Common optimizations:**
- O(n²) → O(n log n): sort + two pointers
- O(n²) → O(n): hash map, sliding window, prefix sums
- O(n log n) → O(n): counting sort (if range is small)
- O(2ⁿ) DP → O(n²) DP: memoize

---

### Step 5: Code + Test

Write clean code, then trace through your examples.

```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    unordered_map<int, int> seen;
    for (int i = 0; i < nums.size(); i++) {
        int complement = target - nums[i];
        if (seen.count(complement))
            return {seen[complement], i};
        seen[nums[i]] = i;
    }
    return {};  // guaranteed to have a solution
}
```

**Test trace:**
- i=0: nums[0]=2, need 7, not in map, add {2:0}
- i=1: nums[1]=7, need 2, found at index 0 → return [0,1] ✓

---

## Communicating Complexity

Always state **both** time and space:

> "This solution is O(n) time because we iterate once through the array, and O(n) space because the hash map can hold up to n entries."

If you optimize space:
> "We can reduce to O(1) space by... with a trade-off of O(n log n) time because..."

---

## Handling Stuck Moments

1. **Restate the problem** in your own words — often reveals a missed constraint
2. **Try a smaller example** — n=1, n=2, n=3
3. **Think about the decision tree** — what choices do I have at each step?
4. **Think backwards** — what would the answer look like? Can I build toward it?
5. **Ask yourself**: "Is there a data structure that makes this operation O(1)?"
6. **State what you know**: "I know the answer must be in [lo, hi]..."

---

## Common C++ Interview Utilities

```cpp
#include <bits/stdc++.h>  // includes everything (competitive only)

// Integer limits
INT_MIN, INT_MAX, LONG_MIN, LONG_MAX

// Sort
sort(v.begin(), v.end());
sort(v.begin(), v.end(), greater<int>());
sort(v.begin(), v.end(), [](auto& a, auto& b){ ... });

// Accumulate sum
accumulate(v.begin(), v.end(), 0);

// Min/max element
*min_element(v.begin(), v.end());
*max_element(v.begin(), v.end());

// Reverse
reverse(v.begin(), v.end());

// Binary search
lower_bound(v.begin(), v.end(), x);
upper_bound(v.begin(), v.end(), x);
binary_search(v.begin(), v.end(), x);

// String → int / int → string
stoi("42"); stod("3.14"); to_string(42);

// Lambda in-place
auto fn = [&](int x) { return x * 2; };
```

---

## Red Flags to Avoid

| Anti-Pattern | Fix |
|--------------|-----|
| Code before understanding | Ask clarifying questions first |
| Jumping straight to complex solution | State brute force first |
| Silent coding | Talk through your thinking aloud |
| Not testing | Trace through an example after coding |
| `int` overflow | Use `long long` or check constraints |
| Off-by-one in binary search | Use the `left <= right` template consistently |
| Forgetting null checks in trees/lists | Always check `if (!root)` / `if (!head)` |
| Mutating input without asking | Ask "can I modify the input?" |

---

## Practice Routine

**Daily (45–60 min):**
1. Pick 2 problems: one Easy (warm-up), one Medium (main)
2. Time yourself: 5 min understand, 25 min solve, 10 min review
3. Read editorial even if you solved it — there's often a better approach

**Weekly review:**
- Re-solve problems you struggled with
- Categorize by pattern: which patterns are your weak spots?

**Target before interview:**
- 75+ problems across all major patterns
- Internalize the 15 core patterns without hints
- Can write BFS, DFS, binary search, DP from memory
