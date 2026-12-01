# Curso completo de TypeScript desde cero

En este curso aprenderás a leer los avisos del compilador, a describir con tipos los datos que recibe una función y a conectar esos datos con una página web. El proyecto final es una aplicación de notas en la que podrás añadir títulos, editarlos y marcar qué queda pendiente.

Los apuntes siguen la presentación, las 18 lecciones numeradas, las dos partes del proyecto y el cierre de AMazaing Code. Cada tema enlaza su vídeo y tiene diez ejercicios con soluciones desplegables. Puedes ver los vídeos en orden desde la miniatura de presentación o abrir la lista completa. [Lista de reproducción en YouTube](https://www.youtube.com/playlist?list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[![Presentación del curso de TypeScript](https://img.youtube.com/vi/5XUAQqlYMw0/0.jpg)](https://www.youtube.com/watch?v=5XUAQqlYMw0&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

## Antes de empezar

Si nunca has programado, empieza por la presentación. Podrás escribir y ejecutar unas líneas en el navegador antes de instalar nada. Los primeros temas explican cómo leer una función, qué significa un tipo y cómo encontrar la línea que señala un error. Cuando llegues al navegador encontrarás el HTML que acompaña a cada ejemplo. También puedes consultar los cursos de [JavaScript](../JavaScript/) y [HTML](../HTML/) cuando necesites más práctica.

Para la primera toma de contacto puedes trabajar en el navegador. A partir del tema 1 necesitarás un editor, una terminal y Node.js con npm. Los ejemplos usan un compilador local de TypeScript 5.9. [TypeScript Playground](https://www.typescriptlang.org/play) · [Descargar Node.js](https://nodejs.org/es/download)

## Temas y ejercicios

| Orden | Tema | Qué vas a practicar | Actividades |
| --- | --- | --- | --- |
| Presentación | [Presentación del curso](Temas/TypeScript-00-Presentacion.md) | Cómo escribir y ejecutar las primeras instrucciones en el Playground. | [Ejercicios](Ejercicios/Ejercicios-00-Presentacion.md) |
| 01 | [Instalación y primer programa](Temas/TypeScript-01-Primer-programa.md) | Del archivo `.ts` al JavaScript que ejecuta Node.js. | [Ejercicios](Ejercicios/Ejercicios-01-Primer-programa.md) |
| 02 | [Configuración del proyecto y modo watch](Temas/TypeScript-02-Configuracion-y-watch.md) | Cómo separar `src` y `public` y recompilar al guardar. | [Ejercicios](Ejercicios/Ejercicios-02-Configuracion-y-watch.md) |
| 03 | [Tipos de datos básicos](Temas/TypeScript-03-Tipos-basicos.md) | Anotaciones, inferencia, objetos, arrays, `any` y valores ausentes. | [Ejercicios](Ejercicios/Ejercicios-03-Tipos-basicos.md) |
| 04 | [Uniones, intersecciones y alias de tipo](Temas/TypeScript-04-Tipos-avanzados.md) | Identificadores mixtos, estados literales y objetos que combinan propiedades. | [Ejercicios](Ejercicios/Ejercicios-04-Tipos-avanzados.md) |
| 05 | [Funciones](Temas/TypeScript-05-Funciones.md) | Parámetros, retornos y funciones que reciben otras funciones. | [Ejercicios](Ejercicios/Ejercicios-05-Funciones.md) |
| 06 | [Elementos del DOM](Temas/TypeScript-06-Elementos-del-DOM.md) | Cómo leer y actualizar elementos que pueden faltar en el HTML. | [Ejercicios](Ejercicios/Ejercicios-06-Elementos-del-DOM.md) |
| 07 | [Genéricos](Temas/TypeScript-07-Genericos.md) | Funciones y estructuras que conservan el tipo de cada dato. | [Ejercicios](Ejercicios/Ejercicios-07-Genericos.md) |
| 08 | [Clases y encapsulamiento](Temas/TypeScript-08-Clases.md) | Constructores, métodos y acceso a los datos de una instancia. | [Ejercicios](Ejercicios/Ejercicios-08-Clases.md) |
| 09 | [Herencia de clases](Temas/TypeScript-09-Herencia.md) | Clases derivadas con `extends`, `super` y `override`. | [Ejercicios](Ejercicios/Ejercicios-09-Herencia.md) |
| 10 | [Interfaces](Temas/TypeScript-10-Interfaces.md) | Contratos para objetos y extensión de interfaces. | [Ejercicios](Ejercicios/Ejercicios-10-Interfaces.md) |
| 11 | [Implementar interfaces en clases](Temas/TypeScript-11-Implementar-interfaces.md) | Cómo intercambiar clases que cumplen el mismo contrato. | [Ejercicios](Ejercicios/Ejercicios-11-Implementar-interfaces.md) |
| 12 | [Módulos con import y export](Temas/TypeScript-12-Modulos.md) | Cómo conectar archivos y cargar módulos en el navegador. | [Ejercicios](Ejercicios/Ejercicios-12-Modulos.md) |
| 13 | [Espacios de nombres](Temas/TypeScript-13-Namespaces.md) | Miembros públicos, nombres anidados y diferencias con los módulos. | [Ejercicios](Ejercicios/Ejercicios-13-Namespaces.md) |
| 14 | [Webpack y ts-loader](Temas/TypeScript-14-Webpack.md) | Cómo convertir varios módulos en un archivo para el navegador. | [Ejercicios](Ejercicios/Ejercicios-14-Webpack.md) |
| 15 | [Servidor de desarrollo de Webpack](Temas/TypeScript-15-Webpack-Dev-Server.md) | Archivos estáticos, recompilación y recarga automática. | [Ejercicios](Ejercicios/Ejercicios-15-Webpack-Dev-Server.md) |
| 16 | [HTML y eventos](Temas/TypeScript-16-HTML-y-eventos.md) | Cómo responder a `click`, `input` y `submit` y reflejar cambios en la página. | [Ejercicios](Ejercicios/Ejercicios-16-HTML-y-eventos.md) |
| 17 | [Pruebas unitarias con Jest](Temas/TypeScript-17-Jest.md) | Cómo comprobar resultados y errores de funciones y métodos. | [Ejercicios](Ejercicios/Ejercicios-17-Jest.md) |
| 18 | [Peticiones con fetch y async/await](Temas/TypeScript-18-Fetch-y-async-await.md) | Respuestas HTTP, validación del JSON y errores de red. | [Ejercicios](Ejercicios/Ejercicios-18-Fetch-y-async-await.md) |
| Proyecto 1/2 | [Aplicación de notas · primera parte](Temas/TypeScript-19-App-de-notas-1.md) | Un modelo de nota y una lista que se dibuja a partir de sus datos. | [Ejercicios](Ejercicios/Ejercicios-19-App-de-notas-1.md) |
| Proyecto 2/2 | [Aplicación de notas · segunda parte](Temas/TypeScript-20-App-de-notas-2.md) | Alta, edición y cambio de estado desde el formulario. | [Ejercicios](Ejercicios/Ejercicios-20-App-de-notas-2.md) |
| Cierre | [Fin de curso y próximos pasos](Temas/TypeScript-21-Fin-de-curso.md) | Cómo comprobar lo aprendido y llevar la aplicación a otro proyecto. | [Ejercicios](Ejercicios/Ejercicios-21-Fin-de-curso.md) |

## Cómo practicar

Trabaja en una carpeta propia. El tema 1 parte de un único archivo. En el tema 2 organizarás el código en `src` y `public`. Desde ahí, prueba cada ejemplo por separado en `src/main.ts` salvo que el tema indique otro archivo. En el tema 14 abrirás un proyecto con Webpack que reutilizarás para eventos, pruebas y peticiones HTTP.

Empieza cada hoja con el ejemplo del tema. Si un ejercicio continúa otro, el enunciado indica qué función o clase vas a reutilizar. Puedes copiar su definición y omitir las llamadas de demostración para que la consola muestre solo los resultados de la práctica actual. Intenta resolverlo antes de abrir **Mostrar solución** y compara el resultado con el que se pide. Las dos partes de la aplicación de notas se hacen en la misma carpeta y en ese orden.

## Material del curso en vídeo

La grabación completa reúne las lecciones en un solo vídeo. Si prefieres comparar tu código con el de una grabación, en los temas encontrarás la rama que le corresponde. [Código original de AMazaing por ramas](https://github.com/Amaza-ing/AMazaing-TypeScript-Course)

[![Curso completo de TypeScript desde cero](https://img.youtube.com/vi/sBgcHD1JsL4/0.jpg)](https://www.youtube.com/watch?v=sBgcHD1JsL4)
