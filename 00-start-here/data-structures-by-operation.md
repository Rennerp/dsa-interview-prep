# Data Structures By Operation

No elijas una estructura por nombre. Elige por la operacion que necesitas hacer rapido.

## Tabla principal

| Necesito hacer rapido | Estructura probable | Costo tipico |
|---|---|---|
| acceder por posicion | array/list | O(1) |
| buscar si existe un valor | hash set | O(1) promedio |
| asociar clave -> valor | hash map | O(1) promedio |
| mantener orden sorted | balanced tree / sorted structure | O(log n) |
| sacar minimo/maximo | heap | O(log n) para sacar |
| ultimo pendiente | stack | O(1) |
| primero pendiente | queue | O(1) |
| agregar/quitar por ambos lados | deque | O(1) |
| prefijos de palabras | trie | O(length) |
| grupos conectados | Union-Find | casi O(1) amortizado |

## Pregunta correcta

Antes de escoger estructura, escribe:

```text
La operacion repetida es ____.
Quiero que cueste ____.
La estructura que lo hace barato es ____.
```

Ejemplo:

```text
La operacion repetida es buscar si ya vi el complemento.
Quiero que cueste O(1).
La estructura que lo hace barato es hash map.
```

## Cuando no usar una estructura

| Estructura | No ayuda si... |
|---|---|
| hash map | no buscas existencia, frecuencia o clave -> valor |
| stack | no hay idea de "ultimo abierto/pendiente" |
| queue | no hay niveles ni orden FIFO |
| heap | no necesitas sacar minimo/maximo repetidamente |
| trie | no hay prefijos o busqueda por caracteres |
| Union-Find | no hay conexiones entre grupos |

## Ejemplo: por que hash no ayuda en Increasing Triplet

Increasing Triplet pregunta:

```text
existe first < second < current respetando orden?
```

No pregunta:

```text
existe este valor exacto?
cuantas veces aparece?
cual es el indice de este valor?
```

Por eso hash map no ataca la operacion principal.

La operacion real es:

```text
mantener los mejores candidatos pequeno y mediano
```

La herramienta correcta es:

```text
estado/candidatos
```
