# Learning Roadmap

Esta es la ruta recomendada para usar el repo si tu objetivo es LeetCode primero y entrevistas despues.

## Fase 0: Mecanica basica

Objetivo: dejar de bloquearte en problemas Easy por control de flujo, indices o estado.

Lee:

1. [Basic Mechanics](./basic-mechanics.md)
2. [State and Candidates](./state-and-candidates.md)
3. [Data Structures By Operation](./data-structures-by-operation.md)
4. [Problem Solving Loop](./problem-solving-loop.md)

Practica:

- recorrer un input;
- construir un resultado;
- contar;
- mantener minimo/maximo;
- manejar `empty OR better`;
- clasificar con `if / else if / else`.

Puedes avanzar cuando:

```text
Puedes explicar que guarda cada variable en tu solucion.
```

## Fase 1: Complejidad

Objetivo: entender por que una solucion es lenta o buena.

Lee:

1. [Big-O](../01-complexity/01-big-o.md)
2. [Complexity Exercises](../01-complexity/exercises.md)

Puedes avanzar cuando:

```text
Puedes mirar loops y decir tiempo/espacio sin adivinar.
```

## Fase 2: Arrays y strings basicos

Objetivo: resolver Easy sin depender de soluciones.

Lee:

1. [Array Techniques](../02-arrays/01-techniques.md)
2. [String Techniques](../03-strings/01-techniques.md)

Practica primero:

- Build Array From Permutation
- Concatenation of Array
- Running Sum
- Richest Customer Wealth
- Find Minimum
- Second Largest
- Merge Strings Alternately
- Defanging an IP Address
- Goal Parser Interpretation
- Shuffle String
- Greatest Common Divisor of Strings

Puedes avanzar cuando:

```text
Ves un problema Easy y puedes decir:
"esto es recorrer/construir/contar/mantener estado".
```

## Fase 3: Patrones base de entrevista

Objetivo: reconocer patrones comunes.

Orden:

1. Hashing
2. Two pointers
3. Sliding window
4. Prefix sums
5. Binary search
6. Sorting

Puedes avanzar cuando:

```text
Puedes explicar por que elegiste el patron y cual era la fuerza bruta.
```

## Fase 4: Estructuras de datos

Objetivo: entender estructuras por operaciones, no por memoria.

Orden:

1. Stack
2. Queue / Deque
3. Linked List
4. Trees
5. Heap
6. Graphs
7. Trie

Puedes avanzar cuando:

```text
Puedes decir que operacion hace barata cada estructura.
```

## Fase 5: Patrones avanzados

Objetivo: resolver problemas donde debes disenar estados o explorar decisiones.

Orden:

1. Recursion
2. Backtracking
3. Greedy
4. Dynamic Programming

Puedes avanzar cuando:

```text
Puedes definir estado, decision, transicion o criterio greedy en palabras.
```

## Fase 6: Entrevistas

Objetivo: comunicar mientras resuelves.

Practica:

- explicar fuerza bruta;
- optimizar con una razon;
- decir complejidad;
- probar casos borde;
- hablar mientras corriges.

Lee:

1. [Problem-Solving Framework](../15-interview-patterns/02-problem-solving-framework.md)
2. [Pattern Decision Tree](../15-interview-patterns/pattern-decision-tree.md)

## Como repetir

Para cada problema que te cueste:

```text
Dia 1: resolver con ayuda
Dia 2: reescribir explicacion sin codigo
Dia 4: resolver sin mirar
Dia 7: resolver otra variante del mismo patron
```
