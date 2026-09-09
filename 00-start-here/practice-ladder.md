# Practice Ladder

Esta escalera existe para no saltar de cero a Medium.

Cada nivel entrena una habilidad especifica. No subas hasta que puedas explicar el nivel actual.

## Nivel A: Loop simple

Habilidad:

```text
recorrer un input de inicio a fin
```

Problemas tipo:

- contar cuantos cumplen una condicion;
- sumar elementos;
- transformar cada elemento;
- encontrar minimo/maximo.

Plantilla:

```text
answer = initial value

for each item:
    update answer

return answer
```

## Nivel B: Construir resultado

Habilidad:

```text
crear un string/list nuevo mientras recorres
```

Problemas tipo:

- concatenar array;
- defang IP address;
- reemplazar caracteres;
- filtrar elementos.

Plantilla:

```text
result = empty

for each item:
    append transformed item to result

return result
```

## Nivel C: Indices

Habilidad:

```text
usar posicion actual sin salirte de limites
```

Problemas tipo:

- build array from permutation;
- shuffle string;
- comparar actual con anterior;
- leer tokens.

Plantilla:

```text
for i from 0 to length(input) - 1:
    use input[i]
```

## Nivel D: Dos inputs

Habilidad:

```text
recorrer dos arrays/strings a la vez
```

Problemas tipo:

- merge strings alternately;
- merge sorted arrays;
- comparar strings;
- agregar sobrantes.

Plantilla:

```text
i = 0
j = 0

while i < length(a) or j < length(b):
    if i < length(a):
        use a[i]
        i = i + 1

    if j < length(b):
        use b[j]
        j = j + 1
```

## Nivel E: Estado

Habilidad:

```text
recordar algo entre iteraciones
```

Problemas tipo:

- running sum;
- richest customer wealth;
- best time to buy and sell stock;
- maximum subarray.

Plantilla:

```text
state = initial value

for each item:
    update state
```

## Nivel F: Candidatos

Habilidad:

```text
guardar posibilidades, no respuestas finales
```

Problemas tipo:

- find minimum;
- second largest;
- increasing triplet.

Plantilla:

```text
candidate = empty

for each item:
    if candidate is empty OR item improves candidate:
        candidate = item
```

## Nivel G: Estructura de datos

Habilidad:

```text
usar una estructura para hacer barata una operacion
```

Problemas tipo:

- two sum;
- contains duplicate;
- valid anagram;
- group anagrams.

Pregunta clave:

```text
Que operacion quiero hacer rapido?
```

## Nivel H: Patron de entrevista

Habilidad:

```text
reconocer una familia de problemas
```

Patrones:

- two pointers;
- sliding window;
- prefix sums;
- binary search;
- stack;
- BFS/DFS;
- DP.

Pregunta clave:

```text
Que forma tiene el problema?
```
