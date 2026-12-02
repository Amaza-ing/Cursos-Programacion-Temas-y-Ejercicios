# Ejercicios · Ramas en Git - Creación, fusión y resolución de conflictos

Parte de un repositorio de práctica en `main` con `mapa.txt` ya confirmado. Usa el editor cuando se pida un cambio de texto.

## Ejercicio 1. Abre una ruta alternativa

Crea una rama `sendero` y cambia a ella en una sola orden.

<details><summary>Mostrar solución</summary>

`git switch -c sendero` crea la rama en el commit actual. `git branch --show-current` devuelve `sendero`.

</details>

---

## Ejercicio 2. Aísla una edición

Añade «Mirador» a `mapa.txt` en `sendero` y comprueba que `main` conserva la versión anterior.

<details><summary>Mostrar solución</summary>

Confirma la edición con `git add mapa.txt` y `git commit -m "Incluye el mirador"`. `git show main:mapa.txt` muestra la otra versión.

</details>

---

## Ejercicio 3. Mide la distancia

Cuenta los commits que tiene `sendero` y todavía no están en `main`.

<details><summary>Mostrar solución</summary>

`git rev-list --count main..sendero` devuelve `1` si solo hiciste la edición anterior.

</details>

---

## Ejercicio 4. Incorpora el sendero

Lleva ese único cambio a `main` mediante un avance rápido.

<details><summary>Mostrar solución</summary>

Usa `git switch main` y `git merge --ff-only sendero`. Ambas referencias apuntan ahora al mismo commit.

</details>

---

## Ejercicio 5. Reconoce una rama integrada

Averigua si ya puedes retirar la rama de trabajo y conserva el mirador.

<details><summary>Mostrar solución</summary>

En `main`, `git branch --merged` incluye `sendero`. `git branch -d sendero` retira el nombre y `mapa.txt` conserva la línea.

</details>

---

## Ejercicio 6. Crea dos alternativas

Desde el mismo commit crea `norte` y `sur`. Añade un archivo distinto y un commit en cada rama.

<details><summary>Mostrar solución</summary>

Crea `norte` desde `main`, confirma `norte.txt` y vuelve a `main` antes de crear `sur` y confirmar `sur.txt`. `git log --oneline --all --graph` muestra las dos puntas.

</details>

---

## Ejercicio 7. Fusiona cambios independientes

Reúne en `main` los archivos de las dos alternativas.

<details><summary>Mostrar solución</summary>

Desde `main` ejecuta `git merge norte` y `git merge --no-edit sur`. `git ls-files` incluye los dos archivos.

</details>

---

## Ejercicio 8. Provoca un desacuerdo de texto

Desde `main` crea `nombre-a` y `nombre-b`. En cada rama sustituye la misma línea del mapa por un nombre distinto y confírmalo. Intenta unirlas.

<details><summary>Mostrar solución</summary>

En `nombre-b`, `git merge nombre-a` deja `mapa.txt` en conflicto. `git status --short` indica `UU`.

</details>

---

## Ejercicio 9. Decide qué nombre queda

Resuelve el conflicto anterior conservando ambos nombres en una sola línea.

<details><summary>Mostrar solución</summary>

Edita `mapa.txt`, elimina los marcadores y guarda los dos nombres. Ejecuta `git add mapa.txt` y `git commit -m "Acuerda los nombres del mapa"`.

</details>

---

## Ejercicio 10. Lee la historia de la fusión

Comprueba cuántos padres tiene el commit que resolvió el desacuerdo.

<details><summary>Mostrar solución</summary>

`git show -s --format=%P HEAD` muestra dos identificadores, uno para cada historia que acabas de unir.

</details>

---

[Volver al tema](../Temas/Git-03-Ramas.md)
