# Diagnostic

Usa este archivo cuando falles un problema y no sepas que estudiar.

No lo uses para juzgarte. Usalo para encontrar la habilidad exacta que falto.

## Si te pasa esto, estudia esto

| Sintoma | Lo que probablemente falta | Lee |
|---|---|---|
| No sabes por donde empezar | Traducir enunciado a acciones | [Basic Mechanics](./basic-mechanics.md) |
| Lees `append`, `merge`, `replace` y no sabes que hacer | Construir resultado paso a paso | [Basic Mechanics](./basic-mechanics.md) |
| Te trabas inicializando variables | Estado vacio y candidatos | [State and Candidates](./state-and-candidates.md) |
| No se te ocurre el `or` de `nil OR better` | Variables vacias | [State and Candidates](./state-and-candidates.md#variables-vacias) |
| No entiendes `if / else if / else` dentro de loops | Ramas excluyentes | [State and Candidates](./state-and-candidates.md#ramas-excluyentes) |
| Quieres usar hash para todo | Elegir estructura por operacion | [Hashing](../08-hashing/01-hashing.md) |
| Quieres usar two pointers aunque el array no esta ordenado | Reconocer limites del patron | [Arrays](../02-arrays/01-techniques.md#two-pointers) |
| No sabes calcular Big-O | Contar loops, memoria y recursion | [Big-O](../01-complexity/01-big-o.md) |
| Tu solucion funciona en ejemplos simples pero falla en bordes | Casos borde | [Problem Solving Loop](./problem-solving-loop.md) |
| Entiendes la solucion al verla pero no la produces | Falta repetir patrones pequenos | [Practice Ladder](./practice-ladder.md) |

## Como analizar un fallo

Despues de fallar un problema, escribe:

```text
Problema:
Donde me bloquee:
Que intente:
Que patron pense usar:
Por que no funciono:
Habilidad que falto:
Archivo para repasar:
Lo resolvere de nuevo el:
```

Ejemplo:

```text
Problema: Increasing Triplet
Donde me bloquee: no supe crear condiciones para first/second
Que intente: hash map, maximo global, luego variables first/second
Que patron pense usar: two pointers
Por que no funciono: el array no esta ordenado y no queria pares
Habilidad que falto: estado y candidatos, empty OR better
Archivo para repasar: state-and-candidates.md
Lo resolvere de nuevo el: manana
```

## Regla de progreso

No necesitas resolver un problema solo para que cuente como aprendizaje.

Cuenta como aprendizaje si puedes completar esto:

```text
Antes pensaba que el patron era ____.
Ahora entiendo que el patron era ____.
La pista del enunciado era ____.
La variable clave significa ____.
```

Eso es progreso real.
