# Ejercicios · Creación de un Página Completa con Vue.js

Aplica las técnicas de la aplicación de notas a una lista de encargos con `id`, `titulo` y `entregado`. Puedes empezar usando un array reactivo y sustituir la persistencia por una API de prueba.

## Ejercicio 1. Acepta encargos válidos

Rechaza un título de tres espacios y admite «  Recoger plano  » sin los espacios exteriores.

<details><summary>Mostrar solución</summary>

En `@submit.prevent` calcula `const limpio = titulo.value.trim()`. Sal si está vacío y guarda `limpio` en el alta válida.

</details>

---

## Ejercicio 2. Conserva la identidad

Añade dos encargos titulados «Plano» y marca solo el segundo como entregado.

<details><summary>Mostrar solución</summary>

Asigna un id al crear cada encargo y usa `:key="encargo.id"` en `v-for`. El manejador recibe la ficha o su id y modifica solo esa coincidencia.

</details>

---

## Ejercicio 3. Resume el estado

Muestra el número de encargos pendientes al marcar y desmarcar una entrega.

<details><summary>Mostrar solución</summary>

`const pendientes = computed(() => encargos.value.filter(e => !e.entregado).length)`. Con dos encargos y una entrega debe mostrar 1.

</details>

---

## Ejercicio 4. Edita sin crear otro elemento

Cambia el título del primer encargo manteniendo la longitud de la lista y su id.

<details><summary>Mostrar solución</summary>

Carga el título en un borrador de edición y, al confirmar, actualiza el objeto identificado. Comprueba el mismo id y el mismo número de filas.

</details>

---

## Ejercicio 5. Recupera un borrador cancelado

Entra en edición, escribe otro título y cancela. El título confirmado debe seguir siendo el anterior.

<details><summary>Mostrar solución</summary>

Mantén el texto provisional en un ref independiente. Al cancelar, abandona la edición sin copiar el borrador a la ficha.

</details>

---

## Ejercicio 6. Guarda entre visitas

Recupera la lista desde `localStorage` y conserva también los cambios en el booleano de cada encargo.

<details><summary>Mostrar solución</summary>

Inicializa el ref leyendo y validando el array guardado. Usa `watch(encargos, lista => localStorage.setItem('encargos', JSON.stringify(lista)), { deep: true })` para los cambios internos.

</details>

---

## Ejercicio 7. Prueba una lista almacenada dañada

Introduce un valor que no sea JSON en la clave de práctica. Comprueba que aún puedas añadir un encargo.

<details><summary>Mostrar solución</summary>

Atrapa el error de `JSON.parse` durante la inicialización y usa un array vacío. Informa de que los datos guardados no se pudieron leer.

</details>

---

## Ejercicio 8. Sustituye el origen por una API

Carga dos encargos desde una respuesta simulada y separa el indicador de carga del mensaje de lista vacía.

<details><summary>Mostrar solución</summary>

Activa el indicador antes de la petición y desactívalo en `finally`. Asigna los encargos solo tras comprobar la respuesta. Muestra el mensaje de lista vacía después de una carga correcta.

</details>

---

## Ejercicio 9. Reintenta una modificación

El primer envío de una edición devuelve 503 y el segundo tiene éxito. Conserva el borrador para el reintento.

<details><summary>Mostrar solución</summary>

Mantén el texto y muestra el error ante el 503. Actualiza la ficha y cierra la edición al recibir una respuesta correcta para el mismo id.

</details>

---

## Ejercicio 10. Ensaya la jornada completa

Define una prueba de interfaz que añada «Entregar llave», la marque y compruebe el resumen final.

<details><summary>Mostrar solución</summary>

Monta la aplicación con almacenamiento de prueba vacío, escribe el título con `setValue`, envía el formulario y marca la casilla. Verifica una fila con ese título y cero pendientes.

</details>

---

[Volver al tema](../Temas/Vue-Pagina-Completa.md)
