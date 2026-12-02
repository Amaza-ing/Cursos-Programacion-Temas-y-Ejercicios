# Ejercicios · Uso de etiquetas (tags) y releases en Git

Usa un repositorio de práctica con tres commits en `main`. Las versiones de estos ejercicios corresponden a una pequeña guía de rutas.

## Ejercicio 1. Etiqueta un borrador

Crea una etiqueta ligera `borrador` sobre el commit anterior a la punta.

<details><summary>Mostrar solución</summary>

Usa `git tag borrador HEAD~1`. `git show -s --oneline borrador` identifica ese commit.

</details>

---

## Ejercicio 2. Anota una entrega con un mensaje

Crea la etiqueta anotada `guia-1.0` con el mensaje «Primera guía de rutas».

<details><summary>Mostrar solución</summary>

Ejecuta `git tag -a guia-1.0 -m "Primera guía de rutas"`. `git show guia-1.0` enseña el mensaje y el commit.

</details>

---

## Ejercicio 3. Distingue ambos objetos

Averigua en qué se diferencian las referencias creadas en los dos ejercicios anteriores.

<details><summary>Mostrar solución</summary>

`git cat-file -t borrador` devuelve `commit`. Para `guia-1.0` devuelve `tag`, el objeto que contiene la anotación.

</details>

---

## Ejercicio 4. Filtra el catálogo

Lista solo las etiquetas cuyo nombre empiece por `guia-`.

<details><summary>Mostrar solución</summary>

Usa `git tag --list "guia-*"`. La etiqueta `borrador` queda fuera.

</details>

---

## Ejercicio 5. Relaciona cambios y versiones

Enumera los commits posteriores al borrador que sí entraron en la guía.

<details><summary>Mostrar solución</summary>

`git log --oneline borrador..guia-1.0` muestra el commit situado entre las dos referencias en esta historia.

</details>

---

## Ejercicio 6. Comprueba la instantánea

Consulta los archivos incluidos en la entrega sin cambiar de rama.

<details><summary>Mostrar solución</summary>

`git ls-tree -r --name-only guia-1.0` enumera las rutas del árbol guardado en esa versión.

</details>

---

## Ejercicio 7. Corrige sobre una entrega

Abre una rama `errata` desde la entrega etiquetada y confirma una corrección. ¿Se mueve la etiqueta?

<details><summary>Mostrar solución</summary>

`git switch -c errata guia-1.0` crea la rama. Tras confirmar la corrección, `git log guia-1.0..errata --oneline` muestra el nuevo commit.

</details>

---

## Ejercicio 8. Numera una corrección

Etiqueta el commit de `errata` como `guia-1.0.1` y comprueba qué etiquetas apuntan a la punta.

<details><summary>Mostrar solución</summary>

Ejecuta `git tag -a guia-1.0.1 -m "Corrige una errata"` y `git tag --points-at HEAD`. Aparece la versión corregida.

</details>

---

## Ejercicio 9. Envía una sola etiqueta

Prepara un remoto local de prueba y envíale únicamente `guia-1.0.1`.

<details><summary>Mostrar solución</summary>

Desde el repositorio crea `git init --bare ../entregas.git`, añade `git remote add entregas ../entregas.git` y usa `git push entregas refs/tags/guia-1.0.1`. Comprueba el resultado con `git ls-remote --tags entregas`.

</details>

---

## Ejercicio 10. Redacta la nota de versión

Prepara dos líneas de una publicación para informar a quien descargó la primera guía.

<details><summary>Mostrar solución</summary>

Un texto posible es «Guía 1.0.1. Corregida la errata en la ruta circular». Asocia la publicación a `guia-1.0.1` para que la descarga corresponda al commit corregido.

</details>

---

[Volver al tema](../Temas/Git-05-Tags.md)
