# Ejercicios · Módulos con import y export

Usa el proyecto con módulos nativos del tema. Escribe `.js` en los imports relativos y comprueba la salida a través de `http://localhost:8080`. Cada ejercicio independiente puede sustituir el punto de entrada anterior.

## Ejercicio 1. Exporta una función

Crea `src/tiempo.ts` con una función que convierta minutos en segundos. Impórtala desde `src/main.ts`. Comprueba en el navegador que 3 minutos dan 180 segundos.

<details><summary>Mostrar solución</summary>

**`src/tiempo.ts`**

```ts
export function aSegundos(minutos: number): number { return minutos * 60; }
```

**`src/main.ts`**

```ts
import { aSegundos } from "./tiempo.js";
console.log(aSegundos(3)); // 180
```

Compila y usa el HTML con `type="module"` del tema.

</details>

---

## Ejercicio 2. Exporta solo el tipo

Crea `src/parada.ts` con una interfaz que tenga nombre y línea. Úsala en el punto de entrada para tipar un objeto. ¿Queda alguna importación de la interfaz en el JavaScript?

<details><summary>Mostrar solución</summary>

**`src/parada.ts`**

```ts
export interface Parada { nombre: string; linea: number }
```

**`src/main.ts`**

```ts
import type { Parada } from "./parada.js";
const parada: Parada = { nombre: "Puerto", linea: 3 };
console.log(parada.nombre); // Puerto
```

La importación de tipo se elimina al compilar.

</details>

---

## Ejercicio 3. Resuelve dos nombres iguales

Dos módulos exportan una función llamada `etiqueta`. Una recibe un número de mesa y otra una ciudad. Impórtalas con nombres locales distintos.

<details><summary>Mostrar solución</summary>

**`src/mesa.ts`**

```ts
export function etiqueta(numero: number): string { return "Mesa " + numero; }
```

**`src/ciudad.ts`**

```ts
export function etiqueta(ciudad: string): string { return ciudad.toUpperCase(); }
```

**`src/main.ts`**

```ts
import { etiqueta as etiquetaMesa } from "./mesa.js";
import { etiqueta as etiquetaCiudad } from "./ciudad.js";
console.log(etiquetaMesa(2), etiquetaCiudad("Vigo")); // Mesa 2 VIGO
```

</details>

---

## Ejercicio 4. Deja un dato privado en el módulo

Crea `src/precios.ts` con una tarifa fija de 3 y exporta solo la función `importe(cantidad)`. Desde `main.ts` calcula el precio de cuatro unidades.

<details><summary>Mostrar solución</summary>

En `src/precios.ts` guarda el cálculo.

```ts
const tarifa = 3;
export function importe(cantidad: number): number { return tarifa * cantidad; }
```

En `src/main.ts` importa únicamente la operación pública.

```ts
import { importe } from "./precios.js";
console.log(importe(4)); // 12
```

</details>

---

## Ejercicio 5. Ajusta una ruta entre carpetas

Mueve el archivo `tiempo.ts` del ejercicio 1 a `src/utilidades/tiempo.ts`. Corrige el punto de entrada para calcular 120 segundos a partir de dos minutos.

<details><summary>Mostrar solución</summary>

```ts
import { aSegundos } from "./utilidades/tiempo.js";
console.log(aSegundos(2)); // 120
```

Tras compilar, comprueba que existe `public/utilidades/tiempo.js`.

</details>

---

## Ejercicio 6. Distingue exportación y nombre local

En `src/temperatura.ts` exporta `aFahrenheit`, que calcule `celsius * 9 / 5 + 32`. Úsala con el nombre local `convertir` para transformar 0 °C.

<details><summary>Mostrar solución</summary>

Guarda la conversión en `src/temperatura.ts`.

```ts
export function aFahrenheit(celsius: number): number { return celsius * 9 / 5 + 32; }
```

En `src/main.ts` cambia el nombre al importar.

```ts
import { aFahrenheit as convertir } from "./temperatura.js";
console.log(convertir(0)); // 32
```

</details>

---

## Ejercicio 7. Comparte un tipo con dos funciones

Crea `src/medida.ts` con `Medida`, que tenga cantidad y unidad. En `src/mostrar.ts` escribe dos funciones que reciban esa interfaz. Una devuelve la cantidad y la otra el texto completo.

<details><summary>Mostrar solución</summary>


**`src/medida.ts`**

```ts
export interface Medida { cantidad: number; unidad: string }
```


**`src/mostrar.ts`**

```ts
import type { Medida } from "./medida.js";
export function valor(m: Medida): number { return m.cantidad; }
export function rotulo(m: Medida): string { return m.cantidad + " " + m.unidad; }
```

Pruébalas desde `src/main.ts`.

```ts
import { valor, rotulo } from "./mostrar.js";
const arroz = { cantidad: 500, unidad: "g" };
console.log(valor(arroz), rotulo(arroz)); // 500 500 g
```

</details>

---

## Ejercicio 8. Conserva dos variables locales con el mismo nombre

Usa `src/norte.ts` y `src/sur.ts`. En ambos módulos declara una constante interna `nombre`. Exporta funciones que permitan leer ambas desde `main.ts` sin que sus nombres entren en conflicto.

<details><summary>Mostrar solución</summary>

Guarda `const nombre = "Norte"; export function norte() { return nombre; }` en `norte.ts`. En `sur.ts` escribe `const nombre = "Sur"; export function sur() { return nombre; }`. En `main.ts` importa las dos funciones.

```ts
import { norte } from "./norte.js";
import { sur } from "./sur.js";
console.log(norte(), sur()); // Norte Sur
```

Cada `nombre` pertenece a su módulo.

</details>

---

## Ejercicio 9. Detecta un nombre que no se ha exportado

El módulo del ejercicio 4 exporta `importe` y alguien escribió `import { tarifa } from "./precios.js"` para cobrar seis unidades. Repara el código manteniendo la tarifa dentro de su módulo.

<details><summary>Mostrar solución</summary>

```ts
import { importe } from "./precios.js";
console.log(importe(6)); // 18
```

La función ya conoce la tarifa. El consumidor solo necesita pasarle las unidades.

</details>

---

## Ejercicio 10. Sigue una cadena de tres módulos

Usa la función `aSegundos` del ejercicio 1 en `src/reloj.ts` para construir una etiqueta. Importa solo la etiqueta en `main.ts`. Comprueba en la pestaña Red que se cargan los tres archivos al mostrar `"90 s"`.

<details><summary>Mostrar solución</summary>

Con `tiempo.ts` en `src`, crea `src/reloj.ts`.

```ts
import { aSegundos } from "./tiempo.js";
export function etiquetaTiempo(minutos: number): string { return aSegundos(minutos) + " s"; }
```


**`src/main.ts`**

```ts
import { etiquetaTiempo } from "./reloj.js";
console.log(etiquetaTiempo(1.5)); // 90 s
```

Compila, abre **Red** y recarga. Deben aparecer `main.js`, `reloj.js` y `tiempo.js`.

</details>

---

[Volver al tema](../Temas/TypeScript-12-Modulos.md)
