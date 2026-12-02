# **Ejercicios - Tema 14: Uso del Router y `RouterLink` en Angular**

## **Instrucciones:**

A continuación, encontrarás ejercicios sobre cómo configurar rutas y navegar dentro de una SPA en Angular.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Configurar un Router con Rutas Básicas**

Define un enrutador con dos rutas: `home` y `about`, y haz que la aplicación arranque con `home`.

<details><summary>Mostrar solución</summary>

#### **Archivo: `app.routes.ts`**

```ts
import { Routes } from "@angular/router";

import { HomeComponent } from "./home/home.component";
import { AboutComponent } from "./about/about.component";

export const routes: Routes = [
  { path: "", redirectTo: "home", pathMatch: "full" },
  { path: "home", component: HomeComponent },
  { path: "about", component: AboutComponent },
];
```

</details>

---

### **Ejercicio 2: Crear Enlaces con `RouterLink`**

Añade a un componente el código necesario para incluir enlaces de navegación con `RouterLink` y a otro componente `<router-outlet>` para renderizar las páginas.

<details><summary>Mostrar solución</summary>

Importa `RouterOutlet` en el array `imports` del componente raíz y `RouterLink` en el de la cabecera. Incluye la cabecera en la plantilla del componente raíz e impórtala también si es un componente independiente.

#### **Archivo: `app.component.html`**

```html
<router-outlet></router-outlet>
```

#### **Archivo: `header.component.html`**

```html
<nav>
  <a routerLink="/">Inicio</a>
  <a routerLink="/about">Acerca de</a>
</nav>
```

</details>

---

### **Ejercicio 3: Crear una Ruta con Parámetros**

Crea una nueva ruta `/profile/:id` y un componente `ProfileComponent` que muestre el ID del usuario recibido por la URL.

<details><summary>Mostrar solución</summary>

#### **Archivo: `app.routes.ts`**

```ts
import { Routes } from "@angular/router";
import { HomeComponent } from "./home/home.component";
import { AboutComponent } from "./about/about.component";
import { ProfileComponent } from "./profile/profile.component";

export const routes: Routes = [
  { path: "", redirectTo: "home", pathMatch: "full" },
  { path: "home", component: HomeComponent },
  { path: "about", component: AboutComponent },
  { path: "profile/:id", component: ProfileComponent },
];
```

#### **Archivo: `profile.component.ts`**

```ts
import { AsyncPipe } from "@angular/common";
import { Component, inject } from "@angular/core";
import { ActivatedRoute } from "@angular/router";
import { map } from "rxjs";

@Component({
  selector: "app-profile",
  imports: [AsyncPipe],
  template: "<h1>Perfil de usuario: {{ userId$ | async }}</h1>",
})
export class ProfileComponent {
  userId$ = inject(ActivatedRoute).paramMap.pipe(map(params => params.get("id")));
}
```

#### **Archivo: `users.component.html`**

```html
<a routerLink="/profile/1">Ver Perfil de Usuario 1</a>
```

</details>

---

### **Ejercicio 4: Redirección de Rutas y Manejo de 404**

Configura el Router para que cualquier ruta no definida redirija a `home`.

<details><summary>Mostrar solución</summary>

#### **Archivo: `app.routes.ts`**

```ts
// Añade esta entrada al final del array routes de los ejercicios anteriores.
// La ruta "home" ya está definida en ese array.
const rutaDesconocida = { path: "**", redirectTo: "home" };
routes.push(rutaDesconocida);
```

</details>

---

### **Ejercicio 5: Establecer una Ruta Activa con `routerLinkActive`**

Añade una clase CSS para resaltar el enlace activo. Importa `RouterLink` y `RouterLinkActive` en el componente de la cabecera.

<details><summary>Mostrar solución</summary>

#### **Archivo: `header.component.html`**

```html
<nav>
  <a routerLink="/home" routerLinkActive="active">Inicio</a>
  <a routerLink="/about" routerLinkActive="active">Acerca de</a>
</nav>
```

#### **Archivo: `styles.css`**

```css
.active {
  font-weight: bold;
  color: blue;
}
```

</details>

---

### Ejercicio 6. Ordena rutas que se solapan

Tienes `salas/nueva` y `salas/:id`. Haz que «nueva» abra un formulario y no una ficha.

<details><summary>Mostrar solución</summary>

Sitúa la ruta literal antes de la paramétrica. Angular prueba el listado en orden y selecciona la primera coincidencia.

</details>

---

### Ejercicio 7. Evita una redirección demasiado amplia

Al visitar la raíz se debe ir a `agenda` sin interceptar las demás páginas.

<details><summary>Mostrar solución</summary>

Usa `{ path: '', redirectTo: 'agenda', pathMatch: 'full' }` para exigir que coincida todo el camino vacío.

</details>

---

### Ejercicio 8. Construye un enlace con un id

Desde una lista de salas enlaza la sala con código 17 sin concatenar manualmente las barras.

<details><summary>Mostrar solución</summary>

Importa `RouterLink` y usa `<a [routerLink]="['/salas', 17]">Sala 17</a>`. El destino es `/salas/17`.

</details>

---

### Ejercicio 9. Lee un parámetro cambiante

Desde `/salas/1` navegas a `/salas/2` con el mismo componente. ¿Cómo leerías el nuevo identificador?

<details><summary>Mostrar solución</summary>

Observa `ActivatedRoute.paramMap` y toma `p.get('id')` en cada emisión. Un valor leído exclusivamente de la instantánea inicial no sigue esos cambios.

</details>

---

### Ejercicio 10. Comprueba el destino desconocido

Define un componente de página ausente y predice qué sucede con `/zonas/inexistente`.

<details><summary>Mostrar solución</summary>

Añade `{ path: '**', component: NoEncontradaComponent }` al final. Las rutas válidas siguen resolviéndose antes del comodín.

</details>
