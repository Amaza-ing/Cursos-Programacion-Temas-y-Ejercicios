# Proyecto 2/2. Aplicación de notas · segunda parte

En la primera parte, el programa creaba dos notas de ejemplo al abrir la página. Ahora empezarás con una colección vacía. Quien use el formulario podrá crear notas, corregir sus títulos y marcar las que haya terminado. Vamos a seguir una nota desde que entra por el formulario hasta que cambia su casilla.

[![Aplicación de notas · segunda parte](https://img.youtube.com/vi/eRasFpLDVtI/0.jpg)](https://www.youtube.com/watch?v=eRasFpLDVtI&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

## Sustituir el botón por el formulario

Abre la misma carpeta `app-notas`. En `public/index.html` cambia únicamente el botón `#mostrar` por este formulario y su contador. Debajo necesitas el `<ul id="notas"></ul>` que ya tenías. Conserva también `src/nota.ts`, la hoja de estilos y el script del proyecto. El campo «Nueva nota» recogerá el título que quieras añadir. Debajo del botón, el párrafo `resumen` mostrará cuántas notas siguen pendientes.

```html
<form id="nueva-nota">
  <label for="titulo">Nueva nota</label>
  <input id="titulo" name="titulo" required>
  <button type="submit">Añadir</button>
</form>
<p id="resumen" aria-live="polite"></p>
```

Cuando aparezcan las filas, podrás distinguir los dos usos del texto por su posición. Escribes arriba para añadir una nota y en la propia fila para corregir su título.

## Asociar cada fila a su objeto

Sustituye `src/vista.ts`. Ahora `mostrarNotas` construirá una fila editable por cada objeto de la lista. Cuando edites un título y salgas del campo, el manejador guardará el nuevo texto en esa nota si contiene algo más que espacios. Al marcar la casilla, se actualizará el estado de la misma nota y verás tachado su título.

Fíjate en el tercer argumento de `mostrarNotas`, la función `alCambiar`. La vista la llamará después de atender cualquiera de los dos cambios. Más adelante, desde `main.ts`, le pasaremos la función que actualiza el contador.

```ts
import type { Nota } from "./nota";

export function mostrarNotas(
  lista: HTMLUListElement,
  notas: readonly Nota[],
  alCambiar: () => void
): void {
  lista.replaceChildren();
  for (const nota of notas) {
    const fila = document.createElement("li");
    const editor = document.createElement("input");
    const casilla = document.createElement("input");
    editor.type = "text";
    editor.value = nota.titulo;
    editor.setAttribute("aria-label", "Editar " + nota.titulo);
    casilla.type = "checkbox";
    casilla.checked = nota.completada;
    casilla.setAttribute("aria-label", "Completar " + nota.titulo);
    fila.dataset.completada = String(nota.completada);

    editor.addEventListener("change", () => {
      const texto = editor.value.trim();
      if (texto) nota.titulo = texto;
      editor.value = nota.titulo;
      editor.setAttribute("aria-label", "Editar " + nota.titulo);
      casilla.setAttribute("aria-label", "Completar " + nota.titulo);
      alCambiar();
    });
    casilla.addEventListener("change", () => {
      nota.completada = casilla.checked;
      fila.dataset.completada = String(nota.completada);
      alCambiar();
    });

    fila.append(casilla, editor);
    lista.append(fila);
  }
}
```

En cada vuelta del `for` hay una `nota`, un `editor` y una `casilla`. Los dos manejadores conservan esas referencias para cuando ocurra `change`. Por eso editar la segunda de dos filas llamadas *Compra* modifica el segundo objeto. El programa puede trabajar con él aunque el título esté repetido.

Al salir del campo de texto, `trim()` limpia la edición. Si el título queda vacío, la asignación del `if` se omite y el editor recupera el último título válido. La casilla sigue otro recorrido. `checked` es un booleano que puedes copiar a `nota.completada`. `dataset.completada` refleja después ese estado en el elemento HTML para que el CSS aplique el tachado.

## Añadir por un lado y contar por otro

En `src/main.ts` vamos a conectar el botón **Añadir** con la lista. Al enviar el formulario, el programa pasará el texto a `crearNota`. Si obtiene una nota, la colocará al principio, volverá a dibujar las filas y dejará el campo listo para el siguiente título.

`actualizarResumen` contará cuántas notas siguen pendientes y mostrará esa cifra junto al total. Se llamará al abrir la página, después de cada alta y también desde una fila cuando cambies una nota. Sustituye el contenido de `src/main.ts` por este punto de entrada.

```ts
import { crearNota, type Nota } from "./nota";
import { mostrarNotas } from "./vista";

const formulario = document.querySelector("#nueva-nota");
const titulo = document.querySelector("#titulo");
const lista = document.querySelector("#notas");
const resumen = document.querySelector("#resumen");

if (formulario instanceof HTMLFormElement && titulo instanceof HTMLInputElement
    && lista instanceof HTMLUListElement && resumen) {
  const notas: Nota[] = [];

  const actualizarResumen = () => {
    const pendientes = notas.filter(nota => !nota.completada).length;
    resumen.textContent = "Pendientes: " + pendientes + " de " + notas.length;
  };

  formulario.addEventListener("submit", evento => {
    evento.preventDefault();
    const nueva = crearNota(titulo.value);
    if (!nueva) return;
    notas.unshift(nueva);
    mostrarNotas(lista, notas, actualizarResumen);
    actualizarResumen();
    formulario.reset();
    titulo.focus();
  });

  mostrarNotas(lista, notas, actualizarResumen);
  actualizarResumen();
}
```

Sigue una primera alta con el título *Devolver el atlas*. El evento `submit` llama a `crearNota`. Si devuelve una nota, `unshift` la coloca al principio de `notas`, se dibujan las filas y se llama a `actualizarResumen`. Dentro, `filter` construye la lista de notas para las que `!nota.completada` es verdadero y `length` cuenta cuántas son. El resultado debe ser **Pendientes: 1 de 1**. El formulario vuelve a quedar listo para escribir con el teclado.

Marca esa fila. Esta vez el formulario no interviene. El manejador de la casilla cambia el dato y llama a `alCambiar`, que en este proyecto apunta a `actualizarResumen`. La cuenta pasa a **Pendientes: 0 de 1**. Añade otra nota para comprobar que la primera conserva la marca cuando se vuelve a dibujar toda la lista.

Los objetos viven en memoria mientras dure la página. Si la recargas, el array vuelve a crearse vacío. El ejercicio 10 te guía para conservar los datos entre visitas con `localStorage`. [Formulario del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/notes-app-3) · [Edición de las notas](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/notes-app-4)

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-20-App-de-notas-2.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-20-App-de-notas-2)
