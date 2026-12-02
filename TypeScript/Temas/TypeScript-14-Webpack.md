# Tema 14. Webpack y ts-loader

En el catálogo del tema 12, la página descargaba un archivo JavaScript por módulo. **Webpack** puede empezar por uno de los módulos, seguir sus importaciones y producir un único archivo para el navegador. A ese archivo generado se le llama *bundle*. Vamos a preparar un panel que muestre el nombre de una parada y a seguir el recorrido del texto hasta la página.

[![Webpack y ts-loader](https://img.youtube.com/vi/Q-O9gbZ9Lxo/0.jpg)](https://www.youtube.com/watch?v=Q-O9gbZ9Lxo&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/14-webpack)

## Crear una carpeta para el panel

Crea `taller-webpack` para preparar el panel. Las órdenes instalarán el compilador y las herramientas que reúnen los módulos en un archivo. También dejarán guardada la orden `build` para cuando tengas código que compilar. Ejecútalas una por una en la terminal.

```sh
mkdir taller-webpack
cd taller-webpack
npm init -y
npm install -D typescript@5.9 webpack@5 webpack-cli@6 ts-loader@9
npm pkg set "scripts.build=webpack --mode production"
mkdir src
mkdir public
```

`webpack` construye el bundle y `webpack-cli` permite pedir esa construcción desde la terminal. `ts-loader` se encarga de los archivos TypeScript usando el compilador del proyecto. `npm pkg set` registra la orden bajo el nombre `build` en `package.json`. A partir de ahí, `npm run build` repetirá esa orden.

Guarda `tsconfig.json` junto a `package.json`. Aquí le indicas a TypeScript que compruebe el código de `src`. La opción `module: "ESNext"` conserva las importaciones para que, al encontrar una, Webpack pueda localizar el siguiente módulo.

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "types": [],
    "noEmitOnError": true
  },
  "include": ["src"]
}
```

## Leer la configuración siguiendo un archivo

Crea `webpack.config.js` en la misma carpeta. Este archivo indica por dónde empezar (`src/main.ts`), qué herramienta debe leer los archivos `.ts` (`ts-loader`) y dónde guardar el resultado (`public/dist/app.js`). El proyecto que creaste con `npm init -y` admite `require` y `module.exports` en esta configuración.

```js
const path = require("node:path");

module.exports = {
  entry: "./src/main.ts",
  module: {
    rules: [{ test: /\.ts$/, use: "ts-loader", exclude: /node_modules/ }]
  },
  resolve: { extensions: [".ts", ".js"] },
  output: {
    filename: "app.js",
    path: path.resolve(__dirname, "public", "dist"),
    publicPath: "/dist/"
  }
};
```

1. `entry` señala `src/main.ts`. Ahí empieza la lectura.
2. `module.rules` indica que los archivos terminados en `.ts` pasan por `ts-loader`. El directorio `node_modules` queda fuera de esa regla.
3. Al encontrar `import ... from "./rotulo"`, Webpack usa `resolve.extensions` para localizar `rotulo.ts`.
4. `output.path` determina la carpeta física de salida y `filename` el nombre del archivo. `path.resolve` construye esa ruta desde la carpeta de la configuración. `publicPath` identifica la ruta pública, que usaremos con el servidor de desarrollo.

## Crear los dos módulos y la página

El panel anuncia la próxima parada. En `src/rotulo.ts`, la función `rotulo` recibirá su nombre y devolverá el texto completo del anuncio. Así podrás pedirle un rótulo para cualquier parada con solo cambiar el nombre.

```ts
export function rotulo(nombre: string): string {
  return "Próxima parada: " + nombre;
}
```

En `src/main.ts`, importa `rotulo` y busca el encabezado `#panel`. Si el encabezado existe, el programa le pedirá a `rotulo` el anuncio de Mercado y escribirá allí el texto que reciba.

```ts
import { rotulo } from "./rotulo";

const panel = document.querySelector("#panel");
if (panel) panel.textContent = rotulo("Mercado");
```

Prepara el lugar donde se verá ese anuncio en `public/index.html`. El encabezado empieza vacío. El atributo `defer` hace que `app.js` se ejecute después de leer el HTML, cuando el programa ya puede encontrar `#panel`.

```html
<!doctype html>
<html lang="es">
  <head>
    <meta charset="utf-8">
    <title>Panel de paradas</title>
    <script defer src="./dist/app.js"></script>
  </head>
  <body>
    <h1 id="panel"></h1>
  </body>
</html>
```

Ejecuta `npm run build`. Comprueba en el explorador que existe `public/dist/app.js` y abre `public/index.html`. El encabezado debe decir **Próxima parada: Mercado**. Cambia la parada en `src/main.ts` para probar el recorrido completo. Guarda, reconstruye y recarga la página.

Si Webpack dice que no puede resolver `./rotulo`, mira el nombre del módulo y su ubicación respecto a `main.ts`. Si la construcción termina bien y la página sigue vacía, mira en **Red** qué script intenta cargar el HTML. Son dos momentos distintos del recorrido y cada uno proporciona una pista distinta. [Guía de TypeScript de Webpack](https://webpack.js.org/guides/typescript/)

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-14-Webpack.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-14-Webpack)
