# Tema 12. Módulos con import y export

Hasta ahora has podido probar cada ejemplo en un solo archivo. Un catálogo empieza a crecer en cuanto tiene datos de libros, una búsqueda y código para mostrar el resultado. Vamos a repartir ese trabajo entre dos archivos que el navegador podrá cargar por separado.

[![Módulos con import y export](https://img.youtube.com/vi/FsCxPKratMM/0.jpg)](https://www.youtube.com/watch?v=FsCxPKratMM&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/12-modules)

## Decidir qué necesita salir de cada archivo

`src/catalogo.ts` contendrá el modelo y la búsqueda. `src/main.ts` será el **punto de entrada**, el archivo con el que empieza la aplicación. La palabra `export` indica qué nombres pone un módulo a disposición de otros. Al escribir `import` en otro archivo, declaras de dónde vienen los nombres que vas a usar.

Crea `src/catalogo.ts` en el proyecto del tema 2. Cada `Libro` tendrá un título y un número de páginas. Al crear un `Catalogo` le darás una lista de libros. Su método `buscar` recibirá un título y devolverá el primer libro que coincida, o `undefined` si el título no está en la lista.

```ts
export interface Libro {
  titulo: string;
  paginas: number;
}

export class Catalogo {
  constructor(private libros: Libro[]) {}

  buscar(titulo: string): Libro | undefined {
    return this.libros.find(libro => libro.titulo === titulo);
  }
}
```

En `libro => libro.titulo === titulo`, la parte izquierda de la comparación lee el título de la ficha que está examinando `find`. La derecha contiene el título que pidió quien llamó a `buscar`.

En `src/main.ts` queremos averiguar cuántas páginas tiene *Mareas*. Importaremos `Libro` para describir la lista de fichas y `Catalogo` para crear el catálogo que las contiene. La última línea buscará *Mareas* por su título y consultará `paginas` si encuentra el libro. Sustituye el contenido de `src/main.ts` por este bloque.

```ts
import { Catalogo } from "./catalogo.js";
import type { Libro } from "./catalogo.js";

const fondo: Libro[] = [{ titulo: "Mareas", paginas: 96 }];
const catalogo = new Catalogo(fondo);
console.log(catalogo.buscar("Mareas")?.paginas); // 96
```

Las llaves de `import { Catalogo }` seleccionan una exportación con ese nombre. La clase es necesaria al ejecutar `new Catalogo(...)`. `Libro` sirve para comprobar el tipo de `fondo`, por eso se usa `import type`. Al compilar, esa importación de tipo desaparece. `./` significa «desde la carpeta de este archivo». Aunque escribas `catalogo.ts` en el editor, en la ruta de importación aparece `catalogo.js` porque ese es el archivo que pedirá el navegador.

## Seguir las dos peticiones del navegador

Guarda esta página en `public/index.html`. Dale al navegador el archivo por el que debe empezar, `main.js`, y márcalo con `type="module"`. Cuando encuentre la importación del catálogo, el propio navegador pedirá `catalogo.js`. El resultado de la consulta se verá en la consola.

```html
<!doctype html>
<html lang="es">
  <head>
    <meta charset="utf-8">
    <title>Catálogo</title>
    <script type="module" src="./main.js"></script>
  </head>
  <body>
    <p>Abre la consola para consultar el catálogo.</p>
  </body>
</html>
```

Ejecuta estas órdenes desde la raíz del proyecto. `npx tsc` generará los dos archivos JavaScript en `public`. La segunda orden servirá el contenido de esa carpeta en el puerto `8080`, para que el navegador pueda solicitar la página y sus módulos.

```sh
npx tsc
npx --yes http-server@14 public -p 8080 -c-1
```

Abre `http://localhost:8080`, entra en **Inspeccionar → Red** y recarga. Verás primero la página, luego `main.js` y también `catalogo.js`, que pide el punto de entrada. En la consola aparecerá `96`. Busca un título distinto en `main.ts`, recompila y recarga para observar el caso en que la búsqueda no encuentra el libro.

Si el HTML abre pero falta el resultado, revisa la petición que falla en **Red**. Una ruta a `catalogo.ts` le pediría al servidor el archivo fuente, que está fuera de `public`. Si has movido `catalogo.ts` a `src/biblioteca`, la ruta desde `main.ts` debe pasar a `"./biblioteca/catalogo.js"`. Para detener el servidor, pulsa Ctrl+C en su terminal.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-12-Modulos.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-12-Modulos)
