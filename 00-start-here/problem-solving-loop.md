# Problem Solving Loop

Usa este ciclo para cada problema. La meta es entrenar el pensamiento, no solo llegar al codigo.

## 1. Reescribe el problema

Completa esta frase:

> Dado `____`, tengo que devolver `____`, cumpliendo `____`.

Ejemplo:

> Dado un array de numeros y un target, tengo que devolver dos indices cuyos valores sumen target.

## 2. Haz un ejemplo a mano

Antes de programar:

- usa un ejemplo normal;
- usa un caso pequeno;
- usa un caso borde.

Preguntas utiles:

- Que pasa con input vacio?
- Hay duplicados?
- El input esta ordenado?
- Puedo modificar el input?

## 3. Escribe la fuerza bruta

No la saltes. La fuerza bruta te muestra que trabajo estas repitiendo.

Ejemplo:

```text
Two Sum:
Probar todos los pares.
Tiempo: O(n^2)
Espacio: O(1)
```

## 4. Detecta el cuello de botella

Pregunta:

```text
Que estoy buscando una y otra vez?
```

Ejemplos:

| Si repites... | Puede servir... |
|---|---|
| construir una respuesta paso a paso siguiendo reglas | simulacion |
| recordar la mejor posibilidad hasta ahora | estado/candidatos |
| buscar si un valor existe | hash set/map |
| probar pares en array ordenado | two pointers |
| sumar rangos muchas veces | prefix sums |
| mantener max/min en ventana | deque o heap |
| explorar vecinos | BFS/DFS |
| recalcular subproblemas | DP |

## 5. Escoge un patron

Di el patron antes de escribir codigo:

```text
Voy a usar ____ porque necesito ____.
```

Ejemplo:

```text
Voy a usar hash map porque necesito saber en O(1) promedio si ya vi el complemento.
```

Si el patron usa estado, define esto antes del codigo:

```text
Variable:
Que significa:
Valor inicial:
Cuando se actualiza:
```

## 6. Codigo pequeno

Primero haz que funcione para el ejemplo. Luego limpia.

Checklist:

- nombres claros;
- condiciones de borde al inicio;
- no mezclar demasiadas ideas en una linea;
- complejidad al final.

## 7. Prueba manual

Traza el codigo con:

- ejemplo principal;
- caso minimo;
- caso con duplicados;
- caso donde no entra al while/for si aplica.

## 8. Nota final

Escribe una nota corta:

```text
Patron: ____
Idea clave: ____
Error que debo evitar: ____
Complejidad: ____
```
