# Tema 15. Servidor de desarrollo de Webpack

Con el panel del tema 14, cada cambio de texto exigía volver a construir el archivo y recargar la página. **Webpack Dev Server** mantiene la compilación en marcha y sirve el resultado por HTTP. Verás el efecto de guardar un cambio sin tener que repetir esas dos acciones.

[![Servidor de desarrollo de Webpack](https://img.youtube.com/vi/P41AVnH-t1c/0.jpg)](https://www.youtube.com/watch?v=P41AVnH-t1c&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/15-webpack-dev-server)

## Poner en marcha el servidor

Abre una terminal en `taller-webpack`. Conserva `src/main.ts`, `public/index.html` y la configuración del tema anterior. La primera orden instalará el servidor de desarrollo. La segunda guardará en `package.json` una orden llamada `dev` con la que podrás arrancarlo una vez elegida la configuración.

```sh
npm install -D webpack-dev-server@5
npm pkg set "scripts.dev=webpack serve --mode development"
```

El servidor necesita saber en qué carpeta está la página y qué debe pasar cuando guardes un cambio. Le pediremos que sirva el HTML de `public` en el puerto `8080` y que recargue la página al recompilar.

Abre `webpack.config.js` y coloca esta propiedad dentro de `module.exports`, entre `entry` y `module`. La coma final la separa de la siguiente propiedad. `path` ya está importado al principio del archivo.

```js
devServer: {
  static: { directory: path.resolve(__dirname, "public") },
  port: 8080,
  hot: false,
  liveReload: true
},
```

Ejecuta `npm run dev`. Deja esa terminal abierta y visita `http://localhost:8080` en el navegador. `localhost` apunta a tu propio equipo. El número `8080` indica en qué puerto escucha este proceso. Si aún tienes en ese puerto el servidor del tema 12, detenlo con Ctrl+C en su terminal.

## Qué está sirviendo esa dirección

Al pedir `/`, el servidor busca `index.html` en el directorio `public` que configuraste en `static.directory`. El HTML pide a su vez `/dist/app.js`. El servidor de desarrollo ofrece ahí la compilación que acaba de preparar en memoria. Puedes tener una copia anterior de `app.js` en el disco y estar viendo los cambios nuevos en el navegador.

Para comprobar que el navegador recibe la nueva compilación, deja a la vista la terminal y la página. Cambia `"Mercado"` por `"Estación"` en `src/main.ts` y guarda. La terminal debe informar de otra compilación. Después verás **Próxima parada: Estación** en el encabezado. Cambia también el `<title>` del HTML para reconocer la pestaña que estás mirando.

En esta configuración, `hot: false` y `liveReload: true` hacen que se recargue la página completa. Al recargar se vuelve a ejecutar el punto de entrada. Esto importa cuando tu aplicación guarda un contador en una variable, porque la variable recuperará su valor inicial.

## Localizar la causa cuando el panel no se actualiza

- Si el navegador no puede conectarse, consulta la URL que imprime la terminal y comprueba que el proceso sigue abierto.
- Si abre el HTML pero el encabezado está vacío, busca en **Red** la petición de `/dist/app.js`. Un 404 indica que el navegador pidió una ruta que el servidor no ofrece.
- Si la terminal presenta un error de TypeScript, corrige el archivo y guarda. Espera a que termine la compilación antes de interpretar lo que ves en pantalla.

Cuando quieras entregar la página, necesitarás el bundle en disco junto al HTML. Ejecuta `npm run build` para escribirlo en `public/dist/app.js` y poder distribuir la carpeta `public`. [Configuración de Webpack Dev Server](https://webpack.js.org/configuration/dev-server/)

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-15-Webpack-Dev-Server.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-15-Webpack-Dev-Server)
