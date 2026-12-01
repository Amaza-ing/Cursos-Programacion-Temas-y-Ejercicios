# Ejercicios · Webpack y ts-loader

Parte del proyecto `taller-webpack` del tema. Cada práctica utiliza la configuración inicial salvo que indique otra cosa. Comprueba los cambios de salida con `npm run build`.

## Ejercicio 1. Conecta una regla al panel

Crea `src/linea.ts` con una función numérica que devuelva `"Fuera de servicio"` para la línea 0 y `"Línea 4"` para la 4. Desde el punto de entrada, usa esa función para mostrar juntas las dos líneas del array `[4, 0]`.

<details><summary>Mostrar solución</summary>

Guarda la regla en `src/linea.ts`.

```ts
export function linea(numero: number): string {
  return numero === 0 ? "Fuera de servicio" : "Línea " + numero;
}
```

En `src/main.ts` convierte cada número a un rótulo y reúne los resultados en el panel.

```ts
import { linea } from "./linea";

const servicios = [4, 0];
const rotulos = servicios.map(linea);
const panel = document.querySelector("#panel");
if (panel) panel.textContent = rotulos.join(" · ");
```

Al compilar y abrir la página debes ver `Línea 4 · Fuera de servicio`.

</details>

---

## Ejercicio 2. Renombra el bundle

Haz que Webpack escriba `panel.js` en `public/dist` y que el navegador lo cargue. ¿Qué dos referencias cambian?

<details><summary>Mostrar solución</summary>

En `webpack.config.js`, cambia `output.filename` a `"panel.js"`. En `public/index.html`, usa `<script defer src="./dist/panel.js"></script>`. Ejecuta `npm run build` y comprueba en la pestaña **Red** que la página pide `panel.js`.

</details>

---

## Ejercicio 3. Diagnostica el tipo que llega al módulo

Cambia el array del primer ejercicio a `["4", 0]`. Ejecuta la compilación, localiza la llamada que ya no admite todos los elementos y consigue que el panel vuelva a mostrar ambos rótulos.

<details><summary>Mostrar solución</summary>

El array admite ahora cadenas y números. `map(linea)` no puede garantizar que la función vaya a recibir siempre el `number` que pide. Devuelve el array a `[4, 0]` y ejecuta `npm run build`. La página debe mostrar `Línea 4 · Fuera de servicio`.

</details>

---

## Ejercicio 4. Cambia el punto de entrada

Mueve `src/main.ts` a `src/panel.ts` sin cambiar su contenido. Ajusta la configuración para que siga generando `public/dist/app.js` y comprueba la página.

<details><summary>Mostrar solución</summary>

En `webpack.config.js`, cambia `entry` a `"./src/panel.ts"`. La función importada sigue en la misma carpeta. El HTML conserva su ruta a `./dist/app.js` porque el nombre de salida viene de `output.filename`.

</details>

---

## Ejercicio 5. Agrupa módulos en una subcarpeta

En la práctica 1, mueve `linea.ts` a `src/transporte/linea.ts`. Corrige el import que usa el punto de entrada. ¿Cuántos scripts de la aplicación debe solicitar el HTML?

<details><summary>Mostrar solución</summary>

Escribe `import { linea } from "./transporte/linea";`. Compila y recarga. Seguirás viendo una sola petición al bundle de la aplicación. Webpack resuelve la nueva ruta durante la construcción.

</details>

---

## Ejercicio 6. Empaqueta una cadena de dependencias

Una etiqueta para la biblioteca debe decir `"Cierre en 90 minutos"`. Crea un módulo que convierta horas a minutos y otro que lo utilice para formar la frase. Desde `main.ts` importa únicamente la función de la etiqueta.

<details><summary>Mostrar solución</summary>

En `src/tiempo.ts` escribe `export function minutos(h: number) { return h * 60; }`. Crea la etiqueta en `src/horario.ts`.

```ts
import { minutos } from "./tiempo";
export function cierre(horas: number): string { return "Cierre en " + minutos(horas) + " minutos"; }
```


**`src/main.ts`**

```ts
import { cierre } from "./horario";
console.log(cierre(1.5)); // Cierre en 90 minutos
```

Construye, abre la página y mira la consola. Webpack alcanza `tiempo.ts` a través de `horario.ts`.

</details>

---

## Ejercicio 7. Entrega también una hoja de estilos

Añade `public/panel.css` con una regla que subraye el encabezado. Enlázala desde el HTML manteniendo la configuración de Webpack del tema. Comprueba qué petición carga el estilo.

<details><summary>Mostrar solución</summary>

En `panel.css` escribe `h1 { text-decoration: underline; }` e incluye `<link rel="stylesheet" href="./panel.css">` en el `head`. El navegador pide `panel.css` al lado de `index.html` y carga el JavaScript desde `dist/app.js`.

</details>

---

## Ejercicio 8. Distingue la regla del cargador y las extensiones

Con la práctica 1, deja `".ts"` en `resolve.extensions` pero comenta temporalmente la regla de `ts-loader`. Intenta construir y explica por qué encontrar un archivo no basta para usar sus anotaciones.

<details><summary>Mostrar solución</summary>

Webpack localiza `linea.ts` pero carece de la transformación configurada para leer su sintaxis TypeScript. Restaura la regla `{ test: /\.ts$/, use: "ts-loader", exclude: /node_modules/ }` y reconstruye. El error concreto puede señalar la primera anotación que encuentre.

</details>

---

## Ejercicio 9. Comprueba qué llega al navegador

Añade `src/diagnostico.ts` con `console.log("Módulo conectado")`. Construye y abre la consola. Después añade `import "./diagnostico";` a `main.ts`, vuelve a construir y compara las salidas.

<details><summary>Mostrar solución</summary>

El mensaje aparece cuando importas el archivo desde el punto de entrada. El import sin llaves ejecuta el módulo por su efecto al cargar. `include` en `tsconfig.json` puede hacer que TypeScript compruebe un archivo que todavía no forma parte del bundle.

</details>

---

## Ejercicio 10. Reproduce la construcción en otra carpeta

Un compañero tiene `src`, `public/index.html`, `package.json`, `package-lock.json` y los dos archivos de configuración. Indica cómo podría generar el bundle partiendo de esos archivos y verificarlo sin usar tu carpeta `node_modules`.

<details><summary>Mostrar solución</summary>

Desde la raíz de la copia puede ejecutar `npm ci` para instalar las versiones del archivo de bloqueo y `npm run build` para construir. Debe aparecer `public/dist/app.js`. Al abrir el HTML verá el resultado del `main.ts` que le has pasado. Si la página usa `panel.css`, debe copiar también esa hoja.

</details>

---

[Volver al tema](../Temas/TypeScript-14-Webpack.md)
