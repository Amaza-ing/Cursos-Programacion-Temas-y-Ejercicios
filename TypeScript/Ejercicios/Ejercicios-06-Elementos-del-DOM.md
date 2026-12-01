# Ejercicios · Elementos del DOM

Usa `public/index.html` para el marcado y `src/main.ts` para el código. Compila y recarga tras cada cambio. Estos ejercicios leen el documento tal como está al abrir la página.

## Ejercicio 1. Escribe en una salida

Añade `<p id="estado"></p>` al HTML del tema. Escribe `"Lista preparada"` en el párrafo solo si existe. Prueba a cambiarle el identificador.

<details><summary>Mostrar solución</summary>

```ts
const estado = document.querySelector("#estado");
if (estado) estado.textContent = "Lista preparada";
```

Al cambiar el identificador, la condición omite la escritura y la página sigue cargando.

</details>

---

## Ejercicio 2. Lee una cantidad

Añade `<input id="unidades" type="number" value="4">`. Escribe en la consola el doble del valor. Prueba también con el campo vacío y con otro tipo de etiqueta.

<details><summary>Mostrar solución</summary>

```ts
const unidades = document.querySelector("#unidades");
if (unidades instanceof HTMLInputElement && Number.isFinite(unidades.valueAsNumber)) {
  console.log(unidades.valueAsNumber * 2);
}
```

Con `4` aparece `8`. Un campo vacío produce `NaN` y un `div` no pasa la comprobación de clase. Recarga la página tras cada cambio en el HTML.

</details>

---

## Ejercicio 3. Cuenta las casillas marcadas

Prepara dos casillas de verificación, una con `checked`. Cuenta cuántas aparecen marcadas al cargar la página. Quita ambas y repite.

<details><summary>Mostrar solución</summary>

```html
<label><input type="checkbox" checked> Mañana</label>
<label><input type="checkbox"> Tarde</label>
```

```ts
let marcadas = 0;
for (const campo of document.querySelectorAll("input")) {
  if (campo.type === "checkbox" && campo.checked) marcadas++;
}
console.log(marcadas);
```

La primera página muestra `1` en la consola. Sin casillas el contador vale `0`.

</details>

---

## Ejercicio 4. Lee una opción seleccionada

Añade `<select id="ruta"><option value="sur">Ruta del sur</option></select>`. Muestra en consola el valor seleccionado solo si el elemento es una lista desplegable.

<details><summary>Mostrar solución</summary>

```ts
const ruta = document.querySelector("#ruta");
if (ruta instanceof HTMLSelectElement) console.log(ruta.value); // sur
```

`value` devuelve el valor de la opción, aunque el texto que lee el usuario sea más largo.

</details>

---

## Ejercicio 5. Desactiva un botón al cargar

Con `<button id="enviar">Enviar</button>` y `<input id="permiso" type="checkbox">`, haz que el botón empiece desactivado cuando la casilla esté sin marcar. Añade `checked` al HTML y vuelve a cargar.

<details><summary>Mostrar solución</summary>

```ts
const enviar = document.querySelector("#enviar");
const permiso = document.querySelector("#permiso");
if (enviar instanceof HTMLButtonElement && permiso instanceof HTMLInputElement) {
  enviar.disabled = !permiso.checked;
}
```

Con `checked` el botón queda habilitado al cargar.

</details>

---

## Ejercicio 6. Recoge varios títulos

Prepara dos etiquetas `<h2>` con `Rutas` y `Horarios`. Imprime sus textos separados por una barra. Añade una tercera y comprueba que entra en el resultado.

<details><summary>Mostrar solución</summary>

```ts
const titulos: string[] = [];
for (const encabezado of document.querySelectorAll("h2")) {
  titulos.push(encabezado.textContent ?? "");
}
console.log(titulos.join(" / ")); // Rutas / Horarios
```

</details>

---

## Ejercicio 7. Crea una fila desde TypeScript

Empieza con `<ul id="paradas"></ul>`. Si hay una lista, crea un `li` con el texto `"Puerto"` e insértalo en ella.

<details><summary>Mostrar solución</summary>

```ts
const paradas = document.querySelector("#paradas");
if (paradas instanceof HTMLUListElement) {
  const fila = document.createElement("li");
  fila.textContent = "Puerto";
  paradas.append(fila);
}
```

En el inspector verás un `li` que no estaba escrito en el archivo HTML.

</details>

---

## Ejercicio 8. Comprueba qué es opcional

Una página puede incluir `<aside id="aviso">Abierto</aside>`. Muestra en consola su contenido o `"Sin aviso"` si se ha retirado.

<details><summary>Mostrar solución</summary>

```ts
const aviso = document.querySelector("#aviso");
console.log(aviso?.textContent ?? "Sin aviso");
```

Prueba recargando primero con el elemento y después sin él.

</details>

---

## Ejercicio 9. Obtén el texto según la clase de campo

El selector `#comentario` puede apuntar a un `textarea`, a un `input` o a un `p`. Escribe una función que devuelva el valor de los dos primeros y `undefined` en los demás casos.

<details><summary>Mostrar solución</summary>

```ts
function leerComentario(): string | undefined {
  const campo = document.querySelector("#comentario");
  if (campo instanceof HTMLTextAreaElement || campo instanceof HTMLInputElement) {
    return campo.value;
  }
  return undefined;
}
console.log(leerComentario());
```

Pruébalo con `<textarea id="comentario">Gracias</textarea>` y luego con `<p id="comentario">Gracias</p>`.

</details>

---

## Ejercicio 10. Distingue vacío y ausente

Con un `<input id="referencia" value="">`, muestra `"Sin escribir"` si está vacío, el valor si tiene contenido y `"Campo ausente"` si quitas la etiqueta.

<details><summary>Mostrar solución</summary>

```ts
const referencia = document.querySelector("#referencia");
if (referencia instanceof HTMLInputElement) {
  console.log(referencia.value.trim() || "Sin escribir");
} else {
  console.log("Campo ausente");
}
```

La primera decisión comprueba si el elemento existe. La segunda examina lo que contiene.

</details>

---

[Volver al tema](../Temas/TypeScript-06-Elementos-del-DOM.md)
