# Greedy Algorithms

## What is Greedy?

Make the locally optimal choice at each step, hoping it leads to a globally optimal solution. Greedy works when the **greedy choice property** holds: a globally optimal solution can always be built from locally optimal choices.

**Key question:** Can I prove that never taking back a choice leads to optimum?

## Interval Scheduling

### Activity Selection (Maximum Non-overlapping Intervals)

```cpp
// Maximize number of non-overlapping intervals
// Greedy: always pick the interval that ends earliest
int maxActivities(vector<pair<int,int>>& intervals) {
    sort(intervals.begin(), intervals.end(),
         [](auto& a, auto& b){ return a.second < b.second; });  // sort by end

    int count = 1, lastEnd = intervals[0].second;
    for (int i = 1; i < intervals.size(); i++) {
        if (intervals[i].first >= lastEnd) {
            count++;
            lastEnd = intervals[i].second;
        }
    }
    return count;
}

// Minimum intervals to remove to make rest non-overlapping
int eraseOverlapIntervals(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end(),
         [](auto& a, auto& b){ return a[1] < b[1]; });
    int keep = 1, lastEnd = intervals[0][1];
    for (int i = 1; i < intervals.size(); i++) {
        if (intervals[i][0] >= lastEnd) { keep++; lastEnd = intervals[i][1]; }
    }
    return intervals.size() - keep;
}
```

### Merge Intervals

```cpp
vector<vector<int>> merge(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end());
    vector<vector<int>> result;

    for (auto& iv : intervals) {
        if (!result.empty() && iv[0] <= result.back()[1])
            result.back()[1] = max(result.back()[1], iv[1]);
        else
            result.push_back(iv);
    }
    return result;
}
```

### Meeting Rooms (Minimum Rooms)

```cpp
int minMeetingRooms(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end());
    priority_queue<int, vector<int>, greater<int>> endTimes;  // min-heap

    for (auto& iv : intervals) {
        if (!endTimes.empty() && endTimes.top() <= iv[0])
            endTimes.pop();   // reuse this room
        endTimes.push(iv[1]);
    }
    return endTimes.size();
}
```

## Greedy on Arrays

### Jump Game II — Minimum Jumps

```cpp
int jump(vector<int>& nums) {
    int jumps = 0, curEnd = 0, farthest = 0;
    for (int i = 0; i < nums.size() - 1; i++) {
        farthest = max(farthest, i + nums[i]);
        if (i == curEnd) {  // must jump here
            jumps++;
            curEnd = farthest;
        }
    }
    return jumps;
}
```

### Gas Station — Circular Route

```cpp
int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
    int total = 0, tank = 0, start = 0;
    for (int i = 0; i < gas.size(); i++) {
        int net = gas[i] - cost[i];
        total += net;
        tank += net;
        if (tank < 0) { start = i + 1; tank = 0; }  // reset start
    }
    return total >= 0 ? start : -1;
}
```

### Task Scheduler

```cpp
int leastInterval(vector<char>& tasks, int n) {
    vector<int> freq(26, 0);
    for (char c : tasks) freq[c - 'A']++;
    int maxFreq = *max_element(freq.begin(), freq.end());
    int maxCount = count(freq.begin(), freq.end(), maxFreq);

    // Slots = (maxFreq - 1) * (n + 1) + maxCount
    return max((int)tasks.size(), (maxFreq - 1) * (n + 1) + maxCount);
}
```

## Greedy on Strings

### Reorganize String

```cpp
// Rearrange so no two adjacent chars are the same
string reorganizeString(string s) {
    vector<int> freq(26, 0);
    for (char c : s) freq[c-'a']++;

    priority_queue<pair<int,char>> pq;
    for (int i = 0; i < 26; i++)
        if (freq[i]) pq.push({freq[i], 'a'+i});

    string result;
    while (pq.size() >= 2) {
        auto [f1, c1] = pq.top(); pq.pop();
        auto [f2, c2] = pq.top(); pq.pop();
        result += c1; result += c2;
        if (f1 > 1) pq.push({f1-1, c1});
        if (f2 > 1) pq.push({f2-1, c2});
    }
    if (!pq.empty()) {
        if (pq.top().first > 1) return "";
        result += pq.top().second;
    }
    return result;
}
```

## Huffman Coding Idea

Build optimal prefix code by always merging two lowest-frequency symbols.

```cpp
int minCostHuffman(vector<int>& freq) {
    priority_queue<int, vector<int>, greater<int>> pq(freq.begin(), freq.end());
    int totalCost = 0;
    while (pq.size() > 1) {
        int a = pq.top(); pq.pop();
        int b = pq.top(); pq.pop();
        totalCost += a + b;
        pq.push(a + b);
    }
    return totalCost;
}
```

## Greedy vs DP

| | Greedy | DP |
|-|--------|----|
| Choices | Make one choice, never revise | Considers all subproblems |
| Optimal substructure | Required | Required |
| Overlapping subproblems | Not needed | Required |
| Time complexity | Usually O(n log n) | Usually O(n²) or more |
| When correct | Provable greedy choice property | Optimal substructure + overlapping |

**Greedy fails** when local choices don't lead to global optimum. Classic failure: coin change with non-standard denominations.
