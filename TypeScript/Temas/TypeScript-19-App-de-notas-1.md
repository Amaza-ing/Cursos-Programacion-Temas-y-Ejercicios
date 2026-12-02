# Proyecto 1/2. Aplicación de notas · primera parte

Vas a reunir lo aprendido en una aplicación de notas. La primera versión tendrá un botón que muestra dos notas. Para llegar a ese resultado verás cómo se crea cada nota, dónde se guarda la colección y cómo sus datos acaban en las filas de la página. En la segunda parte sustituirás el botón por un formulario.

[![Aplicación de notas · primera parte](https://img.youtube.com/vi/SsgCdyl-eUY/0.jpg)](https://www.youtube.com/watch?v=SsgCdyl-eUY&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

## Preparar una carpeta que puedas retomar mañana

Crea `app-notas` y ábrela en la terminal. Si ya completaste el [tema de Webpack](TypeScript-14-Webpack.md) y el [del servidor de desarrollo](TypeScript-15-Webpack-Dev-Server.md), copia de `taller-webpack` los archivos `package.json`, `package-lock.json`, `tsconfig.json` y `webpack.config.js`. Ejecuta `npm install` dentro de `app-notas` y crea las carpetas `src` y `public`. Si empiezas con una carpeta vacía, sigue las instrucciones de instalación y configuración de esos dos temas desde `app-notas`.

La entrada de Webpack debe apuntar a `./src/main.ts` y la página cargará `./dist/app.js`. Usa este esquema para ubicar cada archivo antes de crearlo. En `src` escribirás las instrucciones para crear y mostrar notas. En `public` prepararás la página en la que podrás probar el botón.

```text
src/
  nota.ts       Datos y creación de una nota
  vista.ts      Construcción de las filas
  main.ts       Datos iniciales y conexión del botón
public/
  index.html    Página que abre el navegador
  estilos.css   Reglas de presentación
```

## Definir qué cuenta como una nota

Crea `src/nota.ts`. La clase `Nota` guardará un identificador, un título y el estado de la tarea. Podrás cambiar el título después y seguir reconociendo la nota por su identificador.

`crearNota` decide si con el texto recibido se puede crear una nota. Por ejemplo, con `"  Regar el tomillo  "` devolverá una nota pendiente cuyo título es `"Regar el tomillo"`. Si solo recibe espacios, devolverá `undefined` para que quien la llame pueda descartar ese intento.

```ts
export class Nota {
  constructor(
    public readonly id: string,
    public titulo: string,
    public completada = false
  ) {}
}

export function crearNota(texto: string): Nota | undefined {
  const titulo = texto.trim();
  if (!titulo) return undefined;
  return new Nota(crypto.randomUUID(), titulo);
}
```

`trim()` elimina los espacios de los extremos y `if (!titulo)` detecta que, tras ese paso, la cadena está vacía. El retorno `Nota | undefined` obliga al llamante a tener en cuenta ese intento fallido. Con un título válido, `crypto.randomUUID()` genera el identificador. Servirás la aplicación desde `localhost` para usar esta función del navegador.

## Pasar de datos a elementos visibles

Guarda `mostrarNotas` en `src/vista.ts`. Recibirá la lista de la página (el elemento `ul`) y la colección de notas que ya tienes. La función sustituirá las filas anteriores por una fila con el título de cada nota, en el orden de la colección. Así podrás pedirle que muestre las mismas notas dos veces sin duplicarlas.

```ts
import type { Nota } from "./nota";

export function mostrarNotas(lista: HTMLUListElement, notas: readonly Nota[]): void {
  lista.replaceChildren();
  for (const nota of notas) {
    const fila = document.createElement("li");
    fila.textContent = nota.titulo;
    lista.append(fila);
  }
}
```

Al llamar a `replaceChildren()` sin argumentos se vacía el contenido del `ul`. En cada vuelta del bucle, `createElement("li")` crea una fila y `append` la añade a la lista. `textContent` coloca el título como texto. Si el título contiene los caracteres `<` y `>`, seguirás viendo esos caracteres en pantalla.

## Preparar la página y conectar el botón

Prepara `public/index.html` con un botón y una lista vacía. Gracias a los identificadores, `main.ts` podrá localizar el botón por `mostrar` y colocar las filas dentro de la lista `notas`.

```html
<!doctype html>
<html lang="es">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Mis notas</title>
    <link rel="stylesheet" href="./estilos.css">
    <script defer src="./dist/app.js"></script>
  </head>
  <body>
    <main>
      <h1>Mis notas</h1>
      <button id="mostrar" type="button">Mostrar notas de ejemplo</button>
      <ul id="notas"></ul>
    </main>
  </body>
</html>
```

Añade `public/estilos.css` para limitar el ancho de la página y separar las filas. En esta primera versión podrás reconocer el efecto de `margin-block` en el espacio entre las notas. La última regla tachará el título cuando marques una nota como completada en la segunda parte.

```css
body { font-family: system-ui, sans-serif; margin: 2rem auto; max-width: 40rem; padding: 0 1rem; }
input, button { font: inherit; }
li { margin-block: 0.6rem; }
li[data-completada="true"] input[type="text"] { text-decoration: line-through; }
```

Por último, crea `src/main.ts`. Al abrir la página, el programa llamará a `crearNota` con cada título de ejemplo y guardará las notas válidas en el array `notas`. La llamada a `mostrarNotas` quedará dentro de la función que atiende el clic. Por eso las notas ya existirán cuando se abra la página y las filas aparecerán al pulsar el botón.

```ts
import { crearNota, type Nota } from "./nota";
import { mostrarNotas } from "./vista";

const notas: Nota[] = [];
for (const texto of ["Devolver el atlas", "Regar el tomillo"]) {
  const nota = crearNota(texto);
  if (nota) notas.push(nota);
}

const boton = document.querySelector("#mostrar");
const lista = document.querySelector("#notas");
if (boton instanceof HTMLButtonElement && lista instanceof HTMLUListElement) {
  boton.addEventListener("click", () => mostrarNotas(lista, notas));
}
```

Ejecuta `npm run dev` y abre `http://localhost:8080`. Pulsa el botón. Deberías ver *Devolver el atlas* y *Regar el tomillo*, en ese orden. Vuelve a pulsarlo y cuenta las filas. Si ves cuatro, revisa dónde vacías la lista en `mostrarNotas`.

Si la página carga sin mostrar el botón, empieza por el HTML. Si el botón aparece pero al pulsarlo no sucede nada, comprueba los identificadores y la carga del bundle. Esta separación entre datos, vista y punto de entrada te ayudará a localizar los fallos también en la siguiente entrega. [Modelo del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/notes-app-1) · [Primera lista](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/notes-app-2)

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-19-App-de-notas-1.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-19-App-de-notas-1)
