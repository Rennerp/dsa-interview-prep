# Big-O Complexity Analysis

## What is Big-O?

Big-O describes how an algorithm's **time** or **space** grows relative to input size `n` as `n → ∞`. It describes the **worst case** upper bound.

## Complexity Classes (Best → Worst)

| Notation | Name | Example |
|----------|------|---------|
| O(1) | Constant | Array index lookup |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Single loop |
| O(n log n) | Linearithmic | Merge sort |
| O(n²) | Quadratic | Nested loops |
| O(n³) | Cubic | Triple nested loops |
| O(2ⁿ) | Exponential | Recursive subsets |
| O(n!) | Factorial | Permutations |

## Rules for Calculating Big-O

### Drop constants

```cpp
for (int i = 0; i < n; i++) { ... }   // O(n)
for (int i = 0; i < 3*n; i++) { ... } // still O(n)
```

### Drop lower-order terms

```cpp
// O(n² + n) → O(n²)
for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++) { ... }  // O(n²)
for (int i = 0; i < n; i++) { ... }      // + O(n)
```

### Sequential code → Add

```cpp
for (int i = 0; i < n; i++) { ... }  // O(n)
for (int j = 0; j < n; j++) { ... }  // O(n)
// Total: O(n) + O(n) = O(2n) → O(n)
```

### Nested code → Multiply

```cpp
for (int i = 0; i < n; i++)         // O(n)
    for (int j = 0; j < n; j++) { } // O(n)
// Total: O(n) × O(n) = O(n²)
```

### Logarithmic loops (halving each time)

```cpp
for (int i = 1; i < n; i *= 2) { }  // O(log n)
for (int i = n; i > 1; i /= 2) { }  // O(log n)
```

## Common Examples

```cpp
// O(1)
int first = arr[0];
std::unordered_map<int,int> m; m[key];

// O(log n)
int binarySearch(vector<int>& a, int t) {
    int lo = 0, hi = a.size() - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == t) return mid;
        else if (a[mid] < t) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}

// O(n)
int sum(vector<int>& a) {
    int s = 0;
    for (int x : a) s += x;
    return s;
}

// O(n log n)
sort(v.begin(), v.end());  // merge sort / introsort

// O(n²)
for (int i = 0; i < n; i++)
    for (int j = i+1; j < n; j++)
        if (a[i] > a[j]) swap(a[i], a[j]);

// O(2ⁿ) — all subsets
void subsets(vector<int>& a, int i, vector<int>& cur) {
    if (i == a.size()) { process(cur); return; }
    subsets(a, i+1, cur);          // skip a[i]
    cur.push_back(a[i]);
    subsets(a, i+1, cur);          // include a[i]
    cur.pop_back();
}
```

## Space Complexity

Space complexity counts **extra** memory used (not counting input).

```cpp
// O(1) space — only a few variables
int maxVal(vector<int>& a) {
    int mx = INT_MIN;
    for (int x : a) mx = max(mx, x);
    return mx;
}

// O(n) space — extra array
vector<int> doubled(vector<int>& a) {
    vector<int> res(a.size());      // O(n) extra
    for (int i = 0; i < a.size(); i++) res[i] = a[i] * 2;
    return res;
}

// O(n) space — recursive call stack
int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);    // n stack frames
}
```

## Amortized Analysis

Some operations are occasionally expensive but cheap on average.

**`vector::push_back`**: usually O(1), but O(n) when it resizes (doubles capacity). Over n pushes: total work is O(n), so amortized O(1) per push.

## Recurrence Relations

For recursive algorithms:

| Recurrence | Solution | Example |
|-----------|----------|---------|
| T(n) = T(n/2) + O(1) | O(log n) | Binary search |
| T(n) = T(n-1) + O(1) | O(n) | Linear recursion |
| T(n) = 2T(n/2) + O(n) | O(n log n) | Merge sort |
| T(n) = 2T(n-1) + O(1) | O(2ⁿ) | Naive fibonacci |

## Interview Tips

- Always state your complexity **before** coding, then verify after.
- Consider both **time** and **space** complexity.
- If you can't think of a better algorithm, state what you have and its complexity.
- O(n log n) is usually optimal for comparison-based sorting.
- Hash maps trade O(n) space for O(1) average lookup — often the key insight.
