# DSA Interview Prep

Repositorio personal para aprender **Data Structures & Algorithms (DSA)** desde cero, con una ruta progresiva y ejercicios orientados a entrevistas tecnicas.

La prioridad de este repo no es memorizar soluciones. La prioridad es aprender a reconocer patrones, explicar el razonamiento y resolver problemas sin sentirse perdido.

## Empieza aqui

Si DSA te cuesta, sigue este orden:

1. Lee [00-start-here/README.md](./00-start-here/README.md).
2. Revisa [00-start-here/repo-audit.md](./00-start-here/repo-audit.md) para entender que faltaba y como esta cubierto.
3. Usa [00-start-here/diagnostic.md](./00-start-here/diagnostic.md) cuando falles y no sepas que estudiar.
4. Sigue [00-start-here/learning-roadmap.md](./00-start-here/learning-roadmap.md).
5. Practica con [00-start-here/practice-ladder.md](./00-start-here/practice-ladder.md).
6. Aprende [00-start-here/state-and-candidates.md](./00-start-here/state-and-candidates.md).
7. Aprende [00-start-here/data-structures-by-operation.md](./00-start-here/data-structures-by-operation.md).
8. Lee [00-start-here/how-to-study-a-problem.md](./00-start-here/how-to-study-a-problem.md).
9. Usa el ciclo de estudio de [00-start-here/problem-solving-loop.md](./00-start-here/problem-solving-loop.md).
10. Marca avance en [00-start-here/progress-tracker.md](./00-start-here/progress-tracker.md).
11. Cuando resuelvas un problema, copia la estructura de [templates/problem-notes.md](./templates/problem-notes.md).
12. Guarda tus soluciones en `solutions/` usando carpetas por modulo.

## Arquitectura del repo

| Carpeta | Proposito |
|---|---|
| [00-start-here](./00-start-here/) | Diagnostico, fundamentos, roadmap y escalera de practica |
| [01-complexity](./01-complexity/) | Big-O, tiempo, espacio y recursion |
| [02-arrays](./02-arrays/) | Recorridos, candidatos, two pointers, sliding window, prefix sums |
| [03-strings](./03-strings/) | Construccion de strings, repeticion, frecuencia, palindromos, ventanas |
| [04-14](./04-linked-lists/) | Estructuras y patrones principales de DSA |
| [15-interview-patterns](./15-interview-patterns/) | Framework de entrevista y mapa de patrones |
| [templates](./templates/) | Plantillas para notas y soluciones |
| [solutions](./solutions/) | Tus intentos y soluciones |

## Como estudiar cada modulo

Para cada tema, no saltes directo a los problemas dificiles.

1. **Entiende el concepto:** lee el archivo `01-*.md`.
2. **Copia la idea base:** reescribe el algoritmo en pseudocodigo una vez.
3. **Resuelve 2 Easy:** sin presion de tiempo.
4. **Resuelve 2 Medium:** usando pistas si te trabas mas de 20 minutos.
5. **Resume el patron:** escribe en tus palabras cuando se usa.
6. **Repite despues:** vuelve al mismo problema 2 o 3 dias despues.

## Ruta recomendada

### Nivel 0: Fundamentos

| Orden | Modulo | Objetivo |
|---|---|---|
| 00 | [Start Here](./00-start-here/) | Diagnosticar fallos y dominar mecanicas basicas: recorrer, construir, contar, manejar limites y candidatos |
| 01 | [Complexity](./01-complexity/) | Entender tiempo, espacio y por que una solucion escala mejor que otra |
| 02 | [Arrays](./02-arrays/) | Practicar recorridos simples antes de two pointers, sliding window, prefix sums y Kadane |
| 08 | [Hashing](./08-hashing/) | Aprender a cambiar busquedas O(n) por consultas O(1) promedio |
| 03 | [Strings](./03-strings/) | Construir strings con indices antes de aplicar hashing y ventanas |

### Nivel 1: Estructuras lineales

| Orden | Modulo | Objetivo |
|---|---|---|
| 04 | [Linked Lists](./04-linked-lists/) | Dominar punteros, dummy nodes y fast/slow pointers |
| 05 | [Stacks & Queues](./05-stacks-and-queues/) | Reconocer LIFO/FIFO, monotonic stack y monotonic deque |
| 13 | [Binary Search](./13-binary-search/) | Pensar en rangos, condiciones monotomas y limites |
| 09 | [Sorting](./09-sorting/) | Saber cuando ordenar simplifica el problema |

### Nivel 2: Estructuras jerarquicas y grafos

| Orden | Modulo | Objetivo |
|---|---|---|
| 06 | [Trees](./06-trees/) | Recorrer arboles con DFS/BFS y entender BST/heaps |
| 07 | [Graphs](./07-graphs/) | Modelar relaciones con BFS, DFS, topological sort y Union-Find |

### Nivel 3: Patrones avanzados

| Orden | Modulo | Objetivo |
|---|---|---|
| 10 | [Recursion & Backtracking](./10-recursion-and-backtracking/) | Construir soluciones por decision/undo |
| 11 | [Dynamic Programming](./11-dynamic-programming/) | Aprender estados, transiciones y memoizacion |
| 12 | [Greedy](./12-greedy/) | Identificar decisiones locales que producen optimo global |
| 14 | [Tries](./14-tries/) | Resolver problemas de prefijos y busqueda por caracteres |
| 15 | [Interview Patterns](./15-interview-patterns/) | Repasar patrones y comunicacion de entrevista |

## Regla para no frustrarte

Usa esta escala:

| Tiempo atascado | Accion |
|---|---|
| 5 min | Reescribe el problema con tus palabras |
| 10 min | Haz un ejemplo pequeno a mano |
| 20 min | Lee una pista, no la solucion completa |
| 35 min | Mira la idea principal y cierra la solucion |
| Dia siguiente | Resuelve de nuevo sin mirar |

Atascarse no significa que no entiendes DSA. Normalmente significa que falta reconocer el patron.

## Formato recomendado para soluciones

Guarda cada intento asi, usando la extension del lenguaje que estes practicando:

```text
solutions/
  02-arrays/
    two-sum.solution
    two-sum.md
```

En el `.md`, usa [templates/problem-notes.md](./templates/problem-notes.md) para explicar:

- que pide el problema;
- fuerza bruta;
- pseudocodigo;
- patron usado;
- complejidad;
- errores que cometiste;
- que debes recordar.

## Lenguaje

Este repo debe ensenarte DSA, no un lenguaje especifico.

Usa el lenguaje con el que estes mas comodo. En los apuntes, prioriza:

- explicar la idea en palabras;
- escribir pseudocodigo;
- luego traducirlo a tu lenguaje.

Si un ejemplo antiguo aparece con sintaxis de un lenguaje concreto, usalo solo como referencia del algoritmo. La fuente de verdad debe ser el patron, no la sintaxis.

## Cheatsheet rapido

| Estructura | Access | Search | Insert | Delete |
|---|---:|---:|---:|---:|
| Array | O(1) | O(n) | O(n) | O(n) |
| Linked List | O(n) | O(n) | O(1) | O(1) |
| Hash Table | - | O(1)* | O(1)* | O(1)* |
| Balanced BST | - | O(log n) | O(log n) | O(log n) |
| Heap | - | O(n) | O(log n) | O(log n) |
| Stack/Queue | - | O(n) | O(1) | O(1) |

`*` promedio; en peor caso puede degradarse.
