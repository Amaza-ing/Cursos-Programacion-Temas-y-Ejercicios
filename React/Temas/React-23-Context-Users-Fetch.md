# **Tema 23: Users, Fetch y Context**

## **1. Introducción**

En aplicaciones reales es muy común combinar **usuarios**, **peticiones a APIs** y **Context**. Por ejemplo:

- Cargar usuarios desde una API.
- Guardarlos en un estado global.
- Acceder a esos usuarios desde cualquier componente.

En este tema aprenderás a:

- Gestionar usuarios con Context.
- Cargar datos con Fetch (o Axios) dentro de un Provider.
- Compartir datos y funciones globalmente.
- Mantener una arquitectura clara y escalable.

---

## **2. Problema a resolver**

Sin Context:

- Cada componente hace su propio fetch.
- Se repite lógica.
- El estado se fragmenta.

Con Context:

- El proveedor comparte una sola lista entre los consumidores. La petición se inicia al montar el proveedor, y un montaje nuevo o la comprobación de desarrollo de `StrictMode` puede iniciarla de nuevo.
- Los datos se comparten.
- Los componentes solo consumen lo que necesitan.

---

## **3. Arquitectura recomendada**

Estructura típica:

```txt
src/
 ├─ context/
 │   └─ UsersContext.jsx
 ├─ pages/
 │   ├─ Users.jsx
 │   └─ UserDetail.jsx
 ├─ components/
 │   └─ UsersList.jsx
```

---

## **4. Crear el UsersContext**

Creamos el contexto que compartirá los usuarios.

```js
import { createContext } from "react";

const UsersContext = createContext();

export default UsersContext;
```

---

## **5. Crear el UsersProvider con Fetch**

El Provider se encarga de:

- Hacer la petición a la API.
- Guardar los usuarios en estado.
- Gestionar `loading` y `error`.

```js
import { useEffect, useState } from "react";
import UsersContext from "./UsersContext";

function UsersProvider({ children }) {
  const [users, setUsers] = useState([]);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let ignore = false;
    const loadUsers = async () => {
      try {
        setIsLoading(true);
        setError(null);

        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users"
        );
        if (!response.ok) throw new Error("Request failed");

        const data = await response.json();
        if (!ignore) setUsers(data);
      } catch (err) {
        if (!ignore) setError(err.message);
      } finally {
        if (!ignore) setIsLoading(false);
      }
    };

    loadUsers();
    return () => { ignore = true; };
  }, []);

  return (
    <UsersContext.Provider value={{ users, isLoading, error }}>
      {children}
    </UsersContext.Provider>
  );
}

export default UsersProvider;
```

---

## **6. Envolver la app con el Provider**

```js
import UsersProvider from "./context/UsersProvider";

function App() {
  return (
    <UsersProvider>
      <Routes />
    </UsersProvider>
  );
}

export default App;
```

Ahora cualquier componente puede acceder a los usuarios.

---

## **7. Consumir usuarios desde Context**

Ejemplo de lista de usuarios:

```js
import { useContext } from "react";
import UsersContext from "../context/UsersContext";

function UsersList() {
  const { users, isLoading, error } = useContext(UsersContext);

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}

export default UsersList;
```

---

## **8. Compartir funciones en Context**

Para que un formulario pueda añadir un usuario a la lista, declara `addUser` dentro de `UsersProvider`, antes de su `return`. Después inclúyela en el valor que reciben los componentes hijos.

```js
const addUser = (newUser) => {
  setUsers((prevUsers) => [...prevUsers, newUser]);
};
```

Sustituye el contenido del `return` del proveedor por este elemento.

```jsx
<UsersContext.Provider value={{ users, isLoading, error, addUser }}>
  {children}
</UsersContext.Provider>
```

El cambio se refleja en los componentes que consumen el mismo proveedor. Para conservarlo después de recargar la página, también habría que guardarlo.

---

## **9. Context + rutas paramétricas (detalle de usuario)**

En una página de detalle:

```js
import { useParams } from "react-router-dom";
import { useContext } from "react";
import UsersContext from "../context/UsersContext";

function UserDetail() {
  const { id } = useParams();
  const { users, isLoading, error } = useContext(UsersContext);

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;
  const user = users.find((u) => u.id === Number(id));

  if (!user) return <p>User not found</p>;

  return <h2>{user.name}</h2>;
}

export default UserDetail;
```

No hace falta hacer un nuevo fetch.

---

## **10. Errores típicos**

### **10.1. Hacer fetch en cada componente**

Duplica lógica y llamadas.

### **10.2. Context demasiado grande**

Mejor varios contextos pequeños.

### **10.3. No manejar loading/error**

Siempre deben existir.

---

## **11. Buenas prácticas**

- Haz el fetch en el Provider.
- Comparte solo lo necesario.
- Separa Context por dominio (users, auth, settings).
- Mantén Providers simples y predecibles.

---

[![Context Users Login/Logout](https://img.youtube.com/vi/nJzRGHUBK8o/0.jpg)](https://www.youtube.com/watch?v=nJzRGHUBK8o&list=PLzA2VyZwsq_-dE3Jvunglxq8a6UcH6gnF)

---

[![Fetch & Context](https://img.youtube.com/vi/P3Pt-VuWV4w/0.jpg)](https://www.youtube.com/watch?v=P3Pt-VuWV4w&list=PLzA2VyZwsq_-dE3Jvunglxq8a6UcH6gnF)

---

En el siguiente tema profundizarás en **optimización con React Memo**.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-23.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/React/Temas/React-23-Context-Users-Fetch)
