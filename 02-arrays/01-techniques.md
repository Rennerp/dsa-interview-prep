# Array Techniques

Los arrays son la base de muchos problemas de DSA. La clave no es memorizar codigo, sino reconocer que tipo de recorrido necesitas.

## Antes de patrones: recorrer y construir

Muchos problemas Easy no necesitan una estructura de datos especial. Solo piden simular una regla.

Antes de pensar en two pointers, sliding window o hashing, pregunta:

```text
Puedo resolverlo recorriendo una vez y construyendo una respuesta?
```

### Recorrer un input

```text
result = empty list

for each value in nums:
    if value passes condition:
        append value to result

return result
```

Usalo cuando el problema dice:

- filtrar;
- transformar;
- construir un nuevo array;
- contar mientras recorres.

### Recorrer por indice

```text
result = empty list

for i from 0 to length(nums) - 1:
    value = nums[i]
    append transformed value to result

return result
```

Usa indice cuando necesitas:

- posicion actual;
- comparar con el anterior o siguiente;
- leer dos arrays al mismo tiempo;
- saltar posiciones.

### Recorrer dos inputs

```text
i = 0
j = 0
result = empty list

while i < length(a) or j < length(b):
    if i < length(a):
        append a[i] to result
        i = i + 1

    if j < length(b):
        append b[j] to result
        j = j + 1

return result
```

Este patron sirve para problemas como "merge alternately": no estas optimizando nada, solo estas siguiendo una regla con cuidado.

### Regla mental

```text
Si el enunciado dice "haz A, luego B, repite, y si sobra algo agregalo",
probablemente necesitas indices + result.
```

## Mantener estado y candidatos

Algunos problemas no piden construir un resultado. Piden saber si existe algo, o cual es la mejor posibilidad hasta ahora.

En esos casos recorres el array y guardas estado.

```text
state = empty or initial value

for each num in nums:
    update state using num

return answer based on state
```

## Empty OR better

Cuando una variable empieza vacia, la condicion suele tener esta forma:

```text
if candidate is empty OR num improves candidate:
    candidate = num
```

Ejemplo: minimo visto hasta ahora.

```text
minimum = empty

for each num in nums:
    if minimum is empty OR num < minimum:
        minimum = num
```

El `OR` existe porque necesitas cubrir dos casos:

- todavia no tienes candidato;
- ya tienes candidato, pero encontraste uno mejor.

## Ramas excluyentes para clasificar

Cuando usas `if / else if / else`, cada numero cae en una sola categoria.

```text
for each num in nums:
    if num belongs to category A:
        update A
    else if num belongs to category B:
        update B
    else:
        num belongs to category C
```

Este estilo sirve cuando quieres mantener candidatos ordenados por prioridad.

Ejemplo conceptual:

```text
first = empty
second = empty

for each num:
    if num improves first:
        update first
    else if num improves second:
        update second
    else:
        num completes the pattern
```

Lo importante:

- el `else if` solo se revisa si el `if` fallo;
- el `else` significa que las condiciones anteriores fallaron;
- por eso puedes sacar una conclusion fuerte en el `else`.

## Increasing candidates

Usa este patron cuando el problema pregunta si existe una subsecuencia creciente, como:

```text
i < j < k
nums[i] < nums[j] < nums[k]
```

No necesitas guardar todos los indices. Necesitas guardar los mejores candidatos.

```text
first = mejor candidato pequeno
second = mejor candidato mediano
```

La pregunta para cada numero es:

```text
Puede mejorar first?
Si no, puede mejorar second?
Si no, entonces es mayor que ambos candidatos?
```

Antes de programarlo, llena esta tabla:

| Variable | Que significa | Cuando mejora |
|---|---|---|
| first | mejor pequeno visto | cuando encuentro algo mas pequeno o igual |
| second | mejor mediano visto | cuando encuentro algo mayor que first pero menor o igual que second |

## Two Pointers

Usa dos indices cuando el problema habla de pares, extremos, comparaciones o mover limites.

### Punteros desde extremos

Sirve mucho cuando el array esta ordenado o cuando comparar extremos te dice que lado mover.

Ejemplo: encontrar dos numeros que suman `target` en un array ordenado.

```text
left = 0
right = length(nums) - 1

while left < right:
    sum = nums[left] + nums[right]

    if sum == target:
        return [left, right]

    if sum < target:
        left = left + 1
    else:
        right = right - 1

return not_found
```

Idea clave:

- si la suma es pequena, necesitas un numero mas grande;
- si la suma es grande, necesitas un numero mas pequeno.

### Punteros misma direccion

Sirve para compactar, filtrar o mantener una parte valida del array.

Ejemplo: remover duplicados de un array ordenado.

```text
if nums is empty:
    return 0

slow = 0

for fast from 1 to length(nums) - 1:
    if nums[fast] != nums[slow]:
        slow = slow + 1
        nums[slow] = nums[fast]

return slow + 1
```

Idea clave:

- `slow` marca donde termina la parte valida;
- `fast` explora elementos nuevos.

## Sliding Window

Usa una ventana cuando el problema pide un subarray o substring contiguo.

Una ventana normalmente tiene:

- `left`: inicio;
- `right`: final;
- algun estado interno, como suma, frecuencia o cantidad.

### Ventana fija

Sirve cuando el problema dice "de tamano k".

Ejemplo: maxima suma de un subarray de tamano `k`.

```text
window_sum = sum of first k numbers
best = window_sum

for right from k to length(nums) - 1:
    window_sum = window_sum + nums[right]
    window_sum = window_sum - nums[right - k]
    best = max(best, window_sum)

return best
```

Idea clave:

- agregas el nuevo elemento;
- quitas el elemento que salio de la ventana.

### Ventana variable

Sirve cuando la ventana debe crecer hasta volverse invalida y luego contraerse.

Ejemplo: substring mas largo sin caracteres repetidos.

```text
left = 0
best = 0
frequency = empty map

for right from 0 to length(s) - 1:
    add s[right] to frequency

    while s[right] appears more than once:
        remove s[left] from frequency
        left = left + 1

    best = max(best, right - left + 1)

return best
```

Idea clave:

- `right` expande;
- `left` contrae hasta recuperar una ventana valida.

## Prefix Sums

Usa prefix sums cuando necesitas calcular muchas sumas de rangos.

Construccion:

```text
prefix[0] = 0

for i from 0 to length(nums) - 1:
    prefix[i + 1] = prefix[i] + nums[i]
```

Consulta de suma `left..right`:

```text
range_sum = prefix[right + 1] - prefix[left]
```

Idea clave:

```text
suma(left..right) = suma(0..right) - suma(0..left-1)
```

### Prefix sum + hash map

Sirve para contar subarrays con suma exacta `k`.

```text
count_by_prefix = map with 0 -> 1
current_sum = 0
answer = 0

for each number in nums:
    current_sum = current_sum + number

    needed = current_sum - k
    answer = answer + count_by_prefix[needed]

    count_by_prefix[current_sum] = count_by_prefix[current_sum] + 1

return answer
```

Idea clave:

- si `current_sum - old_prefix = k`, entonces hay un subarray que suma `k`;
- por eso buscas `current_sum - k`.

## Kadane's Algorithm

Sirve para encontrar la suma maxima de un subarray contiguo.

```text
current = nums[0]
best = nums[0]

for i from 1 to length(nums) - 1:
    current = max(nums[i], current + nums[i])
    best = max(best, current)

return best
```

Idea clave:

- en cada posicion decides si conviene extender el subarray anterior o empezar uno nuevo.

## Cyclic Sort

Sirve cuando el array contiene numeros dentro de un rango como `1..n` y cada numero tiene una posicion natural.

```text
i = 0

while i < length(nums):
    correct_index = nums[i] - 1

    if nums[i] is not at correct_index:
        swap nums[i] with nums[correct_index]
    else:
        i = i + 1
```

Idea clave:

- el numero `x` deberia estar en la posicion `x - 1`;
- si no esta ahi, lo intercambias.

## Como escoger patron

| Pista del problema | Patron probable |
|---|---|
| "construir resultado", "alternar", "agregar sobrantes" | recorrido con indices |
| "existe una secuencia creciente", "mejor candidato" | estado/candidatos |
| "array ordenado", "par", "dos valores" | Two pointers |
| "subarray contiguo de tamano k" | Sliding window fija |
| "substring/subarray mas largo/corto que cumple condicion" | Sliding window variable |
| "muchas sumas de rangos" | Prefix sums |
| "subarray con suma maxima" | Kadane |
| "numeros 1..n", "missing", "duplicate" | Cyclic sort |
