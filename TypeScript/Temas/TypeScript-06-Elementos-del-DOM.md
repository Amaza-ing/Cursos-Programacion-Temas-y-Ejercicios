# Tema 6. Elementos del DOM

Hasta aquí has visto los resultados en la consola. Ahora vamos a escribir un saludo en una página. Al abrir un archivo HTML, el navegador construye un árbol de objetos que representa sus etiquetas. Ese árbol es el **DOM**. Podemos pedirle un objeto, leer su contenido o cambiar lo que ve la persona que está delante de la pantalla.

[![Elementos del DOM](https://img.youtube.com/vi/mhNbCWJHjmc/0.jpg)](https://www.youtube.com/watch?v=mhNbCWJHjmc&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/06-dom-elements)

## Preparar el HTML y encontrar el campo

Guarda esta página como `public/index.html` en el proyecto del tema 2. El atributo `id` da a cada elemento un nombre que puedes buscar en esa página. El campo contendrá el alias `Luna`. Deja el párrafo vacío para que el programa pueda escribir allí el saludo cuando se abra la página.

```html
<!doctype html>
<html lang="es">
  <head>
    <meta charset="utf-8">
    <title>Tarjeta de lector</title>
    <script defer src="./main.js"></script>
  </head>
  <body>
    <label>Alias <input id="alias" value="Luna"></label>
    <p id="saludo"></p>
  </body>
</html>
```

En `src/main.ts` vamos a buscar dos elementos con `querySelector`, el campo `alias` y el párrafo `saludo`. Si el primero es un campo de entrada y existe el párrafo, el programa leerá el alias y escribirá el saludo en la página. Guarda este bloque, ejecuta `npx tsc` desde la raíz y abre `public/index.html` en el navegador.

```ts
const campo = document.querySelector("#alias");
const saludo = document.querySelector("#saludo");

if (campo instanceof HTMLInputElement && saludo) {
  saludo.textContent = "Hola, " + campo.value;
}
```

El HTML carga `./main.js` desde su misma carpeta. El atributo `defer` permite que el navegador termine de leer la página antes de ejecutar el script. En ese momento, `document` representa la página abierta. `querySelector("#alias")` pide el elemento cuyo identificador es `alias`. El signo `#` forma parte del selector, mientras que en el HTML el identificador se escribe sin él. `campo.value` lee el valor actual del campo y `saludo.textContent` coloca texto dentro del párrafo. Deberías ver **Hola, Luna**.

## Qué comprueba la condición

TypeScript comprueba el `.ts` por separado, sin inspeccionar el HTML que vas a servir. Para `"#alias"` sabe que puede encontrar un `Element` o recibir `null`. Una etiqueta cualquiera puede tener ese identificador, pero solo algunos elementos tienen `value`. `campo instanceof HTMLInputElement` resuelve esas dos dudas en el navegador. `&& saludo` comprueba que existe el destino antes de escribir en él.

Cambia `id="alias"` por `id="apodo"` en el HTML y recarga. Seguirás viendo la caja, aunque el párrafo quedará vacío. Abre **Inspeccionar → Consola** y ejecuta `document.querySelector("#alias")`. El resultado `null` te da una pista concreta sobre el selector que debes revisar. Recupera el identificador original para continuar.

## Elegir entre una coincidencia y varias

Al buscar una etiqueta conocida, como en `document.querySelector("input")`, TypeScript sí puede deducir `HTMLInputElement | null`. También puedes escribir `querySelector<HTMLInputElement>("#alias")` si sabes qué HTML habrá. Esa anotación es una expectativa del código. La comprobación `instanceof` del ejemplo también detectaría que alguien sustituyó el campo por un `div`.

Para consultar todos los campos de la página de una vez, añade este bucle a `src/main.ts`. `querySelectorAll("input")` reunirá las entradas y el bucle escribirá el valor de cada una en la consola del navegador. Vuelve a compilar y recarga la página para probarlo.

```ts
for (const entrada of document.querySelectorAll("input")) {
  console.log(entrada.value);
}
```

Con `for...of`, el nombre `entrada` se refiere a un campo distinto en cada vuelta. Si añades un segundo campo con otro `value`, verás dos líneas en la consola al recargar. Si quitas los dos, el bucle dará cero vueltas. En este tema el saludo se calcula al cargar. Para actualizarlo en el momento en que alguien escribe, necesitarás el evento `input` del tema 16.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-06-Elementos-del-DOM.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-06-Elementos-del-DOM)
