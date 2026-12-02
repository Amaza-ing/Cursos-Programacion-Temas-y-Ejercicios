# **Ejercicios - Tema 12: Fetch a una API usando async/await**

A continuación, encontrarás 10 ejercicios prácticos sobre cómo hacer peticiones a una API externa usando `fetch` y `async/await` en Vue.

Intenta resolverlos antes de consultar la solución.

---

## **Ejercicio 1: Obtener y mostrar una lista de usuarios**

Crea un componente `UserList.vue` que haga una petición a `https://jsonplaceholder.typicode.com/users` al montarse, y muestre el nombre de cada usuario en una lista.

<details><summary>Mostrar Solución</summary>

`UserList.vue`

```vue
<script setup>
import { ref, onMounted } from "vue";

const users = ref([]);

async function fetchUsers() {
  const response = await fetch("https://jsonplaceholder.typicode.com/users");
  users.value = await response.json();
}

onMounted(() => {
  fetchUsers();
});
</script>

<template>
  <ul>
    <li v-for="user in users" :key="user.id">{{ user.name }}</li>
  </ul>
</template>

<style scoped>
ul {
  padding: 0;
  list-style: none;
}
</style>
```

</details>

---

## **Ejercicio 2: Mostrar estado de carga mientras se obtienen posts**

Crea un componente `PostLoader.vue` que haga un fetch a `https://jsonplaceholder.typicode.com/posts`, y mientras carga, muestre el mensaje "Cargando posts...".

<details><summary>Mostrar Solución</summary>

`PostLoader.vue`

```vue
<script setup>
import { ref, onMounted } from "vue";

const posts = ref([]);
const isLoading = ref(true);

async function fetchPosts() {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts");
  posts.value = await response.json();
  isLoading.value = false;
}

onMounted(fetchPosts);
</script>

<template>
  <div>
    <p v-if="isLoading">Cargando posts...</p>
    <ul v-else>
      <li v-for="post in posts" :key="post.id">{{ post.title }}</li>
    </ul>
  </div>
</template>

<style scoped>
ul {
  padding: 0;
  list-style: none;
}
</style>
```

</details>

---

## **Ejercicio 3: Manejar errores al obtener datos de una API**

Crea un componente `ErrorHandler.vue` que intente hacer fetch a `https://api.fakeurl.com/data`, y si falla, muestre un mensaje de error.

<details><summary>Mostrar Solución</summary>

`ErrorHandler.vue`

```vue
<script setup>
import { ref, onMounted } from "vue";

const data = ref(null);
const error = ref(null);

async function fetchData() {
  try {
    const response = await fetch("https://api.fakeurl.com/data");
    if (!response.ok) {
      throw new Error("Error al cargar los datos");
    }
    data.value = await response.json();
  } catch (err) {
    error.value = err.message;
  }
}

onMounted(fetchData);
</script>

<template>
  <div>
    <p v-if="error" class="error">{{ error }}</p>
    <p v-else-if="data">Datos cargados correctamente</p>
  </div>
</template>

<style scoped>
.error {
  color: red;
}
</style>
```

</details>

---

## **Ejercicio 4: Botón para refrescar datos manualmente**

Crea un componente `RefreshableList.vue` que obtenga una lista de posts al montarse y tenga un botón para volver a hacer el fetch.

<details><summary>Mostrar Solución</summary>

`RefreshableList.vue`

```vue
<script setup>
import { ref, onMounted } from "vue";

const posts = ref([]);

async function fetchPosts() {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/posts?_limit=5",
  );
  posts.value = await response.json();
}

onMounted(fetchPosts);
</script>

<template>
  <div>
    <button @click="fetchPosts">Refrescar</button>
    <ul>
      <li v-for="post in posts" :key="post.id">{{ post.title }}</li>
    </ul>
  </div>
</template>

<style scoped>
button {
  margin-bottom: 10px;
}
</style>
```

</details>

---

## Ejercicio 5. Reconoce una respuesta HTTP fallida

La API devuelve 404 con un cuerpo JSON. Evita tratar ese cuerpo como una sala válida.

<details><summary>Mostrar solución</summary>

Después de `const r = await fetch(url)`, comprueba `if (!r.ok) throw new Error('HTTP ' + r.status)` antes de asignar `await r.json()`.

</details>

---

## Ejercicio 6. Distingue una lista vacía

Una petición correcta devuelve `[]`. Muestra «Sin salas» cuando haya terminado de cargar.

<details><summary>Mostrar solución</summary>

Renderiza primero los estados de carga y error. Después usa `v-if="salas.length === 0"` para el mensaje de vacío y `v-else` para la lista.

</details>

---

## Ejercicio 7. Cancela al desmontar

Una vista inicia una consulta que ya no se necesita al abandonarla. Cancela la petición pendiente.

<details><summary>Mostrar solución</summary>

Crea `const ctrl = new AbortController()` y pasa `{ signal: ctrl.signal }` a `fetch`. Registra `onUnmounted(() => ctrl.abort())` y trata el rechazo por cancelación.

</details>

---

## Ejercicio 8. Recupera el botón tras un fallo

El botón de refresco se desactiva al cargar y queda bloqueado si falla la red. Corrige el ciclo de carga.

<details><summary>Mostrar solución</summary>

Pon `cargando.value = true` antes de la petición y `cargando.value = false` en `finally`. Muestra el fallo desde `catch`.

</details>

---

## Ejercicio 9. Distingue dos selecciones rápidas

Una consulta de la sala A termina después de la de B. La pantalla debe conservar B.

<details><summary>Mostrar solución</summary>

Guarda un id de solicitud por carga y publica el resultado solo si sigue siendo el actual. Otra solución es cancelar A cuando se selecciona B.

</details>

---

## Ejercicio 10. Separa transporte y presentación

Dos vistas consultan las mismas salas. Evita duplicar la petición y describe cómo comprobar que comparten los datos.

<details><summary>Mostrar solución</summary>

Guarda la lista y una acción `cargarSalas` en Pinia. Ambas vistas leen el mismo store. Tras llamar a la acción desde una, ambas deben reflejar la lista recibida.

</details>
