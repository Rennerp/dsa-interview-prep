# Stacks & Queues

## Stack

Un stack es LIFO: el ultimo en entrar es el primero en salir.

Operaciones:

```text
push(value)
top()
pop()
is_empty()
```

Usalo cuando necesitas recordar el ultimo elemento pendiente.

## Valid Parentheses

```text
stack = empty stack
matching = map of closing -> opening

for each char in s:
    if char is opening bracket:
        push char
    else:
        if stack is empty:
            return false
        if top of stack != matching[char]:
            return false
        pop

return stack is empty
```

## Monotonic Stack

Mantiene elementos en orden creciente o decreciente para encontrar "next greater" o "next smaller".

```text
stack = empty stack of indices
answer = array filled with default value

for i from 0 to n - 1:
    while stack is not empty and nums[i] is greater than nums[stack.top]:
        index = pop stack
        answer[index] = nums[i]

    push i
```

## Queue

Una queue es FIFO: el primero en entrar es el primero en salir.

Operaciones:

```text
enqueue(value)
front()
dequeue()
is_empty()
```

Usala en BFS o procesamiento por orden de llegada.

## Deque

Un deque permite agregar y quitar por ambos extremos.

Sirve para sliding window maximum.

```text
deque = empty deque of indices
answer = empty list

for right from 0 to n - 1:
    while deque is not empty and deque.front is outside window:
        remove front

    while deque is not empty and nums[deque.back] <= nums[right]:
        remove back

    add right to back

    if window has size k:
        append nums[deque.front] to answer
```

## Priority Queue / Heap

Un heap te permite sacar rapidamente el minimo o maximo.

Usalo para:

- top K;
- merge de listas ordenadas;
- scheduling;
- median from stream.

## Como escoger estructura

| Necesitas | Usa |
|---|---|
| ultimo pendiente | stack |
| orden de llegada | queue |
| max/min por ventana | deque |
| top K o prioridad | heap |
