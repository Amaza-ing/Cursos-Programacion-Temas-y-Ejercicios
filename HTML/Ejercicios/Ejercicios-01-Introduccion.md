# Ejercicios · ¿Qué es HTML y cómo funciona?

Usa un editor de texto y un navegador. Trabajarás en una carpeta llamada `cartelera` con un archivo `index.html`.

## Ejercicio 1. Abre tu primera página

Guarda un archivo HTML que muestre «Sesión de tarde» como encabezado al abrirlo en el navegador.

<details><summary>Mostrar solución</summary>

Guarda como `index.html` un documento con `<!doctype html>` y coloca `<h1>Sesión de tarde</h1>` en su `body`. Ábrelo desde la carpeta.

</details>

---

## Ejercicio 2. Distingue archivo y extensión

Un compañero ve el texto de las etiquetas y descubre que el nombre real es `index.html.txt`. Corrige el archivo.

<details><summary>Mostrar solución</summary>

Activa la visualización de extensiones en el explorador, renómbralo a `index.html` y ábrelo de nuevo en el navegador.

</details>

---

## Ejercicio 3. Cambia el título de la pestaña

Haz que la pestaña diga «Cine del barrio» y que el encabezado visible siga diciendo «Sesión de tarde».

<details><summary>Mostrar solución</summary>

Escribe `<title>Cine del barrio</title>` en `head` y conserva el `h1` en `body`.

</details>

---

## Ejercicio 4. Añade dos párrafos

Añade el horario y el lugar en párrafos separados. Comprueba en el inspector cuántos elementos `p` hay.

<details><summary>Mostrar solución</summary>

En `body` escribe `<p>18:30</p><p>Sala Norte</p>`. El inspector debe mostrar dos elementos hermanos.

</details>

---

## Ejercicio 5. Repara un cierre

Alguien ha escrito `<h2>Programa<h2>` antes de un párrafo. Corrígelo y revisa el árbol de elementos.

<details><summary>Mostrar solución</summary>

Cambia la segunda etiqueta por `</h2>`. El encabezado contiene solo «Programa» y el párrafo queda como hermano.

</details>

---

## Ejercicio 6. Guarda y recarga

Cambia el lugar a «Sala Sur». Comprueba qué paso falta si el archivo ya está guardado y la pestaña aún muestra «Sala Norte».

<details><summary>Mostrar solución</summary>

Recarga la pestaña que abre ese `index.html`. El navegador volverá a leer el archivo guardado.

</details>

---

## Ejercicio 7. Escribe una nota para edición

Deja junto al horario el recordatorio «Confirmar apertura» sin que aparezca en la página.

<details><summary>Mostrar solución</summary>

Añade `<!-- Confirmar apertura -->`. La nota se conserva en el código fuente y queda fuera del texto visible.

</details>

---

## Ejercicio 8. Muestra una etiqueta literalmente

Haz que un párrafo explique al lector cómo se escribe la etiqueta de párrafo, con sus signos angulares.

<details><summary>Mostrar solución</summary>

Usa `<p>Se escribe &lt;p&gt;.</p>`. El navegador muestra «Se escribe <p>.».

</details>

---

## Ejercicio 9. Compara fuente y presentación

Abre el código fuente de la cartelera y localiza algo que se vea en la pestaña y algo que solo veas en el código.

<details><summary>Mostrar solución</summary>

El título aparece en la pestaña. El comentario sobre la apertura se puede localizar en el código fuente.

</details>

---

## Ejercicio 10. Comprueba una entrega local

Copia la carpeta a otra ubicación y averigua si todavía muestra el título y el horario sin conexión.

<details><summary>Mostrar solución</summary>

Abre la copia de `index.html` con la red desactivada. El título y el horario están en el documento y deben verse igual.

</details>

---

[Volver al tema](../Temas/HTML-01-Introduccion.md)
