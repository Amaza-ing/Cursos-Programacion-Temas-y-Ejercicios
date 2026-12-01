# Ejercicios · Peticiones con fetch y async/await

Usa el navegador o el proyecto Webpack. Las prácticas con `new Response(...)` crean respuestas locales, de modo que puedes repetir los errores sin depender de un servicio externo.

## Ejercicio 1. Comprueba solo los campos que utilizas

Un recurso de usuario necesita `id: number` y `name: string`. Escribe un guard para datos de tipo `unknown`. Debe aceptar un usuario con un campo extra y rechazar un usuario con identificador de texto.

<details><summary>Mostrar solución</summary>

```ts
interface Usuario { id: number; name: string }
function esUsuario(dato: unknown): dato is Usuario {
  return typeof dato === "object" && dato !== null
    && "id" in dato && typeof dato.id === "number"
    && "name" in dato && typeof dato.name === "string";
}
console.log(esUsuario({ id: 2, name: "Ada", ciudad: "Cádiz" })); // true
console.log(esUsuario({ id: "2", name: "Ada" })); // false
```

</details>

---

## Ejercicio 2. Procesa un error HTTP

Escribe una función que reciba un `Response`, devuelva su JSON como `unknown` si ha ido bien y lance un error con el estado en otro caso. Pruébala con una respuesta 404 creada en el navegador.

<details><summary>Mostrar solución</summary>

```ts
async function leerJson(respuesta: Response): Promise<unknown> {
  if (!respuesta.ok) throw new Error("HTTP " + respuesta.status);
  return respuesta.json();
}

leerJson(new Response(null, { status: 404 }))
  .catch((error: unknown) => console.log(error instanceof Error ? error.message : error));
// HTTP 404
```

</details>

---

## Ejercicio 3. Carga varias tareas

A partir de `esTarea` y `Tarea` del tema, escribe `cargarLista` para el recurso `/todos` de la misma API. Exige un array válido antes de leer su longitud.

<details><summary>Mostrar solución</summary>

```ts
async function cargarLista(): Promise<Tarea[]> {
  const respuesta = await fetch("https://jsonplaceholder.typicode.com/todos");
  if (!respuesta.ok) throw new Error("HTTP " + respuesta.status);
  const datos: unknown = await respuesta.json();
  if (!Array.isArray(datos) || !datos.every(esTarea)) {
    throw new Error("Lista de tareas inválida");
  }
  return datos;
}

cargarLista()
  .then(tareas => console.log(tareas.length))
  .catch((error: unknown) => console.error(error));
```

`Array.isArray` comprueba el contenedor. `every` aplica la comprobación a cada elemento.

</details>

---

## Ejercicio 4. Muestra una respuesta en la página

Añade `<p id="resultado"></p>` al HTML. Con `cargarTarea` del tema, muestra `"Cargando…"`, el título cuando llegue y un mensaje legible si ocurre un error.

<details><summary>Mostrar solución</summary>

```ts
async function pintar(id: number): Promise<void> {
  const salida = document.querySelector("#resultado");
  if (!salida) return;
  salida.textContent = "Cargando…";
  try {
    const tarea = await cargarTarea(id);
    salida.textContent = tarea.title;
  } catch (error) {
    salida.textContent = error instanceof Error ? error.message : "No se pudo cargar";
  }
}
pintar(1);
```

Prueba después `pintar(99999)` para ver el estado de error.

</details>

---

## Ejercicio 5. Interpreta una respuesta correcta local

Construye una respuesta con el JSON de un usuario, léela con `await` y usa `esUsuario` del primer ejercicio para mostrar su nombre.

<details><summary>Mostrar solución</summary>

Añade esta función después de `esUsuario`.

```ts
async function mostrarUsuarioLocal(): Promise<void> {
  const respuesta = new Response(JSON.stringify({ id: 5, name: "Mara" }));
  const dato: unknown = await respuesta.json();
  if (esUsuario(dato)) console.log(dato.name);
}
mostrarUsuarioLocal(); // Mara
```

</details>

---

## Ejercicio 6. Distingue JSON inválido de estructura equivocada

Compara dos respuestas locales con estado 200. Una contiene el texto `hola` sin comillas JSON y la otra el objeto `{}`. ¿Cuál falla al leer el cuerpo y cuál llega a `esUsuario`?

<details><summary>Mostrar solución</summary>

Conserva el guard del ejercicio 1.

```ts
async function clasificar(cuerpo: string): Promise<string> {
  try {
    const dato: unknown = await new Response(cuerpo).json();
    return esUsuario(dato) ? "Usuario" : "Faltan campos";
  } catch {
    return "JSON ilegible";
  }
}
clasificar("hola").then(console.log); // JSON ilegible
clasificar("{}").then(console.log);   // Faltan campos
```

</details>

---

## Ejercicio 7. Trata una respuesta sin contenido

Una operación puede responder con estado 204 y sin cuerpo. Escribe una función que devuelva `undefined` en ese caso y lea el JSON en una respuesta correcta con contenido. Prueba los dos caminos.

<details><summary>Mostrar solución</summary>

```ts
async function contenido(respuesta: Response): Promise<unknown> {
  if (!respuesta.ok) throw new Error("HTTP " + respuesta.status);
  if (respuesta.status === 204) return undefined;
  return respuesta.json();
}
contenido(new Response(null, { status: 204 })).then(console.log); // undefined
contenido(new Response("42")).then(console.log); // 42
```

Una respuesta 204 no contiene texto que se pueda interpretar como JSON.

</details>

---

## Ejercicio 8. Escoge el título de las pendientes

Con `Tarea` del tema, prepara dos tareas locales, una completada y otra pendiente. Escribe una función que devuelva solo los títulos pendientes. Debe aceptar también un array vacío.

<details><summary>Mostrar solución</summary>

```ts
function titulosPendientes(tareas: Tarea[]): string[] {
  return tareas.filter(tarea => !tarea.completed).map(tarea => tarea.title);
}
const muestra: Tarea[] = [
  { id: 1, title: "Llamar", completed: true },
  { id: 2, title: "Recoger", completed: false }
];
console.log(titulosPendientes(muestra), titulosPendientes([])); // ["Recoger"] []
```

La misma función puede procesar la lista que obtienes en el ejercicio 3.

</details>

---

## Ejercicio 9. Evita pedir un identificador inválido

Escribe una función asíncrona que reciba una cadena de un campo. Devuelve un mensaje si no contiene un entero positivo y llama a `cargarTarea` del tema solo para un identificador válido. Prueba `""`, `"-2"` y `"1"`.

<details><summary>Mostrar solución</summary>

```ts
async function consultar(texto: string): Promise<string> {
  const id = Number(texto);
  if (!Number.isInteger(id) || id <= 0) return "Identificador inválido";
  const tarea = await cargarTarea(id);
  return tarea.title;
}
consultar("").then(console.log); // Identificador inválido
consultar("-2").then(console.log); // Identificador inválido
consultar("1").then(console.log).catch(console.error);
```

Las dos primeras llamadas terminan antes de llegar a la red.

</details>

---

## Ejercicio 10. Repite una consulta sin internet

Haz que una función `nombreUsuario` reciba como argumento una función asíncrona que entrega una respuesta. Usa el guard del ejercicio 1 y una respuesta simulada para comprobar el resultado `"Nora"` sin hacer un GET real.

<details><summary>Mostrar solución</summary>

```ts
async function nombreUsuario(pedir: () => Promise<Response>): Promise<string> {
  const respuesta = await pedir();
  if (!respuesta.ok) throw new Error("HTTP " + respuesta.status);
  const dato: unknown = await respuesta.json();
  if (!esUsuario(dato)) throw new Error("Usuario inválido");
  return dato.name;
}
const local = async () => new Response(JSON.stringify({ id: 4, name: "Nora" }));
nombreUsuario(local).then(console.log); // Nora
```

Un llamante que necesite la red puede pasar una función que haga `fetch`. El tratamiento de la respuesta es el mismo.

</details>

---

[Volver al tema](../Temas/TypeScript-18-Fetch-y-async-await.md)
