# String Techniques

## Core Operations

```cpp
string s = "Hello, World!";

s.length()                  // 13
s.substr(7, 5)              // "World"
s.find("World")             // 7, or string::npos
s.rfind("l")                // last 'l'
s[i]                        // char access
s.push_back('!')            // append char
s += " more"                // append string

// Reverse
reverse(s.begin(), s.end());

// Sort characters
sort(s.begin(), s.end());

// Convert case
transform(s.begin(), s.end(), s.begin(), ::tolower);
transform(s.begin(), s.end(), s.begin(), ::toupper);
```

## Character Classification

```cpp
#include <cctype>
isalpha(c)    // letter
isdigit(c)    // 0-9
isalnum(c)    // letter or digit
islower(c)    // lowercase letter
isupper(c)    // uppercase letter
isspace(c)    // whitespace
tolower(c)    // 'A' → 'a'
toupper(c)    // 'a' → 'A'
```

## Frequency Count

```cpp
// Count character frequencies
unordered_map<char, int> freq;
for (char c : s) freq[c]++;

// Or use array for lowercase letters only (faster)
vector<int> count(26, 0);
for (char c : s) count[c - 'a']++;
```

## Anagram Check

```cpp
bool isAnagram(string a, string b) {
    if (a.size() != b.size()) return false;
    vector<int> count(26, 0);
    for (char c : a) count[c - 'a']++;
    for (char c : b) count[c - 'a']--;
    for (int x : count) if (x != 0) return false;
    return true;
}
```

## Palindrome Check

```cpp
bool isPalindrome(string s) {
    int left = 0, right = s.size() - 1;
    while (left < right) {
        if (s[left] != s[right]) return false;
        left++; right--;
    }
    return true;
}

// Alphanumeric only, case-insensitive
bool isPalindromeClean(string s) {
    int left = 0, right = s.size() - 1;
    while (left < right) {
        while (left < right && !isalnum(s[left])) left++;
        while (left < right && !isalnum(s[right])) right--;
        if (tolower(s[left]) != tolower(s[right])) return false;
        left++; right--;
    }
    return true;
}
```

## KMP Algorithm — Pattern Matching O(n+m)

```cpp
// Build failure function (prefix table)
vector<int> buildLPS(const string& pattern) {
    int m = pattern.size();
    vector<int> lps(m, 0);
    int len = 0, i = 1;
    while (i < m) {
        if (pattern[i] == pattern[len]) {
            lps[i++] = ++len;
        } else if (len) {
            len = lps[len - 1];
        } else {
            lps[i++] = 0;
        }
    }
    return lps;
}

// Find all occurrences of pattern in text
vector<int> kmpSearch(const string& text, const string& pattern) {
    vector<int> lps = buildLPS(pattern);
    vector<int> matches;
    int i = 0, j = 0;
    while (i < text.size()) {
        if (text[i] == pattern[j]) { i++; j++; }
        if (j == pattern.size()) {
            matches.push_back(i - j);
            j = lps[j - 1];
        } else if (i < text.size() && text[i] != pattern[j]) {
            j ? (j = lps[j - 1]) : i++;
        }
    }
    return matches;
}
```

## Sliding Window on Strings

```cpp
// Minimum window substring containing all chars of t
string minWindow(string s, string t) {
    unordered_map<char, int> need, have;
    for (char c : t) need[c]++;
    int formed = 0, required = need.size();
    int left = 0, minLen = INT_MAX, minLeft = 0;

    for (int right = 0; right < s.size(); right++) {
        char c = s[right];
        have[c]++;
        if (need.count(c) && have[c] == need[c]) formed++;

        while (formed == required) {
            if (right - left + 1 < minLen) {
                minLen = right - left + 1;
                minLeft = left;
            }
            char lc = s[left++];
            have[lc]--;
            if (need.count(lc) && have[lc] < need[lc]) formed--;
        }
    }
    return minLen == INT_MAX ? "" : s.substr(minLeft, minLen);
}
```

## String Hashing (Rolling Hash)

Used in Rabin-Karp for O(n+m) pattern matching.

```cpp
// Hash a string mod p
long long hashStr(const string& s, long long base = 31, long long mod = 1e9+7) {
    long long h = 0, power = 1;
    for (char c : s) {
        h = (h + (c - 'a' + 1) * power) % mod;
        power = power * base % mod;
    }
    return h;
}
```

## Common String Patterns

| Problem | Technique |
|---------|-----------|
| Anagram/permutation | Character frequency array |
| Palindrome | Two pointers |
| Longest substring | Sliding window + set/map |
| Pattern search | KMP, Rabin-Karp |
| Repeated substring | String hashing or KMP |
| String parsing | `istringstream`, `getline` |
| Encode/decode | Stack or custom delimiters |
