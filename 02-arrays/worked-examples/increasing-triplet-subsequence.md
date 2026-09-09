# Increasing Triplet Subsequence

## Problema

Dado `nums`, devuelve `true` si existen indices:

```text
i < j < k
```

Tales que:

```text
nums[i] < nums[j] < nums[k]
```

## Como reconocer el patron

Palabras importantes:

| Senal | Significado |
|---|---|
| exists | solo necesitas true/false |
| i < j < k | debes respetar el orden original |
| nums[i] < nums[j] < nums[k] | secuencia creciente |
| no dice sorted | no puedes asumir orden |

Patron:

```text
estado + candidatos crecientes
```

No es two pointers clasico porque el array no esta ordenado.

No es hash map porque no buscas un valor exacto.

## Fuerza bruta

```text
for i from 0 to n - 1:
    for j from i + 1 to n - 1:
        for k from j + 1 to n - 1:
            if nums[i] < nums[j] and nums[j] < nums[k]:
                return true

return false
```

Tiempo: O(n^3)

## Idea optimizada

No necesitas guardar todas las tripletas. Solo necesitas guardar la mejor oportunidad de formar una.

Variables:

| Variable | Que significa |
|---|---|
| first | mejor candidato pequeno |
| second | mejor candidato mediano |

Mejor candidato significa:

```text
lo mas pequeno posible
```

Mientras mas pequenos sean `first` y `second`, mas facil es encontrar un tercer numero mayor.

## Condiciones

Para cada `num`, clasificalo en una sola categoria:

```text
1. mejora first
2. mejora second
3. es mayor que second, entonces completa tripleta
```

Pseudocodigo:

```text
first = empty
second = empty

for each num in nums:
    if first is empty OR num <= first:
        first = num
    else if second is empty OR num <= second:
        second = num
    else:
        return true

return false
```

## Por que funciona el `else`

Si llegas al `else`, significa:

```text
num no fue <= first
num no fue <= second
```

Entonces:

```text
num > first
num > second
```

Y como `second` solo se asigna en la rama donde `num > first`, existe:

```text
first < second < num
```

## Walkthrough

```text
nums = [20, 100, 10, 12, 5, 13]
```

```text
20 -> first = 20
100 -> second = 100
10 -> first = 10
12 -> second = 12
5 -> first = 5
13 -> greater than second, return true
```

Parece raro que `first` cambie a `5` despues de `second = 12`.

La razon:

```text
second = 12 ya recordaba que existio una pareja valida antes: 10 < 12
first = 5 solo abre una oportunidad mejor para el futuro
```

## Complejidad

```text
Tiempo: O(n)
Espacio: O(1)
```

## Errores comunes

- Inicializar `first` y `second` con `0` aunque el array puede tener negativos.
- Asignar `second` al segundo elemento sin verificar que sea mayor que `first`.
- No actualizar `second` cuando aparece un mediano mejor.
- Usar `if` separados en vez de ramas excluyentes.
