# Ejercicios · Pruebas unitarias con Jest

Usa Jest en `taller-webpack`. Para los ejercicios sobre alias, crea `src/alias.ts` con esta función y coloca sus pruebas en `tests/alias.test.ts`. Ejecuta `npm run test:tipos` y `npm test` al terminar cada cambio.

```ts
export function normalizarAlias(nombre: string): string {
  const limpio = nombre.trim();
  if (!limpio) throw new Error("Falta el alias");
  return limpio.toUpperCase();
}
```

## Ejercicio 1. Comprueba un resultado concreto

Importa `normalizarAlias` y escribe una prueba que pida `"LUNA"` al pasarle `" luna "`. El nombre de la prueba debe explicar qué comprueba.

<details><summary>Mostrar solución</summary>

```ts
import { normalizarAlias } from "../src/alias";

test("quita los espacios exteriores y pasa el alias a mayúsculas", () => {
  expect(normalizarAlias(" luna ")).toBe("LUNA");
});
```

</details>

---

## Ejercicio 2. Verifica una excepción

En el mismo archivo, añade una prueba para un alias compuesto solo por espacios. Comprueba el mensaje exacto que explica el fallo.

<details><summary>Mostrar solución</summary>

```ts
test("un alias en blanco informa del dato que falta", () => {
  expect(() => normalizarAlias("   ")).toThrow(/^Falta el alias$/);
});
```

En la expresión regular, `^` marca el principio del mensaje y `$` el final. Así se comprueba el mensaje completo.

</details>

---

## Ejercicio 3. Prueba un método tras dos llamadas

Crea una clase `Contador` que empiece en cero y devuelva el siguiente número cada vez que llames a `siguiente`. Escribe una prueba que detecte si se pierde el estado entre llamadas.

<details><summary>Mostrar solución</summary>

**`src/contador.ts`**

```ts
export class Contador {
  private valor = 0;
  siguiente(): number {
    this.valor++;
    return this.valor;
  }
}
```

**`tests/contador.test.ts`**

```ts
import { Contador } from "../src/contador";

test("avanza sobre la misma instancia", () => {
  const contador = new Contador();
  expect(contador.siguiente()).toBe(1);
  expect(contador.siguiente()).toBe(2);
});
```

</details>

---

## Ejercicio 4. Lee una prueba fallida

Cambia temporalmente el primer resultado esperado de `"LUNA"` a `"luna"`. Ejecuta Jest y explica los valores de *Expected* y *Received*. Recupera después la expectativa correcta.

<details><summary>Mostrar solución</summary>

Jest indica que esperaba `"luna"` y recibió `"LUNA"`. Como el requisito del enunciado pide mayúsculas, la corrección está en la prueba. Restituye `toBe("LUNA")` y ejecútala otra vez.

</details>

---

## Ejercicio 5. Agrupa entradas con el mismo comportamiento

Amplía la prueba de alias a `"Ana"`, `"  sol"` y `"mar "` sin copiar el mismo cuerpo tres veces. Usa una tabla con entrada y salida esperada.

<details><summary>Mostrar solución</summary>

```ts
test.each([
  ["Ana", "ANA"],
  ["  sol", "SOL"],
  ["mar ", "MAR"]
])("normaliza %s como %s", (entrada, esperado) => {
  expect(normalizarAlias(entrada)).toBe(esperado);
});
```

Jest ejecuta una prueba independiente por fila.

</details>

---

## Ejercicio 6. Compara colecciones

Una función devuelve una lista nueva con el nombre `"Paz"` añadido a `["Ivo"]`. En una prueba compara el contenido y verifica que el array de entrada conserva un único nombre.

<details><summary>Mostrar solución</summary>

```ts
function inscribir(lista: string[], nombre: string): string[] { return [...lista, nombre]; }

test("inscribe en una copia", () => {
  const original = ["Ivo"];
  expect(inscribir(original, "Paz")).toEqual(["Ivo", "Paz"]);
  expect(original).toEqual(["Ivo"]);
});
```

`toEqual` compara el contenido de los arrays.

</details>

---

## Ejercicio 7. Aísla el estado entre pruebas

Con `Contador` del ejercicio 3, escribe dos pruebas que puedan ejecutarse en cualquier orden. En una la primera llamada debe dar 1. En la otra, dos llamadas deben llegar a 2.

<details><summary>Mostrar solución</summary>

Añade estas pruebas al archivo que importa `Contador`.

```ts
test("un contador nuevo empieza su secuencia en uno", () => {
  expect(new Contador().siguiente()).toBe(1);
});

test("el segundo paso del mismo contador devuelve dos", () => {
  const actual = new Contador();
  actual.siguiente();
  expect(actual.siguiente()).toBe(2);
});
```

Cada prueba construye su instancia antes de usarla.

</details>

---

## Ejercicio 8. Comprueba qué regla protege la prueba

Sustituye `nombre.trim()` por `nombre` en la función de alias. ¿Qué caso del ejercicio 1 permite distinguir las dos versiones? Restablece el código.

<details><summary>Mostrar solución</summary>

El caso `" luna "` produce `" LUNA "` si se pierde el `trim()`. Una prueba que pasara solo `"luna"` seguiría aprobada con ambas versiones. Después de recuperar `trim()` deben aprobarse los dos primeros ejercicios.

</details>

---

## Ejercicio 9. Distingue una llamada incompatible

Añade provisionalmente `normalizarAlias(7)` dentro de un test del alias. Ejecuta el comando que comprueba las anotaciones. ¿Qué cambiarías si el requisito real es aceptar el texto `"7"`?

<details><summary>Mostrar solución</summary>

`npm run test:tipos` señala que `number` es incompatible con `string`. Usa `expect(normalizarAlias("7")).toBe("7")` y vuelve a comprobar los tipos y los tests. La firma de la función se conserva.

</details>

---

## Ejercicio 10. Haz que un límite distinga dos implementaciones

Un pedido llega sin gastos desde 30 euros inclusive. Escribe una función y una prueba con 29, 30 y 31 que detecte el error de usar `>` donde hace falta `>=`.

<details><summary>Mostrar solución</summary>

```ts
function envioGratis(total: number): boolean { return total >= 30; }

test("el umbral de envío gratuito incluye treinta", () => {
  expect(envioGratis(29)).toBe(false);
  expect(envioGratis(30)).toBe(true);
  expect(envioGratis(31)).toBe(true);
});
```

Cambia el operador para comprobar que falla la expectativa del valor exacto.

</details>

---

[Volver al tema](../Temas/TypeScript-17-Jest.md)
