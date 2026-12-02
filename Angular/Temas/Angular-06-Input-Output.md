# **Tema 6: Comunicación entre Componentes en Angular**

## **1. Introducción**

En Angular, la comunicación entre componentes es clave para la construcción de aplicaciones escalables. Existen varias formas de pasar datos entre componentes, pero las más comunes son:

- `@Input()` y `@Output()`, que permiten la comunicación entre un componente padre y un componente hijo.
- Las funciones `input()` y `output()`, estables desde Angular 19. La primera declara una entrada de tipo señal y la segunda un emisor de eventos.

En este tema, exploraremos cómo utilizar estas técnicas para la comunicación entre componentes.

---

## **2. Comunicación con `@Input()`**

La directiva `@Input()` permite que un componente hijo reciba datos desde su componente padre.

### **Ejemplo de `@Input()`**

#### **Archivo: `child.component.ts`**

```ts
import { Component, Input } from "@angular/core";

@Component({
  selector: "app-child",
  templateUrl: "./child.component.html",
})
export class ChildComponent {
  @Input()
  message: string = "";
}
```

#### **Archivo: `child.component.html`**

```html
<p>Mensaje recibido: {{ message }}</p>
```

#### **Archivo: `parent.component.ts`**

```ts
import { Component } from "@angular/core";
import { ChildComponent } from "../child/child.component";

@Component({
  selector: "app-parent",
  imports: [ChildComponent],
  templateUrl: "./parent.component.html",
})
export class ParentComponent {
  parentMsg: string = "Hola desde el componente padre";
}
```

#### **Archivo: `parent.component.html`**

```html
<app-child [message]="parentMsg"></app-child>
```

Por supuesto, se pueden pasar cualquier tipo de datos, no solamente strings. Se pueden pasar tambien objetos y cualquier otro tipo de dato.

---

[![@Input](https://img.youtube.com/vi/UgrlXyxxfUc/0.jpg)](https://www.youtube.com/watch?v=UgrlXyxxfUc&list=PLzA2VyZwsq_9cD3JIxBymaIVyef07PJ-y)

---

## **3. Comunicación con `@Output()`**

La directiva `@Output()` permite que un componente hijo envíe datos al componente padre mediante eventos.

### **Ejemplo de `@Output()`**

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
    this.emittedMsg.emit("Mensaje desde el hijo");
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
import { ChildComponent } from "../child/child.component";

@Component({
  selector: "app-parent",
  imports: [ChildComponent],
  templateUrl: "./parent.component.html",
})
export class ParentComponent {
  receivedMsg: string = "";

  updateMsg(newMsg: string) {
    this.receivedMsg = newMsg;
  }
}
```

#### **Archivo: `parent.component.html`**

```html
<app-child (emittedMsg)="updateMsg($event)"></app-child>
<p>Mensaje recibido del hijo: {{ receivedMsg }}</p>
```

---

[![@Output](https://img.youtube.com/vi/8dQ_Kt7V6Dg/0.jpg)](https://www.youtube.com/watch?v=8dQ_Kt7V6Dg&list=PLzA2VyZwsq_9cD3JIxBymaIVyef07PJ-y)

---

## **4. Comunicación con `input()` y `output()`**

En Angular 17.1 y 17.3 se introdujeron, respectivamente, `input()` y `output()` (estables desde Angular 19), dos formas de declarar la comunicación del componente. La entrada se lee con `message()` y la salida se emite con `.emit()`.

### **Ejemplo de `input()`**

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

[![input signal](https://img.youtube.com/vi/3Jg9OYIqdSA/0.jpg)](https://www.youtube.com/watch?v=3Jg9OYIqdSA&list=PLzA2VyZwsq_9cD3JIxBymaIVyef07PJ-y)

### **Ejemplo de `output()`**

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
    this.emittedMsg.emit("Mensaje desde el hijo con Signals");
  }
}
```

#### **Archivo: `parent.component.html`**

```html
<app-child (emittedMsg)="updateMsg($event)"></app-child>
```

#### **Archivo: `parent.component.ts`**

```ts
import { Component } from "@angular/core";
import { ChildComponent } from "../child/child.component";

@Component({
  selector: "app-parent",
  imports: [ChildComponent],
  templateUrl: "./parent.component.html",
})
export class ParentComponent {
  receivedMsg: string = "";

  updateMsg(newMsg: string) {
    this.receivedMsg = newMsg;
  }
}
```

[![output signal](https://img.youtube.com/vi/y5qUAE3ruP8/0.jpg)](https://www.youtube.com/watch?v=y5qUAE3ruP8&list=PLzA2VyZwsq_9cD3JIxBymaIVyef07PJ-y)

---

## **5. Comparación entre `@Input/@Output` y `input()/output()`**

| Operación | Decoradores | Funciones de inicialización |
| --- | --- | --- |
| Leer la entrada | `message` | `message()` |
| Declarar la salida | `@Output() emittedMsg = new EventEmitter<string>()` | `emittedMsg = output<string>()` |
| Enviar el evento | `emittedMsg.emit(texto)` | `emittedMsg.emit(texto)` |

---

## **6. Conclusión**

- `@Input()` y `@Output()` son la forma clásica de comunicación entre componentes en Angular.
- El padre actualiza la entrada mediante un enlace y escucha la salida con `(emittedMsg)`. En los ejemplos se supone que `parent` y `child` son carpetas hermanas.

---

En el próximo tema, exploraremos el **constructor y el ngOnInit** y cómo influyen en el ciclo de vida del componente

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-06-Input-Output.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/Angular/Temas/Angular-06-Input-Output)
