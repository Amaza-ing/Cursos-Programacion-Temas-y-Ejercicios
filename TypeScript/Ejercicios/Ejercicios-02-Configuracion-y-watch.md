# Ejercicios · Configuración del proyecto y modo watch

Usa `tsconfig.json` del tema y empieza desde la raíz de tu carpeta de prácticas. Cuando un ejercicio cambie una opción, restáurala antes del siguiente.

## Ejercicio 1. Localiza el resultado

Crea `src/avisos/hora.ts` con `console.log("Abierto")`. Compila el proyecto. ¿Qué archivo ejecutarías para leer el aviso?

<details><summary>Mostrar solución</summary>

```sh
npx tsc -p .
node public/avisos/hora.js
```

El compilador conserva la carpeta `avisos` dentro de `public`.

</details>

---

## Ejercicio 2. Incorpora un archivo con watch en marcha

Deja abierta la vigilancia en el proyecto del ejercicio 1. Crea, sin detenerla, otro archivo llamado `src/avisos/cierre.ts` que muestre `"Cierre a las seis"`. Comprueba que se puede ejecutar su salida desde otra terminal.

<details><summary>Mostrar solución</summary>

Ejecuta `npx tsc -w` en la primera terminal. Guarda `console.log("Cierre a las seis");` en el archivo nuevo. El patrón `include` abarca también ese archivo. Cuando finalice la compilación, `node public/avisos/cierre.js` muestra el mensaje.

</details>

---

## Ejercicio 3. Interpreta una salida anterior

Con el último ejemplo compilado, añade `const plazas: number = "tres";` al archivo fuente y guarda. ¿Por qué el JavaScript que ya existía sigue mostrando el aviso anterior?

<details><summary>Mostrar solución</summary>

`noEmitOnError` conserva el último archivo generado cuando hay errores. Sustituye `"tres"` por `3` y guarda. La terminal debe informar de cero errores y el compilador volverá a escribir la salida.

</details>

---

## Ejercicio 4. Comprueba sin escribir

Necesitas revisar todos los tipos del proyecto sin actualizar `public`. Escribe el comando desde la raíz.

<details><summary>Mostrar solución</summary>

```sh
npx tsc -p . --noEmit
```

Se respetan las opciones y los archivos seleccionados en `tsconfig.json`.

</details>

---

## Ejercicio 5. Reconstruye dos carpetas de destino

Crea `src/carteles/entrada.ts` y `src/tickets/total.ts`, con un mensaje diferente en cada uno. Predice las dos rutas de salida antes de compilar.

<details><summary>Mostrar solución</summary>

`npx tsc -p .` debe generar `public/carteles/entrada.js` y `public/tickets/total.js`. Con `node public/carteles/entrada.js` y `node public/tickets/total.js` puedes comprobar cuál imprime cada mensaje.

</details>

---

## Ejercicio 6. Cambia dónde se escribe el resultado

Haz una compilación que escriba en `entrega` en lugar de `public`. Comprueba dónde aparece `avisos/hora.js` del primer ejercicio y recupera después la configuración inicial.

<details><summary>Mostrar solución</summary>

En `compilerOptions` cambia `outDir` a `"./entrega"` y ejecuta `npx tsc`. La ruta nueva es `entrega/avisos/hora.js`, ya que `rootDir` sigue siendo `src`. Después devuelve `outDir` a `"./public"`.

</details>

---

## Ejercicio 7. Deja un borrador fuera

Guarda un `experimento.ts` directamente en la carpeta del proyecto, junto a `tsconfig.json`. Deja en él un mensaje de consola y compila con `npx tsc`. ¿Qué debes hacer para que ese archivo se compile con las opciones del tema?

<details><summary>Mostrar solución</summary>

El patrón `src/**/*.ts` solo selecciona archivos bajo `src`. Mueve el borrador a `src/experimento.ts` y repite `npx tsc`. Aparecerá `public/experimento.js`.

</details>

---

## Ejercicio 8. Comprueba qué archivos eligió el compilador

Tienes dudas sobre si el compilador ha incluido `src/carteles/entrada.ts` del ejercicio 5. Pídele la lista de archivos sin escribir JavaScript. Busca la ruta en la salida.

<details><summary>Mostrar solución</summary>

```sh
npx tsc -p . --listFilesOnly
```

La salida contiene archivos de biblioteca y los del proyecto. Busca el tramo final `carteles/entrada.ts` o `carteles\entrada.ts` según tu sistema.

</details>

---

## Ejercicio 9. Decide si debes recompilar

Con la vigilancia detenida, modifica en el editor dos mensajes de dos archivos distintos de `src`. Consigue que ambos se actualicen con una sola orden y luego ejecuta solo el segundo.

<details><summary>Mostrar solución</summary>

Guarda los dos cambios y ejecuta `npx tsc -p .` en la raíz. Si el segundo era `src/tickets/total.ts`, ejecuta `node public/tickets/total.js`. Compilar el proyecto y elegir un programa para ejecutar son pasos independientes.

</details>

---

## Ejercicio 10. Corrige una compilación fuera de sitio

Un compañero ejecutó `npx tsc src/carteles/entrada.ts` y apareció un `entrada.js` al lado del fuente. Explica la causa con TypeScript 5.9 y escribe la orden que genera la salida dentro de `public`.

<details><summary>Mostrar solución</summary>

En 5.9, indicar el archivo directamente omite las opciones de `tsconfig.json`. Ejecuta `npx tsc -p .` desde la raíz. El resultado que sirve la página está en `public/carteles/entrada.js`.

</details>

---

[Volver al tema](../Temas/TypeScript-02-Configuracion-y-watch.md)
