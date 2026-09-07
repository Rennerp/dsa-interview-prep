# Tries

Un trie es un arbol para guardar palabras por prefijos.

Cada nodo representa un caracter dentro de un camino.

```text
node:
    children = map from char to node
    is_word = false
```

## Insert

```text
current = root

for each char in word:
    if char is not in current.children:
        current.children[char] = new node

    current = current.children[char]

current.is_word = true
```

## Search Word

```text
current = root

for each char in word:
    if char is not in current.children:
        return false

    current = current.children[char]

return current.is_word
```

## Starts With

```text
current = root

for each char in prefix:
    if char is not in current.children:
        return false

    current = current.children[char]

return true
```

## Wildcard Search

Cuando `.` puede representar cualquier caracter:

```text
function search(node, index):
    if index == length(word):
        return node.is_word

    char = word[index]

    if char != '.':
        if char not in node.children:
            return false
        return search(node.children[char], index + 1)

    for each child in node.children:
        if search(child, index + 1):
            return true

    return false
```

## Word Search II

Combina trie + backtracking.

```text
build trie from words

for each cell in board:
    dfs(cell, trie_root)

function dfs(cell, trie_node):
    if cell is invalid or visited:
        return

    char = board[cell]
    if char not in trie_node.children:
        return

    next_node = trie_node.children[char]
    if next_node.is_word:
        save word

    mark cell visited
    dfs(up, next_node)
    dfs(down, next_node)
    dfs(left, next_node)
    dfs(right, next_node)
    unmark cell
```

## Complejidad

| Operacion | Tiempo |
|---|---:|
| insert word | O(length of word) |
| search word | O(length of word) |
| startsWith | O(length of prefix) |

## Como reconocer trie

| Pista | Trie |
|---|---|
| prefijos | si |
| autocomplete | si |
| diccionario de palabras | si |
| buscar muchas palabras en grid | si |
| wildcard por caracter | a veces |
