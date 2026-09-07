# Trees

Un arbol tiene nodos conectados por relaciones padre/hijo.

```text
node:
    value
    left
    right
```

## DFS

Depth-first search baja por una rama antes de probar otra.

### Preorder

```text
function preorder(node):
    if node is null:
        return

    visit node
    preorder(node.left)
    preorder(node.right)
```

### Inorder

```text
function inorder(node):
    if node is null:
        return

    inorder(node.left)
    visit node
    inorder(node.right)
```

En un BST, inorder produce valores ordenados.

### Postorder

```text
function postorder(node):
    if node is null:
        return

    postorder(node.left)
    postorder(node.right)
    visit node
```

Sirve cuando necesitas calcular hijos antes que padre.

## BFS / Level Order

```text
if root is null:
    return empty list

queue = [root]
result = empty list

while queue is not empty:
    level_size = size of queue
    level = empty list

    repeat level_size times:
        node = dequeue
        add node.value to level

        if node.left exists:
            enqueue node.left
        if node.right exists:
            enqueue node.right

    add level to result
```

## Binary Search Tree

En un BST:

```text
left subtree values < node.value < right subtree values
```

Validar BST:

```text
function isValid(node, low, high):
    if node is null:
        return true

    if node.value <= low or node.value >= high:
        return false

    return isValid(node.left, low, node.value)
       and isValid(node.right, node.value, high)
```

## Tree Height

```text
function height(node):
    if node is null:
        return 0

    return 1 + max(height(node.left), height(node.right))
```

## Como escoger recorrido

| Pista | Recorrido |
|---|---|
| procesar por niveles | BFS |
| buscar camino | DFS |
| hijos antes que padre | postorder |
| BST en orden | inorder |
| construir/copiar arbol | preorder |
