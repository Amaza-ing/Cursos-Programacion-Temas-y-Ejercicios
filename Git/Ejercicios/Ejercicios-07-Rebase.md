# Ejercicios · Uso de `git rebase` para un historial de commits limpio y organizado

Trabaja con ramas locales de práctica. Parte de un primer commit en `main` que contenga `guia.txt`.

## Ejercicio 1. Prepara dos historias

Crea `horarios` y confirma `verano.txt`. Vuelve a `main` y confirma `invierno.txt`. Localiza el punto en que se separaron.

<details><summary>Mostrar solución</summary>

`git merge-base main horarios` da el commit común. `git log --oneline --all --graph` permite ver las dos puntas.

</details>

---

## Ejercicio 2. Conserva una referencia

Antes de reorganizar `horarios`, guarda un nombre que siga apuntando a su punta actual.

<details><summary>Mostrar solución</summary>

`git branch antes horarios` crea la referencia. `git rev-parse horarios antes` devuelve dos identificadores iguales.

</details>

---

## Ejercicio 3. Reaplica el horario

Desde `horarios` incorpora la nueva base de `main` mediante un rebase.

<details><summary>Mostrar solución</summary>

Ejecuta `git switch horarios` y `git rebase main`. Ahora `git log --oneline main..horarios` muestra el cambio de verano sobre el de invierno.

</details>

---

## Ejercicio 4. Compara los identificadores

Averigua si el commit de verano conserva su identificador y si conserva el contenido de su archivo.

<details><summary>Mostrar solución</summary>

`git rev-parse antes horarios` muestra dos identificadores distintos. `git diff antes horarios -- verano.txt` queda vacío.

</details>

---

## Ejercicio 5. Comprueba el ancestro

Verifica que la punta actual de `main` forma parte de la nueva historia de `horarios`.

<details><summary>Mostrar solución</summary>

`git merge-base main horarios` debe coincidir con `git rev-parse main`.

</details>

---

## Ejercicio 6. Integra la rama reorganizada

Lleva `main` a la punta de `horarios` sin crear un commit de fusión.

<details><summary>Mostrar solución</summary>

Usa `git switch main` y `git merge --ff-only horarios`. `git log --oneline -3` muestra una historia lineal.

</details>

---

## Ejercicio 7. Cambia el mensaje de un borrador

En una rama local nueva crea dos commits. Corrige el mensaje del primero con rebase interactivo.

<details><summary>Mostrar solución</summary>

Lanza `git rebase -i HEAD~2`, marca el primer commit con `reword` y guarda el mensaje corregido. Verifica los dos con `git log -2`.

</details>

---

## Ejercicio 8. Reúne una rectificación

En esa rama combina los dos commits en uno conservando el mensaje del primero.

<details><summary>Mostrar solución</summary>

En `git rebase -i HEAD~2` deja `pick` para el primero y usa `fixup` para el segundo. El resultado contiene el cambio conjunto.

</details>

---

## Ejercicio 9. Cancela un ensayo con conflicto

En dos ramas de práctica modifica la misma línea de `guia.txt` de forma diferente y confirma ambas. Inicia un rebase y recupera la punta inicial.

<details><summary>Mostrar solución</summary>

Anota `git rev-parse HEAD` antes de `git rebase otra-rama`, sustituyendo el nombre por la rama real. Ante el conflicto, `git rebase --abort` recupera aquel identificador.

</details>

---

## Ejercicio 10. Termina la resolución

Repite el rebase anterior y conserva las dos aportaciones de texto.

<details><summary>Mostrar solución</summary>

Edita la línea en conflicto, quita los marcadores y ejecuta `git add guia.txt` y `git rebase --continue`. Comprueba el contenido y `git status`.

</details>

---

[Volver al tema](../Temas/Git-07-Rebase.md)
