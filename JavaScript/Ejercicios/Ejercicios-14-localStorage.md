# **Ejercicios - Tema 14: Almacenamiento en el Cliente con `localStorage` y `sessionStorage`**

A continuación, encontrarás 10 ejercicios prácticos sobre cómo utilizar `localStorage` y `sessionStorage` en JavaScript.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Guardar y recuperar un nombre de usuario en `localStorage`**

Crea una función que almacene un nombre de usuario ingresado por el usuario en `localStorage` y otra función que lo recupere y lo muestre en la consola.

<details><summary>Mostrar solución</summary>

```js
function saveUsername(name) {
  localStorage.setItem("username", name);
}

function getUsername() {
  console.log(localStorage.getItem("username"));
}

saveUsername("Juan Pérez");
getUsername(); // Salida: "Juan Pérez"
```

</details>

---

### **Ejercicio 2: Contador de clics con `localStorage`**

Crea un botón en HTML con `id="click-btn"` que cuente cuántas veces ha sido presionado y almacene ese valor en `localStorage` para persistencia entre sesiones.

<details><summary>Mostrar solución</summary>

```js
let count = localStorage.getItem("clicks") || 0;

document.getElementById("click-btn").addEventListener("click", () => {
  count++;
  localStorage.setItem("clicks", count);
  console.log(`Botón presionado ${count} veces`);
});
```

</details>

---

### **Ejercicio 3: Guardar y recuperar preferencias del usuario con `sessionStorage`**

Crea un formulario con un `select` para elegir un color de fondo. Guarda la preferencia en `sessionStorage` y aplícala a la página al cargar.

<details><summary>Mostrar solución</summary>

```js
function saveTheme(color) {
  sessionStorage.setItem("themeColor", color);
  document.body.style.backgroundColor = color;
}

function loadTheme() {
  const savedColor = sessionStorage.getItem("themeColor");
  if (savedColor) {
    document.body.style.backgroundColor = savedColor;
  }
}

document
  .getElementById("color-selector")
  .addEventListener("change", (event) => {
    saveTheme(event.target.value);
  });

loadTheme();
```

</details>

---

### **Ejercicio 4: Almacenar y recuperar una lista de tareas en `localStorage`**

Crea una función que permita agregar tareas a una lista y guardarlas en `localStorage`, asegurando que las tareas persistan entre sesiones.

<details><summary>Mostrar solución</summary>

```js
function addTask(task) {
  let tasks = JSON.parse(localStorage.getItem("tasks")) || [];
  tasks.push(task);
  localStorage.setItem("tasks", JSON.stringify(tasks));
}

function getTasks() {
  console.log(JSON.parse(localStorage.getItem("tasks")) || []);
}

addTask("Comprar leche");
addTask("Hacer ejercicio");
getTasks();
```

</details>

---

### **Ejercicio 5: Eliminar datos almacenados en `localStorage` y `sessionStorage`**

Crea dos botones en HTML para limpiar el almacenamiento de `localStorage` y `sessionStorage` al hacer clic en ellos.

<details><summary>Mostrar solución</summary>

```js
document.getElementById("clear-local").addEventListener("click", () => {
  localStorage.clear();
  console.log("localStorage limpiado");
});

document.getElementById("clear-session").addEventListener("click", () => {
  sessionStorage.clear();
  console.log("sessionStorage limpiado");
});
```

</details>

---

### Ejercicio 6. Distingue una clave ausente

Recupera `lectura.tema` y usa «claro» si nunca se guardó esa preferencia.

<details><summary>Mostrar solución</summary>

`const tema = localStorage.getItem("lectura.tema") ?? "claro";`. `getItem` devuelve `null` si falta la clave.

</details>

---

### Ejercicio 7. Recupera un número

Guarda el índice de página 7 y léelo de forma que sumarle uno produzca 8.

<details><summary>Mostrar solución</summary>

`localStorage.setItem("lectura.pagina", "7"); const siguiente = Number(localStorage.getItem("lectura.pagina")) + 1;`.

</details>

---

### Ejercicio 8. Aísla dos preferencias

Guarda el idioma y el tamaño de letra bajo claves diferentes. Borra solo la segunda y comprueba la primera.

<details><summary>Mostrar solución</summary>

Usa `setItem("lectura.idioma", "es")` y `setItem("lectura.tamano", "18")` sobre `localStorage`. Tras `removeItem("lectura.tamano")` el idioma sigue siendo «es».

</details>

---

### Ejercicio 9. Reconoce un valor mal formado

Simula que `lectura.favoritos` contiene solo `{`. Evita que la página se detenga al leer el JSON.

<details><summary>Mostrar solución</summary>

Usa `try { favoritos = JSON.parse(texto); } catch { favoritos = []; }`. Comprueba además `Array.isArray(favoritos)` si la hoja espera un array.

</details>

---

### Ejercicio 10. Comprueba una recarga

Guarda «borrador» en `sessionStorage` y recarga la misma pestaña con el mismo origen. ¿Debe seguir disponible?

<details><summary>Mostrar solución</summary>

Sí. `sessionStorage.setItem("lectura.estado", "borrador")` sobrevive a esa recarga. Verifícalo con `getItem` en la misma pestaña.

</details>
