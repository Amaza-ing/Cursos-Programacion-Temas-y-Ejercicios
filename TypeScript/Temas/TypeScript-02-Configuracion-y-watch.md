# Tema 2. Configuración del proyecto y modo watch

En el tema anterior ejecutaste dos órdenes por cada cambio. Si el proyecto empieza a tener varios archivos, también tendrás que decidir dónde van sus versiones compiladas. Un archivo llamado `tsconfig.json` reúne esas decisiones, y el modo *watch* recompila cuando guardas el código.

[![Configuración del proyecto y modo watch](https://img.youtube.com/vi/kvGAGQLOE_k/0.jpg)](https://www.youtube.com/watch?v=kvGAGQLOE_k&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/02-watch-and-tsconfig)

## Ordenar el proyecto una sola vez

Abre la carpeta `taller-ts` del tema 1. Desde el explorador del editor crea `src` y `public`, ambas junto a `package.json`. Mueve `main.ts` dentro de `src`. `src` abrevia *source*, el código fuente que tú editas. Usaremos `public` para los archivos que podrá cargar el navegador.

En la terminal, sitúate en `taller-ts` y ejecuta `npx tsc --init`. Aparecerá `tsconfig.json`. Vamos a indicarle al compilador dónde buscar tus archivos (`src`), dónde guardar el JavaScript (`public`) y qué hacer si detecta un error de tipos. Sustituye el contenido de `tsconfig.json` por estas opciones.

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ES2022",
    "moduleResolution": "Bundler",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "types": [],
    "rootDir": "./src",
    "outDir": "./public",
    "strict": true,
    "noEmitOnError": true
  },
  "include": ["src/**/*.ts"]
}
```

Las llaves agrupan opciones y cada nombre va seguido de su valor. Empieza leyendo `include`, que indica qué archivos se comprueban. El patrón `src/**/*.ts` incluye los archivos TypeScript de `src` y sus subcarpetas. `rootDir` fija el punto desde el que se conserva esa estructura. Por eso `src/utilidades/fecha.ts` termina en `public/utilidades/fecha.js`.

`target` establece la versión de JavaScript que se genera. `lib` da al compilador información sobre funciones de JavaScript y objetos del navegador. `module` y `moduleResolution` entrarán en juego al repartir un programa entre varios archivos en el tema 12. `types: []` limita la incorporación automática de declaraciones de paquetes instalados. Puedes dejar estas opciones como aparecen aquí.

## Seguir el recorrido de un archivo

Vuelve al programa de la taquilla. Desde la carpeta que contiene `tsconfig.json`, usa `npx tsc` para compilarlo con las opciones que acabas de guardar. La segunda orden le pide a Node.js que ejecute el archivo generado y muestre el coste de las entradas.

```sh
npx tsc
node public/main.js
```

Compara el esquema con lo que ves en el editor. `src/main.ts` es el archivo que editas y `public/main.js` es el que acabas de ejecutar. Si conservas otro `main.js` junto a `package.json` del tema anterior, puedes distinguirlos por la carpeta que los contiene.

```text
taller-ts/
  package.json
  tsconfig.json
  src/main.ts
  public/main.js
```

Con TypeScript 5.9, `npx tsc src/main.ts` toma el archivo indicado y omite la configuración del proyecto. Para usar esta configuración, escribe `npx tsc` sin archivo o `npx tsc -p .`. El punto significa «la carpeta actual».

## Trabajar con dos terminales

Vamos a comprobar qué ocurre cuando cambias el precio de una entrada. Una terminal se quedará vigilando los archivos para recompilar al guardar. Desde la otra podrás ejecutar el programa cuando quieras ver el nuevo total.

1. En la primera terminal, ejecuta `npx tsc -w`. La orden sigue activa después de la compilación inicial.
2. Cambia el precio en `src/main.ts` y guarda. Espera al mensaje que indica cero errores.
3. En una segunda terminal situada en `taller-ts`, ejecuta `node public/main.js`. El nuevo resultado confirma que se recompiló el programa.

Prueba a pasar texto donde se espera un número. `strict` activa las comprobaciones estrictas y `noEmitOnError` impide escribir una versión nueva si hay un error. El JavaScript anterior sigue en el disco. Fíjate primero en el diagnóstico de la terminal que vigila el proyecto, corrige el archivo fuente y vuelve a guardar. Para terminar el modo *watch*, pulsa Ctrl+C en esa terminal.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-02-Configuracion-y-watch.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-02-Configuracion-y-watch)
