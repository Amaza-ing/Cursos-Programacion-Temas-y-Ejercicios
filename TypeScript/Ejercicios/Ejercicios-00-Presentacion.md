# Ejercicios · Presentación del curso

Haz estas pruebas en el Playground. Sustituye el código entre ejercicios. Antes de pulsar **Run**, anota qué crees que aparecerá en el panel de salida.

## Ejercicio 1. Muestra un mensaje

Escribe una instrucción que muestre `Turno abierto`. Conserva el espacio entre las palabras.

<details><summary>Mostrar solución</summary>

```ts
console.log("Turno abierto");
```

Las comillas delimitan el texto. La consola muestra las palabras sin esas comillas.

</details>

---

## Ejercicio 2. Dale un nombre a un dato

Guarda el número de la planta, `4`, en una constante llamada `planta`. Muestra primero la palabra *planta* y luego el número que contiene.

<details><summary>Mostrar solución</summary>

```ts
const planta = 4;
console.log("planta");
console.log(planta);
```

En la segunda línea pides un texto literal. En la tercera pides el valor de la constante.

</details>

---

## Ejercicio 3. Calcula lo que queda

Un juego empieza con 12 fichas y reparte 5. Guarda cada cantidad con un nombre y calcula cuántas quedan. Cambia las repartidas a 8 y vuelve a ejecutar.

<details><summary>Mostrar solución</summary>

```ts
const iniciales = 12;
const repartidas = 5;
console.log(iniciales - repartidas); // 7
```

Al cambiar `5` por `8` se imprimirá `4`. La resta se puede conservar.

</details>

---

## Ejercicio 4. Lee dos instrucciones en orden

Muestra primero `"Preparando"` y luego `"Listo"`. Intercambia las líneas y comprueba qué parte del resultado cambia.

<details><summary>Mostrar solución</summary>

```ts
console.log("Preparando");
console.log("Listo");
```

Aparecen dos mensajes en ese orden. Al mover la segunda línea arriba, `Listo` aparece primero.

</details>

---

## Ejercicio 5. Distingue texto y suma

Prueba por separado `console.log(6 + 2)` y `console.log("6" + "2")`. Predice ambos resultados y elige qué versión usarías para sumar dos puntuaciones.

<details><summary>Mostrar solución</summary>

La primera muestra `8` porque los dos valores son números. La segunda une las cadenas y muestra `62`. Al sumar puntuaciones, usa `6 + 2`.

</details>

---

## Ejercicio 6. Escribe una función pequeña

Crea `doble`, una función con un único parámetro numérico que devuelva el doble. Muestra el resultado con `7` y con `0`.

<details><summary>Mostrar solución</summary>

```ts
function doble(valor: number) {
  return valor * 2;
}

console.log(doble(7), doble(0)); // 14 0
```

`valor` recibe un número distinto en cada llamada.

</details>

---

## Ejercicio 7. Reconoce el argumento señalado

Una función `mitad` divide un número entre dos. Escríbela, llámala con el texto `"18"` y lee el aviso. Corrige solo la llamada para obtener `9`.

<details><summary>Mostrar solución</summary>

```ts
function mitad(cantidad: number) {
  return cantidad / 2;
}

console.log(mitad(18)); // 9
```

Con comillas, el argumento sería una cadena. El subrayado señala el valor que debe coincidir con `number`.

</details>

---

## Ejercicio 8. Reutiliza el valor devuelto

Una fila tiene 6 asientos. Usa la función `doble` del ejercicio 6, guarda el resultado de duplicar la fila y réstale un asiento reservado. Deben quedar 11.

<details><summary>Mostrar solución</summary>

```ts
function doble(valor: number) {
  return valor * 2;
}

const dosFilas = doble(6);
console.log(dosFilas - 1); // 11
```

El `return` permite usar lo calculado en otra operación.

</details>

---

## Ejercicio 9. Comenta una línea

Prepara un programa que escriba `"Ensayo"` y `"Función"`. Utiliza `//` para que por ahora solo se muestre `"Función"`. Recupera el primer mensaje sin volver a escribirlo.

<details><summary>Mostrar solución</summary>

```ts
// console.log("Ensayo");
console.log("Función");
```

Quita `//` de la primera línea para volver a ejecutar ambas instrucciones.

</details>

---

## Ejercicio 10. Compara los dos paneles

Escribe `repartir(total: number, grupos: number)` para dividir 20 objetos entre 4 grupos. Abre la pestaña **JS** y localiza qué parte de la función permite reconocer todavía el cálculo.

<details><summary>Mostrar solución</summary>

```ts
function repartir(total: number, grupos: number) {
  return total / grupos;
}
console.log(repartir(20, 4)); // 5
```

En el panel de JavaScript continúan los nombres `total` y `grupos`, la división y el `return`. Las anotaciones `: number` solo aparecen en el panel TypeScript.

</details>

---

[Volver al tema](../Temas/TypeScript-00-Presentacion.md)
