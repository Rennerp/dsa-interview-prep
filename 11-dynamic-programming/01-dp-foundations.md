# Dynamic Programming

DP sirve cuando un problema tiene subproblemas repetidos.

La pregunta clave:

```text
Estoy resolviendo la misma pregunta muchas veces?
```

## Dos enfoques

### Top-down

Recursion + cache.

```text
memo = empty map

function solve(state):
    if state is base case:
        return answer

    if state is in memo:
        return memo[state]

    result = compute from smaller states
    memo[state] = result
    return result
```

### Bottom-up

Tabla desde casos pequenos hacia grandes.

```text
dp[base] = known answer

for states from small to large:
    dp[state] = compute from previous states

return dp[target]
```

## Como disenar DP

1. Define el estado: que significa `dp[i]`?
2. Define la transicion: como calculo `dp[i]`?
3. Define casos base.
4. Decide orden de calculo.
5. Devuelve la respuesta correcta.

## Climbing Stairs

```text
dp[i] = ways to reach step i

dp[0] = 1
dp[1] = 1

for i from 2 to n:
    dp[i] = dp[i - 1] + dp[i - 2]
```

## House Robber

```text
dp[i] = max money considering houses 0..i

dp[i] = max(
    dp[i - 1],              // skip house i
    dp[i - 2] + money[i]    // rob house i
)
```

## Coin Change

```text
dp[amount] = minimum coins needed for amount

dp[0] = 0
all other dp values = infinity

for value from 1 to target:
    for each coin:
        if value - coin >= 0:
            dp[value] = min(dp[value], dp[value - coin] + 1)
```

## 2D DP

Usa `dp[i][j]` cuando el estado depende de dos posiciones.

Ejemplos:

- dos strings;
- grid;
- elegir entre dos indices;
- subsequences.

Longest Common Subsequence:

```text
dp[i][j] = LCS length using first i chars of a and first j chars of b

if a[i - 1] == b[j - 1]:
    dp[i][j] = 1 + dp[i - 1][j - 1]
else:
    dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
```

## Como reconocer DP

| Pista | DP probable |
|---|---|
| max/min number of ways | si |
| contar formas | si |
| elegir o no elegir | si |
| subsequence | si |
| grid paths | si |
| recursion lenta con estados repetidos | si |
