# Hashing

## Hash Map and Hash Set

```cpp
#include <unordered_map>
#include <unordered_set>

// Hash map — O(1) average insert/lookup/delete
unordered_map<string, int> freq;
freq["apple"]++;
freq.count("apple");    // 1 if exists, 0 if not
freq.find("apple");     // iterator, or .end() if not found
freq.erase("apple");
freq.size();

// Iterate
for (auto& [key, val] : freq) {
    cout << key << ": " << val << "\n";
}

// Hash set — O(1) average membership test
unordered_set<int> seen;
seen.insert(5);
seen.count(5);          // 1 if present
seen.erase(5);
```

## Ordered vs Unordered

```cpp
// map — sorted keys, O(log n) operations
map<string, int> ordered;

// unordered_map — hash-based, O(1) average, O(n) worst case
unordered_map<string, int> hashed;
```

Use `unordered_map` by default. Use `map` when you need sorted iteration or range queries.

## Custom Hash for Complex Keys

```cpp
// Pair hash
struct PairHash {
    size_t operator()(const pair<int,int>& p) const {
        return hash<long long>()(((long long)p.first << 32) | (unsigned)p.second);
    }
};
unordered_map<pair<int,int>, int, PairHash> grid;

// String hash (built-in)
unordered_map<string, int> strMap;  // works out of the box

// Tuple hash (C++)
struct TupleHash {
    template <class T>
    size_t operator()(const T& t) const {
        auto h1 = hash<tuple_element_t<0,T>>{}(get<0>(t));
        auto h2 = hash<tuple_element_t<1,T>>{}(get<1>(t));
        return h1 ^ (h2 << 1);
    }
};
```

## Common Patterns

### Frequency Count

```cpp
// Count word frequencies
vector<string> words = {"apple","banana","apple","cherry","banana","apple"};
unordered_map<string, int> freq;
for (const auto& w : words) freq[w]++;

// Find most common
auto it = max_element(freq.begin(), freq.end(),
    [](auto& a, auto& b){ return a.second < b.second; });
cout << it->first << ": " << it->second << "\n";
```

### Two Sum

```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    unordered_map<int,int> seen;  // value → index
    for (int i = 0; i < nums.size(); i++) {
        int complement = target - nums[i];
        if (seen.count(complement)) return {seen[complement], i};
        seen[nums[i]] = i;
    }
    return {};
}
```

### Subarray Sum = K (Prefix Sum + Map)

```cpp
int subarraySum(vector<int>& nums, int k) {
    unordered_map<int,int> prefixCount;
    prefixCount[0] = 1;
    int sum = 0, result = 0;
    for (int x : nums) {
        sum += x;
        result += prefixCount[sum - k];
        prefixCount[sum]++;
    }
    return result;
}
```

### Detect Duplicate Within K Distance

```cpp
bool containsNearbyDuplicate(vector<int>& nums, int k) {
    unordered_map<int,int> lastSeen;  // value → last index
    for (int i = 0; i < nums.size(); i++) {
        if (lastSeen.count(nums[i]) && i - lastSeen[nums[i]] <= k)
            return true;
        lastSeen[nums[i]] = i;
    }
    return false;
}
```

### Group by Hash Key

```cpp
// Group anagrams: key = sorted string
vector<vector<string>> groupAnagrams(vector<string>& strs) {
    unordered_map<string, vector<string>> groups;
    for (const auto& s : strs) {
        string key = s;
        sort(key.begin(), key.end());
        groups[key].push_back(s);
    }
    vector<vector<string>> result;
    for (auto& [k, v] : groups) result.push_back(v);
    return result;
}
```

## Rolling Hash

Used in Rabin-Karp, polynomial hashing, substring matching.

```cpp
// Polynomial rolling hash
long long rollingHash(const string& s) {
    const long long BASE = 31, MOD = 1e9 + 7;
    long long h = 0, power = 1;
    for (char c : s) {
        h = (h + (c - 'a' + 1) * power) % MOD;
        power = power * BASE % MOD;
    }
    return h;
}
```

## Hash Collisions

- Load factor > 0.75 triggers rehashing (doubles capacity)
- Worst case O(n) if many keys collide to same bucket
- In competitive programming: use custom hash or `map` to avoid anti-hash test cases

```cpp
// Custom hash to avoid worst-case attacks
struct SafeHash {
    static uint64_t splitmix64(uint64_t x) {
        x += 0x9e3779b97f4a7c15; x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9;
        x = (x ^ (x >> 27)) * 0x94d049bb133111eb; return x ^ (x >> 31);
    }
    size_t operator()(uint64_t x) const {
        static const uint64_t FIXED_RANDOM = chrono::steady_clock::now().time_since_epoch().count();
        return splitmix64(x + FIXED_RANDOM);
    }
};
unordered_map<int, int, SafeHash> safe_map;
```
