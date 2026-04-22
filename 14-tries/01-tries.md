# Tries (Prefix Trees)

## What is a Trie?

A tree where each node represents a character. Common prefixes share branches. Used for efficient prefix-based operations on strings.

**Time complexity:** O(m) per operation where m = key length  
**Space:** O(ALPHABET × m × n) worst case

## Implementation

```cpp
struct TrieNode {
    TrieNode* children[26] = {};
    bool isEnd = false;
};

class Trie {
    TrieNode* root;

public:
    Trie() : root(new TrieNode()) {}

    void insert(const string& word) {
        TrieNode* node = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx])
                node->children[idx] = new TrieNode();
            node = node->children[idx];
        }
        node->isEnd = true;
    }

    bool search(const string& word) {
        TrieNode* node = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx]) return false;
            node = node->children[idx];
        }
        return node->isEnd;
    }

    bool startsWith(const string& prefix) {
        TrieNode* node = root;
        for (char c : prefix) {
            int idx = c - 'a';
            if (!node->children[idx]) return false;
            node = node->children[idx];
        }
        return true;
    }

    ~Trie() { deleteNode(root); }
private:
    void deleteNode(TrieNode* node) {
        if (!node) return;
        for (auto child : node->children) deleteNode(child);
        delete node;
    }
};
```

## Trie with HashMap Children (Flexible Alphabet)

```cpp
struct TrieNode {
    unordered_map<char, TrieNode*> children;
    bool isEnd = false;
};
```

## Word Dictionary with Wildcards

```cpp
class WordDictionary {
    TrieNode* root;

    bool dfs(TrieNode* node, const string& word, int i) {
        if (i == word.size()) return node->isEnd;
        char c = word[i];
        if (c == '.') {
            for (auto& [ch, child] : node->children)
                if (dfs(child, word, i + 1)) return true;
            return false;
        }
        if (!node->children.count(c)) return false;
        return dfs(node->children[c], word, i + 1);
    }

public:
    WordDictionary() : root(new TrieNode()) {}

    void addWord(const string& word) {
        TrieNode* node = root;
        for (char c : word) {
            if (!node->children.count(c))
                node->children[c] = new TrieNode();
            node = node->children[c];
        }
        node->isEnd = true;
    }

    bool search(const string& word) {
        return dfs(root, word, 0);
    }
};
```

## Word Search II (Trie + Backtracking)

```cpp
class Solution {
    struct TrieNode {
        TrieNode* ch[26] = {};
        string* word = nullptr;
    };

    TrieNode* root = new TrieNode();

    void insert(const string& w) {
        TrieNode* node = root;
        for (char c : w) {
            if (!node->ch[c-'a']) node->ch[c-'a'] = new TrieNode();
            node = node->ch[c-'a'];
        }
        node->word = const_cast<string*>(&w);
    }

public:
    vector<string> findWords(vector<vector<char>>& board, vector<string>& words) {
        for (const auto& w : words) insert(w);

        int m = board.size(), n = board[0].size();
        vector<string> result;

        function<void(int,int,TrieNode*)> dfs = [&](int r, int c, TrieNode* node) {
            if (r<0||r>=m||c<0||c>=n||board[r][c]=='#') return;
            char ch = board[r][c];
            TrieNode* next = node->ch[ch-'a'];
            if (!next) return;

            if (next->word) { result.push_back(*next->word); next->word = nullptr; }

            board[r][c] = '#';
            dfs(r+1,c,next); dfs(r-1,c,next);
            dfs(r,c+1,next); dfs(r,c-1,next);
            board[r][c] = ch;
        };

        for (int r = 0; r < m; r++)
            for (int c = 0; c < n; c++)
                dfs(r, c, root);

        return result;
    }
};
```

## Autocomplete System

```cpp
class AutocompleteSystem {
    TrieNode* root;
    string current;

    // DFS to collect all words in trie subtree
    void collect(TrieNode* node, string path, vector<pair<int,string>>& res) {
        if (!node) return;
        if (node->isEnd) res.push_back({node->count, path});
        for (int i = 0; i < 26; i++)
            if (node->children[i])
                collect(node->children[i], path + char('a'+i), res);
    }
    // ... (full implementation left as exercise)
};
```

## When to Use a Trie

- **Prefix search / autocomplete**: O(m) prefix lookup vs O(n×m) with array
- **Word validation with wildcards**: DFS through trie
- **Longest common prefix**: Walk until trie branches
- **IP routing tables**: Longest prefix match
- **Spell checker**: Find words close to a given word

## Complexity

| Operation | Trie | Hash Set |
|-----------|------|---------|
| Insert | O(m) | O(m) avg |
| Search | O(m) | O(m) avg |
| Starts with prefix | O(m) | O(n×m) |
| List all with prefix | O(m + output) | O(n×m) |
| Space | O(ALPHA × m × n) | O(m × n) |
