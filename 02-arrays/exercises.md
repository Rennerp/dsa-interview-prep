# Arrays — Exercises

## Beginner 1: Build Array From Permutation [Easy]

Dado un array `nums`, construye un nuevo array `answer` donde:

```text
answer[i] = nums[nums[i]]
```

Ejemplo:

```text
nums = [0,2,1,5,3,4]
answer = [0,1,2,4,5,3]
```

### Como pensarlo

Este problema es de recorrido por indice.

```text
result = empty list

for i from 0 to length(nums) - 1:
    append nums[nums[i]] to result

return result
```

Patron: recorrer y construir.

---

## Beginner 2: Concatenation of Array [Easy]

Dado `nums`, devuelve un nuevo array que sea `nums` seguido de `nums`.

```text
nums = [1,2,1]
answer = [1,2,1,1,2,1]
```

Pseudocodigo:

```text
result = empty list

for each value in nums:
    append value to result

for each value in nums:
    append value to result

return result
```

Patron: construir resultado.

---

## Beginner 3: Running Sum [Easy]

Dado un array, devuelve la suma acumulada.

```text
nums = [1,2,3,4]
answer = [1,3,6,10]
```

Pseudocodigo:

```text
running = 0
result = empty list

for each value in nums:
    running = running + value
    append running to result

return result
```

Patron: recorrer + mantener estado.

---

## Beginner 4: Richest Customer Wealth [Easy]

Dada una matriz `accounts`, donde cada fila representa un cliente y cada numero su dinero en un banco, devuelve la mayor suma por cliente.

```text
accounts = [
    [1, 2, 3],
    [3, 2, 1]
]

answer = 6
```

Pseudocodigo:

```text
best = 0

for each customer in accounts:
    total = 0

    for each amount in customer:
        total = total + amount

    best = max(best, total)

return best
```

Patron: nested traversal + mantener mejor valor.

---

## Beginner 5: Find Minimum [Easy]

Dado un array, devuelve el menor numero.

Este ejercicio existe para practicar la condicion:

```text
empty OR better
```

Pseudocodigo:

```text
minimum = empty

for each num in nums:
    if minimum is empty OR num < minimum:
        minimum = num

return minimum
```

Patron: estado + mejor candidato.

---

## Beginner 6: Second Largest [Easy]

Dado un array, encuentra el segundo numero mas grande.

No pienses en ordenar primero. Practica mantener candidatos.

Preguntas:

- Que guarda `largest`?
- Que guarda `second_largest`?
- Que pasa si el numero actual mejora `largest`?
- Que pasa si no mejora `largest`, pero mejora `second_largest`?

Patron: dos candidatos + ramas excluyentes.

---

## Practice: Increasing Triplet Subsequence [Medium]

Worked example: [Increasing Triplet Subsequence](./worked-examples/increasing-triplet-subsequence.md)

Dado `nums`, devuelve `true` si existe:

```text
i < j < k
nums[i] < nums[j] < nums[k]
```

No empieces con hash map ni two pointers desde extremos.

Piensa en:

```text
first = mejor candidato pequeno
second = mejor candidato mediano
```

Preguntas guia:

- Que significa que `first` este vacio?
- Que significa que `second` este vacio?
- Cuando un numero mejora `first`?
- Cuando un numero mejora `second`?
- Si un numero no mejora ni `first` ni `second`, que puedes concluir?

Patron: estado + candidatos crecientes.

---

## Exercise 1: Two Sum [Easy]

Worked example: [Two Sum](./worked-examples/two-sum.md)

Given an unsorted array and a target, return indices of two numbers that add up to target. Each input has exactly one solution.

`nums = [2,7,11,15], target = 9` → `[0, 1]`

<details>
<summary>Hint</summary>

Use a hash map: for each number, check if `target - num` exists.  
Time: O(n), Space: O(n).

</details>

---

## Exercise 2: Best Time to Buy and Sell Stock [Easy]

Worked example: [Best Time to Buy and Sell Stock](./worked-examples/best-time-to-buy-sell-stock.md)

Find the maximum profit from one buy and one sell (buy before sell).

`prices = [7,1,5,3,6,4]` → `5` (buy at 1, sell at 6)

<details>
<summary>Hint</summary>

Track the minimum price seen so far. At each step, profit = current - minSoFar.

</details>

---

## Exercise 3: Contains Duplicate [Easy]

Return `true` if any value appears at least twice.

`[1,2,3,1]` → `true`

---

## Exercise 4: Product of Array Except Self [Medium]

Return array where `output[i]` = product of all elements except `nums[i]`. No division allowed.

`[1,2,3,4]` → `[24,12,8,6]`

<details>
<summary>Hint</summary>

Forward pass: build prefix products. Backward pass: multiply by suffix products.  
O(n) time, O(1) extra space (output array doesn't count).

</details>

---

## Exercise 5: Maximum Subarray [Medium]

Find the contiguous subarray with the largest sum (Kadane's algorithm).

`[-2,1,-3,4,-1,2,1,-5,4]` → `6` (subarray `[4,-1,2,1]`)

---

## Exercise 6: Container With Most Water [Medium]

Given heights of vertical lines, find two lines that form a container holding the most water.

`[1,8,6,2,5,4,8,3,7]` → `49`

<details>
<summary>Hint</summary>

Two pointers from both ends. Move the shorter pointer inward.

</details>

---

## Exercise 7: 3Sum [Medium]

Find all unique triplets that sum to zero.

`[-1,0,1,2,-1,-4]` → `[[-1,-1,2],[-1,0,1]]`

<details>
<summary>Hint</summary>

Sort first. Fix one number, then use two pointers for the other two.  
Skip duplicates carefully.

</details>

---

## Exercise 8: Minimum Size Subarray Sum [Medium]

Find the minimum length subarray with sum ≥ target.

`target = 7, nums = [2,3,1,2,4,3]` → `2` (subarray `[4,3]`)

<details>
<summary>Hint</summary>

Sliding window: expand right, shrink left when sum ≥ target.

</details>

---

## Exercise 9: Subarray Sum Equals K [Medium]

Count subarrays with sum exactly equal to k.

`nums = [1,1,1], k = 2` → `2`

<details>
<summary>Hint</summary>

Prefix sum + hash map. Count how many times `prefixSum - k` has appeared.

</details>

---

## Exercise 10: Trapping Rain Water [Hard]

Given elevation heights, compute how much water can be trapped after rain.

`[0,1,0,2,1,0,1,3,2,1,2,1]` → `6`

<details>
<summary>Hint</summary>

Two pointers. Water at position i = min(maxLeft, maxRight) - height[i].  
Process from the side with the smaller max.

</details>

---

## Exercise 11: Rotate Array [Medium]

Rotate array to the right by k steps in O(1) space.

`[1,2,3,4,5,6,7], k=3` → `[5,6,7,1,2,3,4]`

<details>
<summary>Hint</summary>

Reverse entire array, then reverse first k, then reverse remaining.

</details>

---

## Exercise 12: Longest Consecutive Sequence [Medium]

Find the length of the longest consecutive sequence. O(n) time.

`[100,4,200,1,3,2]` → `4` (sequence: 1,2,3,4)

<details>
<summary>Hint</summary>

Put all numbers in a hash set. For each number that has no left neighbor (num-1 not in set), count forward.

</details>
