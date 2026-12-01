# Ejercicios · Fin de curso y próximos pasos

Usa esta hoja para llevar decisiones del proyecto a problemas pequeños. Cada ejercicio tiene una comprobación observable en el compilador, en Jest o en la página.

## Ejercicio 1. Separa un fallo de selección de uno de datos

En una copia de la app cambia en el HTML `id="nueva-nota"` a `id="registro"`, manteniendo el selector anterior. La página carga, pero ya no se conectan sus manejadores. ¿Cómo comprobarías la causa y recuperarías el comportamiento?

<details><summary>Mostrar solución</summary>

En la consola, `document.querySelector("#nueva-nota")` devuelve `null` y `document.querySelector("#registro")` encuentra el formulario. La condición de `main.ts` no puede completarse. Recupera el identificador original o ajusta el selector, recarga y prueba a crear una nota. La prueba de `crearNota` por sí sola puede seguir aprobada aunque falle esa conexión.

</details>

---

## Ejercicio 2. Extrae una regla que se pueda probar

Extrae el cálculo de las pendientes a una función pura. Úsala con dos objetos sencillos y escribe una prueba para la lista vacía y otra para dos notas de las que una está completada.

<details><summary>Mostrar solución</summary>

**`src/pendientes.ts`**

```ts
export function contarPendientes(notas: readonly { completada: boolean }[]): number {
  return notas.filter(nota => !nota.completada).length;
}
```

Crea `tests/pendientes.test.ts` con la configuración de Jest del tema 17.

```ts
import { contarPendientes } from "../src/pendientes";

test("una lista vacía tiene cero pendientes", () => {
  expect(contarPendientes([])).toBe(0);
});

test("cuenta solo las que están abiertas", () => {
  expect(contarPendientes([{ completada: false }, { completada: true }])).toBe(1);
});
```

En `src/main.ts` importa `contarPendientes` desde `"./pendientes"` y sustituye el `filter` de `actualizarResumen` por `contarPendientes(notas)`.

</details>

---

## Ejercicio 3. Lleva la regla a otro dominio

Modela un préstamo con un libro y dos estados posibles. Escribe una función que lo marque como devuelto sin perder el título. Comprueba el resultado y que el objeto original conserva su estado.

<details><summary>Mostrar solución</summary>

```ts
type EstadoPrestamo = "en préstamo" | "devuelto";
interface Prestamo { libro: string; estado: EstadoPrestamo }

function devolver(prestamo: Prestamo): Prestamo {
  return { ...prestamo, estado: "devuelto" };
}

const original: Prestamo = { libro: "Atlas", estado: "en préstamo" };
const devuelto = devolver(original);
console.log(devuelto.libro, devuelto.estado, original.estado); // Atlas devuelto en préstamo
```

Con esta función ya puedes conectar un botón de devolución o escribir una prueba, sin cambiar el modelo.

</details>

---

## Ejercicio 4. Valida una importación de datos

Una agenda recibe JSON con una reunión que debe tener sala de texto y aforo numérico. Escribe una comprobación para aceptar `{ sala: "Oeste", aforo: 0 }` y rechazar un aforo enviado como texto.

<details><summary>Mostrar solución</summary>

```ts
interface Reunion { sala: string; aforo: number }
function esReunion(dato: unknown): dato is Reunion {
  return typeof dato === "object" && dato !== null
    && "sala" in dato && typeof dato.sala === "string"
    && "aforo" in dato && typeof dato.aforo === "number";
}
console.log(esReunion({ sala: "Oeste", aforo: 0 }));   // true
console.log(esReunion({ sala: "Oeste", aforo: "0" })); // false
```

</details>

---

## Ejercicio 5. Elige una identidad para una colección

Dos ejemplares se titulan `"Atlas"`. Modela ambos con identificadores distintos y escribe una búsqueda que devuelva el ejemplar exacto o `undefined`.

<details><summary>Mostrar solución</summary>

```ts
interface Ejemplar { readonly id: string; titulo: string }
function encontrar(lista: Ejemplar[], id: string): Ejemplar | undefined {
  return lista.find(ejemplar => ejemplar.id === id);
}
const fondo = [{ id: "norte-1", titulo: "Atlas" }, { id: "sur-1", titulo: "Atlas" }];
console.log(encontrar(fondo, "sur-1")?.id, encontrar(fondo, "este-1")); // sur-1 undefined
```

</details>

---

## Ejercicio 6. Define el contrato más pequeño

Un panel muestra cuántas bicicletas quedan libres. Una estación real y un objeto de prueba deben poder proporcionarle esa cifra. Escribe el contrato, el panel y una prueba con cero bicicletas.

<details><summary>Mostrar solución</summary>

```ts
interface Disponibilidad { libres(): number }
function textoPanel(origen: Disponibilidad): string { return "Libres: " + origen.libres(); }

test("muestra la estación vacía", () => {
  expect(textoPanel({ libres: () => 0 })).toBe("Libres: 0");
});
```

Guarda el bloque en un archivo `.test.ts`. El panel solo necesita consultar un número.

</details>

---

## Ejercicio 7. Reutiliza una regla sin llevarte la vista

Separa una función `puedePrestar(disponibles)` en `src/prestamos.ts`. Importa la función en un test y prueba los valores 0 y 1 sin crear botones ni elementos HTML.

<details><summary>Mostrar solución</summary>


**`src/prestamos.ts`**

```ts
export function puedePrestar(disponibles: number): boolean { return disponibles > 0; }
```


**`tests/prestamos.test.ts`**

```ts
import { puedePrestar } from "../src/prestamos";

test("hace falta al menos un ejemplar disponible", () => {
  expect(puedePrestar(0)).toBe(false);
  expect(puedePrestar(1)).toBe(true);
});
```

</details>

---

## Ejercicio 8. Diagnostica una copia de producción antigua

Una corrección de la aplicación aparece en `npm run dev` y sus tests pasan, pero la carpeta entregada sigue mostrando el comportamiento anterior. Indica qué revisar y cómo comprobar el arreglo con el navegador.

<details><summary>Mostrar solución</summary>

Comprueba que has ejecutado `npm run build` en la carpeta correcta y que la entrega contiene el `public/dist/app.js` recién generado junto al HTML. Sirve esa carpeta con `npx --yes http-server@14 public -p 8081 -c-1` desde la raíz y recarga el puerto 8081. Repite la acción concreta que fallaba.

</details>

---

## Ejercicio 9. Reconstruye el estado después de leer JSON

Un almacén guarda `[{ "codigo": "B7", "cantidad": 2 }]`. Explica por qué al leer JSON no se recupera por sí solo un método `retirar`. Reconstruye una instancia a partir de una ficha ya validada y prueba una retirada.

<details><summary>Mostrar solución</summary>

```ts
class Existencia {
  constructor(public readonly codigo: string, private cantidad: number) {}
  retirar(): boolean {
    if (this.cantidad === 0) return false;
    this.cantidad--;
    return true;
  }
}
const ficha = { codigo: "B7", cantidad: 2 };
const stock = new Existencia(ficha.codigo, ficha.cantidad);
console.log(stock.retirar(), stock.retirar(), stock.retirar()); // true true false
```

JSON contiene las propiedades guardadas. El método pertenece a la clase, de ahí la construcción de una instancia después de validar los campos.

</details>

---

## Ejercicio 10. Construye una pequeña cola de atención

Integra tipos, formulario y DOM en una página nueva. Un nombre válido entra al final de una cola, el botón Atender retira el primero y la página muestra quién va a continuación. Comprueba la secuencia Ana, Ivo y dos atenciones.

<details><summary>Mostrar solución</summary>

Carga desde el HTML el bundle del proyecto de Webpack y prepara estos controles.

```html
<form id="turnos"><label>Nombre <input id="nombre"></label><button>Añadir</button></form>
<button type="button" id="atender">Atender</button>
<p id="siguiente" aria-live="polite"></p>
```

Usa este `src/main.ts`.

```ts
const form = document.querySelector("#turnos");
const nombre = document.querySelector("#nombre");
const atender = document.querySelector("#atender");
const siguiente = document.querySelector("#siguiente");
if (form instanceof HTMLFormElement && nombre instanceof HTMLInputElement && atender && siguiente) {
  const cola: string[] = [];
  const pintar = () => { siguiente.textContent = cola[0] ?? "Cola vacía"; };
  form.addEventListener("submit", evento => {
    evento.preventDefault();
    const texto = nombre.value.trim();
    if (!texto) return;
    cola.push(texto);
    form.reset();
    pintar();
  });
  atender.addEventListener("click", () => { cola.shift(); pintar(); });
  pintar();
}
```

Tras añadir ambos nombres se ve `Ana`. La primera atención deja `Ivo` al frente y la segunda recupera `Cola vacía`.

</details>

---

[Volver al tema](../Temas/TypeScript-21-Fin-de-curso.md)
