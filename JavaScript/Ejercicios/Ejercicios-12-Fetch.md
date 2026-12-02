# **Ejercicios - Tema 12: Peticiones a una API con `fetch()`**

A continuación, encontrarás 10 ejercicios prácticos sobre cómo hacer peticiones HTTP utilizando `fetch()` en JavaScript.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Hacer una petición `GET` a una API pública**

Realiza una petición `GET` a la API `https://jsonplaceholder.typicode.com/users/3` y muestra el nombre del usuario en la consola.

<details><summary>Mostrar solución</summary>

```js
fetch("https://jsonplaceholder.typicode.com/users/3")
  .then((response) => response.json())
  .then((data) => console.log("Nombre del usuario:", data.name))
  .catch((error) => console.error("Error al obtener los datos", error));
```

</details>

---

### **Ejercicio 2: Hacer una petición `POST` para crear un nuevo usuario**

Crea una función `createUser` que haga una petición `POST` a `https://jsonplaceholder.typicode.com/users` enviando un objeto con `name` y `email`. Muestra la respuesta en la consola.

<details><summary>Mostrar solución</summary>

```js
async function createUser() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        name: "María Pérez",
        email: "maria@example.com",
      }),
    });
    const data = await response.json();
    console.log("Usuario creado:", data);
  } catch (error) {
    console.error("Error al crear usuario", error);
  }
}

createUser();
```

</details>

---

### **Ejercicio 3: Actualizar información de un post con `PUT`**

Crea una función `updatePost` que haga una petición `PUT` a `https://jsonplaceholder.typicode.com/posts/2`, modificando el título y el contenido del post.

<details><summary>Mostrar solución</summary>

```js
async function updatePost() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/posts/2",
      {
        method: "PUT",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          title: "Título actualizado",
          body: "Nuevo contenido del post",
          userId: 1,
        }),
      },
    );
    const data = await response.json();
    console.log("Post actualizado:", data);
  } catch (error) {
    console.error("Error al actualizar post", error);
  }
}

updatePost();
```

</details>

---

### **Ejercicio 4: Modificar parcialmente un post con `PATCH`**

Crea una función `modifyPostTitle` que haga una petición `PATCH` a `https://jsonplaceholder.typicode.com/posts/3`, modificando solo el título.

<details><summary>Mostrar solución</summary>

```js
async function modifyPostTitle() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/posts/3",
      {
        method: "PATCH",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ title: "Nuevo título" }),
      },
    );
    const data = await response.json();
    console.log("Título modificado:", data);
  } catch (error) {
    console.error("Error al modificar título", error);
  }
}

modifyPostTitle();
```

</details>

---

### **Ejercicio 5: Eliminar un usuario con `DELETE`**

Crea una función `deleteUser` que haga una petición `DELETE` a `https://jsonplaceholder.typicode.com/users/5` y muestre un mensaje en la consola confirmando la eliminación.

<details><summary>Mostrar solución</summary>

```js
async function deleteUser() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users/5",
      {
        method: "DELETE",
      },
    );
    if (response.ok) {
      console.log("Usuario eliminado correctamente");
    }
  } catch (error) {
    console.error("Error al eliminar usuario", error);
  }
}

deleteUser();
```

</details>

---

### Ejercicio 6. Reconoce un 404

Un servidor responde con estado 404 y un cuerpo JSON. ¿Qué comprobarías antes de tratarlo como un resultado correcto?

<details><summary>Mostrar solución</summary>

Después de `const r = await fetch(url)`, usa `if (!r.ok) throw new Error("HTTP " + r.status);` antes de leer los datos.

</details>

---

### Ejercicio 7. Lee texto plano

El recurso `/avisos/hoy.txt` contiene únicamente «Abierto». Recupéralo sin pedir un analizador JSON.

<details><summary>Mostrar solución</summary>

`const r = await fetch("/avisos/hoy.txt"); if (!r.ok) throw Error(String(r.status)); const aviso = await r.text();`.

</details>

---

### Ejercicio 8. Construye una búsqueda

Solicita a `/api/salas` el término «aula azul» sin concatenar los espacios de la URL a mano.

<details><summary>Mostrar solución</summary>

`const p = new URLSearchParams({ q: "aula azul" }); const r = await fetch("/api/salas?" + p);`. El servidor recibe un parámetro `q` con el texto completo.

</details>

---

### Ejercicio 9. Interpreta una baja sin cuerpo

Una API responde 204 después de borrar un registro. Evita interpretar un cuerpo inexistente.

<details><summary>Mostrar solución</summary>

Comprueba `r.ok` y, si `r.status === 204`, da la baja por finalizada sin llamar a `r.json()`.

</details>

---

### Ejercicio 10. Cancela una petición pendiente

La persona cierra un panel mientras espera su resultado. Conecta un controlador de cancelación a la petición.

<details><summary>Mostrar solución</summary>

`const c = new AbortController(); const pendiente = fetch(url, { signal: c.signal });`. En el cierre llama a `c.abort()` y maneja el rechazo de `pendiente` para distinguir la cancelación.

</details>
