# Recursion & Backtracking

## Backtracking Template

```cpp
void backtrack(state, result, ...) {
    if (isComplete(state)) {
        result.push_back(state);
        return;
    }
    for (choice : choices) {
        if (isValid(choice)) {
            makeChoice(state, choice);       // choose
            backtrack(state, result, ...);   // explore
            undoChoice(state, choice);       // unchoose
        }
    }
}
```

## Subsets

```cpp
// All 2^n subsets
vector<vector<int>> subsets(vector<int>& nums) {
    vector<vector<int>> result;
    vector<int> current;

    function<void(int)> bt = [&](int start) {
        result.push_back(current);
        for (int i = start; i < nums.size(); i++) {
            current.push_back(nums[i]);   // choose
            bt(i + 1);                    // explore
            current.pop_back();           // unchoose
        }
    };
    bt(0);
    return result;
}

// Subsets with duplicates — sort first, skip duplicates
vector<vector<int>> subsetsWithDup(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> result;
    vector<int> current;

    function<void(int)> bt = [&](int start) {
        result.push_back(current);
        for (int i = start; i < nums.size(); i++) {
            if (i > start && nums[i] == nums[i-1]) continue;  // skip dup
            current.push_back(nums[i]);
            bt(i + 1);
            current.pop_back();
        }
    };
    bt(0);
    return result;
}
```

## Permutations

```cpp
// All n! permutations
vector<vector<int>> permutations(vector<int>& nums) {
    vector<vector<int>> result;
    sort(nums.begin(), nums.end());

    do {
        result.push_back(nums);
    } while (next_permutation(nums.begin(), nums.end()));

    return result;
}

// Custom backtracking approach
vector<vector<int>> permute(vector<int>& nums) {
    vector<vector<int>> result;
    function<void(int)> bt = [&](int start) {
        if (start == nums.size()) { result.push_back(nums); return; }
        for (int i = start; i < nums.size(); i++) {
            swap(nums[start], nums[i]);
            bt(start + 1);
            swap(nums[start], nums[i]);
        }
    };
    bt(0);
    return result;
}
```

## Combinations

```cpp
// All C(n,k) combinations
vector<vector<int>> combine(int n, int k) {
    vector<vector<int>> result;
    vector<int> current;

    function<void(int)> bt = [&](int start) {
        if (current.size() == k) { result.push_back(current); return; }
        // Pruning: need at least k-current.size() more elements
        for (int i = start; i <= n - (k - current.size()) + 1; i++) {
            current.push_back(i);
            bt(i + 1);
            current.pop_back();
        }
    };
    bt(1);
    return result;
}
```

## Combination Sum

```cpp
// Choose from candidates (with reuse) to sum to target
vector<vector<int>> combinationSum(vector<int>& candidates, int target) {
    sort(candidates.begin(), candidates.end());
    vector<vector<int>> result;
    vector<int> current;

    function<void(int, int)> bt = [&](int start, int remaining) {
        if (remaining == 0) { result.push_back(current); return; }
        for (int i = start; i < candidates.size(); i++) {
            if (candidates[i] > remaining) break;  // pruning
            current.push_back(candidates[i]);
            bt(i, remaining - candidates[i]);       // i: can reuse
            current.pop_back();
        }
    };
    bt(0, target);
    return result;
}
```

## N-Queens

```cpp
vector<vector<string>> solveNQueens(int n) {
    vector<vector<string>> result;
    vector<string> board(n, string(n, '.'));
    vector<bool> cols(n), diag1(2*n), diag2(2*n);

    function<void(int)> bt = [&](int row) {
        if (row == n) { result.push_back(board); return; }
        for (int col = 0; col < n; col++) {
            if (cols[col] || diag1[row-col+n] || diag2[row+col]) continue;
            cols[col] = diag1[row-col+n] = diag2[row+col] = true;
            board[row][col] = 'Q';
            bt(row + 1);
            board[row][col] = '.';
            cols[col] = diag1[row-col+n] = diag2[row+col] = false;
        }
    };
    bt(0);
    return result;
}
```

## Word Search

```cpp
bool wordSearch(vector<vector<char>>& board, string word) {
    int m = board.size(), n = board[0].size();
    vector<pair<int,int>> dirs = {{0,1},{0,-1},{1,0},{-1,0}};

    function<bool(int,int,int)> bt = [&](int r, int c, int idx) -> bool {
        if (idx == word.size()) return true;
        if (r<0 || r>=m || c<0 || c>=n || board[r][c] != word[idx]) return false;

        char tmp = board[r][c];
        board[r][c] = '#';   // mark visited
        for (auto [dr, dc] : dirs)
            if (bt(r+dr, c+dc, idx+1)) return true;
        board[r][c] = tmp;   // restore
        return false;
    };

    for (int r = 0; r < m; r++)
        for (int c = 0; c < n; c++)
            if (bt(r, c, 0)) return true;
    return false;
}
```

## Pruning Techniques

1. **Bound check**: stop early if remaining choices can't reach the goal
2. **Visited set**: avoid revisiting states
3. **Symmetry breaking**: sort input, skip equal siblings
4. **Feasibility check**: only recurse if current partial solution is valid
