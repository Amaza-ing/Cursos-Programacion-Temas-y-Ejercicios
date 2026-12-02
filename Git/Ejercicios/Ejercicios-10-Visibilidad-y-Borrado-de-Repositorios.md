# Ejercicios · Repositorios públicos vs privados y cómo borrar ramas y repositorios

Resuelve los casos con un repositorio local de ensayo. Para la visibilidad en GitHub basta con razonar sobre los permisos descritos.

## Ejercicio 1. Elige la visibilidad

Un borrador de horarios debe estar disponible solo para tres revisores. ¿Qué visibilidad y acceso elegirías?

<details><summary>Mostrar solución</summary>

Un repositorio privado con acceso explícito para esos tres revisores. Comprueba qué cuentas tienen acceso antes de añadir material.

</details>

---

## Ejercicio 2. Distingue lectura y escritura

Una guía pública necesita lectores anónimos y solo dos editores. ¿Qué permiso necesita el lector?

<details><summary>Mostrar solución</summary>

Puede leer o clonar la guía pública sin recibir permiso de escritura. Concede escritura únicamente a los dos editores.

</details>

---

## Ejercicio 3. Interpreta una copia existente

Una persona clonó una guía pública ayer. Hoy pasa a privada. ¿Qué sucede con aquella copia local?

<details><summary>Mostrar solución</summary>

Los archivos e historial que ya descargó siguen en su equipo. El servidor controla los siguientes accesos al remoto.

</details>

---

## Ejercicio 4. Localiza la rama activa

Antes de retirar una rama temporal, comprueba dónde estás y qué otras ramas existen.

<details><summary>Mostrar solución</summary>

`git branch --show-current` muestra la activa y `git branch` enumera las ramas locales con un asterisco junto a ella.

</details>

---

## Ejercicio 5. Retira una rama integrada

Desde `main`, crea `ensayo` sobre el mismo commit y elimina solo esa referencia.

<details><summary>Mostrar solución</summary>

`git branch ensayo` seguido de `git branch -d ensayo` retira la rama ya integrada. `git log -1 main` conserva el commit.

</details>

---

## Ejercicio 6. Reconoce trabajo exclusivo

Crea `pendiente`, confirma allí una ficha y vuelve a `main`. Averigua por qué Git se opone al borrado con `-d`.

<details><summary>Mostrar solución</summary>

`git log main..pendiente --oneline` muestra el commit exclusivo. Conserva la rama mientras se decide si incorporar la ficha.

</details>

---

## Ejercicio 7. Distingue las dos ubicaciones

Hay una rama local `carteles` y una rama remota del mismo nombre. ¿Cuál retira `git branch -d carteles`?

<details><summary>Mostrar solución</summary>

Retira la referencia local si está integrada. `git ls-remote --heads origin carteles` permite consultar por separado la referencia del servidor.

</details>

---

## Ejercicio 8. Ensaya una retirada remota

En un remoto de práctica crea y publica una rama integrada llamada `ensayo`. Retírala del remoto y comprueba el resultado.

<details><summary>Mostrar solución</summary>

Desde `main`, `git branch ensayo`, `git push origin ensayo` y `git push origin --delete ensayo`. `git ls-remote --heads origin ensayo` termina sin mostrar referencias.

</details>

---

## Ejercicio 9. Prepara una copia de las referencias

Antes de retirar un repositorio de demostración, copia sus referencias a otra carpeta y comprueba que están allí.

<details><summary>Mostrar solución</summary>

`git clone --mirror ruta-del-repositorio respaldo.git` crea una copia de sus referencias Git. `git -C respaldo.git show-ref` permite revisarlas. Incidencias y permisos del alojamiento se exportan aparte si hacen falta.

</details>

---

## Ejercicio 10. Decide entre archivar y retirar

Un curso terminado debe seguir disponible para consulta, con su historial e incidencias. ¿Qué harías en GitHub?

<details><summary>Mostrar solución</summary>

Archivaría el repositorio para conservar la consulta en modo de solo lectura. Comprueba su visibilidad y abre un enlace a una incidencia para verificar el acceso esperado.

</details>

---

[Volver al tema](../Temas/Git-10-Visibilidad-y-Borrado-de-Repositorios.md)
