# Ejercicios · Elementos, etiquetas y atributos en HTML

## Ejercicio 1. Identifica un destino único

Asigna al horario un identificador que permita llegar con el fragmento `#turnos`.

<details><summary>Mostrar solución</summary>

`<h2 id="turnos">Horario</h2>` crea el destino. Usa el identificador una sola vez en la página.

</details>

---

## Ejercicio 2. Repite una clase

Dos avisos necesitan la misma clase sin compartir identificador. Escribe el marcado.

<details><summary>Mostrar solución</summary>

`<p class="aviso">Llegada</p><p class="aviso">Salida</p>`. Una clase puede aparecer en varios elementos.

</details>

---

## Ejercicio 3. Agrupa dos clases

La salida es un aviso y además es urgente. Conserva ambas clases en un solo atributo.

<details><summary>Mostrar solución</summary>

`<p class="aviso urgente">Salida</p>`. Los nombres se separan con espacios.

</details>

---

## Ejercicio 4. Etiqueta una entrada

Conecta el texto «Código postal» con un campo que tenga el identificador `cp`.

<details><summary>Mostrar solución</summary>

`<label for="cp">Código postal</label><input id="cp" name="cp">`. Al pulsar la etiqueta se enfoca el campo.

</details>

---

## Ejercicio 5. Lee un atributo booleano

Un botón tiene `disabled="false"` y sigue desactivado. Haz que vuelva a responder.

<details><summary>Mostrar solución</summary>

Quita el atributo `disabled`. En HTML su presencia activa el estado, incluso si se le asigna la cadena `false`.

</details>

---

## Ejercicio 6. Distingue identificador y nombre

Haz que la etiqueta de un campo apunte a `correo-contacto` y que el formulario envíe el dato con la clave `correo`.

<details><summary>Mostrar solución</summary>

`<label for="correo-contacto">Correo</label><input id="correo-contacto" name="correo" type="email">`.

</details>

---

## Ejercicio 7. Marca un cambio de idioma

En un párrafo en español aparece la expresión francesa «bon voyage». Indica ese idioma solo para la expresión.

<details><summary>Mostrar solución</summary>

`<p>Le deseamos <span lang="fr">bon voyage</span>.</p>` delimita el cambio de lengua.

</details>

---

## Ejercicio 8. Guarda un código de inventario

Añade a una fila el dato de aplicación `A17` sin mostrarlo dentro del texto.

<details><summary>Mostrar solución</summary>

`<li data-codigo="A17">Atril</li>` guarda el código. En el inspector se puede leer como atributo `data-codigo`.

</details>

---

## Ejercicio 9. Escribe valores con espacios

Una imagen necesita el texto alternativo «Vista del patio central». Detecta qué falla si omites las comillas del valor.

<details><summary>Mostrar solución</summary>

Sin comillas, los espacios separan atributos. Escribe `alt="Vista del patio central"` para conservar la frase entera.

</details>

---

## Ejercicio 10. Corrige dos identificadores iguales

Dos campos de libros comparten `id="libro"`. Haz que cada etiqueta active su propio campo.

<details><summary>Mostrar solución</summary>

Usa identificadores `titulo-libro` y `autor-libro`. Pon esos valores en los atributos `for` de las etiquetas correspondientes y pruébalas con un clic.

</details>

---

[Volver al tema](../Temas/HTML-06-Atributos.md)
