# Greedy Algorithms

Greedy toma la mejor decision local en cada paso.

La parte dificil no es implementarlo. La parte dificil es justificar por que esa decision local no arruina el resultado global.

## Template

```text
sort or prepare input
answer = initial value

for each item in chosen order:
    if item should be taken:
        update answer

return answer
```

## Interval Scheduling

Para elegir la mayor cantidad de intervalos no solapados, suele convenir ordenar por final.

```text
sort intervals by end time
count = 0
last_end = negative infinity

for each interval:
    if interval.start >= last_end:
        count = count + 1
        last_end = interval.end
```

Idea: tomar el que termina antes deja mas espacio para los siguientes.

## Merge Intervals

```text
sort intervals by start
result = empty list

for each interval:
    if result is empty or interval.start > last result end:
        append interval
    else:
        last result end = max(last result end, interval.end)
```

## Jump Game

```text
farthest = 0

for i from 0 to length(nums) - 1:
    if i > farthest:
        return false

    farthest = max(farthest, i + nums[i])

return true
```

Idea: mantienes el punto mas lejano alcanzable.

## Gas Station

```text
if total gas < total cost:
    return no solution

start = 0
tank = 0

for i from 0 to n - 1:
    tank = tank + gas[i] - cost[i]

    if tank < 0:
        start = i + 1
        tank = 0

return start
```

## Greedy vs DP

| Situacion | Probable |
|---|---|
| necesitas probar muchas combinaciones | DP/backtracking |
| una decision local claramente elimina peores opciones | greedy |
| intervalos ordenados por inicio/fin | greedy |
| max/min con estados repetidos | DP |

## Como justificar greedy

Usa esta frase:

```text
Elijo ____ porque deja la mayor libertad para lo que falta.
```

O:

```text
Si una solucion optima no toma esta decision, puedo cambiarla por esta sin empeorar el resultado.
```
