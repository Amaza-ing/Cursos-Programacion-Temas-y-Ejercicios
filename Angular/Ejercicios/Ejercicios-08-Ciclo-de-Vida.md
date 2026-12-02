# **Ejercicios - Tema 8: Ciclo de Vida Completo de los Componentes en Angular**

## **Instrucciones:**

A continuación, encontrarás ejercicios sobre los hooks del ciclo de vida en Angular.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Uso de `ngOnChanges()`**

Crea un componente hijo que detecte cambios en una propiedad recibida del componente padre.

<details><summary>Mostrar solución</summary>

#### **Archivo: `child.component.ts`**

```ts
import { Component, Input, OnChanges, SimpleChanges } from "@angular/core";

@Component({
  selector: "app-child",
  templateUrl: "./child.component.html",
})
export class ChildComponent implements OnChanges {
  @Input() data: string = "";

  ngOnChanges(changes: SimpleChanges): void {
    console.log("ngOnChanges ejecutado:", changes);
  }
}
```

#### **Archivo: `parent.component.html`**

```html
<input [(ngModel)]="message" placeholder="Escribe algo" />
<app-child [data]="message"></app-child>
```

</details>

---

### **Ejercicio 2: Uso de `ngOnInit()`**

Inicializa un valor en `ngOnInit()` y muéstralo en la plantilla.

<details><summary>Mostrar solución</summary>

#### **Archivo: `example.component.ts`**

```ts
import { Component, OnInit } from "@angular/core";

@Component({
  selector: "app-example",
  templateUrl: "./example.component.html",
})
export class ExampleComponent implements OnInit {
  message: string = "";

  ngOnInit(): void {
    this.message = "Componente inicializado en ngOnInit";
  }
}
```

#### **Archivo: `example.component.html`**

```html
<p>{{ message }}</p>
```

</details>

---

### **Ejercicio 3: Uso de `ngDoCheck()`**

Implementa `ngDoCheck()` para detectar cambios manualmente.

<details><summary>Mostrar solución</summary>

#### **Archivo: `example.component.ts`**

```ts
import { Component, DoCheck } from "@angular/core";

@Component({
  selector: "app-example",
  templateUrl: "./example.component.html",
})
export class ExampleComponent implements DoCheck {
  counter: number = 0;

  ngDoCheck(): void {
    console.log("ngDoCheck ejecutado, contador:", this.counter);
  }
}
```

</details>

---

### **Ejercicio 4: Uso de `ngAfterViewInit()`**

Modifica el color de un elemento HTML usando `ngAfterViewInit()`.

<details><summary>Mostrar solución</summary>

#### **Archivo: `example.component.ts`**

```ts
import { Component, AfterViewInit, ViewChild, ElementRef } from "@angular/core";

@Component({
  selector: "app-example",
  templateUrl: "./example.component.html",
})
export class ExampleComponent implements AfterViewInit {
  @ViewChild("title") title!: ElementRef;

  ngAfterViewInit(): void {
    this.title.nativeElement.style.color = "blue";
  }
}
```

#### **Archivo: `example.component.html`**

```html
<h1 #title>Título modificado en AfterViewInit</h1>
```

</details>

---

### **Ejercicio 5: Uso de `ngOnDestroy()`**

Ejecuta una acción antes de que el componente sea destruido.

<details><summary>Mostrar solución</summary>

#### **Archivo: `example.component.ts`**

```ts
import { Component, OnDestroy } from "@angular/core";

@Component({
  selector: "app-example",
  templateUrl: "./example.component.html",
})
export class ExampleComponent implements OnDestroy {
  ngOnDestroy(): void {
    console.log("Componente destruido");
  }
}
```

</details>

---

### Ejercicio 6. Compara dos valores de entrada

Una entrada `turno` cambia de «A» a «B». Recupera ambos valores en `ngOnChanges`.

<details><summary>Mostrar solución</summary>

En `ngOnChanges(cambios: SimpleChanges)` lee `cambios['turno'].previousValue` y `currentValue` cuando exista esa entrada. En el segundo cambio obtendrás A y B.

</details>

---

### Ejercicio 7. Reconoce la primera asignación

Distingue la creación de la ficha de una actualización posterior de su entrada `id`.

<details><summary>Mostrar solución</summary>

Consulta `cambios['id']?.firstChange` en `ngOnChanges`. Será verdadero en la primera asignación y falso en las siguientes.

</details>

---

### Ejercicio 8. Sitúa una consulta a la vista

Una referencia `@ViewChild` dinámica apunta a un campo que siempre está en la plantilla. ¿En qué momento puedes leerlo tras la creación?

<details><summary>Mostrar solución</summary>

En `ngAfterViewInit` la vista ya está inicializada y puedes consultar la referencia al campo.

</details>

---

### Ejercicio 9. Detén un reloj

El componente guarda en `reloj` el valor devuelto por `setInterval`. Evita que siga escribiendo cuando se elimine su vista.

<details><summary>Mostrar solución</summary>

Implementa `ngOnDestroy() { clearInterval(this.reloj); }`. Oculta el componente con `@if` y comprueba que cesan los mensajes.

</details>

---

### Ejercicio 10. Separa contenido y vista

Una tarjeta proyecta un título con `ng-content` y también tiene un botón propio. Relaciona cada parte con el hook de inicialización correspondiente.

<details><summary>Mostrar solución</summary>

El título proyectado se puede consultar tras `ngAfterContentInit`. El botón de la plantilla del componente pertenece a la vista, disponible en `ngAfterViewInit`.

</details>
