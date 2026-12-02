# Ejercicios · Clonar todas las ramas de un repositorio y actualizar un archivo en todas las ramas

Prepara un repositorio local con `README.md` confirmado en `main`. Crea desde ese punto dos ramas, `primavera` y `otono`. Puedes hacer la práctica sin un servicio de alojamiento.

## Ejercicio 1. Haz inventario de ramas

Lista solo los nombres de las ramas locales para comprobar cuáles van a recibir el cambio.

<details><summary>Mostrar solución</summary>

`git branch --format="%(refname:short)"` devuelve `main`, `otono` y `primavera`.

</details>

---

## Ejercicio 2. Prepara una corrección común

En `main` añade al README el horario de consulta y dedica un commit solo a ese cambio.

<details><summary>Mostrar solución</summary>

Usa `git add README.md` y `git commit -m "Indica el horario de consulta"`. Anota el identificador con `git rev-parse HEAD`.

</details>

---

## Ejercicio 3. Traslada el cambio a primavera

Actualiza `primavera` con el commit del horario sin modificar aún `otono`.

<details><summary>Mostrar solución</summary>

Usa `git switch primavera` y `git cherry-pick main` mientras `main` siga apuntando al commit del horario. `git show otono:README.md` conserva el texto anterior.

</details>

---

## Ejercicio 4. Comprueba dos archivos sin cambiar de rama

Compara el README de `primavera` con el de `main` y después con el de `otono`.

<details><summary>Mostrar solución</summary>

`git diff main primavera -- README.md` está vacío. `git diff otono primavera -- README.md` muestra el horario.

</details>

---

## Ejercicio 5. Actualiza la otra temporada

Incorpora el mismo cambio a `otono` y verifica que las tres versiones contienen el horario.

<details><summary>Mostrar solución</summary>

Usa `git switch otono` y `git cherry-pick main`. `git grep -n horario main primavera otono -- README.md` localiza la línea si contiene «horario».

</details>

---

## Ejercicio 6. Mantén las particularidades

Añade a `otono` una línea sobre hojas secas y confírmala. ¿Qué comparación debería dejar de estar vacía?

<details><summary>Mostrar solución</summary>

`git diff main otono -- README.md` muestra la línea de otoño. `git diff main primavera -- README.md` sigue vacío.

</details>

---

## Ejercicio 7. Distingue contenido y ascendencia

¿Demuestra un README idéntico que dos ramas apuntan al mismo commit? Compruébalo.

<details><summary>Mostrar solución</summary>

Compara `git diff main primavera -- README.md` con `git rev-parse main primavera`. El archivo puede coincidir aunque los commits tengan distinta identidad.

</details>

---

## Ejercicio 8. Revisa el árbol antes de cambiar

Edita el README local de una temporada. Averigua si puedes empezar una actualización común dejando esa edición pendiente.

<details><summary>Mostrar solución</summary>

`git status --short` muestra el cambio. Confírmalo en su rama si está listo o guárdalo con `git stash push -m "borrador de temporada"` antes de continuar.

</details>

---

## Ejercicio 9. Abre dos ramas a la vez

Desde `otono` abre `primavera` en otra carpeta para comparar los documentos en el editor.

<details><summary>Mostrar solución</summary>

`git worktree add ../vista-primavera primavera` abre otro árbol de trabajo. `git worktree list` muestra cada carpeta y su rama.

</details>

---

## Ejercicio 10. Cierra la vista auxiliar

Comprueba que la segunda carpeta está limpia y retírala conservando su rama y su historial.

<details><summary>Mostrar solución</summary>

`git -C ../vista-primavera status --short` debe quedar vacío. Usa `git worktree remove ../vista-primavera` y verifica con `git branch --list primavera`.

</details>

---

[Volver al tema](../Temas/Git-12-Varias-Ramas.md)
