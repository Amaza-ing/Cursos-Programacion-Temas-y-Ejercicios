# Tema 18. Peticiones con fetch y async/await

Los datos de una lista pueden venir de otro equipo. Una **API** ofrece direcciones a las que tu programa puede pedir información. Aquí vas a solicitar una tarea de JSONPlaceholder, leer su título y averiguar qué ocurre si se corta la conexión, el servidor rechaza la petición o los datos llegan con una forma inesperada.

[![Peticiones con fetch y async/await](https://img.youtube.com/vi/tSbpnpa004M/0.jpg)](https://www.youtube.com/watch?v=tSbpnpa004M&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/18-fetch-asyc-await)

## Mirar una respuesta antes de programar

Abre el recurso de prueba en el navegador. Verás un objeto escrito en **JSON**, un formato de texto para intercambiar datos. Localiza `id`, `title` y `completed`. El recurso también contiene `userId`, aunque nuestro programa puede trabajar con los otros tres campos. [Tarea de ejemplo](https://jsonplaceholder.typicode.com/todos/1)

Para consultar la tarea número 1, empieza a leer el ejemplo por `mostrarTarea(1)`. Esta función le encarga la petición a `cargarTarea`. La palabra `await` le indica que espere el resultado antes de continuar. Si recibe la tarea, muestra su número, su título y su estado en la consola. Si algo falla, muestra el mensaje de error.

`cargarTarea` usa el identificador para construir la dirección de la petición. Cuando llega la respuesta, comprueba si el servidor la ha atendido con éxito y lee los datos. Antes de devolverlos, llama a `esTarea`. Esta última función devuelve `true` si encuentra un identificador numérico, un título de texto y un estado booleano. Así sabrás qué se ha comprobado cuando veas `return dato`.

Guarda el bloque en `src/main.ts` del proyecto Webpack, arranca `npm run dev` y abre la consola y la pestaña **Red** del navegador.

```ts
interface Tarea {
  id: number;
  title: string;
  completed: boolean;
}

function esTarea(dato: unknown): dato is Tarea {
  return typeof dato === "object" && dato !== null
    && "id" in dato && typeof dato.id === "number"
    && "title" in dato && typeof dato.title === "string"
    && "completed" in dato && typeof dato.completed === "boolean";
}

async function cargarTarea(id: number): Promise<Tarea> {
  const respuesta = await fetch("https://jsonplaceholder.typicode.com/todos/" + id);
  if (!respuesta.ok) throw new Error("HTTP " + respuesta.status);

  const dato: unknown = await respuesta.json();
  if (!esTarea(dato)) throw new Error("La respuesta no tiene forma de tarea");
  return dato;
}

async function mostrarTarea(id: number): Promise<void> {
  try {
    const tarea = await cargarTarea(id);
    console.log(tarea.id, tarea.title, tarea.completed);
  } catch (error) {
    console.error(error instanceof Error ? error.message : "Error desconocido");
  }
}

mostrarTarea(1);
```

## Seguir una petición desde la llamada

1. `mostrarTarea(1)` llama a `cargarTarea`. Al ser `async`, `cargarTarea` devuelve enseguida una promesa. `Promise<Tarea>` indica que, si la operación tiene éxito, esa promesa entregará un objeto `Tarea`.
2. `fetch` envía una petición GET. `await` suspende esa función hasta que hay una respuesta o un fallo de red. Mientras espera, el navegador puede seguir atendiendo a quien usa la página.
3. Una respuesta HTTP incluye un estado. `respuesta.ok` es verdadero para los estados del 200 al 299. Si pides una tarea inexistente, puedes recibir un 404 aunque la comunicación con el servidor haya funcionado.
4. `await respuesta.json()` lee el cuerpo e interpreta el texto como JSON. Después `esTarea` comprueba que puedes usar sus campos con los tipos esperados. Solo entonces `return dato` entrega la tarea al llamante.

## Por qué comprobar los campos

Una interfaz solo participa en la compilación. La persona que gestiona el servidor podría cambiar un campo y devolverte `"false"` como texto. `const dato: unknown` te obliga a examinar lo que recibes. Dentro de `esTarea`, la primera condición descarta valores como `null`. Las comprobaciones con `in` miran si existe cada propiedad y `typeof` revisa su tipo. La firma `dato is Tarea` permite al compilador seguir ese razonamiento después de la llamada.

## Provocar un fallo que puedas reconocer

Con `mostrarTarea(1)` aparecerán el identificador, el título y el estado. Cambia el identificador a `99999` y busca la petición en **Red**. Verás cómo se relacionan el estado del servidor y el mensaje de `catch`. Para probar datos inesperados sin depender de la red, escribe `esTarea({ id: 1, title: 7, completed: false })` y comprueba que devuelve `false`. Si el cuerpo ni siquiera fuera JSON válido, `respuesta.json()` también podría fallar y el control llegaría al mismo `catch`. [Uso de Fetch](https://developer.mozilla.org/es/docs/Web/API/Fetch_API/Using_Fetch)

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-18-Fetch-y-async-await.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-18-Fetch-y-async-await)
