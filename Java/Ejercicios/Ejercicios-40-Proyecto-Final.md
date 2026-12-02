# Ejercicios · Proyecto Final

Trabaja con el gestor de tareas del tema y con una carpeta de datos reservada a las pruebas. Comprueba los resultados desde el menú o mediante llamadas a `TaskService`.

## Ejercicio 1. Conserva una fecha ausente

Crea la tarea «Revisar mapa» sin fecha límite, guárdala y vuelve a cargarla. Comprueba el valor del campo.

<details><summary>Mostrar solución</summary>

Consulta la tarea por su id antes y después de cargar. `dueDate()` devuelve `null` en ambos casos y `isOverdue()` devuelve `false`.

</details>

---

## Ejercicio 2. Comprueba los valores por defecto

Construye una tarea con título válido y prioridad, descripción y estado nulos. ¿Qué debe exponer el modelo?

<details><summary>Mostrar solución</summary>

El constructor de `Task` sustituye los nulos por `Priority.MEDIUM`, una cadena vacía y `TaskStatus.PENDING` respectivamente.

</details>

---

## Ejercicio 3. Distingue tareas homónimas

Crea dos tareas tituladas «Llamar» con descripciones diferentes. Completa solo la segunda.

<details><summary>Mostrar solución</summary>

Conserva los dos ids devueltos por `createTask` y llama a `completeTask` con el segundo. `findById` debe devolver una pendiente y otra completada.

</details>

---

## Ejercicio 4. Reanuda la numeración

Carga un archivo creado por la aplicación cuyos ids sean 2 y 8. Crea otra tarea y predice el id.

<details><summary>Mostrar solución</summary>

Tras `loadTasks()`, `createTask` debe asignar 9. El servicio calcula el siguiente identificador a partir del mayor cargado.

</details>

---

## Ejercicio 5. Comprueba una baja fallida

Intenta eliminar el id 900 en una colección vacía. Decide qué resultado debe devolver y qué ocurre con la colección.

<details><summary>Mostrar solución</summary>

`deleteTask(900)` devuelve un `DeleteError`. `findAll().size()` debe seguir en cero.

</details>

---

## Ejercicio 6. Conserva la fecha de creación

Guarda el instante de creación de una tarea, complétala y compara la nueva ficha con la original.

<details><summary>Mostrar solución</summary>

`completeTask(id)` devuelve otra ficha. Deben coincidir `id()` y `createdAt()`. Su `status()` será `COMPLETED` y la original conservará `PENDING`.

</details>

---

## Ejercicio 7. Distingue un límite de hoy

Compara dos tareas pendientes, una con fecha de ayer y otra con fecha de hoy. ¿Cuál está vencida?

<details><summary>Mostrar solución</summary>

Usa `LocalDate.now().minusDays(1)` y `LocalDate.now()` al crearlas. `isOverdue()` devuelve verdadero solo para la de ayer.

</details>

---

## Ejercicio 8. Comprueba una carga repetida

Guarda dos tareas, llama dos veces a `loadTasks` y cuenta los elementos después de cada llamada.

<details><summary>Mostrar solución</summary>

Tras cada carga deben quedar dos tareas con los mismos ids. El servicio reemplaza su colección con los datos del repositorio.

</details>

---

## Ejercicio 9. Recupera un título sin alteraciones

Guarda el título «Papel; tinta, 50%» y comprueba su lectura mediante una instancia nueva del repositorio.

<details><summary>Mostrar solución</summary>

Compara el `title()` cargado con la cadena original mediante `assertEquals`. El punto y coma, la coma y el porcentaje deben seguir en sus posiciones.

</details>

---

## Ejercicio 10. Verifica la separación de capas

Después de crear una tarea, localiza qué objeto decide su id y cuál se encarga de escribir la línea en disco.

<details><summary>Mostrar solución</summary>

`TaskService` mantiene `nextId` y crea la tarea. Al pedir `saveTasks()` delega en `TaskRepository.save`. Con `FileTaskRepository` puedes comprobar el archivo generado y con un repositorio en memoria puedes probar la asignación del id por separado.

</details>

---

[Volver al tema](../Temas/Java-40-Proyecto-Final.md)
