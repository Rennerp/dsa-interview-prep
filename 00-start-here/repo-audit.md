# Repo Audit

Esta auditoria resume que tenia el repo y que le faltaba para servir como guia real de aprendizaje.

## Lo que ya tenia

- Modulos principales de DSA.
- Ejercicios por tema.
- Apuntes conceptuales en pseudocodigo.
- Ruta general de estudio.

## Lo que faltaba

### 1. Mecanica antes de patrones

El repo saltaba rapido a:

- two pointers;
- sliding window;
- hashing;
- DP.

Pero muchos problemas Easy requieren primero:

- recorrer;
- construir resultado;
- avanzar indices;
- manejar sobrantes;
- contar;
- mantener estado.

Solucion agregada:

- [Basic Mechanics](./basic-mechanics.md)
- [Practice Ladder](./practice-ladder.md)

### 2. Estado y candidatos

Problemas como Increasing Triplet no se entienden solo con "arrays".

Requieren:

- variables candidatas;
- inicializacion vacia;
- condiciones `empty OR better`;
- ramas excluyentes;
- significado de cada variable.

Solucion agregada:

- [State and Candidates](./state-and-candidates.md)
- [Increasing Triplet Worked Example](../02-arrays/worked-examples/increasing-triplet-subsequence.md)

### 3. Diagnostico despues de fallar

Antes, si fallabas un problema, el repo no te decia que habilidad concreta repasar.

Solucion agregada:

- [Diagnostic](./diagnostic.md)

### 4. Escalera de dificultad

Los ejercicios estaban agrupados por tema, pero no siempre por habilidad previa.

Solucion agregada:

- ejercicios `Beginner` en arrays y strings;
- [Practice Ladder](./practice-ladder.md);
- ejemplos trabajados antes de ejercicios.

### 5. Mapa de patrones

Faltaba una forma de ir del enunciado al patron.

Solucion agregada:

- [Pattern Decision Tree](../15-interview-patterns/pattern-decision-tree.md)
- actualizacion de [Interview Patterns Cheatsheet](../15-interview-patterns/01-patterns-cheatsheet.md)

## Regla nueva del repo

Cada tema debe ensenar tres cosas:

```text
1. Como reconocerlo en el enunciado
2. Que estado/estructura usa
3. Que errores comunes provoca
```

Si un archivo solo lista problemas, esta incompleto.
