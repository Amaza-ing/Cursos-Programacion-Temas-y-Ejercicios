# Ejercicios · Flujo de trabajo en Git

En un repositorio de práctica con un primer commit y una rama `main`, crea dos archivos en el editor, `lunes.txt` y `martes.txt`.

## Ejercicio 1. Prepara un solo día

Deja `lunes.txt` listo para confirmar y `martes.txt` fuera del siguiente commit.

<details><summary>Mostrar solución</summary>

Ejecuta `git add lunes.txt`. En `git status --short` verás `A` para el lunes y `??` para el martes.

</details>

---

## Ejercicio 2. Lee lo que vas a guardar

Comprueba el contenido preparado para el lunes antes de confirmarlo.

<details><summary>Mostrar solución</summary>

`git diff --cached -- lunes.txt` muestra las líneas que se añadirán al historial.

</details>

---

## Ejercicio 3. Edita después de preparar

Añade una línea a `lunes.txt` después de hacer `add`. ¿Dónde aparece la segunda versión?

<details><summary>Mostrar solución</summary>

`git diff -- lunes.txt` muestra la edición reciente. `git diff --cached -- lunes.txt` sigue mostrando la versión preparada.

</details>

---

## Ejercicio 4. Confirma la primera versión

Guarda solo lo que estaba preparado y busca la línea más reciente en el archivo y en el commit.

<details><summary>Mostrar solución</summary>

Ejecuta `git commit -m "Registra el turno del lunes"` y `git show HEAD:lunes.txt`. La línea reciente sigue en el archivo de trabajo.

</details>

---

## Ejercicio 5. Retira un archivo del índice

Prepara los dos días, pero decide que el martes irá en un commit posterior. Conserva su contenido.

<details><summary>Mostrar solución</summary>

Usa `git add lunes.txt martes.txt` y `git restore --staged martes.txt`. El archivo del martes vuelve a aparecer como `??`.

</details>

---

## Ejercicio 6. Agrupa un cambio coherente

Confirma la corrección del lunes y guarda el martes en un segundo commit.

<details><summary>Mostrar solución</summary>

Ejecuta `git commit -m "Ajusta el turno del lunes"`, `git add martes.txt` y `git commit -m "Registra el turno del martes"`.

</details>

---

## Ejercicio 7. Localiza un cambio por archivo

Muestra únicamente los commits que modificaron `lunes.txt`.

<details><summary>Mostrar solución</summary>

`git log --oneline -- lunes.txt` devuelve las dos anotaciones del lunes. El alta del martes queda fuera.

</details>

---

## Ejercicio 8. Compara dos entregas

Comprueba qué ruta se añadió en el último commit.

<details><summary>Mostrar solución</summary>

`git diff --name-status HEAD~1 HEAD` muestra `A` junto a `martes.txt`.

</details>

---

## Ejercicio 9. Encuentra un texto en la última versión

Escribe «guardia» en el archivo del martes, confirma el cambio y localiza esa palabra en el commit.

<details><summary>Mostrar solución</summary>

Después de `git add martes.txt` y `git commit -m "Añade la guardia"`, ejecuta `git grep -n guardia HEAD -- martes.txt`.

</details>

---

## Ejercicio 10. Reconoce el estado limpio

Comprueba si queda alguna edición o archivo sin seguimiento después de guardar ambos días.

<details><summary>Mostrar solución</summary>

`git status --short` debe quedar vacío. `git status` confirma que el árbol de trabajo está limpio.

</details>

---

[Volver al tema](../Temas/Git-02-Flujo-de-Trabajo.md)
