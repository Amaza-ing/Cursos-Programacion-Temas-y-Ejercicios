# Tema 1. Instalación y primer programa

En el Playground, un botón se ocupaba de preparar y ejecutar el programa. Vamos a hacer esos pasos por separado para que puedas localizar tus archivos y saber en cuál corregir un error. Al terminar tendrás un pequeño programa que calcula el coste de unas entradas.

[![Instalación y primer programa](https://img.youtube.com/vi/9lYJjWkm6-Y/0.jpg)](https://www.youtube.com/watch?v=9lYJjWkm6-Y&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/01-typescript-installaion)

## Dónde escribir cada cosa

Abre tu editor de código y una terminal. La **terminal** es la ventana donde escribes órdenes como `node --version` y pulsas Intro. El programa que vas a construir se escribe en un archivo del editor. Si usas Visual Studio Code, puedes abrir la terminal desde el menú **Terminal**.

Instala Node.js con npm y abre una terminal nueva después de instalarlo. **Node.js** ejecuta JavaScript en tu equipo. **npm** instala las herramientas del proyecto. **TypeScript** incluye el compilador `tsc`, que comprueba tu archivo y puede convertirlo a JavaScript. [Descargas de Node.js](https://nodejs.org/es/download)

## Crear el proyecto

Empieza en la carpeta donde quieras guardar tus prácticas. Las dos primeras órdenes comprueban que puedes usar Node.js y npm desde la terminal. Después crearás `taller-ts`, entrarás en esa carpeta e instalarás allí el compilador de TypeScript. Ejecuta las órdenes una a una.

```sh
node --version
npm --version
mkdir taller-ts
cd taller-ts
npm init -y
npm install --save-dev typescript@5.9
npx tsc --version
```

`mkdir` crea la carpeta y `cd` hace que las siguientes órdenes se ejecuten dentro de ella. `npm init -y` crea `package.json`, el archivo que describe el proyecto. `--save-dev` registra TypeScript como herramienta de desarrollo. Verás también `node_modules`, donde npm instala los paquetes, y `package-lock.json`, donde anota las versiones concretas.

`npx tsc --version` te confirma que la copia local está disponible. En el vídeo se instala el compilador globalmente con `npm install -g typescript`. Los apuntes usan `npx tsc` desde la carpeta del proyecto para que todos los ejemplos trabajen con la versión 5.9.

## Del archivo fuente al resultado

En la taquilla quieres calcular cuánto cuestan tres entradas de ocho euros. `costeEntradas` recibirá la cantidad de entradas y el precio de una, y devolverá el importe de la compra. La última línea llamará a la función y mostrará ese importe en la consola. Abre `taller-ts` en el editor y guarda el programa en `main.ts`, junto a `package.json`.

```ts
function costeEntradas(cantidad: number, precio: number): number {
  return cantidad * precio;
}

console.log(costeEntradas(3, 8));
```

`cantidad` y `precio` son las entradas de la función. La anotación que va después del paréntesis, `): number`, indica qué resultado debe devolver. Ahora pasa a la terminal, dentro de `taller-ts`. Primero, `npx tsc` convertirá el archivo que acabas de guardar en `main.js`. Después, Node.js ejecutará ese JavaScript para que puedas ver el importe.

```sh
npx tsc main.ts
node main.js
```

Una compilación correcta puede terminar sin mostrar ningún mensaje. Al ejecutar `node main.js` deberías ver `24`, el resultado de multiplicar tres por ocho. Abre ambos archivos en el editor y compara la primera línea de cada uno. En el JavaScript verás los nombres de los parámetros sin las anotaciones.

## Hacer un cambio y localizar un error

Cambia el precio a `9` en `main.ts`. Guarda, compila de nuevo y ejecuta el JavaScript. Debes obtener `27`. Si sigues viendo `24`, comprueba el nombre del archivo que editaste y repite las dos órdenes en ese orden. Un cambio en `main.js` se perderá la próxima vez que compiles.

Ahora pasa `"9"` como precio y ejecuta `npx tsc main.ts --noEmit`. Lee el nombre de archivo, la línea y el argumento señalado. Las comillas convierten el precio en texto. `--noEmit` permite revisar los tipos sin volver a escribir `main.js`. Quita las comillas y comprueba que la orden termina sin diagnósticos.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-01-Primer-programa.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-01-Primer-programa)
