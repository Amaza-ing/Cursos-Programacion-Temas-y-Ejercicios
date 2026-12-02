# Ejercicios · Repositorios remotos, `git push`, `git pull` y colaboración en GitHub

Crea una carpeta vacía para simular una colaboración en tu propio equipo. Usarás un repositorio central y dos copias llamadas `mesa-a` y `mesa-b`. Configura tu identidad de Git si es necesario.

## Ejercicio 1. Prepara el almacén central

Dentro de esa carpeta crea un repositorio sin árbol de trabajo con `main` como rama inicial.

<details><summary>Mostrar solución</summary>

Ejecuta `git init --bare -b main central.git`. `git -C central.git rev-parse --is-bare-repository` devuelve `true`.

</details>

---

## Ejercicio 2. Obtén la primera copia

Clona el central vacío en `mesa-a` y consulta la dirección que guardó Git.

<details><summary>Mostrar solución</summary>

`git clone central.git mesa-a` crea la copia. `git -C mesa-a remote get-url origin` apunta a `central.git`.

</details>

---

## Ejercicio 3. Publica el primer turno

En `mesa-a` guarda una línea en `turnos.txt`, confírmala y envía la rama indicando su seguimiento.

<details><summary>Mostrar solución</summary>

Desde `mesa-a` usa `git add turnos.txt`, `git commit -m "Abre el cuadrante"` y `git push -u origin main`. `git branch -vv` muestra `origin/main`.

</details>

---

## Ejercicio 4. Incorpora a otra mesa

Desde la carpeta superior clona el central en `mesa-b`. Comprueba qué texto recibe.

<details><summary>Mostrar solución</summary>

Ejecuta `git clone central.git mesa-b`. `git -C mesa-b show HEAD:turnos.txt` devuelve el primer turno.

</details>

---

## Ejercicio 5. Descubre una actualización

En `mesa-a` confirma un segundo turno y haz `push`. Descubre el cambio desde `mesa-b` sin modificar todavía su fichero.

<details><summary>Mostrar solución</summary>

En `mesa-b` ejecuta `git fetch origin` y `git log --oneline HEAD..origin/main`. Se ve el commit nuevo y el archivo de trabajo sigue como antes.

</details>

---

## Ejercicio 6. Actualiza sin crear una fusión

Lleva `mesa-b` hasta el commit que acabas de descargar.

<details><summary>Mostrar solución</summary>

`git merge --ff-only origin/main` avanza la rama local. `git diff HEAD origin/main` queda vacío.

</details>

---

## Ejercicio 7. Publica una rama aparte

En `mesa-b` crea `festivo`, confirma `festivo.txt` y comparte solo esa rama.

<details><summary>Mostrar solución</summary>

Usa `git switch -c festivo`, prepara y confirma el archivo y ejecuta `git push -u origin festivo`. `main` conserva su punta.

</details>

---

## Ejercicio 8. Consulta las referencias remotas

Desde `mesa-a` comprueba qué ramas ofrece el central antes de crear otra rama local.

<details><summary>Mostrar solución</summary>

`git ls-remote --heads origin` muestra `refs/heads/main` y `refs/heads/festivo`.

</details>

---

## Ejercicio 9. Sigue el festivo desde la primera mesa

Crea en `mesa-a` una rama local que siga la aportación de `mesa-b`.

<details><summary>Mostrar solución</summary>

Haz `git fetch origin` y `git switch --track origin/festivo`. `git branch -vv` muestra la relación de seguimiento.

</details>

---

## Ejercicio 10. Cambia el nombre del remoto

En `mesa-a` renombra `origin` a `equipo` y verifica que todavía puedes consultar el central.

<details><summary>Mostrar solución</summary>

`git remote rename origin equipo` actualiza el nombre local. `git ls-remote --heads equipo` sigue mostrando las mismas ramas.

</details>

---

[Volver al tema](../Temas/Git-04-Repositorios-Remotos.md)
