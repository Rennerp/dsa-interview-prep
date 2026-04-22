# Array Techniques

## Two Pointers

Use two indices moving toward or away from each other. Eliminates a nested loop — turns O(n²) into O(n).

### Opposite-direction (sorted array)

```cpp
// Two Sum II — find pair summing to target in sorted array
vector<int> twoSum(vector<int>& nums, int target) {
    int left = 0, right = nums.size() - 1;
    while (left < right) {
        int sum = nums[left] + nums[right];
        if (sum == target) return {left + 1, right + 1};
        else if (sum < target) left++;
        else right--;
    }
    return {};
}
```

### Same-direction (fast/slow)

```cpp
// Remove duplicates from sorted array in-place, return new length
int removeDuplicates(vector<int>& nums) {
    if (nums.empty()) return 0;
    int slow = 0;
    for (int fast = 1; fast < nums.size(); fast++) {
        if (nums[fast] != nums[slow]) {
            nums[++slow] = nums[fast];
        }
    }
    return slow + 1;
}
```

## Sliding Window

Maintain a window `[left, right]` that slides through the array. O(n) instead of O(n²) or O(n³).

### Fixed-size window

```cpp
// Maximum sum subarray of size k
int maxSumSubarray(vector<int>& nums, int k) {
    int windowSum = 0;
    for (int i = 0; i < k; i++) windowSum += nums[i];

    int maxSum = windowSum;
    for (int i = k; i < nums.size(); i++) {
        windowSum += nums[i] - nums[i - k];   // slide: add right, remove left
        maxSum = max(maxSum, windowSum);
    }
    return maxSum;
}
```

### Variable-size window

```cpp
// Longest substring without repeating characters
int lengthOfLongestSubstring(string s) {
    unordered_map<char, int> freq;
    int left = 0, maxLen = 0;

    for (int right = 0; right < s.size(); right++) {
        freq[s[right]]++;
        while (freq[s[right]] > 1) {   // shrink window if invalid
            freq[s[left]]--;
            if (freq[s[left]] == 0) freq.erase(s[left]);
            left++;
        }
        maxLen = max(maxLen, right - left + 1);
    }
    return maxLen;
}
```

## Prefix Sums

Precompute cumulative sums to answer range-sum queries in O(1).

```cpp
// Build prefix sum array
vector<int> buildPrefix(vector<int>& nums) {
    int n = nums.size();
    vector<int> prefix(n + 1, 0);
    for (int i = 0; i < n; i++)
        prefix[i + 1] = prefix[i] + nums[i];
    return prefix;
}

// Sum of nums[left..right] (inclusive, 0-indexed)
int rangeSum(vector<int>& prefix, int left, int right) {
    return prefix[right + 1] - prefix[left];
}
```

### Prefix sum + hash map: count subarrays with sum k

```cpp
int subarraySum(vector<int>& nums, int k) {
    unordered_map<int, int> count;
    count[0] = 1;   // empty prefix
    int sum = 0, result = 0;
    for (int x : nums) {
        sum += x;
        result += count[sum - k];   // subarray [j..i] has sum k
        count[sum]++;
    }
    return result;
}
```

## Kadane's Algorithm — Maximum Subarray

```cpp
// O(n) time, O(1) space
int maxSubArray(vector<int>& nums) {
    int current = nums[0], best = nums[0];
    for (int i = 1; i < nums.size(); i++) {
        current = max(nums[i], current + nums[i]);  // extend or restart
        best = max(best, current);
    }
    return best;
}
```

## Cyclic Sort (1..n arrays)

When array contains numbers 1..n, place each number at index `num-1` in O(n).

```cpp
void cyclicSort(vector<int>& nums) {
    int i = 0;
    while (i < nums.size()) {
        int correct = nums[i] - 1;
        if (nums[i] != nums[correct])
            swap(nums[i], nums[correct]);
        else
            i++;
    }
}

// Find missing number after cyclic sort
int findMissing(vector<int>& nums) {
    cyclicSort(nums);
    for (int i = 0; i < nums.size(); i++)
        if (nums[i] != i + 1) return i + 1;
    return nums.size() + 1;
}
```

## Useful Tricks

```cpp
// INT_MIN / INT_MAX
#include <climits>
int mn = INT_MAX, mx = INT_MIN;

// Avoid overflow in mid calculation
int mid = left + (right - left) / 2;   // NOT (left + right) / 2

// Check if index is valid
0 <= i && i < n

// Modular arithmetic to wrap around
int next = (i + 1) % n;

// XOR trick: find single number in array where all others appear twice
int single = 0;
for (int x : nums) single ^= x;
```
