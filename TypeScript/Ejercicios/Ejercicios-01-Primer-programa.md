# Ejercicios · Instalación y primer programa

Trabaja en una carpeta nueva para estas prácticas. Escribe las órdenes en la terminal y guarda los programas con extensión `.ts` en el editor.

## Ejercicio 1. Reconoce la instalación local

Prepara en una carpeta llamada `taquilla` un proyecto que pueda usar otra persona con la misma rama 5.9 del compilador. Localiza en qué archivo quedó registrada la herramienta y comprueba la versión instalada.

<details><summary>Mostrar solución</summary>

```sh
mkdir taquilla
cd taquilla
npm init -y
npm install --save-dev typescript@5.9
npx tsc --version
```

Abre `package.json` y busca `typescript` bajo `devDependencies`. La versión concreta instalada también aparece en `package-lock.json`. La orden de la última línea debe indicar `Version 5.9.` con su número de revisión.

</details>

---

## Ejercicio 2. Calcula las plazas libres

Escribe en `main.ts` una función que reste las plazas ocupadas al aforo. Con aforo 30 y 12 plazas ocupadas, la terminal debe mostrar 18.

<details><summary>Mostrar solución</summary>

```ts
function plazasLibres(aforo: number, ocupadas: number): number {
  return aforo - ocupadas;
}

console.log(plazasLibres(30, 12)); // 18
```

Compila con `npx tsc main.ts` y ejecuta `node main.js`.

</details>

---

## Ejercicio 3. Diagnostica una llamada

Prueba `plazasLibres(30, "12")` con el código anterior. Comprueba los tipos sin generar otro `.js`. Corrige el argumento y repite la comprobación.

<details><summary>Mostrar solución</summary>

`npx tsc main.ts --noEmit` señala `"12"`. Es una cadena, aunque contenga dígitos. Con `plazasLibres(30, 12)` el comando termina sin diagnósticos.

</details>

---

## Ejercicio 4. Compila dos programas y elige cuál abrir

Crea `aviso.ts` con un mensaje de apertura y `turno.ts` con el número `12`. Genera los dos archivos JavaScript con una sola orden y ejecuta únicamente el del turno.

<details><summary>Mostrar solución</summary>

Guarda `console.log("Biblioteca abierta");` en `aviso.ts` y `console.log(12);` en `turno.ts`. Desde su carpeta ejecuta estas órdenes.

```sh
npx tsc aviso.ts turno.ts
node turno.js
```

Encontrarás `aviso.js` y `turno.js` en la carpeta. La última orden solo debe mostrar `12`.

</details>

---

## Ejercicio 5. Encuentra un error de nombre

Declara `const carteles = 3` y prueba a imprimir `cartel`. Localiza la palabra subrayada y comprueba los tipos antes de generar la versión corregida.

<details><summary>Mostrar solución</summary>

```ts
const carteles = 3;
console.log(carteles);
```

`npx tsc aviso.ts --noEmit` marcaba el nombre singular, que carecía de declaración. Guarda el plural en `aviso.ts`, comprueba los tipos y ejecuta `npx tsc aviso.ts` para generar la salida.

</details>

---

## Ejercicio 6. Comprueba qué copia ejecutas

Haz que `aviso.ts` muestre `"Turno A"` y compílalo. Cambia el fuente a `"Turno B"` y ejecuta directamente `node aviso.js`. ¿Qué orden falta para ver el turno nuevo?

<details><summary>Mostrar solución</summary>

Seguirás viendo `Turno A` porque Node lee la copia generada. Ejecuta `npx tsc aviso.ts` y después `node aviso.js`. Ahora verás `Turno B`.

</details>

---

## Ejercicio 7. Elige un tipo de retorno

Escribe `esPar` con un argumento numérico y retorno `boolean`. El resto de una división se obtiene con `%`. Comprueba los valores 8 y 7.

<details><summary>Mostrar solución</summary>

```ts
function esPar(valor: number): boolean {
  return valor % 2 === 0;
}
console.log(esPar(8), esPar(7)); // true false
```

La comparación devuelve un valor lógico que coincide con la anotación del retorno.

</details>

---

## Ejercicio 8. Encuentra un archivo que parece llamarse bien

En una carpeta nueva, el editor ha guardado un programa como `cartel.ts.txt`. Al ejecutar `npx tsc cartel.ts`, la terminal indica que no encuentra el archivo. Explica qué revisarías y consigue mostrar `"Entrada libre"`.

<details><summary>Mostrar solución</summary>

Mira el nombre completo en el explorador del editor. Renombra `cartel.ts.txt` a `cartel.ts`, guarda dentro `console.log("Entrada libre");` y abre una terminal en esa carpeta del proyecto. `npx tsc cartel.ts` crea `cartel.js`. Comprueba el mensaje con `node cartel.js`.

</details>

---

## Ejercicio 9. Distingue un cálculo incorrecto de un error de tipos

Una función para hallar el perímetro de un cuadrado multiplica el lado por 2. Usa el lado 5 para demostrar que el programa puede compilar y devolver un resultado incorrecto. Corrígelo.

<details><summary>Mostrar solución</summary>

Con `return lado * 2` la salida era `10`. Una firma numérica admite esa operación. El cuadrado tiene cuatro lados.

```ts
function perimetro(lado: number): number {
  return lado * 4;
}
console.log(perimetro(5)); // 20
```

</details>

---

## Ejercicio 10. Entrega un programa que pueda ejecutar Node

Crea `saldo.ts`. Una función debe recibir tres números, saldo inicial, ingreso y gasto, y devolver el saldo final. Con 20, 6 y 9 debe dar 17. Indica qué archivo necesita quien vaya a ejecutarlo con Node.

<details><summary>Mostrar solución</summary>

```ts
function saldoFinal(inicial: number, ingreso: number, gasto: number): number {
  return inicial + ingreso - gasto;
}
console.log(saldoFinal(20, 6, 9)); // 17
```

Compila con `npx tsc saldo.ts`. Quien tenga Node puede ejecutar `node saldo.js`. Conserva `saldo.ts` para editar el programa.

</details>

---

[Volver al tema](../Temas/TypeScript-01-Primer-programa.md)
