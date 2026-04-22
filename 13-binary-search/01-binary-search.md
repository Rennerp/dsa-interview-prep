# Binary Search

## Classic Binary Search

```cpp
// Returns index of target, or -1 if not found
int binarySearch(vector<int>& nums, int target) {
    int left = 0, right = nums.size() - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;  // avoids overflow
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

## Lower Bound — First element ≥ target

```cpp
// Returns index of first element >= target
int lowerBound(vector<int>& nums, int target) {
    int left = 0, right = nums.size();   // note: right = size (exclusive)
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] < target) left = mid + 1;
        else right = mid;
    }
    return left;  // left == right when done
}
// Same as: lower_bound(nums.begin(), nums.end(), target) - nums.begin()
```

## Upper Bound — First element > target

```cpp
// Returns index of first element > target
int upperBound(vector<int>& nums, int target) {
    int left = 0, right = nums.size();
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] <= target) left = mid + 1;
        else right = mid;
    }
    return left;
}
// Same as: upper_bound(nums.begin(), nums.end(), target) - nums.begin()
```

## Search on Answer (Binary Search on Value Space)

Instead of searching in a sorted array, binary search on the **answer range** when the answer has a monotone property.

```cpp
// Minimum capacity to ship all packages in D days
// Binary search on capacity: lo = max(weights), hi = sum(weights)
int shipWithinDays(vector<int>& weights, int D) {
    int lo = *max_element(weights.begin(), weights.end());
    int hi = accumulate(weights.begin(), weights.end(), 0);

    auto canShip = [&](int capacity) {
        int days = 1, load = 0;
        for (int w : weights) {
            if (load + w > capacity) { days++; load = 0; }
            load += w;
        }
        return days <= D;
    };

    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canShip(mid)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}
```

## Rotated Sorted Array

```cpp
// Find target in rotated sorted array
int searchRotated(vector<int>& nums, int target) {
    int left = 0, right = nums.size() - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;

        // Left half is sorted
        if (nums[left] <= nums[mid]) {
            if (nums[left] <= target && target < nums[mid]) right = mid - 1;
            else left = mid + 1;
        } else {  // Right half is sorted
            if (nums[mid] < target && target <= nums[right]) left = mid + 1;
            else right = mid - 1;
        }
    }
    return -1;
}

// Find minimum in rotated sorted array
int findMin(vector<int>& nums) {
    int left = 0, right = nums.size() - 1;
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] > nums[right]) left = mid + 1;
        else right = mid;
    }
    return nums[left];
}
```

## Binary Search on 2D Matrix

```cpp
// Matrix where each row is sorted and first of each row > last of previous
bool searchMatrix(vector<vector<int>>& matrix, int target) {
    int m = matrix.size(), n = matrix[0].size();
    int lo = 0, hi = m * n - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        int val = matrix[mid / n][mid % n];
        if (val == target) return true;
        else if (val < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return false;
}
```

## Template: Binary Search on Monotone Predicate

```cpp
// Find minimum x in [lo, hi] such that predicate(x) is true
// Assumes predicate is: false, false, ..., false, TRUE, TRUE, ...
int binarySearchTemplate(int lo, int hi, auto predicate) {
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (predicate(mid)) hi = mid;
        else lo = mid + 1;
    }
    return lo;  // lo == hi
}
```

## Common "Search on Answer" Problems

| Problem | lo | hi | Predicate |
|---------|----|----| ----------|
| Min capacity to ship in D days | max(w) | sum(w) | canShip(capacity) |
| Koko eating bananas | 1 | max(piles) | canFinish(speed) |
| Split array largest sum | max(a) | sum(a) | canSplit(maxSum) |
| Sqrt of x | 1 | x | mid*mid > x |
| Median of sorted arrays | — | — | count(≤x) ≥ half |

## STL Binary Search

```cpp
#include <algorithm>
vector<int> v = {1, 3, 5, 7, 9};

binary_search(v.begin(), v.end(), 5);          // true/false
lower_bound(v.begin(), v.end(), 5);            // iterator to first ≥ 5
upper_bound(v.begin(), v.end(), 5);            // iterator to first > 5
equal_range(v.begin(), v.end(), 5);            // pair of [lower, upper)
```
