# Ejercicios · Qué es el `README.md` y cómo trabajar con Markdown

Documenta un proyecto ficticio llamado «Turnos de sala». Tiene un archivo `turnos.csv` y un programa `consulta.py` que imprime los turnos al ejecutar `python consulta.py`.

## Ejercicio 1. Presenta el proyecto

Escribe un encabezado principal y una frase para alguien que visita el repositorio por primera vez.

<details><summary>Mostrar solución</summary>

`# Turnos de sala` seguido de «Consulta qué grupo tiene reservada cada sala a partir de turnos.csv».

</details>

---

## Ejercicio 2. Declara el requisito

El programa funciona con Python 3 y usa su biblioteca estándar. Indica qué debe comprobar quien quiera ejecutarlo.

<details><summary>Mostrar solución</summary>

«Necesitas Python 3. Comprueba la instalación con `python --version`». Quien lea la salida debe ver una versión 3.

</details>

---

## Ejercicio 3. Documenta el arranque

Escribe las instrucciones de uso comenzando desde una copia local ya descargada.

<details><summary>Mostrar solución</summary>

Indica que se abra la terminal en la carpeta que contiene `consulta.py` y se ejecute `python consulta.py`. Coloca la orden en un bloque de código.

</details>

---

## Ejercicio 4. Muestra una salida reconocible

Añade un ejemplo que permita distinguir una ejecución satisfactoria de una pantalla vacía.

<details><summary>Mostrar solución</summary>

Una línea de ejemplo podría ser `Sala 2 | miércoles | coro`. Identifícala como salida para que el lector no la copie como orden.

</details>

---

## Ejercicio 5. Enlaza los datos

Añade un enlace que abra `turnos.csv` desde la portada y que funcione en otra copia del repositorio.

<details><summary>Mostrar solución</summary>

Usa `[Consultar los turnos](./turnos.csv)` en el README de la raíz. La ruta relativa se mantiene al clonar.

</details>

---

## Ejercicio 6. Enumera los campos

Escribe una tabla Markdown con las columnas «Campo» y «Ejemplo» para documentar `sala` y `grupo`.

<details><summary>Mostrar solución</summary>

La primera fila es `| Campo | Ejemplo |`, la segunda `| --- | --- |`. Añade `| sala | Sala 2 |` y `| grupo | Coro |` y revisa la vista previa.

</details>

---

## Ejercicio 7. Explica un fallo habitual

El programa no encuentra `turnos.csv` cuando se lanza desde otra carpeta. Redacta una ayuda comprobable.

<details><summary>Mostrar solución</summary>

«Abre la terminal en la carpeta de `consulta.py`. Comprueba que ves `turnos.csv` junto al programa y repite `python consulta.py`».

</details>

---

## Ejercicio 8. Describe un cambio de datos

Explica cómo añadir un nuevo turno a partir de una fila existente.

<details><summary>Mostrar solución</summary>

Indica que se copie una fila, se cambien sala, día y grupo, se mantenga el separador del archivo y se ejecute la consulta para ver el nuevo turno.

</details>

---

## Ejercicio 9. Repara una ruta cambiada

El proyecto mueve la tabla a `datos/turnos.csv`. Identifica dos partes de la guía que tendrás que revisar.

<details><summary>Mostrar solución</summary>

Actualiza el destino del enlace y el texto que explica dónde encontrar el archivo. Abre el enlace y reproduce las instrucciones desde la raíz.

</details>

---

## Ejercicio 10. Prueba la guía como lector

Revisa el README tras una copia limpia. Especifica tres resultados observables para dar la práctica por terminada.

<details><summary>Mostrar solución</summary>

El vínculo abre la tabla, la orden documentada muestra al menos un turno y la ayuda por archivo ausente permite corregir la carpeta de ejecución.

</details>

---

[Volver al tema](../Temas/Git-11-Readme.md)
