# Recursion & Backtracking

Backtracking sirve cuando tienes que construir respuestas probando decisiones.

La estructura mental:

```text
choose
explore
undo
```

## Template

```text
function backtrack(state):
    if state is complete:
        save answer
        return

    for each choice in possible choices:
        if choice is invalid:
            continue

        apply choice
        backtrack(new state)
        undo choice
```

## Subsets

Cada elemento tiene dos opciones: incluir o no incluir.

```text
function dfs(index):
    if index == length(nums):
        save current subset
        return

    dfs(index + 1) without nums[index]

    add nums[index]
    dfs(index + 1) with nums[index]
    remove nums[index]
```

## Permutations

```text
function dfs():
    if current length == nums length:
        save current permutation
        return

    for each number in nums:
        if number is already used:
            continue

        mark number as used
        add number to current
        dfs()
        remove number from current
        unmark number
```

## Combinations

```text
function dfs(start):
    if current has k elements:
        save current
        return

    for value from start to n:
        add value
        dfs(value + 1)
        remove value
```

## Combination Sum

```text
function dfs(start, remaining):
    if remaining == 0:
        save current
        return

    if remaining < 0:
        return

    for i from start to length(candidates) - 1:
        add candidates[i]
        dfs(i, remaining - candidates[i])
        remove candidates[i]
```

## Word Search

```text
function dfs(row, col, index):
    if index == length(word):
        return true

    if position is invalid or board[row][col] != word[index]:
        return false

    mark cell as visited

    found = dfs(up, index + 1)
         or dfs(down, index + 1)
         or dfs(left, index + 1)
         or dfs(right, index + 1)

    unmark cell
    return found
```

## Como reconocer backtracking

| Pista | Backtracking |
|---|---|
| generar todas las respuestas | si |
| subsets, permutations, combinations | si |
| tablero / grid con decisiones | si |
| probar caminos | si |
| necesitas deshacer estado | si |
