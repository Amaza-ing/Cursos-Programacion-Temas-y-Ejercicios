# Tema 16. HTML y eventos

Una página puede mostrar un valor al abrirse y quedarse así, como el saludo del tema 6. Para que responda a quien escribe hay que indicarle qué hacer cuando ocurra un **evento**. Vamos a preparar un tablón con un borrador y un último aviso publicado. Podrás ver en qué momento cambia cada uno.

[![HTML y eventos](https://img.youtube.com/vi/A9KFcGb6bqw/0.jpg)](https://www.youtube.com/watch?v=A9KFcGb6bqw&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/16-html-and-events)

## Preparar el formulario

En `public/index.html` del proyecto Webpack, sustituye el encabezado del panel por este formulario. Conserva el script que carga `./dist/app.js`. La etiqueta `label` da un nombre al campo. Debajo del formulario habrá dos párrafos. `borrador` enseñará lo que vayas escribiendo y `ultimo` conservará el aviso publicado más reciente. El botón **Publicar** enviará el formulario y **Limpiar** permitirá descartar el borrador.

```html
<form id="aviso">
  <label>Mensaje <input id="mensaje" required></label>
  <button type="submit">Publicar</button>
  <button type="button" id="limpiar">Limpiar</button>
</form>
<p id="borrador"></p>
<p id="ultimo" aria-live="polite"></p>
```

Para que el tablón responda, vamos a registrar con `addEventListener` una función para cada acción. A esa función se la llama **manejador** y el navegador la ejecuta cuando ocurre el evento correspondiente.

- Al escribir (`input`), se copiará el contenido del campo al borrador.
- Al enviar el formulario (`submit`), se quitarán los espacios de los extremos del mensaje. Si queda texto, se publicará como un aviso numerado y se vaciará el borrador.
- Al pulsar **Limpiar** (`click`), se vaciarán el campo y el borrador, y el cursor volverá al campo. El último aviso seguirá visible.

Sustituye `src/main.ts` por este código y arranca `npm run dev`. Las cinco búsquedas iniciales localizan los controles que recibirán los eventos y los dos párrafos donde verás el resultado.

```ts
const formulario = document.querySelector("#aviso");
const mensaje = document.querySelector("#mensaje");
const limpiar = document.querySelector("#limpiar");
const borrador = document.querySelector("#borrador");
const ultimo = document.querySelector("#ultimo");

if (formulario instanceof HTMLFormElement && mensaje instanceof HTMLInputElement
    && limpiar instanceof HTMLButtonElement && borrador && ultimo) {
  let publicados = 0;

  mensaje.addEventListener("input", () => {
    borrador.textContent = mensaje.value;
  });

  formulario.addEventListener("submit", evento => {
    evento.preventDefault();
    const texto = mensaje.value.trim();
    if (!texto) return;
    publicados++;
    ultimo.textContent = "Aviso " + publicados + ": " + texto;
    formulario.reset();
    borrador.textContent = "";
  });

  limpiar.addEventListener("click", () => {
    formulario.reset();
    borrador.textContent = "";
    mensaje.focus();
  });
}
```

## Observar qué hace cada evento

Escribe `Reunión` sin pulsar ningún botón. Con cada cambio se dispara `input` y el párrafo de borrador recibe el texto actual. Esa actualización la haces tú con `textContent`. Si borras dos letras, el párrafo debe reflejarlo en ese mismo momento.

Ahora pulsa Intro. El navegador intenta enviar el formulario y ejecuta el manejador de `submit`. `preventDefault()` evita la navegación que normalmente produciría ese envío. `trim()` elimina los espacios de los extremos y el `if` descarta un mensaje sin contenido. Con un mensaje válido se incrementa `publicados`, se muestra el aviso y se limpian el campo y el borrador. El siguiente envío debe llevar el número 2. El contador se declaró fuera del manejador para conservar el valor entre envíos.

Por último, escribe un borrador y pulsa **Limpiar**. El evento `click` reinicia el formulario y `focus()` devuelve el cursor al campo. `formulario.reset()` recupera los valores iniciales de los controles. El borrador es un párrafo y por eso el programa lo vacía expresamente.

## Leer el dato desde el elemento adecuado

El navegador también le entrega al manejador información sobre lo que ha ocurrido. Al indicar `"submit"` en `addEventListener`, TypeScript puede deducir el tipo del argumento `evento`. Su propiedad `target` identifica el elemento donde se originó el evento y en un clic podría ser incluso un hijo del botón. Para leer el texto del aviso ya tienes una referencia comprobada a `mensaje`, de tipo `HTMLInputElement`.

Prueba a escribir tres espacios y enviar. El atributo HTML `required` detecta un campo vacío, pero los espacios cuentan como caracteres. El `trim()` y la salida temprana son los que evitan publicar ese borrador. Después envía una palabra y comprueba que la numeración sigue donde estaba.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-16-HTML-y-eventos.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-16-HTML-y-eventos)
