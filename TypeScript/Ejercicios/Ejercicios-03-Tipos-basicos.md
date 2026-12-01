# Ejercicios · Tipos de datos básicos

Prueba cada solución por separado en `src/main.ts`. Mantén activo `strict` para que el editor te avise cuando una propiedad o un resultado pueda faltar.

## Ejercicio 1. Cuenta las plazas

Declara un nombre de actividad, un precio decimal y una variable lógica que indique si hay plazas. Imprime el precio de dos inscripciones a 7,50.

<details><summary>Mostrar solución</summary>

```ts
const actividad: string = "Torno";
const precio: number = 7.5;
const hayPlazas: boolean = true;
console.log(actividad, precio * 2, hayPlazas); // Torno 15 true
```

</details>

---

## Ejercicio 2. Rellena una lista vacía

Empieza con un array vacío de números y añade las duraciones 15 y 20. Comprueba su longitud. ¿Qué ocurre si intentas añadir `"30"`?

<details><summary>Mostrar solución</summary>

```ts
const duraciones: number[] = [];
duraciones.push(15, 20);
console.log(duraciones.length); // 2
```

`duraciones.push("30")` produce un error de tipos. Para guardar treinta minutos, usa `30`.

</details>

---

## Ejercicio 3. Describe una medición

Una balanza entrega un peso numérico y el nombre de la unidad. Describe esa forma con un tipo de objeto e imprime `250 g`. Comprueba qué sucede si escribes `unidadMedida` en lugar del nombre declarado.

<details><summary>Mostrar solución</summary>

```ts
const medida: { peso: number; unidad: string } = { peso: 250, unidad: "g" };
console.log(medida.peso + " " + medida.unidad); // 250 g
```

El tipo permite detectar la propiedad mal escrita antes de ejecutar.

</details>

---

## Ejercicio 4. Sustituye any

Una etiqueta admite texto o `null`. Escribe una función que muestre el texto en mayúsculas o `"SIN ETIQUETA"`. Prueba los dos casos.

<details><summary>Mostrar solución</summary>

```ts
function rotulo(etiqueta: string | null): string {
  return etiqueta?.toUpperCase() ?? "SIN ETIQUETA";
}

console.log(rotulo("barro"), rotulo(null)); // BARRO SIN ETIQUETA
```

</details>

---

## Ejercicio 5. Conserva el cero

Una lectura puede ser `0` o estar ausente. Usa un valor predeterminado de 15 solo cuando recibas `undefined`. Prueba los dos casos.

<details><summary>Mostrar solución</summary>

```ts
function temperatura(lectura: number | undefined): number {
  return lectura ?? 15;
}
console.log(temperatura(0), temperatura(undefined)); // 0 15
```

</details>

---

## Ejercicio 6. Obtén un booleano de una comparación

Una maleta se admite si pesa como máximo 20 kg. Guarda el resultado de comprobar una de 20 y otra de 21. Imprime los dos valores lógicos.

<details><summary>Mostrar solución</summary>

```ts
const limite = 20;
const primera: boolean = 20 <= limite;
const segunda: boolean = 21 <= limite;
console.log(primera, segunda); // true false
```

La comparación incluye el valor del límite.

</details>

---

## Ejercicio 7. Lee una posición que conoces

Un array de colores contiene `"rojo"`, `"verde"` y `"azul"` en ese orden. Sustituye el segundo color por `"ámbar"` e imprime la lista con comas. Usa `join(", ")` para unir sus elementos.

<details><summary>Mostrar solución</summary>

```ts
const colores: string[] = ["rojo", "verde", "azul"];
colores[1] = "ámbar";
console.log(colores.join(", ")); // rojo, ámbar, azul
```

La primera posición es `0` y la segunda es `1`.

</details>

---

## Ejercicio 8. Escoge una anotación para una espera

Un dorsal empieza sin asignar y luego recibe el número 12. Describe ambos estados sin usar `any`. Explica qué ocurriría al asignar `"12"`.

<details><summary>Mostrar solución</summary>

```ts
let dorsal: number | null = null;
console.log(dorsal); // null
dorsal = 12;
console.log(dorsal); // 12
```

La cadena `"12"` queda fuera de las dos posibilidades declaradas.

</details>

---

## Ejercicio 9. Busca una palabra por longitud

En `["pan", "arroz"]` busca la primera palabra de cinco letras. Imprime esa palabra o `"ninguna"`. Repite con una longitud de nueve.

<details><summary>Mostrar solución</summary>

```ts
const alimentos = ["pan", "arroz"];
function buscarLongitud(longitud: number): string {
  return alimentos.find(palabra => palabra.length === longitud) ?? "ninguna";
}
console.log(buscarLongitud(5), buscarLongitud(9)); // arroz ninguna
```

</details>

---

## Ejercicio 10. Tipa una caja de herramientas

Reúne en un objeto el nombre de una caja, su lista de herramientas y si está precintada. Añade una llave a la lista e imprime el nombre y la cantidad total.

<details><summary>Mostrar solución</summary>

```ts
const caja: { nombre: string; herramientas: string[]; precintada: boolean } = {
  nombre: "Taller", herramientas: ["sierra"], precintada: false
};
caja.herramientas.push("llave");
console.log(caja.nombre, caja.herramientas.length); // Taller 2
```

</details>

---

[Volver al tema](../Temas/TypeScript-03-Tipos-basicos.md)
