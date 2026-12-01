# Ejercicios · Aplicación de notas · segunda parte

Empieza cada práctica con la segunda parte de la aplicación funcionando. Los cambios son independientes. En la última práctica enlazarás los tres tipos de edición con el almacenamiento del navegador.

## Ejercicio 1. Informa de un alta vacía

Si se envían solo espacios, muestra `"Escribe un título"` junto al formulario. Al añadir una nota válida debe desaparecer el aviso sin alterar la cuenta de pendientes.

<details><summary>Mostrar solución</summary>

Añade `<p id="error-alta" aria-live="polite"></p>` junto al formulario. En el manejador de `submit`, sustituye la salida temprana que sigue a `crearNota` por este bloque.

```ts
const aviso = document.querySelector("#error-alta");
if (aviso) aviso.textContent = nueva ? "" : "Escribe un título";
if (!nueva) return;
```

El contador se actualiza después, solo cuando hay una nota válida.

</details>

---

## Ejercicio 2. Conserva el título anterior al cancelar una edición

En un campo de título ya editado, Escape debe recuperar el texto guardado si todavía no has salido del campo. Prueba también que Tab sigue confirmando los cambios normales.

<details><summary>Mostrar solución</summary>

En `src/vista.ts` añade el manejador después de crear `editor` dentro del bucle y conserva el manejador de `change`.

```ts
editor.addEventListener("keydown", evento => {
  if (evento.key === "Escape") {
    evento.preventDefault();
    editor.value = nota.titulo;
  }
});
```

La nota aún guarda el título anterior mientras escribes. Escape lo copia de vuelta al campo antes de confirmar la edición.

</details>

---

## Ejercicio 3. Añade las completadas al contador

Modifica `actualizarResumen` para indicar también cuántas notas están hechas. Crea tres notas, marca dos y vuelve a desmarcar una. El contador debe pasar de `Hechas: 2` a `Hechas: 1`.

<details><summary>Mostrar solución</summary>

Sustituye la definición de `actualizarResumen` dentro del punto de entrada por esta versión.

```ts
const actualizarResumen = () => {
  const pendientes = notas.filter(nota => !nota.completada).length;
  const hechas = notas.length - pendientes;
  resumen.textContent = "Pendientes: " + pendientes + " de " + notas.length + " · Hechas: " + hechas;
};
```

Al desmarcar una de las dos notas completadas, la página muestra `Pendientes: 2 de 3 · Hechas: 1`. El número de filas tachadas coincide con la cifra de hechas.

</details>

---

## Ejercicio 4. Da a cada casilla un nombre que explique la acción

Haz que la casilla de una nota pendiente se anuncie como `"Completar TÍTULO"` y la de una hecha como `"Reabrir TÍTULO"`. Mantén ese nombre actualizado al renombrar o cambiar el estado.

<details><summary>Mostrar solución</summary>

Dentro de cada vuelta del bucle, con `casilla` y `nota` disponibles, define esta operación.

```ts
const nombrarCasilla = () => {
  const accion = nota.completada ? "Reabrir " : "Completar ";
  casilla.setAttribute("aria-label", accion + nota.titulo);
};
```

Llama a `nombrarCasilla()` al construir la fila, tras asignar el título en `change` y tras copiar `casilla.checked` a la nota. Sustituye por esas llamadas las dos asignaciones anteriores a `aria-label` de la casilla. En el inspector de accesibilidad debe aparecer el nombre correspondiente a cada estado.

</details>

---

## Ejercicio 5. Limita el título en los dos campos

Decide que ningún título pueda tener más de 40 caracteres al añadirlo o editarlo desde la interfaz. Aplica la misma constante al campo de alta y al editor de cada fila.

<details><summary>Mostrar solución</summary>

Exporta `export const MAX_TITULO = 40;` desde `src/nota.ts`. En `src/main.ts` inclúyela en el import de valores y escribe `titulo.maxLength = MAX_TITULO;` dentro de la comprobación de los elementos. En `src/vista.ts` importa la constante como valor y asigna `editor.maxLength = MAX_TITULO;` al crear cada editor. Intenta teclear el carácter 41 en ambos campos.

</details>

---

## Ejercicio 6. Añade un botón para completar todas

Coloca un botón `#completar-todas` fuera del formulario. Debe marcar las notas existentes, volver a dibujarlas y dejar el contador en cero pendientes. Pulsarlo dos veces no debe añadir filas.

<details><summary>Mostrar solución</summary>

Dentro del bloque de `main.ts` que ya tiene acceso a `lista` y `notas`, después de definir `actualizarResumen`, añade la conexión.

```ts
const completarTodas = document.querySelector("#completar-todas");
completarTodas?.addEventListener("click", () => {
  for (const nota of notas) nota.completada = true;
  mostrarNotas(lista, notas, actualizarResumen);
  actualizarResumen();
});
```

Usa `<button type="button" id="completar-todas">Completar todas</button>`. Prueba con una nota ya marcada y otra pendiente.

</details>

---

## Ejercicio 7. Ordena sin perder las ediciones

Añade un botón `#ordenar` para ordenar las notas por título. Cambia un título después de ordenar y comprueba que sigue editándose el objeto correcto.

<details><summary>Mostrar solución</summary>

Añade un botón de tipo `button` al HTML. Dentro del bloque de `main.ts`, después de definir el resumen, registra este manejador.

```ts
document.querySelector("#ordenar")?.addEventListener("click", () => {
  notas.sort((a, b) => a.titulo.localeCompare(b.titulo, "es"));
  mostrarNotas(lista, notas, actualizarResumen);
});
```

El orden cambia, pero cada fila nueva mantiene la referencia a su propia `nota`. La cantidad de pendientes se conserva.

</details>

---

## Ejercicio 8. Elimina solo las completadas

Un botón `#retirar-hechas` debe dejar en la lista únicamente las pendientes. Crea tres notas, completa la central y comprueba qué queda al pulsarlo.

<details><summary>Mostrar solución</summary>

Añade `<button type="button" id="retirar-hechas">Retirar hechas</button>` y registra este manejador junto al de alta.

```ts
document.querySelector("#retirar-hechas")?.addEventListener("click", () => {
  const pendientes = notas.filter(nota => !nota.completada);
  notas.splice(0, notas.length, ...pendientes);
  mostrarNotas(lista, notas, actualizarResumen);
  actualizarResumen();
});
```

`splice` sustituye el contenido del array por el de `pendientes`. Después de la prueba deben quedar dos notas y el contador debe indicar `2 de 2`.

</details>

---

## Ejercicio 9. Añade una nota al final desde el mismo formulario

Una casilla `#al-final` permitirá elegir si una nota nueva se añade al final o al principio. Debe conservarse el comportamiento inicial cuando la casilla esté desmarcada.

<details><summary>Mostrar solución</summary>

Añade `<label><input id="al-final" type="checkbox"> Añadir al final</label>` dentro del formulario. En `submit` sustituye `notas.unshift(nueva)` por este bloque, después de validar `nueva`.

```ts
const alFinal = document.querySelector("#al-final");
if (alFinal instanceof HTMLInputElement && alFinal.checked) {
  notas.push(nueva);
} else {
  notas.unshift(nueva);
}
```

La selección se lee antes de `formulario.reset()`. Añade A y luego B con la casilla marcada en el segundo envío. El orden debe ser A, B.

</details>

---

## Ejercicio 10. Conserva las notas al recargar

Como ampliación, guarda las notas en `localStorage` tras añadirlas, editarlas o marcarlas. Recupera sus identificadores al abrir de nuevo la página. Contempla una primera visita, registros mal formados y un posible fallo de escritura.

<details><summary>Mostrar solución</summary>

Crea `src/almacen.ts`. Al leer se comprueban los campos antes de reconstruir las instancias.

```ts
import { Nota } from "./nota";

const clave = "curso-ts.notas.v1";
type Ficha = { id: string; titulo: string; completada: boolean };

function esFicha(valor: unknown): valor is Ficha {
  return typeof valor === "object" && valor !== null
    && "id" in valor && typeof valor.id === "string" && valor.id.length > 0
    && "titulo" in valor && typeof valor.titulo === "string" && valor.titulo.trim() !== ""
    && "completada" in valor && typeof valor.completada === "boolean";
}

export function cargarNotas(): Nota[] {
  try {
    const texto = localStorage.getItem(clave);
    if (texto === null) return [];
    const datos: unknown = JSON.parse(texto);
    if (!Array.isArray(datos)) return [];
    return datos.filter(esFicha).map(d => new Nota(d.id, d.titulo, d.completada));
  } catch {
    return [];
  }
}

export function guardarNotas(notas: readonly Nota[]): boolean {
  try {
    localStorage.setItem(clave, JSON.stringify(notas));
    return true;
  } catch {
    return false;
  }
}
```

En `src/main.ts` importa `cargarNotas` y `guardarNotas` desde `"./almacen"` e inicializa `const notas = cargarNotas()`. A continuación, define el manejador que actualizará la cuenta y guardará las notas después de cada cambio.

```ts
const alCambiar = () => {
  actualizarResumen();
  if (!guardarNotas(notas)) resumen.textContent += " · No se pudo guardar";
};
```

En las dos llamadas a `mostrarNotas`, pasa `alCambiar` como tercer argumento. En el manejador de `submit` llama a `alCambiar()` después de dibujar. Al abrir la página, conserva la llamada final a `actualizarResumen()` para pintar la cuenta sin escribir en el almacenamiento. Prueba a recargar después de editar una nota y marcarla como completada. Debe conservar ambos cambios.

</details>

---

[Volver al tema](../Temas/TypeScript-20-App-de-notas-2.md)
