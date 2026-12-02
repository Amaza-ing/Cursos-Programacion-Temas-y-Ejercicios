# Ejercicios · Introducción a Git y GitHub

Trabaja en una carpeta nueva llamada `huerto`. Los ejercicios se siguen en orden y solo requieren Git y un editor.

## Ejercicio 1. Comprueba la instalación

Averigua qué versión de Git responde en tu terminal.

<details><summary>Mostrar solución</summary>

Ejecuta `git --version`. La salida comienza por `git version` y continúa con el número instalado.

</details>

---

## Ejercicio 2. Inicia el cuaderno

Desde `huerto`, prepara un repositorio cuya rama inicial se llame `main`.

<details><summary>Mostrar solución</summary>

Usa `git init -b main` y comprueba el nombre con `git branch --show-current`.

</details>

---

## Ejercicio 3. Sitúa la raíz

Crea y abre una subcarpeta llamada `fichas`. Averigua dónde comienza el repositorio.

<details><summary>Mostrar solución</summary>

Desde `fichas`, `git rev-parse --show-toplevel` devuelve la ruta de `huerto`. Vuelve a la raíz con `cd ..`.

</details>

---

## Ejercicio 4. Firma las prácticas

Configura el nombre «Luz Soto» y el correo de prueba `luz@example.org` solo para este cuaderno.

<details><summary>Mostrar solución</summary>

Ejecuta `git config --local user.name "Luz Soto"` y `git config --local user.email luz@example.org`. Consulta ambos valores con `git config --local --list`.

</details>

---

## Ejercicio 5. Detecta un archivo nuevo

Escribe «Sembrar rúcula» en `abril.txt` y averigua qué indica Git antes de guardarlo en el historial.

<details><summary>Mostrar solución</summary>

Guarda el archivo y ejecuta `git status --short`. La línea `?? abril.txt` indica que aún está sin seguimiento.

</details>

---

## Ejercicio 6. Elige el contenido

Prepara solo `abril.txt` y compara el estado con el anterior.

<details><summary>Mostrar solución</summary>

Usa `git add abril.txt` y `git status --short`. Ahora la letra `A` está en la primera columna.

</details>

---

## Ejercicio 7. Guarda el primer cambio

Registra la primera siembra con un mensaje que permita reconocerla en el historial.

<details><summary>Mostrar solución</summary>

Ejecuta `git commit -m "Anota la siembra de abril"`. `git log -1 --oneline` debe mostrar ese mensaje.

</details>

---

## Ejercicio 8. Consulta quién hizo la anotación

Recupera el nombre y el correo que quedaron en el primer commit.

<details><summary>Mostrar solución</summary>

Ejecuta `git log -1 --format="%an <%ae>"`. Verás `Luz Soto <luz@example.org>` aunque después cambies la configuración.

</details>

---

## Ejercicio 9. Excluye una nota personal

Crea `borrador.local` y consigue que deje de figurar entre los archivos sin seguimiento.

<details><summary>Mostrar solución</summary>

Escribe `/borrador.local` en `.gitignore`. `git check-ignore -v borrador.local` identifica la regla. El propio `.gitignore` sí puede guardarse con Git.

</details>

---

## Ejercicio 10. Distingue Git y el alojamiento

Sin crear una cuenta, comprueba si el commit del cuaderno existe y si hay algún remoto configurado.

<details><summary>Mostrar solución</summary>

`git log -1` muestra el commit local. `git remote -v` no imprime direcciones en este repositorio recién creado.

</details>

---

[Volver al tema](../Temas/Git-01-Introducci%C3%B3n.md)
