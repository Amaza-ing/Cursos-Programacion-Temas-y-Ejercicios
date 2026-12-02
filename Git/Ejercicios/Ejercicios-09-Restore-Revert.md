# Ejercicios · Dar marcha atrás a los cambios con `git restore` y `git revert`

Usa una copia de práctica con `reglas.txt` confirmado. Escribe «plazo de cinco días» como contenido inicial para poder reconocer cada versión.

## Ejercicio 1. Recupera el texto del índice

Cambia «cinco» por «seis» sin preparar el archivo. Recupera la versión que estaba preparada.

<details><summary>Mostrar solución</summary>

`git diff -- reglas.txt` muestra la edición. `git restore -- reglas.txt` devuelve «cinco» al árbol de trabajo.

</details>

---

## Ejercicio 2. Retira sin perder la edición

Vuelve a escribir «seis», prepara el archivo y retíralo del índice manteniendo el texto nuevo en el editor.

<details><summary>Mostrar solución</summary>

`git restore --staged reglas.txt` deja vacía la salida de `git diff --cached`. `git diff` muestra «seis».

</details>

---

## Ejercicio 3. Distingue tres versiones

Prepara «seis» y luego escribe «siete» sin preparar. Predice qué texto recupera un `restore` ordinario.

<details><summary>Mostrar solución</summary>

`git restore -- reglas.txt` copia el índice al árbol de trabajo. Verás «seis», mientras `git show HEAD:reglas.txt` sigue mostrando «cinco».

</details>

---

## Ejercicio 4. Recupera una sola ruta

Confirma «seis» y, después, trae el texto de un commit anterior al archivo de trabajo.

<details><summary>Mostrar solución</summary>

`git commit -m "Amplía el plazo"` confirma lo preparado. `git restore --source=HEAD~1 -- reglas.txt` recupera «cinco» como edición local.

</details>

---

## Ejercicio 5. Documenta una vuelta atrás

Devuelve el árbol a `HEAD` y anula el commit que amplió el plazo, manteniendo su rastro en el historial.

<details><summary>Mostrar solución</summary>

`git restore -- reglas.txt` limpia la edición de práctica. `git revert --no-edit HEAD` crea otro commit y el archivo vuelve a «cinco».

</details>

---

## Ejercicio 6. Lee el historial tras revertir

Localiza tanto la ampliación como el cambio que la anuló.

<details><summary>Mostrar solución</summary>

`git log -2 --oneline` muestra ambos. `git show HEAD -- reglas.txt` enseña el parche inverso.

</details>

---

## Ejercicio 7. Reaplica una decisión

El equipo vuelve a necesitar seis días. Recupera la ampliación sin reescribir los commits anteriores.

<details><summary>Mostrar solución</summary>

En esta secuencia, `git revert --no-edit HEAD` revierte la anulación. `git show HEAD:reglas.txt` vuelve a contener «seis».

</details>

---

## Ejercicio 8. Salva otra edición

Cambia dos archivos ya seguidos y descarta solo la edición de `reglas.txt`.

<details><summary>Mostrar solución</summary>

Si hace falta, crea y confirma primero `avisos.txt`. Tras editar ambos, `git restore -- reglas.txt` conserva la edición de `avisos.txt`, visible con `git diff`.

</details>

---

## Ejercicio 9. Revisa una anulación antes de guardarla

En una rama local limpia confirma una línea de prueba. Prepara su reversión para inspeccionarla antes de confirmar.

<details><summary>Mostrar solución</summary>

Usa `git revert --no-commit HEAD`. `git diff --cached` muestra la retirada de la línea. Confirma ese parche con un mensaje propio.

</details>

---

## Ejercicio 10. Elige la herramienta

¿Qué usarías para quitar una edición local de un archivo y qué usarías para anular un commit que otros ya descargaron?

<details><summary>Mostrar solución</summary>

Para la edición local, revisa `git diff` y usa `git restore` sobre la ruta. Para el commit compartido, `git revert` deja un nuevo commit que los demás pueden incorporar.

</details>

---

[Volver al tema](../Temas/Git-09-Restore-Revert.md)
