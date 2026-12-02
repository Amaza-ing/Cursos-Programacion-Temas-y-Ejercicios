# Fin de curso y próximos pasos

Para cerrar el curso, elige una acción de tu aplicación y síguela sin mirar los nombres de los temas. Si puedes explicar cómo el texto de un campo acaba guardado en un objeto y vuelve a aparecer en pantalla, ya tienes una forma de abordar otra aplicación desde una página vacía.

[![Fin de curso y próximos pasos](https://img.youtube.com/vi/ZJQAXcMPd5A/0.jpg)](https://www.youtube.com/watch?v=ZJQAXcMPd5A&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

## Seguir una nota sin perder su identidad

Vamos a comprobar que una corrección llega al objeto que guarda la nota. `crearNota` le da un identificador al crearla. Después, `mostrarNotas` lee el título de ese objeto cada vez que vuelve a dibujar la lista. Eso te permitirá comprobar qué se guardó con solo usar el formulario.

Crea las notas *Pedir cita* y *Recoger el pedido*, en ese orden. Como cada nota nueva se añade arriba, *Pedir cita* habrá quedado en la segunda fila. Cambia su título por *Pedir cita el jueves* y sal del campo. El evento `change` hace que la vista lea el texto, quite los espacios de los extremos y guarde el título en `nota.titulo`. El objeto conserva su `id`.

Ahora añade una tercera nota para obligar a `mostrarNotas` a reconstruir la lista. Busca *Pedir cita el jueves*, que habrá pasado a la tercera fila. Si conserva el título nuevo, la edición llegó al objeto. Si reaparece *Pedir cita*, revisa la asignación del título en el manejador de `change`.

## Escoger una comprobación según el síntoma

Elige una fila según el problema que quieras investigar. Por ejemplo, si el contador se queda en uno al marcar la única nota pendiente, empieza por la prueba de interacción. Si añadiste el guardado entre visitas y el título se pierde al volver a abrir la página, prueba la recuperación de datos.

| Qué quieres comprobar | Qué probar | Qué te dice el resultado |
| --- | --- | --- |
| El tipo de un dato | Intenta pasar un número a `crearNota` y comprueba los tipos. Retira luego el cambio. | Un diagnóstico junto a la llamada identifica la incompatibilidad antes de abrir la página. |
| Una regla del programa | Crea una nota a partir de tres espacios. | El resultado `undefined` permite comprobar la regla por separado del formulario. |
| La interacción | Marca una nota y vuelve a desmarcarla con el teclado. | El contador y la fila deben cambiar con ambas acciones. |
| La recuperación de datos | Si hiciste la ampliación, cambia el título, marca la nota y recarga. | El mismo título y la casilla marcada indican que se recuperaron los datos de esa visita. |

En una prueba automatizada interesa aislar qué pudo causar el fallo. Si una regla da el resultado correcto con una llamada directa pero falla al usar el formulario, revisa el manejador y los valores que le pasa. Si el problema solo aparece tras recargar, sigue la lectura y la escritura del almacenamiento.

## Probar la versión que entregarías

Para probar la aplicación tal como la recibirá otra persona, genera el bundle en disco con `npm run build`. Si incorporaste las pruebas del tema 17, `npm run test:tipos` comprobará los tipos y `npm test` ejecutará los casos de Jest. Después sirve la carpeta `public` con `npx --yes http-server@14 public -p 8081 -c-1` y abre `http://localhost:8081`. Desde esa dirección estarás usando los archivos que acabas de preparar. Si incorporaste el guardado entre visitas, crea una nota en esa dirección y recarga para comprobarlo. El navegador separa su almacenamiento por origen, incluido el puerto.

## Empezar un segundo proyecto

Un control de material prestado es un buen siguiente paso. Antes de abrir el editor, decide qué dato distingue dos ejemplares del mismo libro. Después escribe una operación pequeña. Por ejemplo, una función que reciba la ficha de un ejemplar y devuelva `true` si está disponible para préstamo. Prueba con un ejemplar libre y con otro prestado. Conecta el formulario cuando ya puedas comprobar ese resultado en la consola. Así, si algo falla al pulsar un botón, sabrás qué parte funcionaba antes de añadir la página.

Puedes reutilizar ese modelo en otro proyecto del repositorio. Angular trabaja con TypeScript y también puedes usarlo al llevar la interfaz a React o a Vue. [Curso de Angular](../../Angular/) · [Curso de React](../../React/) · [Curso de Vue](../../Vue/)

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-21-Fin-de-curso.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-21-Fin-de-curso)
