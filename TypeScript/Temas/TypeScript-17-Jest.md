# Tema 17. Pruebas unitarias con Jest

Imagina que cambias por error una resta por una suma. El programa seguirá trabajando con números y TypeScript puede compilarlo. Para saber si la cuenta es correcta necesitas un caso con un resultado conocido. Una **prueba unitaria** convierte ese caso en código que puedes repetir tras cada cambio.

[![Pruebas unitarias con Jest](https://img.youtube.com/vi/c_LldztMj1I/0.jpg)](https://www.youtube.com/watch?v=c_LldztMj1I&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/17-testing-with-jest)

## Preparar el entorno de pruebas

Trabaja en `taller-webpack`. **Jest** encuentra las pruebas, las ejecuta e informa de cuáles fallan. **Babel** transforma los archivos de pruebas para que Jest pueda ejecutar el JavaScript. Como Babel retira las anotaciones, añadiremos también una comprobación con el compilador de TypeScript. Las órdenes instalarán estas herramientas, guardarán las dos formas de comprobar el proyecto en `package.json` y crearán la carpeta `tests`.

```sh
npm install -D jest@29 babel-jest@29 @babel/core@7 @babel/preset-env@7 @babel/preset-typescript@7 @types/jest@29
npm pkg set "scripts.test=jest" "scripts.test:tipos=tsc -p tsconfig.pruebas.json"
mkdir tests
```

Crea `babel.config.cjs` junto a `package.json`. El primer ajuste prepara el código para la versión de Node.js que ejecuta las pruebas. El segundo permite a Babel leer la sintaxis TypeScript.

```js
module.exports = {
  presets: [
    ["@babel/preset-env", { targets: { node: "current" } }],
    "@babel/preset-typescript"
  ]
};
```

Guarda `tsconfig.pruebas.json` en esa misma carpeta. Con este archivo podrás comprobar juntos los tipos del programa y los de las pruebas, incluidas las llamadas a `test` y `expect` de Jest.

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": { "types": ["jest"], "noEmit": true, "rootDir": "." },
  "include": ["src", "tests"]
}
```

`extends` parte de las opciones que ya usas para compilar el proyecto. Aquí `include` abarca `src` y `tests`, y `noEmit` pide al compilador que informe de errores sin escribir más archivos JavaScript.

## Preparar una función que se pueda probar sola

Guarda `restantes` en `src/plazas.ts`. Recibirá el aforo de una sala y el número de plazas ocupadas, y devolverá cuántas quedan libres. Si han entrado tres personas en una sala de diez, debe devolver siete. Si la ocupación es negativa o supera el aforo, la función interrumpirá la llamada con un `RangeError`, el error que usaremos para indicar un valor fuera de rango.

```ts
export function restantes(aforo: number, ocupadas: number): number {
  if (ocupadas < 0 || ocupadas > aforo) {
    throw new RangeError("Ocupación fuera de rango");
  }
  return aforo - ocupadas;
}
```

Como `restantes` solo depende de sus dos argumentos, puedes probarla directamente. En `tests/plazas.test.ts` vas a describir tres situaciones con `test`. Para una sala con plazas libres y para otra llena, usarás `expect(...).toBe(...)` para comparar el valor devuelto con la cantidad esperada. Cuando se supere el aforo, `toThrow` comprobará que la llamada lance `RangeError`.

```ts
import { restantes } from "../src/plazas";

test("quedan siete plazas cuando se ocupan tres de diez", () => {
  expect(restantes(10, 3)).toBe(7);
});

test("una sala llena tiene cero plazas libres", () => {
  expect(restantes(10, 10)).toBe(0);
});

test("rechaza una ocupación mayor que el aforo", () => {
  expect(() => restantes(10, 11)).toThrow(RangeError);
});
```

## Leer una prueba y su resultado

Lee el primer caso en voz alta. Con el aforo y la ocupación que indica el nombre, `restantes(10, 3)` es el resultado real y `7` es el esperado. `toBe` comprueba que coinciden. El segundo caso prueba el límite exacto. En el tercero pasamos `() => restantes(10, 11)` a `expect`. Así Jest decide cuándo ejecutar la llamada y puede observar la excepción. Si la ejecutaras antes de entrar en `expect`, se interrumpiría la prueba antes de la comparación.

Ejecuta estas dos órdenes desde la raíz de `taller-webpack`. `npm run test:tipos` comprobará si los tipos encajan. `npm test` llamará a Jest para ejecutar los tres casos y comparar lo ocurrido con lo esperado.

```sh
npm run test:tipos
npm test
```

Deberías ver tres pruebas aprobadas. Cambia la resta por una suma y repite `npm test`. Lee el nombre de la prueba que falla y los campos *Expected* y *Received*. Para el primer caso, recibirás `13` cuando esperabas `7`. Ese par de valores te permite volver a la operación que causó el fallo. Recupera la resta y vuelve a ejecutar las pruebas.

Cuando escribas un caso propio, elige primero qué tendría que ocurrir con datos concretos. Un buen caso permite distinguir una implementación correcta de una equivocada. En esta función, probar solo el aforo cero y la ocupación cero dejaría pasar tanto la resta como la suma. [Primeros pasos con Jest y TypeScript](https://jestjs.io/docs/29.7/getting-started#using-typescript)

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-17-Jest.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-17-Jest)
