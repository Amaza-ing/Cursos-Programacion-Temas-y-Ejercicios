# Ejercicios · Uso de `git cherry-pick` para seleccionar commits específicos

En un repositorio local con un primer commit en `main`, crea la rama `taller`. Confirma ahí, por separado, tres archivos nuevos, `indice.txt`, `erratas.txt` y `anexo.txt`, en ese orden.

## Ejercicio 1. Identifica la corrección

Busca el commit que añadió las erratas sin tener que recordar su mensaje.

<details><summary>Mostrar solución</summary>

`git log -1 --oneline taller -- erratas.txt` devuelve el identificador de esa incorporación.

</details>

---

## Ejercicio 2. Inspecciona la selección

Comprueba qué rutas toca ese commit antes de llevarlo a otra rama.

<details><summary>Mostrar solución</summary>

`git show --stat taller~1` muestra `erratas.txt`. `git show taller~1 -- erratas.txt` enseña sus líneas.

</details>

---

## Ejercicio 3. Lleva solo las erratas

En `main` incorpora la corrección sin llevar el índice ni el anexo.

<details><summary>Mostrar solución</summary>

`git switch main` y `git cherry-pick taller~1` aplican el cambio. `git ls-files` incluye `erratas.txt`.

</details>

---

## Ejercicio 4. Comprueba la independencia

Averigua si el commit original está ahora entre los antepasados de `main`.

<details><summary>Mostrar solución</summary>

`git branch --contains taller~1` incluye `taller`. El commit copiado sobre `main` tiene otro padre. Comprueba su archivo con `git show HEAD:erratas.txt`.

</details>

---

## Ejercicio 5. Conserva la procedencia

Desde el primer commit crea `soporte` y copia las erratas dejando en el mensaje el identificador original.

<details><summary>Mostrar solución</summary>

`git switch -c soporte taller~3` y `git cherry-pick -x taller~1`. `git log -1 --format=%B` enseña la referencia de procedencia.

</details>

---

## Ejercicio 6. Prepara sin confirmar

Lleva el anexo a `soporte` y revisa el parche antes de crear el commit.

<details><summary>Mostrar solución</summary>

`git cherry-pick --no-commit taller` deja el cambio preparado. `git diff --cached -- anexo.txt` permite leerlo. Confírmalo cuando termines.

</details>

---

## Ejercicio 7. Respeta el orden de un intervalo

Crea otra rama desde la base original y aplica en orden los dos primeros cambios de `taller`.

<details><summary>Mostrar solución</summary>

Usa `git switch -c parcial taller~3` y `git cherry-pick taller~2 taller~1`. `git log -2 --reverse --oneline` muestra primero el índice.

</details>

---

## Ejercicio 8. Detecta una repetición

Antes de copiar las erratas otra vez en `parcial`, averigua qué parches de `taller` tienen un equivalente allí.

<details><summary>Mostrar solución</summary>

`git cherry parcial taller` marca con `+` los cambios pendientes. Los commits compartidos pueden quedar fuera de la lista y los parches equivalentes con otro identificador aparecen con `-`. Solo el anexo debe llevar `+`.

</details>

---

## Ejercicio 9. Resuelve una colisión

En dos ramas salidas de `parcial` cambia la misma línea de `indice.txt` de manera distinta. Copia el commit de una a la otra y concilia los nombres.

<details><summary>Mostrar solución</summary>

Al detenerse `git cherry-pick`, edita la línea, prepara `indice.txt` y ejecuta `git cherry-pick --continue`. `git status` confirma que terminó.

</details>

---

## Ejercicio 10. Elige cuánto incorporar

El equipo de mantenimiento necesita una corrección ya confirmada en desarrollo, pero las dos mejoras posteriores aún están en pruebas. ¿Qué llevarías?

<details><summary>Mostrar solución</summary>

Identifica e inspecciona el commit de la corrección y aplícalo sobre mantenimiento con `git cherry-pick -x` seguido de su identificador. Ejecuta las pruebas de esa rama.

</details>

---

[Volver al tema](../Temas/Git-08-Cherry-Pick.md)
