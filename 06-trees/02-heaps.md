# Heaps

A heap is a complete binary tree where the parent is always larger (max-heap) or smaller (min-heap) than its children. Typically implemented as an array.

## Heap Array Representation

```
Index:   0   1   2   3   4   5   6
Value:  [10,  9,  8,  7,  6,  3,  2]
         ^
       root

Parent of i:     (i-1)/2
Left child of i: 2*i + 1
Right child of i: 2*i + 2
```

## Manual Max-Heap in C++

```cpp
class MaxHeap {
    vector<int> data;

    void bubbleUp(int i) {
        while (i > 0) {
            int parent = (i - 1) / 2;
            if (data[parent] < data[i]) {
                swap(data[parent], data[i]);
                i = parent;
            } else break;
        }
    }

    void bubbleDown(int i) {
        int n = data.size();
        while (true) {
            int largest = i;
            int left = 2*i+1, right = 2*i+2;
            if (left  < n && data[left]  > data[largest]) largest = left;
            if (right < n && data[right] > data[largest]) largest = right;
            if (largest == i) break;
            swap(data[i], data[largest]);
            i = largest;
        }
    }

public:
    void push(int val) { data.push_back(val); bubbleUp(data.size()-1); }

    int top() { return data[0]; }

    void pop() {
        data[0] = data.back();
        data.pop_back();
        if (!data.empty()) bubbleDown(0);
    }

    bool empty() { return data.empty(); }
    int size()   { return data.size(); }
};
```

## STL priority_queue

```cpp
#include <queue>

// Max-heap (default)
priority_queue<int> maxPQ;

// Min-heap
priority_queue<int, vector<int>, greater<int>> minPQ;

// Custom struct min-heap
struct Task { int priority, id; };
auto cmp = [](Task& a, Task& b){ return a.priority > b.priority; };  // min by priority
priority_queue<Task, vector<Task>, decltype(cmp)> taskQueue(cmp);
```

## Heapify — O(n) Heap Construction

```cpp
void heapify(vector<int>& arr) {
    int n = arr.size();
    // Start from last non-leaf and bubble down
    for (int i = n/2 - 1; i >= 0; i--) {
        // bubbleDown(arr, i, n)
    }
}
// Building heap is O(n), not O(n log n)
```

## Key Heap Problems

### Kth Largest Element

```cpp
// O(n log k) — min-heap of size k
int findKthLargest(vector<int>& nums, int k) {
    priority_queue<int, vector<int>, greater<int>> minPQ;
    for (int x : nums) {
        minPQ.push(x);
        if (minPQ.size() > k) minPQ.pop();
    }
    return minPQ.top();
}

// Alternative: O(n) average with nth_element
nth_element(nums.begin(), nums.begin() + k - 1, nums.end(), greater<int>());
return nums[k-1];
```

### Top K Frequent Elements

```cpp
vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    for (int x : nums) freq[x]++;

    // Min-heap of (frequency, value)
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
    for (auto& [val, cnt] : freq) {
        pq.push({cnt, val});
        if (pq.size() > k) pq.pop();
    }

    vector<int> result;
    while (!pq.empty()) { result.push_back(pq.top().second); pq.pop(); }
    return result;
}
```

### Merge K Sorted Arrays

```cpp
vector<int> mergeKSorted(vector<vector<int>>& arrays) {
    // (value, arrayIndex, elementIndex)
    priority_queue<tuple<int,int,int>, vector<tuple<int,int,int>>, greater<>> pq;

    for (int i = 0; i < arrays.size(); i++)
        if (!arrays[i].empty())
            pq.push({arrays[i][0], i, 0});

    vector<int> result;
    while (!pq.empty()) {
        auto [val, arr, idx] = pq.top(); pq.pop();
        result.push_back(val);
        if (idx + 1 < arrays[arr].size())
            pq.push({arrays[arr][idx+1], arr, idx+1});
    }
    return result;
}
```

### Find Median from Data Stream

```cpp
class MedianFinder {
    priority_queue<int> lower;                              // max-heap: lower half
    priority_queue<int, vector<int>, greater<int>> upper;  // min-heap: upper half

public:
    void addNum(int num) {
        lower.push(num);
        upper.push(lower.top()); lower.pop();  // balance
        if (lower.size() < upper.size()) {
            lower.push(upper.top()); upper.pop();
        }
    }

    double findMedian() {
        if (lower.size() > upper.size()) return lower.top();
        return (lower.top() + upper.top()) / 2.0;
    }
};
```

## Complexity

| Operation | Binary Heap |
|-----------|-------------|
| Insert | O(log n) |
| Delete max/min | O(log n) |
| Peek max/min | O(1) |
| Build from array | O(n) |
| Search | O(n) |
