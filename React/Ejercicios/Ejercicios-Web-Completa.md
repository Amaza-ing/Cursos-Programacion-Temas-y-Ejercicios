# Ejercicios · Creación de una Página Completa con React

Amplía la aplicación de notas con un cuaderno de lecturas. Cada ficha puede tener `id`, `titulo` y `leida`. Las prácticas usan estos nombres para que puedas probarlas juntas.

## Ejercicio 1. Da identidad a las lecturas

Crea dos fichas tituladas «Atlas» y consigue que React pueda distinguir sus filas.

<details><summary>Mostrar solución</summary>

Asigna un id distinto al crear cada ficha y renderiza `lecturas.map(l => <li key={l.id}>{l.titulo}</li>)`. Conserva el id al editar.

</details>

---

## Ejercicio 2. Valida el alta

Impide añadir un título con tres espacios y acepta «  Atlas  » con el título limpio.

<details><summary>Mostrar solución</summary>

En el envío llama a `preventDefault()`, calcula `const limpio = titulo.trim()` y sal si está vacío. Crea la ficha usando `limpio`.

</details>

---

## Ejercicio 3. Marca una sola ficha

Marca una lectura usando su id y comprueba que la otra ficha con el mismo título sigue pendiente.

<details><summary>Mostrar solución</summary>

`setLecturas(prev => prev.map(l => l.id === id ? { ...l, leida: true } : l))` cambia únicamente la coincidencia.

</details>

---

## Ejercicio 4. Calcula los pendientes

Muestra un contador que pase de dos a uno al marcar la primera lectura.

<details><summary>Mostrar solución</summary>

Calcula `lecturas.filter(l => !l.leida).length` durante el renderizado. El contador se deriva de la colección.

</details>

---

## Ejercicio 5. Comparte datos con una barra

Una barra superior y una lista necesitan la misma colección. Sitúa el proveedor para que ambas lean el mismo valor.

<details><summary>Mostrar solución</summary>

Envuelve la barra y la lista en una única instancia de `LecturasProvider`. Dentro usa el mismo contexto en los dos componentes.

</details>

---

## Ejercicio 6. Conserva el filtro al marcar

Con el filtro «Pendientes» activo, marca la última lectura sin reiniciar el filtro. ¿Qué debe quedar en pantalla?

<details><summary>Mostrar solución</summary>

Guarda el filtro en un estado independiente. Deriva la lista visible de ese filtro y de `lecturas`. Tras la marca debe aparecer el mensaje de lista vacía.

</details>

---

## Ejercicio 7. Distingue carga y vacío

Una API simulada devuelve `[]` con retraso. Comprueba que antes de responder aparece «Cargando» y después «Sin lecturas».

<details><summary>Mostrar solución</summary>

Inicializa `cargando` a verdadero y ponlo a falso al terminar la petición. Renderiza el mensaje de vacío solo cuando la carga exitosa ya terminó.

</details>

---

## Ejercicio 8. Conserva el borrador ante un fallo

Simula que el alta por HTTP devuelve 503. El título escrito debe seguir ahí para reintentar.

<details><summary>Mostrar solución</summary>

Comprueba `respuesta.ok` antes de incorporar la lectura y limpiar el campo. Ante el fallo conserva `titulo` y muestra un mensaje junto al formulario.

</details>

---

## Ejercicio 9. Elimina por identificador

Retira una de dos fichas llamadas «Atlas» sin cambiar la otra.

<details><summary>Mostrar solución</summary>

`setLecturas(prev => prev.filter(l => l.id !== id))` descarta únicamente la ficha elegida. En una aplicación remota, confirma primero la baja en la API.

</details>

---

## Ejercicio 10. Prueba el recorrido completo

Escribe una prueba de interfaz que cree «Atlas», lo marque y verifique que quedan cero pendientes.

<details><summary>Mostrar solución</summary>

Rellena el campo por su etiqueta, pulsa Añadir y marca la casilla de Atlas. Comprueba el texto del contador con Testing Library. Si interviene la API, simula sus respuestas y espera los cambios visibles.

</details>

---

[Volver al tema](../Temas/React-Web-Completa-&-Fin-de-Curso.md)
