# Best Time to Buy and Sell Stock

## Problema

Dado un array `prices`, cada valor representa el precio de una accion en un dia.

Debes elegir:

```text
un dia para comprar
un dia posterior para vender
```

Y devolver la maxima ganancia.

## Como reconocer el patron

Palabras importantes:

| Senal | Significado |
|---|---|
| buy before sell | el orden importa |
| maximum profit | mantener mejor respuesta |
| one pass possible | guardar estado mientras recorres |

Patron:

```text
estado + mejor candidato
```

## Fuerza bruta

```text
for each buy day:
    for each sell day after buy:
        profit = price[sell] - price[buy]
        best = max(best, profit)
```

Tiempo: O(n^2)

## Idea optimizada

Cuando estas en un dia de venta, el mejor dia para comprar antes es el precio mas bajo visto hasta ahora.

Estado:

| Variable | Que significa |
|---|---|
| min_price | precio mas bajo antes o en el dia actual |
| best_profit | mejor ganancia encontrada |

Pseudocodigo:

```text
min_price = empty
best_profit = 0

for each price in prices:
    if min_price is empty OR price < min_price:
        min_price = price

    profit = price - min_price
    best_profit = max(best_profit, profit)

return best_profit
```

## Walkthrough

```text
prices = [7,1,5,3,6,4]
```

```text
price = 7
min_price = 7
best_profit = 0

price = 1
min_price = 1
best_profit = 0

price = 5
profit = 5 - 1 = 4
best_profit = 4

price = 3
profit = 3 - 1 = 2
best_profit = 4

price = 6
profit = 6 - 1 = 5
best_profit = 5
```

## Complejidad

```text
Tiempo: O(n)
Espacio: O(1)
```

## Error comun

Guardar el precio maximo global no basta, porque la venta debe ocurrir despues de la compra.
