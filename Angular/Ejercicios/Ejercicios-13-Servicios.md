# **Ejercicios - Tema 13: Servicios en Angular y Gestión del Estado Global**

## **Instrucciones:**

A continuación, encontrarás ejercicios sobre cómo usar servicios y gestionar el estado global en Angular.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Crear un Servicio**

Crea un servicio `CounterService` que almacene un contador y permita incrementarlo y reiniciarlo.

<details><summary>Mostrar solución</summary>

#### **Archivo: `counter.service.ts`**

```ts
import { Injectable } from "@angular/core";

@Injectable({ providedIn: "root" })
export class CounterService {
  counter = 0;

  increment() {
    this.counter++;
  }

  reset() {
    this.counter = 0;
  }
}
```

Usando signals:

#### **Archivo: `counter.service.ts`**

```ts
import { Injectable, signal } from "@angular/core";

@Injectable({ providedIn: "root" })
export class CounterService {
  counter = signal(0);

  increment() {
    this.counter.update((value) => value + 1);
  }

  reset() {
    this.counter.set(0);
  }
}
```

</details>

---

### **Ejercicio 2: Usar un Servicio en un Componente**

Crea un componente `CounterComponent` que muestre el valor del contador y permita incrementarlo y reiniciarlo usando `CounterService`.

<details><summary>Mostrar solución</summary>

#### **Archivo: `counter.component.ts`**

```ts
import { CounterService } from "./counter.service";

@Component({
  selector: "app-counter",
})
export class CounterComponent {
  constructor(public counterService: CounterService) {}
}
```

#### **Archivo: `counter.component.html`**

```html
<p>Contador: {{ counterService.counter }}</p>
<button (click)="counterService.increment()">Incrementar</button>
<button (click)="counterService.reset()">Reiniciar</button>
```

</details>

---

### **Ejercicio 3: Crear un Servicio para Almacenar Usuarios**

Crea un servicio `UserService` que maneje una lista de usuarios y permita agregar nuevos usuarios.

<details><summary>Mostrar solución</summary>

#### **Archivo: `user.service.ts`**

```ts
import { Injectable, signal } from "@angular/core";

@Injectable({ providedIn: "root" })
export class UserService {
  users = signal([
    { id: 1, name: "Juan" },
    { id: 2, name: "Ana" },
  ]);

  addUser(name: string) {
    this.users.update((users) => [...users, { id: users.length + 1, name }]);
  }
}
```

</details>

---

### **Ejercicio 4: Mostrar Usuarios en un Componente**

Crea un componente `UserComponent` que muestre la lista de usuarios y permita agregar nuevos.

<details><summary>Mostrar solución</summary>

#### **Archivo: `user.component.ts`**

```ts
import { UserService } from "./user.service";

@Component({
  selector: "app-user",
})
export class UserComponent {
  constructor(public userService: UserService) {}
}
```

#### **Archivo: `user.component.html`**

```html
<ul>
  @for (user of userService.users(); track user.id) {
  <li>{{ user.name }}</li>
  }
</ul>
<input #userName type="text" placeholder="Nuevo usuario" />
<button (click)="userService.addUser(userName.value); userName.value = ''">
  Agregar Usuario
</button>
```

</details>

---

### Ejercicio 5. Comparte una selección

Dos componentes deben leer la misma sala seleccionada. ¿Dónde proporcionarías el servicio para compartirla?

<details><summary>Mostrar solución</summary>

Usa `@Injectable({ providedIn: 'root' })` en el servicio e inyéctalo en ambos. Evita volver a declararlo en los `providers` de cada componente.

</details>

---

### Ejercicio 6. Aísla dos borradores

Cada editor de una página necesita su propio servicio `Borrador`. Comprueba que escribir en uno no altera el otro.

<details><summary>Mostrar solución</summary>

Añade `providers: [Borrador]` al componente editor. Cada instancia y su subárbol reciben su proveedor local.

</details>

---

### Ejercicio 7. Encapsula una modificación

Un servicio lleva la cuenta de entradas. Expón una acción que añada una y un método que permita consultar la cuenta.

<details><summary>Mostrar solución</summary>

En la clase usa `private total = 0; anotar() { this.total++; } leer() { return this.total; }`. Dos llamadas a `anotar` dejan `leer()` en 2.

</details>

---

### Ejercicio 8. Inyecta sin constructor explícito

Recupera el servicio `Agenda` en un campo de un componente standalone.

<details><summary>Mostrar solución</summary>

Importa `inject` desde `@angular/core` y declara `private agenda = inject(Agenda);` dentro de la clase del componente.

</details>

---

### Ejercicio 9. Reinicia un dato común

Un servicio raíz mantiene `sala = 'Norte'`. Dale una operación para volver a la selección inicial después de elegir «Sur».

<details><summary>Mostrar solución</summary>

`restablecer() { this.sala = 'Norte'; }`. Dos componentes que lean esa propiedad de la misma instancia obtendrán «Norte».

</details>

---

### Ejercicio 10. Prueba el servicio por separado

Para un servicio de contador sin dependencias, comprueba el saldo después de dos altas sin crear vistas.

<details><summary>Mostrar solución</summary>

Crea `const contador = new ContadorService();`, invoca dos veces `anotar()` y comprueba `expect(contador.leer()).toBe(2)`.

</details>
