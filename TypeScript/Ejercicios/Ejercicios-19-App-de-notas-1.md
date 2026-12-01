# Ejercicios · Aplicación de notas · primera parte

Parte de la primera versión de `app-notas`. Prueba cada cambio sobre esa base. Cuando el ejercicio afecte solo a los datos, puedes utilizar `src/main.ts` para comprobarlos en la consola.

## Ejercicio 1. Importa varias notas de una vez

Escribe una función que reciba `["  Luz ", "   ", "Agua"]`, use `crearNota` y devuelva solo las notas válidas. Comprueba los títulos y el orden.

<details><summary>Mostrar solución</summary>

```ts
import { crearNota, type Nota } from "./nota";

function importarTitulos(textos: string[]): Nota[] {
  const validas: Nota[] = [];
  for (const texto of textos) {
    const nota = crearNota(texto);
    if (nota) validas.push(nota);
  }
  return validas;
}
console.log(importarTitulos(["  Luz ", "   ", "Agua"]).map(n => n.titulo)); // ["Luz", "Agua"]
```

</details>

---

## Ejercicio 2. Busca por identificador

Usa `Nota` para crear dos notas tituladas `"Compra"` con identificadores de prueba `"a"` y `"b"`. Encuentra la segunda por su identificador y comprueba qué sucede al buscar `"c"`.

<details><summary>Mostrar solución</summary>

```ts
import { Nota } from "./nota";

const notas = [new Nota("a", "Compra"), new Nota("b", "Compra")];
function buscar(id: string): Nota | undefined {
  return notas.find(nota => nota.id === id);
}
console.log(buscar("b")?.id, buscar("c")); // b undefined
```

</details>

---

## Ejercicio 3. Deja el identificador en la fila

Modifica `mostrarNotas` para que cada `li` tenga un atributo `data-id` con el identificador de su nota. Compruébalo en el inspector después de pulsar el botón dos veces.

<details><summary>Mostrar solución</summary>

En `src/vista.ts`, justo después de crear `fila`, añade `fila.dataset.id = nota.id;`. En **Elementos** verás `data-id` en cada `li`. Después del segundo clic, las filas nuevas muestran los mismos identificadores que sus objetos.

</details>

---

## Ejercicio 4. Muestra una lista vacía

Añade un párrafo `<p id="vacio"></p>` junto a la lista. Dentro de `mostrarNotas`, informa al lector cuando no haya notas. Al pasarle las tres notas, el aviso debe desaparecer.

<details><summary>Mostrar solución</summary>

Dentro de `mostrarNotas`, actualiza el aviso justo después de vaciar la lista con `replaceChildren()`.

```ts
const aviso = document.querySelector("#vacio");
if (aviso) aviso.textContent = notas.length === 0 ? "Aún no hay notas" : "";
```

Prueba primero `mostrarNotas(lista, [])` y después `mostrarNotas(lista, notas)` desde el manejador del botón.

</details>

---

## Ejercicio 5. Dibuja los títulos en orden alfabético

Crea una función que devuelva una copia ordenada por título. Con `"Riego"` y `"Agua"`, la vista debe poder mostrar Agua primero y el array original debe seguir empezando por Riego.

<details><summary>Mostrar solución</summary>

```ts
import { Nota } from "./nota";

function porTitulo(notas: readonly Nota[]): Nota[] {
  return [...notas].sort((a, b) => a.titulo.localeCompare(b.titulo, "es"));
}
const originales = [new Nota("a", "Riego"), new Nota("b", "Agua")];
console.log(porTitulo(originales)[0].titulo, originales[0].titulo); // Agua Riego
```

En el manejador del botón puedes pasar `porTitulo(notas)` como segundo argumento de `mostrarNotas`.

</details>

---

## Ejercicio 6. Reconoce notas completadas en la vista

Crea una nota inicial ya completada y haz que su fila empiece por `"Hecha · "`. Las pendientes conservarán solo el título. Comprueba que el título del objeto sigue intacto.

<details><summary>Mostrar solución</summary>

En `src/main.ts` importa `Nota` como valor junto a `crearNota` y añade `notas.push(new Nota("prueba", "Archivar", true));` después del bucle de datos iniciales. En `src/vista.ts` asigna `fila.textContent = nota.completada ? "Hecha · " + nota.titulo : nota.titulo;`. La fila dirá `Hecha · Archivar` y `notas.at(-1)?.titulo` seguirá siendo `Archivar`.

</details>

---

## Ejercicio 7. Construye una vista corta

Para una pantalla pequeña, muestra solo los dos primeros títulos de una colección de cuatro. Usa la función de dibujo existente y conserva las cuatro notas en memoria.

<details><summary>Mostrar solución</summary>

Amplía la lista de textos iniciales a cuatro. En el manejador del botón usa `mostrarNotas(lista, notas.slice(0, 2))`. `slice` devuelve una copia del tramo solicitado. Después del clic habrá dos filas y `notas.length` seguirá valiendo `4`.

</details>

---

## Ejercicio 8. Filtra por una palabra

Añade una función que reciba una colección y un texto. Debe devolver las notas cuyo título contenga ese texto sin distinguir mayúsculas. `"SOL"` debe encontrar `"Girasol"` y `"Solar"`.

<details><summary>Mostrar solución</summary>

```ts
import { Nota } from "./nota";

function filtrar(notas: readonly Nota[], texto: string): Nota[] {
  const consulta = texto.trim().toLowerCase();
  return notas.filter(nota => nota.titulo.toLowerCase().includes(consulta));
}
const semillas = [new Nota("a", "Girasol"), new Nota("b", "Solar"), new Nota("c", "Mar")];
console.log(filtrar(semillas, "SOL").map(n => n.titulo)); // ["Girasol", "Solar"]
```

</details>

---

## Ejercicio 9. Dibuja dos listas con una sola función

Añade un segundo `ul` con id `completadas`. Al pulsar el botón, la primera lista debe mostrar las pendientes y la otra las completadas. Prepara al menos una nota de cada estado.

<details><summary>Mostrar solución</summary>

En `src/main.ts` marca como completada una de las notas iniciales y sustituye la conexión del botón por este bloque. Conserva `notas`, `lista` y `boton` del ejemplo.

```ts
const completadas = document.querySelector("#completadas");
if (boton instanceof HTMLButtonElement && lista instanceof HTMLUListElement
    && completadas instanceof HTMLUListElement) {
  boton.addEventListener("click", () => {
    mostrarNotas(lista, notas.filter(n => !n.completada));
    mostrarNotas(completadas, notas.filter(n => n.completada));
  });
}
```

Cada llamada vacía únicamente la lista que ha recibido.

</details>

---

## Ejercicio 10. Prueba la creación fuera de la vista

Con Jest configurado como en el tema 17, escribe una prueba de `crearNota` para un título que incluya un signo de interrogación y otra para una entrada de tabuladores. Comprueba título y estado sin depender de un identificador concreto.

<details><summary>Mostrar solución</summary>

Crea `tests/nota.test.ts` y ejecútalo con una versión de Node.js que incluya `crypto.randomUUID()`, como la LTS que instalaste.

```ts
import { crearNota } from "../src/nota";

test("conserva los signos del título y empieza pendiente", () => {
  const nota = crearNota("  ¿Llamar? ");
  expect(nota?.titulo).toBe("¿Llamar?");
  expect(nota?.completada).toBe(false);
});

test("descarta una nota compuesta por tabuladores", () => {
  expect(crearNota("\t\t")).toBeUndefined();
});
```

</details>

---

[Volver al tema](../Temas/TypeScript-19-App-de-notas-1.md)
