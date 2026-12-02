# Ejercicios · Uso de `git stash` para gestionar cambios temporales

Usa un repositorio de práctica con `menu.txt` confirmado. Crea y modifica los archivos en el editor.

## Ejercicio 1. Aparta un borrador

Modifica el menú sin confirmarlo y guarda ese trabajo bajo el nombre «postres».

<details><summary>Mostrar solución</summary>

`git stash push -m "postres"` deja el menú como en `HEAD`. `git stash list` muestra la entrada.

</details>

---

## Ejercicio 2. Inspecciona antes de recuperar

Mira qué líneas cambió el borrador sin aplicarlo.

<details><summary>Mostrar solución</summary>

`git stash show -p 'stash@{0}'` enseña el parche del menú.

</details>

---

## Ejercicio 3. Recupera sin retirar la copia

Vuelve a colocar el borrador en el árbol de trabajo y verifica si la entrada sigue disponible.

<details><summary>Mostrar solución</summary>

Usa `git stash apply 'stash@{0}'`, `git diff` y `git stash list`. El parche aparece en el archivo y el guardado sigue en la lista.

</details>

---

## Ejercicio 4. Retira solo el guardado ya incorporado

Confirma el menú recuperado y quita de la lista la entrada «postres».

<details><summary>Mostrar solución</summary>

Ejecuta `git add menu.txt` y `git commit -m "Añade los postres"`. Confirma la posición con `git stash list` antes de `git stash drop 'stash@{0}'`.

</details>

---

## Ejercicio 5. Incluye una ficha nueva

Crea `bebidas.txt` sin prepararlo. Guárdalo temporalmente junto a otra edición del menú.

<details><summary>Mostrar solución</summary>

`git stash push -u -m "bebidas"` incluye el archivo sin seguimiento. Desaparece del directorio hasta que recuperes la entrada.

</details>

---

## Ejercicio 6. Distingue dos borradores

Con «bebidas» aún guardado, cambia el menú de nuevo y guarda «alérgenos». Identifica cuál es más antiguo.

<details><summary>Mostrar solución</summary>

`git stash push -m "alérgenos"` crea otra entrada. `git stash list` muestra «alérgenos» en la posición 0 y «bebidas» en la 1.

</details>

---

## Ejercicio 7. Recupera un borrador concreto

Aplica «bebidas» dejando «alérgenos» en espera.

<details><summary>Mostrar solución</summary>

Usa `git stash pop 'stash@{1}'`. Si aplica limpiamente, reaparece `bebidas.txt` y solo «alérgenos» permanece guardado.

</details>

---

## Ejercicio 8. Continúa el trabajo en otra rama

Confirma las bebidas y recupera «alérgenos» en una rama propia desde su base original.

<details><summary>Mostrar solución</summary>

Tras confirmar los cambios, `git stash branch alergias 'stash@{0}'` crea la rama, aplica el guardado y lo retira si tiene éxito.

</details>

---

## Ejercicio 9. Conserva lo preparado

Confirma lo recuperado. Después prepara una línea del menú y añade otra sin preparar. Aparta solo el trabajo pendiente dejando listo lo preparado.

<details><summary>Mostrar solución</summary>

`git stash push --keep-index -m "segunda línea"` conserva el índice y deja la primera línea en el archivo. `git diff --cached` permite comprobarla.

</details>

---

## Ejercicio 10. Elige entre guardar y confirmar

Tienes que cambiar de tarea con una corrección ya probada y otra todavía incompleta. ¿Qué conservarías en el historial?

<details><summary>Mostrar solución</summary>

Confirma la corrección probada como cambio independiente. Separa la edición incompleta con un guardado identificado por un mensaje hasta que puedas terminarla.

</details>

---

[Volver al tema](../Temas/Git-06-Stash.md)
