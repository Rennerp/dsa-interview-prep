# Big-O Complexity Analysis

## Que es Big-O

Big-O describe como crece el costo de un algoritmo cuando crece el tamano del input `n`.

Puede medir dos cosas:

- **tiempo:** cuantos pasos hace el algoritmo;
- **espacio:** cuanta memoria extra usa.

Big-O no intenta contar cada instruccion exacta. Intenta responder:

```text
Si el input se vuelve enorme, que parte domina el costo?
```

## Clases comunes

| Big-O | Nombre | Idea |
|---|---|---|
| O(1) | Constante | El costo no depende de `n` |
| O(log n) | Logaritmico | El problema se reduce a la mitad cada vez |
| O(n) | Lineal | Recorres el input una vez |
| O(n log n) | Lineal-logaritmico | Dividir + procesar, comun en sorting eficiente |
| O(n^2) | Cuadratico | Comparas pares o usas dos loops anidados |
| O(n^3) | Cubico | Tres niveles anidados |
| O(2^n) | Exponencial | Pruebas incluir/excluir elementos |
| O(n!) | Factorial | Pruebas todos los ordenes posibles |

## Reglas para calcular Big-O

### 1. Ignora constantes

```text
repeat n times:
    do work

repeat 3n times:
    do work
```

Ambos son O(n). El segundo hace mas trabajo real, pero crece linealmente igual.

### 2. Ignora terminos pequenos

```text
repeat n times:
    repeat n times:
        do work

repeat n times:
    do work
```

El costo es O(n^2 + n), pero domina `n^2`, entonces queda O(n^2).

### 3. Codigo en secuencia se suma

```text
repeat n times:
    do work

repeat n times:
    do other work
```

O(n) + O(n) = O(2n), que se simplifica a O(n).

### 4. Codigo anidado se multiplica

```text
repeat n times:
    repeat n times:
        do work
```

O(n) * O(n) = O(n^2).

### 5. Si divides por 2, piensa en O(log n)

```text
size = n
while size > 1:
    size = size / 2
```

Cada paso corta el problema a la mitad, entonces el costo es O(log n).

## Ejemplos comunes

### O(1): acceso directo

```text
return first element of array
```

No importa si el array tiene 10 o 1,000,000 elementos. Lees una posicion.

### O(log n): binary search

```text
left = 0
right = length(array) - 1

while left <= right:
    mid = middle(left, right)

    if array[mid] == target:
        return mid

    if array[mid] < target:
        left = mid + 1
    else:
        right = mid - 1

return not_found
```

Cada iteracion elimina la mitad de las opciones.

### O(n): recorrer una lista

```text
sum = 0

for each number in array:
    sum = sum + number

return sum
```

Si hay `n` elementos, haces `n` pasos principales.

### O(n log n): ordenar eficientemente

```text
sort array
```

Muchos algoritmos de ordenamiento eficientes, como merge sort, tienen este costo.

### O(n^2): comparar todos los pares

```text
for i from 0 to n - 1:
    for j from i + 1 to n - 1:
        compare array[i] with array[j]
```

El algoritmo revisa pares de elementos. Eso crece aproximadamente como `n * n`.

### O(2^n): probar subconjuntos

```text
function buildSubsets(index):
    if index == n:
        save current subset
        return

    skip current element
    buildSubsets(index + 1)

    include current element
    buildSubsets(index + 1)
```

Cada elemento tiene dos decisiones: incluir o no incluir.

## Complejidad espacial

La complejidad espacial mide memoria extra. Normalmente no cuentas el input original.

### O(1) espacio

```text
best = first value

for each value in array:
    best = max(best, value)

return best
```

Solo usas pocas variables.

### O(n) espacio

```text
result = empty array

for each value in array:
    append value * 2 to result

return result
```

Creas otro array que puede tener `n` elementos.

### O(n) espacio por recursion

```text
function factorial(n):
    if n <= 1:
        return 1

    return n * factorial(n - 1)
```

Aunque no crees una lista, cada llamada queda en el call stack hasta terminar.

## Analisis amortizado

Algunas operaciones son casi siempre baratas, pero a veces cuestan mas.

Ejemplo general:

```text
dynamic_array.append(value)
```

Normalmente agregar al final cuesta O(1). Pero si el array interno se queda sin espacio, debe crear un bloque mas grande y copiar elementos.

Si miras muchas inserciones juntas, el costo promedio por insercion sigue siendo O(1) amortizado.

## Recurrencias

Una recurrencia describe el costo de una funcion recursiva.

| Recurrencia | Resultado | Idea |
|---|---|---|
| T(n) = T(n/2) + O(1) | O(log n) | Una llamada con mitad del input |
| T(n) = T(n-1) + O(1) | O(n) | Una llamada reduciendo de uno en uno |
| T(n) = 2T(n/2) + O(n) | O(n log n) | Dos mitades + combinar |
| T(n) = 2T(n-1) + O(1) | O(2^n) | Dos ramas casi completas |

## Como practicar Big-O

Para cada algoritmo, pregunta:

1. Cuantos loops hay?
2. Estan uno despues del otro o anidados?
3. El input se reduce a la mitad?
4. Hay recursion?
5. Estoy creando memoria nueva?

Despues responde siempre:

```text
Tiempo: O(...)
Espacio: O(...)
Porque: ...
```
