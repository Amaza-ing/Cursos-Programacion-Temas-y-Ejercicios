# **Ejercicios - Tema 6: Comunicación entre Componentes**

## **Instrucciones:**

A continuación, encontrarás 10 ejercicios prácticos sobre la comunicación entre componentes en Angular.

En los ejemplos que usan padre e hijo, guarda ambos componentes en la misma carpeta. El padre importa `ChildComponent` para poder usar `<app-child>` en su plantilla.

---

### **Ejercicio 1: Uso básico de `@Input()`**

Crea un componente hijo que reciba un mensaje desde el padre y lo muestre en pantalla.

<details><summary>Mostrar solución</summary>

#### **Archivo: `parent.component.ts`**

```ts
import { Component } from "@angular/core";
import { ChildComponent } from "./child.component";

@Component({
  selector: "app-parent",
  imports: [ChildComponent],
  templateUrl: "./parent.component.html",
})
export class ParentComponent {
  parentMsg: string = "Mensaje desde el padre";
}
```

#### **Archivo: `parent.component.html`**

```html
<app-child [message]="parentMsg"></app-child>
```

#### **Archivo: `child.component.ts`**

```ts
import { Component, Input } from "@angular/core";

@Component({
  selector: "app-child",
  templateUrl: "./child.component.html",
})
export class ChildComponent {
  @Input() message: string = "";
}
```

#### **Archivo: `child.component.html`**

```html
<p>Mensaje recibido: {{ message }}</p>
```

</details>

---

### **Ejercicio 2: Uso básico de `@Output()`**

Permite que un componente hijo envíe un mensaje al componente padre mediante eventos.

<details><summary>Mostrar solución</summary>

#### **Archivo: `child.component.ts`**

```ts
import { Component, EventEmitter, Output } from "@angular/core";

@Component({
  selector: "app-child",
  templateUrl: "./child.component.html",
})
export class ChildComponent {
  @Output() emittedMsg = new EventEmitter<string>();

  sendMsg() {
    this.emittedMsg.emit("Mensaje enviado desde el hijo");
  }
}
```

#### **Archivo: `child.component.html`**

```html
<button (click)="sendMsg()">Enviar mensaje al padre</button>
```

#### **Archivo: `parent.component.ts`**

```ts
import { Component } from "@angular/core";
import { ChildComponent } from "./child.component";

@Component({
  selector: "app-parent",
  imports: [ChildComponent],
  templateUrl: "./parent.component.html",
})
export class ParentComponent {
  receivedMsg: string = "";

  updateMsg(nuevoMensaje: string) {
    this.receivedMsg = nuevoMensaje;
  }
}
```

#### **Archivo: `parent.component.html`**

```html
<app-child (emittedMsg)="updateMsg($event)"></app-child>
<p>Mensaje recibido del hijo: {{ receivedMsg }}</p>
```

</details>

---

### **Ejercicio 3: Uso de `input()` con Signals**

Pasa un texto del padre al hijo. En el hijo, usa `input()` para leerlo como señal y mostrarlo en la plantilla.

<details><summary>Mostrar solución</summary>

#### **Archivo: `parent.component.html`**

```html
<app-child [message]="'Hola desde el padre con Signals'"></app-child>
```

#### **Archivo: `child.component.ts`**

```ts
import { Component, input } from "@angular/core";

@Component({
  selector: "app-child",
  templateUrl: "./child.component.html",
})
export class ChildComponent {
  message = input("");
}
```

#### **Archivo: `child.component.html`**

```html
<p>{{ message() }}</p>
```

</details>

---

### **Ejercicio 4: Enviar un evento con `output()`**

Crea un componente hijo que emita un evento al padre utilizando `output()`.

<details><summary>Mostrar solución</summary>

#### **Archivo: `child.component.ts`**

```ts
import { Component, output } from "@angular/core";

@Component({
  selector: "app-child",
  templateUrl: "./child.component.html",
})
export class ChildComponent {
  emittedMsg = output<string>();

  sendMsg() {
    this.emittedMsg.emit("Mensaje desde el hijo");
  }
}
```

#### **Archivo: `child.component.html`**

```html
<button (click)="sendMsg()">Enviar mensaje</button>
```

#### **Archivo: `parent.component.html`**

```html
<app-child (emittedMsg)="updateMsg($event)"></app-child>
<p>{{ receivedMsg }}</p>
```

#### **Archivo: `parent.component.ts`**

```ts
import { Component } from "@angular/core";
import { ChildComponent } from "./child.component";

@Component({
  selector: "app-parent",
  imports: [ChildComponent],
  templateUrl: "./parent.component.html",
})
export class ParentComponent {
  receivedMsg: string = "";

  updateMsg(nuevoMensaje: string) {
    this.receivedMsg = nuevoMensaje;
  }
}
```

</details>

---

### **Ejercicio 5: Comunicación bidireccional con Signals**

Crea una interacción donde el padre pueda actualizar el estado de un hijo y viceversa.

<details><summary>Mostrar solución</summary>

#### **Archivo: `child.component.ts`**

```ts
import { Component, input, output } from "@angular/core";

@Component({
  selector: "app-child",
  templateUrl: "./child.component.html",
})
export class ChildComponent {
  message = input("");
  emittedMsg = output<string>();

  updateMsg(texto: string) {
    this.emittedMsg.emit(texto);
  }
}
```

#### **Archivo: `child.component.html`**

```html
<label>Mensaje <input #editor [value]="message()" /></label>
<button (click)="updateMsg(editor.value)">Actualizar mensaje en el padre</button>
```

#### **Archivo: `parent.component.html`**

```html
<app-child [message]="parentMsg()" (emittedMsg)="parentMsg.set($event)"></app-child>
<p>Mensaje en el padre: {{ parentMsg() }}</p>
```

#### **Archivo: `parent.component.ts`**

```ts
import { Component, signal } from "@angular/core";
import { ChildComponent } from "./child.component";

@Component({
  selector: "app-parent",
  imports: [ChildComponent],
  templateUrl: "./parent.component.html",
})
export class ParentComponent {
  parentMsg = signal("");
}
```

</details>

---

### Ejercicio 6. Exige un identificador

Un hijo necesita siempre un identificador numérico. Haz que Angular detecte que el padre olvidó proporcionarlo.

<details><summary>Mostrar solución</summary>

Declara `id = input.required<number>()` con `input` importado de `@angular/core`. Usa `[id]="7"` en el padre y comprueba el diagnóstico si lo quitas.

</details>

---

### Ejercicio 7. Ofrece una entrada predeterminada

La tarjeta muestra «Libre» cuando el padre omite su etiqueta. Permite sobrescribirla con «Reservada».

<details><summary>Mostrar solución</summary>

Declara `estado = input('Libre')`. En el hijo usa `{{ estado() }}` y en una instancia del padre pasa `estado="Reservada"`.

</details>

---

### Ejercicio 8. Envía cuál se eligió

Dos fichas emiten una selección. Haz que el padre reciba el código numérico de la pulsada.

<details><summary>Mostrar solución</summary>

En la ficha declara `elegida = output<number>()` y emite `elegida.emit(7)` para el código 7. El padre usa `(elegida)="seleccion = $event"`.

</details>

---

### Ejercicio 9. Distingue literal y expresión

Una entrada `cantidad` requiere un número. Envía el valor tres desde la plantilla del padre.

<details><summary>Mostrar solución</summary>

Escribe `[cantidad]="3"`. Los corchetes evalúan la expresión numérica. Con `cantidad="3"` se entrega texto si la entrada no transforma el atributo.

</details>

---

### Ejercicio 10. Deriva un valor en el hijo

Una ficha recibe `precio = input.required<number>()`. Muestra el doble sin cambiar el precio del padre.

<details><summary>Mostrar solución</summary>

En el template usa `{{ precio() * 2 }}`. Si el padre pasa 6, la ficha muestra 12 y el valor del padre sigue siendo 6.

</details>
