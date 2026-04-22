# Dynamic Programming

## What is DP?

DP solves problems by breaking them into **overlapping subproblems** and storing results to avoid recomputation.

Two properties required:
1. **Optimal substructure** — optimal solution contains optimal solutions to subproblems
2. **Overlapping subproblems** — same subproblems recur many times

## Two Approaches

### Top-Down (Memoization) — Recursive + Cache

```cpp
// Fibonacci with memoization
unordered_map<int, long long> memo;

long long fib(int n) {
    if (n <= 1) return n;
    if (memo.count(n)) return memo[n];
    return memo[n] = fib(n-1) + fib(n-2);
}
```

### Bottom-Up (Tabulation) — Iterative

```cpp
long long fib(int n) {
    if (n <= 1) return n;
    vector<long long> dp(n+1);
    dp[0] = 0; dp[1] = 1;
    for (int i = 2; i <= n; i++) dp[i] = dp[i-1] + dp[i-2];
    return dp[n];
}

// Space-optimized: only need last two values
long long fibOpt(int n) {
    if (n <= 1) return n;
    long long a = 0, b = 1;
    for (int i = 2; i <= n; i++) { long long c = a + b; a = b; b = c; }
    return b;
}
```

## 1D DP Problems

### Climbing Stairs

```cpp
// How many ways to reach step n (take 1 or 2 steps at a time)?
int climbStairs(int n) {
    if (n <= 2) return n;
    int a = 1, b = 2;
    for (int i = 3; i <= n; i++) { int c = a + b; a = b; b = c; }
    return b;
}
```

### House Robber

```cpp
// Rob non-adjacent houses for max value
int rob(vector<int>& nums) {
    int prev2 = 0, prev1 = 0;
    for (int x : nums) {
        int curr = max(prev1, prev2 + x);
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```

### Longest Increasing Subsequence (LIS)

```cpp
// O(n²)
int lis(vector<int>& nums) {
    int n = nums.size();
    vector<int> dp(n, 1);
    int result = 1;
    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++)
            if (nums[j] < nums[i]) dp[i] = max(dp[i], dp[j] + 1);
        result = max(result, dp[i]);
    }
    return result;
}

// O(n log n) with patience sorting
int lisOpt(vector<int>& nums) {
    vector<int> tails;
    for (int x : nums) {
        auto it = lower_bound(tails.begin(), tails.end(), x);
        if (it == tails.end()) tails.push_back(x);
        else *it = x;
    }
    return tails.size();
}
```

## 2D DP Problems

### Unique Paths

```cpp
// Grid m×n, move only right or down, count paths from top-left to bottom-right
int uniquePaths(int m, int n) {
    vector<vector<int>> dp(m, vector<int>(n, 1));
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            dp[i][j] = dp[i-1][j] + dp[i][j-1];
    return dp[m-1][n-1];
}
```

### Longest Common Subsequence (LCS)

```cpp
int lcs(string a, string b) {
    int m = a.size(), n = b.size();
    vector<vector<int>> dp(m+1, vector<int>(n+1, 0));
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++)
            dp[i][j] = (a[i-1] == b[j-1]) ? dp[i-1][j-1] + 1
                                            : max(dp[i-1][j], dp[i][j-1]);
    return dp[m][n];
}
```

### Edit Distance

```cpp
int editDistance(string word1, string word2) {
    int m = word1.size(), n = word2.size();
    vector<vector<int>> dp(m+1, vector<int>(n+1));
    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++)
            dp[i][j] = (word1[i-1] == word2[j-1])
                ? dp[i-1][j-1]
                : 1 + min({dp[i-1][j], dp[i][j-1], dp[i-1][j-1]});
    return dp[m][n];
}
```

## Knapsack Patterns

### 0/1 Knapsack

```cpp
// n items, each with weight and value. Capacity W. Maximize value.
int knapsack(vector<int>& weights, vector<int>& values, int W) {
    int n = weights.size();
    vector<int> dp(W+1, 0);
    for (int i = 0; i < n; i++)
        for (int w = W; w >= weights[i]; w--)   // reverse to avoid reuse
            dp[w] = max(dp[w], dp[w - weights[i]] + values[i]);
    return dp[W];
}
```

### Unbounded Knapsack (items can be reused)

```cpp
int unbounded(vector<int>& weights, vector<int>& values, int W) {
    vector<int> dp(W+1, 0);
    for (int w = 1; w <= W; w++)
        for (int i = 0; i < weights.size(); i++)
            if (weights[i] <= w)
                dp[w] = max(dp[w], dp[w - weights[i]] + values[i]);
    return dp[W];
}
```

### Coin Change

```cpp
// Minimum coins to make amount
int coinChange(vector<int>& coins, int amount) {
    vector<int> dp(amount+1, INT_MAX);
    dp[0] = 0;
    for (int i = 1; i <= amount; i++)
        for (int c : coins)
            if (c <= i && dp[i-c] != INT_MAX)
                dp[i] = min(dp[i], dp[i-c] + 1);
    return dp[amount] == INT_MAX ? -1 : dp[amount];
}

// Number of ways to make amount
int coinWays(vector<int>& coins, int amount) {
    vector<int> dp(amount+1, 0);
    dp[0] = 1;
    for (int c : coins)
        for (int i = c; i <= amount; i++)
            dp[i] += dp[i-c];
    return dp[amount];
}
```

## DP Design Framework

1. **Define state**: what does `dp[i]` (or `dp[i][j]`) represent?
2. **Recurrence**: how does `dp[i]` relate to smaller subproblems?
3. **Base case**: what are the smallest subproblem answers?
4. **Direction**: fill bottom-up in the right order
5. **Answer**: which cell contains the final answer?
