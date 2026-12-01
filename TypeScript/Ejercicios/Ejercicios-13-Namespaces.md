# Ejercicios · Espacios de nombres

Prueba cada solución en un script sin imports. Usa el nombre completo desde fuera de cada `namespace` y observa qué miembros propone el editor después del punto.

## Ejercicio 1. Evita una colisión

Crea los espacios de nombres `Peso` y `Tiempo`. Ambos deben exportar `unidad()`. Una devuelve `"kg"` y la otra `"s"`. Llama a las dos desde el mismo script.

<details><summary>Mostrar solución</summary>

```ts
namespace Peso {
  export function unidad(): string { return "kg"; }
}
namespace Tiempo {
  export function unidad(): string { return "s"; }
}
console.log(Peso.unidad(), Tiempo.unidad()); // kg s
```

</details>

---

## Ejercicio 2. Oculta un detalle

Dentro de `Entradas`, guarda el precio unitario 6 y expón solo la función `total`. Calcula el precio de cuatro entradas. ¿Por qué no puedes leer el precio por `Entradas.precio`?

<details><summary>Mostrar solución</summary>

```ts
namespace Entradas {
  const precio = 6;
  export function total(cantidad: number): number { return cantidad * precio; }
}
console.log(Entradas.total(4)); // 24
```

`precio` pertenece al ámbito interno de `Entradas` y carece de `export`.

</details>

---

## Ejercicio 3. Anida un espacio público

Define `Museo.Horario.apertura` con el valor `10`. Comprueba qué niveles necesitan `export` para poder leer el dato desde fuera.

<details><summary>Mostrar solución</summary>

```ts
namespace Museo {
  export namespace Horario {
    export const apertura = 10;
  }
}
console.log(Museo.Horario.apertura); // 10
```

`Museo` expone `Horario` y `Horario` expone `apertura`.

</details>

---

## Ejercicio 4. Comparte una fórmula interna

Dentro de `Circulos` guarda un valor de π y exporta funciones para el diámetro y la longitud. Haz que longitud use el diámetro y comprueba que para radio 1 el resultado es aproximadamente 6,28.

<details><summary>Mostrar solución</summary>

```ts
namespace Circulos {
  const pi = Math.PI;
  export function diametro(radio: number): number { return radio * 2; }
  export function longitud(radio: number): number { return pi * diametro(radio); }
}
console.log(Circulos.longitud(1).toFixed(2)); // 6.28
```

</details>

---

## Ejercicio 5. Usa un tipo fuera de su grupo

En `Rutas` exporta un tipo `Tramo` con `inicio` y `fin` numéricos. Desde fuera declara un tramo y calcula la distancia entre 8 y 15.

<details><summary>Mostrar solución</summary>

```ts
namespace Rutas {
  export interface Tramo { inicio: number; fin: number }
}
const corto: Rutas.Tramo = { inicio: 8, fin: 15 };
console.log(corto.fin - corto.inicio); // 7
```

`Rutas.Tramo` se usa al comprobar la variable y desaparece del JavaScript generado.

</details>

---

## Ejercicio 6. Conserva un estado interno

En `Turnos` guarda un contador privado que empiece en 0. Dos llamadas públicas a `tomar` deben devolver turnos sucesivos sin permitir que el llamante reasigne el contador.

<details><summary>Mostrar solución</summary>

```ts
namespace Turnos {
  let actual = 0;
  export function tomar(): number { return ++actual; }
}
console.log(Turnos.tomar(), Turnos.tomar()); // 1 2
```

</details>

---

## Ejercicio 7. Construye una instancia desde fuera

En `Archivo` exporta una clase `Carpeta` con un nombre de solo lectura. Crea dos carpetas distintas llamadas Entradas y Salidas e imprime sus nombres.

<details><summary>Mostrar solución</summary>

```ts
namespace Archivo {
  export class Carpeta {
    constructor(public readonly nombre: string) {}
  }
}
const entradas = new Archivo.Carpeta("Entradas");
const salidas = new Archivo.Carpeta("Salidas");
console.log(entradas.nombre, salidas.nombre); // Entradas Salidas
```

</details>

---

## Ejercicio 8. Expón una operación sin abrir un subgrupo

Dentro de `Billetes` crea un namespace interno `Validacion` que decida si una fila es positiva. Exporta únicamente `admite`. Prueba las filas 0 y 3.

<details><summary>Mostrar solución</summary>

```ts
namespace Billetes {
  namespace Validacion {
    export function filaValida(fila: number): boolean { return fila > 0; }
  }
  export function admite(fila: number): boolean { return Validacion.filaValida(fila); }
}
console.log(Billetes.admite(0), Billetes.admite(3)); // false true
```

`Billetes` puede usar la operación interna. Fuera se accede por `Billetes.admite`.

</details>

---

## Ejercicio 9. Amplía una agrupación existente

En un mismo archivo, reparte `Longitudes` en dos declaraciones. La primera exportará `metrosPorKm` y la segunda `aMetros`. Usa la constante desde la segunda y convierte 1,5 km.

<details><summary>Mostrar solución</summary>

```ts
namespace Longitudes {
  export const metrosPorKm = 1000;
}
namespace Longitudes {
  export function aMetros(km: number): number { return km * metrosPorKm; }
}
console.log(Longitudes.aMetros(1.5)); // 1500
```

Las dos declaraciones comparten los miembros exportados del mismo namespace.

</details>

---

## Ejercicio 10. Extrae una utilidad a un módulo

Traslada la operación pública de `Longitudes` del ejercicio 9 a `src/longitud.ts` como módulo. Muestra cómo la pediría el punto de entrada de la página del tema 12 para convertir 2 km.

<details><summary>Mostrar solución</summary>

En `src/longitud.ts` guarda `export function aMetros(km: number): number { return km * 1000; }`. Recupera el HTML con `type="module"` del tema 12 y usa este `src/main.ts`.

```ts
import { aMetros } from "./longitud.js";
console.log(aMetros(2)); // 2000
```

El import declara ahora de qué archivo procede la operación.

</details>

---

[Volver al tema](../Temas/TypeScript-13-Namespaces.md)
