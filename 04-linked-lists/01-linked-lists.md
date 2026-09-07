# Linked Lists

Una linked list es una cadena de nodos. Cada nodo guarda un valor y una referencia al siguiente nodo.

```text
node:
    value
    next
```

## Recorrer una lista

```text
current = head

while current is not null:
    process current.value
    current = current.next
```

## Reverse Linked List

La idea es invertir enlaces uno por uno.

```text
previous = null
current = head

while current is not null:
    next_node = current.next
    current.next = previous
    previous = current
    current = next_node

return previous
```

Error comun: perder `current.next` antes de guardarlo.

## Fast and Slow Pointers

Usa dos punteros que avanzan a distinta velocidad.

### Detectar ciclo

```text
slow = head
fast = head

while fast is not null and fast.next is not null:
    slow = slow.next
    fast = fast.next.next

    if slow == fast:
        return true

return false
```

### Encontrar el medio

```text
slow = head
fast = head

while fast is not null and fast.next is not null:
    slow = slow.next
    fast = fast.next.next

return slow
```

## Dummy Head

Un dummy node simplifica borrar o insertar cerca del inicio.

```text
dummy.next = head
current = dummy

while current.next is not null:
    if current.next should be removed:
        current.next = current.next.next
    else:
        current = current.next

return dummy.next
```

## Merge Two Sorted Lists

```text
dummy = new node
tail = dummy

while list1 is not null and list2 is not null:
    if list1.value <= list2.value:
        tail.next = list1
        list1 = list1.next
    else:
        tail.next = list2
        list2 = list2.next

    tail = tail.next

tail.next = remaining non-empty list
return dummy.next
```

## Como escoger patron

| Pista | Patron |
|---|---|
| invertir enlaces | reverse |
| borrar nodos cerca del inicio | dummy head |
| ciclo, mitad, n desde final | fast/slow |
| listas ordenadas | merge |
| cache LRU | doubly linked list + map |
