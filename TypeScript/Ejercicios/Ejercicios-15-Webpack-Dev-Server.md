# Ejercicios · Servidor de desarrollo de Webpack

Deja que `npm run dev` termine su primera compilación antes de abrir la URL. Usa una segunda terminal para cualquier orden que quieras ejecutar mientras el servidor sigue activo.

## Ejercicio 1. Cambia de puerto

Ya hay otro proceso usando el puerto 8080. Configura el proyecto para abrirlo en el 8081 y comprueba que el panel carga allí.

<details><summary>Mostrar solución</summary>

En `devServer` escribe `port: 8081`. Reinicia `npm run dev` y abre `http://localhost:8081`. El puerto forma parte de la dirección del sitio. El navegador sigue pidiendo el bundle en `/dist/app.js`.

</details>

---

## Ejercicio 2. Sirve una segunda página

Crea `public/ayuda.html` con un título y una instrucción. Ábrela por su URL sin cambiar el punto de entrada de Webpack. Cambia la instrucción y comprueba que la página se actualiza.

<details><summary>Mostrar solución</summary>

Guarda por ejemplo `<h1>Ayuda</h1><p>Elige una línea.</p>` y añade `<script defer src="./dist/app.js"></script>` para cargar también el cliente de recarga del bundle de desarrollo. Visita `http://localhost:8080/ayuda.html`. Tras guardar la edición y recargarse la página, debe aparecer el texto nuevo.

</details>

---

## Ejercicio 3. Corrige la ruta de una página anidada

En `public/turnos/index.html` has copiado el script `./dist/app.js` de la página principal. La pestaña Red pide `/turnos/dist/app.js` y obtiene un 404. Corrige el HTML para que funcione en esa subcarpeta y comprueba qué ruta se solicita.

<details><summary>Mostrar solución</summary>

Usa `<script defer src="/dist/app.js"></script>`. La barra inicial cuenta la ruta desde la raíz del servidor. Al abrir `http://localhost:8080/turnos/` y recargar, en **Red** deberías ver una respuesta correcta para `/dist/app.js`.

</details>

---

## Ejercicio 4. Compila mientras decides cuándo recargar

Necesitas observar una página antes y después de un cambio en el código sin que se recargue sola. Mantén `hot: false` y cambia `liveReload` a `false`. ¿Qué ocurre al guardar un texto nuevo y qué ocurre al pulsar recargar?

<details><summary>Mostrar solución</summary>

Reinicia `npm run dev` para cargar la nueva configuración. Al guardar el código, Webpack sigue compilándolo. La página que tenías abierta mantiene el texto anterior hasta que la recargas manualmente. Devuelve `liveReload` a `true` y reinicia el proceso para las siguientes prácticas.

</details>

---

## Ejercicio 5. Localiza una hoja de estilos que no carga

El HTML pide `/estilos/panel.css`. La hoja está en `public/panel.css` y el navegador muestra 404. Propón dos arreglos posibles sin tocar el código TypeScript y prueba uno en **Red**.

<details><summary>Mostrar solución</summary>

Puedes cambiar el `href` a `/panel.css` o mover la hoja a `public/estilos/panel.css`. Pide la dirección corregida desde el navegador. Debe devolver la hoja que has escrito.

</details>

---

## Ejercicio 6. Recupera el servidor después de detenerlo

Deja el panel abierto, detén el proceso con Ctrl+C y recarga la pestaña. ¿Qué observas al abrirla de nuevo después de ejecutar otra vez `npm run dev`?

<details><summary>Mostrar solución</summary>

Tras detener el proceso, la pestaña que ya estaba pintada puede seguir visible. Una nueva petición falla porque nadie escucha en ese puerto. Cuando reinicias el servidor en el mismo puerto y recargas, el HTML y el bundle vuelven a llegar.

</details>

---

## Ejercicio 7. Reconoce un reinicio de la página

Añade un campo de texto vacío sin valor inicial al panel. Escribe una palabra y modifica el rótulo en `src/main.ts`. Comprueba la recarga y explica por qué ese campo no sirve como almacenamiento de lo escrito.

<details><summary>Mostrar solución</summary>

Añade `<input id="prueba" autocomplete="off">`. Con `hot: false` y `liveReload: true` se vuelve a crear el documento después de compilar. El valor tecleado solo estaba en el elemento anterior y la aplicación no lo ha guardado. Para comprobar que se ejecuta de nuevo el script también puedes añadir `console.log("Panel iniciado")` al punto de entrada.

</details>

---

## Ejercicio 8. Revisa una compilación fallida

En el rótulo original del tema 14, pasa `false` donde se espera el nombre de una parada. Sin detener el servidor, localiza el fallo y restablece una compilación correcta.

<details><summary>Mostrar solución</summary>

La terminal señala que `boolean` no puede pasarse a `string`. Corrige la llamada, por ejemplo a `rotulo("Centro")`, guarda y espera la siguiente compilación. Vuelve a ver la página cuando desaparezca el diagnóstico.

</details>

---

## Ejercicio 9. Añade un atajo para desarrollo

Quieres conservar `npm run dev` y añadir `npm run asistencia` para arrancar el mismo proyecto en el puerto 8083. Crea el segundo script y prueba su dirección.

<details><summary>Mostrar solución</summary>

```sh
npm pkg set "scripts.asistencia=webpack serve --mode development --port 8083"
npm run asistencia
```

La dirección será `http://localhost:8083`. La opción de la línea de comandos elige el puerto para esa ejecución.

</details>

---

## Ejercicio 10. Distingue lo que ve un visitante

La copia de producción dice `"Centro"`. Mientras el servidor está activo, cambias el texto a `"Puerto"`. ¿Cómo comprobarías por separado el contenido en memoria y el del bundle de disco?

<details><summary>Mostrar solución</summary>

Abre `http://localhost:8080` para ver la compilación en memoria. Desde otra terminal, sirve `public` con `npx --yes http-server@14 public -p 8081 -c-1` y abre el puerto 8081. Allí seguirá apareciendo `Centro` si ese era el último build. Ejecuta `npm run build` y recarga el puerto 8081 para ver `Puerto`.

</details>

---

[Volver al tema](../Temas/TypeScript-15-Webpack-Dev-Server.md)
