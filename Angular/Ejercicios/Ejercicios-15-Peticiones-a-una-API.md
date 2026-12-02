# **Ejercicios - Tema 15: Realización de Peticiones HTTP con `HttpClient`**

## **Instrucciones:**

A continuación, encontrarás ejercicios sobre cómo realizar peticiones HTTP en Angular usando `HttpClient`.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Realizar una Petición GET**

Crea un servicio `UserService` que realice una petición GET para obtener una lista de usuarios desde `https://jsonplaceholder.typicode.com/users`.

<details><summary>Mostrar solución</summary>

#### **Archivo: `user.service.ts`**

```ts
import { Injectable } from "@angular/core";
import { HttpClient } from "@angular/common/http";
import { Observable } from "rxjs";

@Injectable({ providedIn: "root" })
export class UserService {
  apiUrl = "https://jsonplaceholder.typicode.com/users";
  users: any[] = [];

  constructor(private http: HttpClient) {}

  getUsers(): Observable<any[]> {
    return this.http.get<any[]>(this.apiUrl);
  }
}
```

#### **Archivo: `user.component.ts`**

```ts
import { Component, OnInit } from "@angular/core";
import { UserService } from "./user.service";

@Component({
  selector: "app-user",
  templateUrl: "./user.component.html",
})
export class UserComponent implements OnInit {
  constructor(public UserService: UserService) {}

  ngOnInit(): void {
    this.getUsers();
  }

  getUsers() {
    this.UserService.getUsers().subscribe({
      next: (data) => {
        console.log(data);
        this.UserService.users = data;
      },
      error: (e) => {
        console.error(e);
      },
    });
  }
}
```

#### **Archivo: `user.component.html`**

```html
<h2>Usuarios</h2>
<ul>
  @for (user of UserService.users; track user.id) {
  <li>{{ user.name }}</li>
  }
</ul>
```

</details>

---

### **Ejercicio 2: Realizar una Petición POST**

Crea un formulario para agregar un nuevo usuario usando una petición POST.

<details><summary>Mostrar solución</summary>

#### **Archivo: `user.service.ts`**

```ts
addUser(user: { name: string; email: string }): Observable<any> {
  return this.http.user(this.apiUrl, user);
}
```

#### **Archivo: `user.component.ts`**

```ts
newUser = { name: '', email: '' };

addNewUser() {
  this.UserService.addUser(this.newUser).subscribe({
    next: (response) => {
      console.log('Nuevo usuario añadido:', response);
      this.UserService.users.push(response);
    },
    error: (e) => {
      console.error(e);
    }
  });
}
```

#### **Archivo: `user.component.html`**

```html
<h2>Añadir Nuevo Usuario</h2>
<input [(ngModel)]="newUser.name" placeholder="Nombre" />
<input [(ngModel)]="newUser.email" placeholder="email" />
<button (click)="addNewUser()">Agregar</button>
```

</details>

---

### **Ejercicio 3: Realizar una Petición PUT**

Actualiza un usuario existente usando una petición PUT.

<details><summary>Mostrar solución</summary>

#### **Archivo: `user.service.ts`**

```ts
updateUser(id: number, user: { name: string; email: string }): Observable<any> {
  return this.http.put(`${this.apiUrl}/${id}`, user);
}
```

#### **Archivo: `user.component.ts`**

```ts
updateExistingUser() {
  const updatedUser = { name: 'Nombre Actualizado', email: 'Email Actualizado' };
  this.UserService.updateUser(1, updatedUser).subscribe({
    next: (response) => {
      console.log('Usuario actualizado:', response);
    },
    error: (e) => {
      console.error(e);
    }
  });
}
```

#### **Archivo: `user.component.html`**

```html
<button (click)="updateExistingUser()">Actualizar Usuario</button>
```

</details>

---

### **Ejercicio 4: Realizar una Petición DELETE**

Elimina un usuario existente usando una petición DELETE.

<details><summary>Mostrar solución</summary>

#### **Archivo: `user.service.ts`**

```ts
deleteUser(id: number): Observable<any> {
  return this.http.delete(`${this.apiUrl}/${id}`);
}
```

#### **Archivo: `user.component.ts`**

```ts
deleteUser(id: number) {
  this.UserService.deleteUser(id).subscribe({
    next: () => {
      console.log(`Usuario con ID ${id} eliminado.`);
      this.UserService.users = this.UserService.users.filter(user => user.id !== id);
    },
    error: (e) => {
      console.error(e);
    }
  });
}
```

#### **Archivo: `user.component.html`**

```html
<ul>
  @for (user of UserService.users; track user.id) {
  <li>
    {{ user.name }}
    <button (click)="deleteUser(user.id)">Eliminar</button>
  </li>
  }
</ul>
```

</details>

---

### Ejercicio 5. Tipa la respuesta

La API de salas devuelve objetos con `id` numérico y `nombre`. Declara una petición que espere esa lista.

<details><summary>Mostrar solución</summary>

Con `interface Sala { id: number; nombre: string }` usa `this.http.get<Sala[]>('/api/salas')`. La anotación describe la forma esperada.

</details>

---

### Ejercicio 6. Activa la petición

Una llamada a `http.get` está preparada y en la pestaña Red no aparece nada. Haz que la vista consuma una vez el resultado.

<details><summary>Mostrar solución</summary>

Suscríbete con `this.http.get<Sala[]>('/api/salas').subscribe(salas => this.salas = salas)` o utiliza `async` en la plantilla.

</details>

---

### Ejercicio 7. Envía un filtro

Solicita a `/api/salas` solo las salas de la planta 2 usando parámetros de consulta.

<details><summary>Mostrar solución</summary>

`this.http.get<Sala[]>('/api/salas', { params: { planta: '2' } })` produce una petición cuya consulta incluye `planta=2` al suscribirse.

</details>

---

### Ejercicio 8. Separa vacío y error

Una consulta puede devolver `[]` o fallar con 503. Distingue los dos casos en el componente.

<details><summary>Mostrar solución</summary>

En `subscribe({ next: salas => this.salas = salas, error: () => this.aviso = 'Servicio no disponible' })` el array vacío pasa por `next`. Presenta el aviso solo en la rama de error.

</details>

---

### Ejercicio 9. Recupera el estado HTTP

Necesitas saber si un alta obtiene el estado 201 además de la sala creada. Solicita la respuesta completa.

<details><summary>Mostrar solución</summary>

Usa `this.http.post<Sala>('/api/salas', datos, { observe: 'response' })`. Al suscribirte puedes consultar `respuesta.status` y `respuesta.body`.

</details>

---

### Ejercicio 10. Configura el cliente standalone

Un proyecto standalone no puede inyectar `HttpClient`. Identifica el proveedor necesario.

<details><summary>Mostrar solución</summary>

Añade `provideHttpClient()` a los `providers` de la configuración de aplicación. Impórtalo desde `@angular/common/http`.

</details>
