# Problem-Solving Framework

Usa este framework para resolver problemas sin depender de un lenguaje especifico.

La meta es ordenar tu pensamiento:

```text
entender -> ejemplos -> fuerza bruta -> patron -> codigo -> prueba
```

## Step 1: Understand

Antes de escribir codigo, aclara que pide el problema.

Preguntas utiles:

- Que debo devolver exactamente?
- El input puede estar vacio?
- Hay duplicados?
- El input esta ordenado?
- Puedo modificar el input?
- Hay limites de tiempo o memoria?

Plantilla:

```text
Dado ____, debo devolver ____.
Restricciones importantes: ____.
```

## Step 2: Examples

Haz 2 o 3 ejemplos a mano.

Incluye:

- caso normal;
- caso pequeno;
- caso borde.

Ejemplo para Two Sum:

```text
nums = [2, 7, 11, 15]
target = 9

2 necesita 7
7 existe
respuesta = [0, 1]
```

Caso borde:

```text
nums = [3, 3]
target = 6

respuesta = [0, 1]
```

## Step 3: Brute Force

Siempre escribe la fuerza bruta primero.

Ejemplo:

```text
Probar todos los pares.
Tiempo: O(n^2)
Espacio: O(1)
```

Esto ayuda porque te muestra que operacion estas repitiendo demasiado.

## Step 4: Optimize

Pregunta:

```text
Que busco, recalculo o comparo una y otra vez?
```

Luego elige un patron.

| Problema repetido | Patron probable |
|---|---|
| Construir una respuesta paso a paso con reglas simples | Simulation |
| Mantener la mejor posibilidad mientras recorres | State / candidates |
| Buscar si un valor existe | Hash set/map |
| Comparar pares en array ordenado | Two pointers |
| Trabajar con subarray contiguo | Sliding window |
| Sumar rangos muchas veces | Prefix sums |
| Explorar niveles | BFS |
| Explorar caminos/profundidad | DFS |
| Recalcular subproblemas | Dynamic programming |
| Elegir y deshacer decisiones | Backtracking |
| Buscar limite minimo/maximo valido | Binary search on answer |

Frase recomendada:

```text
Voy a usar ____ porque necesito ____.
```

## Step 5: Pseudocode

Antes del lenguaje final, escribe pseudocodigo.

Ejemplo de Two Sum:

```text
seen = empty map

for each index i and value x in nums:
    complement = target - x

    if complement exists in seen:
        return [seen[complement], i]

    seen[x] = i
```

Complejidad:

```text
Tiempo: O(n), porque recorremos el array una vez.
Espacio: O(n), porque el map puede guardar hasta n valores.
```

## Step 6: Code

Ahora traduce el pseudocodigo a tu lenguaje.

Checklist:

- Maneja casos borde.
- Usa nombres claros.
- Mantiene una idea por bloque.
- No optimices antes de que funcione.
- Escribe complejidad al final.

## Step 7: Test

Traza tu solucion con ejemplos.

```text
i = 0, x = 2, complement = 7, seen = {}
7 no existe, guardar 2 -> 0

i = 1, x = 7, complement = 2, seen = {2 -> 0}
2 existe, devolver [0, 1]
```

Prueba tambien:

- input minimo;
- duplicados;
- valores negativos si aplican;
- caso donde no existe respuesta si el problema lo permite.

## Cuando te atasques

Haz esto en orden:

1. Reescribe el problema en una frase.
2. Reduce el input a 2 o 3 elementos.
3. Escribe fuerza bruta aunque sea mala.
4. Identifica que se repite.
5. Mira la tabla de patrones.
6. Lee una pista pequena.
7. Reescribe la solucion con tus palabras.

## Red flags

| Problema | Correccion |
|---|---|
| Saltar directo a codigo | Escribe ejemplos primero |
| Memorizar una solucion | Explica el patron |
| No decir complejidad | Cierra con tiempo y espacio |
| Ignorar casos borde | Prueba minimo, vacio, duplicados |
| Copiar editorial | Rehacer al dia siguiente sin mirar |

## Nota importante

El lenguaje importa menos que el razonamiento.

Para aprender DSA, este orden suele funcionar mejor:

```text
idea en palabras
-> pseudocodigo
-> implementacion en tu lenguaje
-> prueba manual
-> complejidad
```
