# Ejercicios · Estructura básica de un documento HTML

Prepara un documento titulado «Guía del mercado» y ábrelo junto al editor para ver cada cambio.

## Ejercicio 1. Declara el modo de documento

Escribe la primera línea que indica al navegador que debe procesar la guía en modo estándar.

<details><summary>Mostrar solución</summary>

Empieza con `<!doctype html>`. En la consola del navegador, `document.compatMode` debe devolver `CSS1Compat`.

</details>

---

## Ejercicio 2. Identifica la lengua

Indica que el contenido principal está en español y comprueba el atributo en la raíz del documento.

<details><summary>Mostrar solución</summary>

Abre el documento con `<html lang="es">`. En el inspector, el elemento raíz tendrá `lang="es"`.

</details>

---

## Ejercicio 3. Separa los dos bloques

Distribuye una configuración de caracteres y un mensaje de bienvenida entre `head` y `body`.

<details><summary>Mostrar solución</summary>

En `head` escribe `<meta charset="utf-8">` y en `body`, `<p>Bienvenida al mercado.</p>`.

</details>

---

## Ejercicio 4. Conserva una eñe

Muestra «Castañas a 3 €» y prepara la codificación para que los dos símbolos se lean correctamente.

<details><summary>Mostrar solución</summary>

Guarda el archivo en UTF-8 y declara `<meta charset="utf-8">` al principio de `head`. Recarga y comprueba «ñ» y «€».

</details>

---

## Ejercicio 5. Da nombre a dos pestañas

Crea `puestos.html` y `horarios.html` de modo que se distingan al abrirlas juntas.

<details><summary>Mostrar solución</summary>

Usa `<title>Puestos del mercado</title>` en una y `<title>Horarios del mercado</title>` en la otra, ambas dentro de `head`.

</details>

---

## Ejercicio 6. Prepara la ventana móvil

Indica que el ancho de referencia de la página debe coincidir con el del dispositivo.

<details><summary>Mostrar solución</summary>

Incluye `<meta name="viewport" content="width=device-width, initial-scale=1">` en la cabecera. Prueba la página en el modo móvil del navegador.

</details>

---

## Ejercicio 7. Ordena un documento mezclado

Sitúa `h1`, `title`, `p` y `meta charset` donde correspondan.

<details><summary>Mostrar solución</summary>

`head` contiene `meta charset` y `title`. En `body` coloca primero `h1` y después `p`. El título de pestaña y el encabezado pueden ser distintos.

</details>

---

## Ejercicio 8. Añade una descripción

Describe en una frase la página de horarios y comprueba dónde se almacena esa frase.

<details><summary>Mostrar solución</summary>

En `head` escribe `<meta name="description" content="Horarios de apertura por día del mercado.">`. Puedes leerla en el inspector.

</details>

---

## Ejercicio 9. Detecta un cuerpo duplicado

Un documento contiene dos bloques `body`. Reorganízalo conservando los dos mensajes.

<details><summary>Mostrar solución</summary>

Deja un solo `<body>`, introduce ambos mensajes como párrafos en su interior y ciérralo antes de `</html>`.

</details>

---

## Ejercicio 10. Lee el documento completo

Prepara una página válida con título de pestaña «Mapa», un encabezado «Entrada norte» y un párrafo «Planta baja».

<details><summary>Mostrar solución</summary>

```html
<!doctype html>
<html lang="es">
  <head><meta charset="utf-8"><title>Mapa</title></head>
  <body><h1>Entrada norte</h1><p>Planta baja</p></body>
</html>
```

</details>

---

[Volver al tema](../Temas/HTML-02-Estructura.md)
