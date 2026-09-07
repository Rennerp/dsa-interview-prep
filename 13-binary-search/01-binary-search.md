# Binary Search

Binary search reduce un rango a la mitad en cada paso.

Usalo cuando:

- el input esta ordenado;
- o existe una condicion monotoma;
- o buscas el minimo/maximo valor que cumple algo.

## Classic Binary Search

```text
left = 0
right = length(nums) - 1

while left <= right:
    mid = left + floor((right - left) / 2)

    if nums[mid] == target:
        return mid

    if nums[mid] < target:
        left = mid + 1
    else:
        right = mid - 1

return not_found
```

## Lower Bound

Primer indice donde `nums[index] >= target`.

```text
left = 0
right = length(nums)

while left < right:
    mid = left + floor((right - left) / 2)

    if nums[mid] >= target:
        right = mid
    else:
        left = mid + 1

return left
```

## Search on Answer

Sirve cuando la respuesta es un numero y puedes preguntar:

```text
Es posible lograrlo con valor x?
```

Si la respuesta cambia de false a true, o de true a false, hay monotonicidad.

Template:

```text
left = minimum_possible_answer
right = maximum_possible_answer

while left < right:
    mid = left + floor((right - left) / 2)

    if can(mid):
        right = mid
    else:
        left = mid + 1

return left
```

## Rotated Sorted Array

```text
while left <= right:
    mid = middle

    if nums[mid] == target:
        return mid

    if left half is sorted:
        if target is inside left half:
            right = mid - 1
        else:
            left = mid + 1
    else:
        if target is inside right half:
            left = mid + 1
        else:
            right = mid - 1
```

## Errores comunes

- Usar `left < right` cuando tu template necesita `left <= right`.
- No actualizar correctamente `left` o `right`.
- Calcular `mid` de forma que pueda desbordar en lenguajes con enteros fijos.
- No definir que significa el rango.

## Como reconocer binary search

| Pista | Tipo |
|---|---|
| array ordenado | classic |
| primer/ultimo valor que cumple | lower/upper bound |
| minimo valor posible | search on answer |
| "can we do it with x?" | search on answer |
| input rotado pero ordenado por partes | rotated binary search |
