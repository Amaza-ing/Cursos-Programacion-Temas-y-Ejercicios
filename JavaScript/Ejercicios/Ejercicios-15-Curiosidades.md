# Ejercicios · Curiosidades y Comportamientos Extraños en JavaScript

Predice el resultado de cada expresión antes de ejecutarla en la consola. Después señala qué conversión o qué regla explica lo que ves.

## Ejercicio 1. Suma antes de concatenar

Compara `2 + 3 + "4"` con `"2" + 3 + 4`.

<details><summary>Mostrar solución</summary>

La primera expresión produce la cadena `"54"`. La segunda concatena desde el principio y produce `"234"`.

</details>

---

## Ejercicio 2. Distingue número inválido

Compara `Number.isNaN("x")` y `Number.isNaN(Number("x"))`.

<details><summary>Mostrar solución</summary>

La primera devuelve falso porque la cadena no es el valor numérico `NaN`. La segunda devuelve verdadero después de la conversión.

</details>

---

## Ejercicio 3. Encuentra un hueco real

Compara `0 in Array(1)` y `0 in [undefined]`. ¿Por qué difieren aunque ambas longitudes sean 1?

<details><summary>Mostrar solución</summary>

El primer resultado es falso porque no existe la propiedad de índice 0. En el segundo sí existe y contiene `undefined`.

</details>

---

## Ejercicio 4. Comprueba dos ceros

Predice `0 === -0` y `Object.is(0, -0)`.

<details><summary>Mostrar solución</summary>

La igualdad estricta devuelve verdadero. `Object.is` distingue los dos ceros y devuelve falso.

</details>

---

## Ejercicio 5. Reconoce dos objetos distintos

Predice `Object.is({ n: 1 }, { n: 1 })` y compáralo con una variable comparada consigo misma.

<details><summary>Mostrar solución</summary>

Los literales crean objetos distintos y el primer resultado es falso. Con `const x = { n: 1 }; Object.is(x, x)` el resultado es verdadero.

</details>

---

## Ejercicio 6. Cuenta unidades de una cadena

Comprueba `"🌙".length` y `[..."🌙"].length`. ¿Qué está contando cada expresión?

<details><summary>Mostrar solución</summary>

La primera cuenta dos unidades UTF-16. El iterador de la segunda produce un punto de código para esa luna, por lo que la longitud es 1.

</details>

---

## Ejercicio 7. Lee una conversión booleana

Compara `Boolean("0")`, `Boolean(0)` y `Boolean([])`.

<details><summary>Mostrar solución</summary>

Dan verdadero, falso y verdadero. La cadena contiene un carácter y el array es un objeto aunque esté vacío.

</details>

---

## Ejercicio 8. Compara un decimal calculado

Averigua si `0.2 + 0.1 === 0.3` y comprueba la diferencia con una tolerancia de `1e-10`.

<details><summary>Mostrar solución</summary>

La comparación exacta es falsa. `Math.abs(0.2 + 0.1 - 0.3) < 1e-10` es verdadera por la representación binaria de estos decimales.

</details>

---

## Ejercicio 9. Interpreta una propiedad ausente

Predice `typeof sitioAusente` si ese nombre ni siquiera está declarado. Compáralo con leerlo directamente.

<details><summary>Mostrar solución</summary>

`typeof sitioAusente` devuelve la cadena `"undefined"` para un nombre no declarado. Leer `sitioAusente` directamente lanza `ReferenceError`.

</details>

---

## Ejercicio 10. Observa el orden de sort

Ordena `[8, 21, 3]` primero con `sort()` y después con un comparador numérico.

<details><summary>Mostrar solución</summary>

En copias separadas, `sort()` da `[21, 3, 8]` porque compara sus representaciones como texto. `sort((a, b) => a - b)` da `[3, 8, 21]`.

</details>

---

[Volver al tema](../Temas/JavaScript-15-Curiosidades.md)
