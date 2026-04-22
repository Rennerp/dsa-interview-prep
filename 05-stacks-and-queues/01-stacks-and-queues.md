# Stacks & Queues

## Stack

LIFO — Last In, First Out.

```cpp
#include <stack>
stack<int> stk;

stk.push(1);     // [1]
stk.push(2);     // [1, 2]
stk.push(3);     // [1, 2, 3]
stk.top();       // 3
stk.pop();       // removes 3
stk.size();      // 2
stk.empty();     // false
```

### Classic Uses

- Function call stack / recursion simulation
- Balanced parentheses
- Undo/redo
- Monotonic stack problems

### Balanced Parentheses

```cpp
bool isValid(string s) {
    stack<char> stk;
    unordered_map<char,char> match = {{')', '('}, {']', '['}, {'}', '{'}};
    for (char c : s) {
        if (c == '(' || c == '[' || c == '{') {
            stk.push(c);
        } else {
            if (stk.empty() || stk.top() != match[c]) return false;
            stk.pop();
        }
    }
    return stk.empty();
}
```

### Monotonic Stack

Maintains a stack in increasing or decreasing order. Used for "next greater/smaller element" problems.

```cpp
// Next Greater Element for each position
vector<int> nextGreater(vector<int>& nums) {
    int n = nums.size();
    vector<int> result(n, -1);
    stack<int> stk;   // stack of indices

    for (int i = 0; i < n; i++) {
        while (!stk.empty() && nums[stk.top()] < nums[i]) {
            result[stk.top()] = nums[i];
            stk.pop();
        }
        stk.push(i);
    }
    return result;
}

// Largest Rectangle in Histogram
int largestRectangle(vector<int>& heights) {
    stack<int> stk;
    int maxArea = 0;
    heights.push_back(0);   // sentinel

    for (int i = 0; i < heights.size(); i++) {
        while (!stk.empty() && heights[stk.top()] > heights[i]) {
            int h = heights[stk.top()]; stk.pop();
            int w = stk.empty() ? i : i - stk.top() - 1;
            maxArea = max(maxArea, h * w);
        }
        stk.push(i);
    }
    return maxArea;
}
```

## Queue

FIFO — First In, First Out.

```cpp
#include <queue>
queue<int> q;

q.push(1);    // [1]
q.push(2);    // [1, 2]
q.push(3);    // [1, 2, 3]
q.front();    // 1
q.back();     // 3
q.pop();      // removes 1
q.size();     // 2
q.empty();    // false
```

### Deque (Double-ended Queue)

```cpp
#include <deque>
deque<int> dq;

dq.push_front(1);
dq.push_back(2);
dq.front();       // 1
dq.back();        // 2
dq.pop_front();
dq.pop_back();
```

### Sliding Window Maximum (Monotonic Deque)

```cpp
vector<int> maxSlidingWindow(vector<int>& nums, int k) {
    deque<int> dq;   // stores indices, front = max index
    vector<int> result;

    for (int i = 0; i < nums.size(); i++) {
        // Remove indices outside the window
        while (!dq.empty() && dq.front() < i - k + 1) dq.pop_front();
        // Remove indices whose values are less than nums[i]
        while (!dq.empty() && nums[dq.back()] < nums[i]) dq.pop_back();

        dq.push_back(i);
        if (i >= k - 1) result.push_back(nums[dq.front()]);
    }
    return result;
}
```

## Priority Queue (Heap)

```cpp
// Max-heap (default)
priority_queue<int> maxPQ;
maxPQ.push(3); maxPQ.push(1); maxPQ.push(4);
maxPQ.top();   // 4

// Min-heap
priority_queue<int, vector<int>, greater<int>> minPQ;

// Custom comparator
auto cmp = [](pair<int,int>& a, pair<int,int>& b) {
    return a.second > b.second;  // min-heap by second element
};
priority_queue<pair<int,int>, vector<pair<int,int>>, decltype(cmp)> pq(cmp);
```

### K Largest / Smallest Elements

```cpp
// K largest: use min-heap of size k
vector<int> kLargest(vector<int>& nums, int k) {
    priority_queue<int, vector<int>, greater<int>> minPQ;
    for (int x : nums) {
        minPQ.push(x);
        if (minPQ.size() > k) minPQ.pop();
    }
    vector<int> result;
    while (!minPQ.empty()) { result.push_back(minPQ.top()); minPQ.pop(); }
    return result;
}
```

## Stack-based Queue Implementation

```cpp
class MyQueue {
    stack<int> in, out;
    void transfer() {
        if (out.empty())
            while (!in.empty()) { out.push(in.top()); in.pop(); }
    }
public:
    void push(int x) { in.push(x); }
    int pop()   { transfer(); int v = out.top(); out.pop(); return v; }
    int peek()  { transfer(); return out.top(); }
    bool empty(){ return in.empty() && out.empty(); }
};
```

## Min Stack

```cpp
class MinStack {
    stack<int> stk, minStk;
public:
    void push(int val) {
        stk.push(val);
        minStk.push(minStk.empty() ? val : min(val, minStk.top()));
    }
    void pop()     { stk.pop(); minStk.pop(); }
    int top()      { return stk.top(); }
    int getMin()   { return minStk.top(); }
};
```
