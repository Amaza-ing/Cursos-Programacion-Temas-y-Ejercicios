# **Ejercicios - Tema 7: El Constructor y `ngOnInit` en Angular**

## **Instrucciones:**

A continuación, encontrarás ejercicios sobre el constructor y `ngOnInit` en Angular.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Uso del Constructor**

Crea un componente que inicialice una variable `message` en el constructor y la muestre en pantalla.

<details><summary>Mostrar solución</summary>

#### **Archivo: `example.component.ts`**

```ts
import { Component } from "@angular/core";

@Component({
  selector: "app-example",
  templateUrl: "./example.component.html",
})
export class ExampleComponent {
  message: string;

  constructor() {
    this.message = "Mensaje inicializado en el constructor";
  }
}
```

#### **Archivo: `example.component.html`**

```html
<p>{{ message }}</p>
```

</details>

---

### **Ejercicio 2: Uso de `ngOnInit`**

Modifica el componente para que el mensaje sea asignado en `ngOnInit` en lugar del constructor.

<details><summary>Mostrar solución</summary>

#### **Archivo: `example.component.ts`**

```ts
import { Component, OnInit } from "@angular/core";

@Component({
  selector: "app-example",
  templateUrl: "./example.component.html",
})
export class ExampleComponent implements OnInit {
  message: string;

  constructor() {
    this.message = "Mensaje inicializado en el constructor";
  }

  ngOnInit(): void {
    this.message = "Mensaje modificado en ngOnInit";
  }
}
```

</details>

---

### **Ejercicio 3: Diferenciar Constructor y `ngOnInit`**

Agrega `console.log()` en ambos métodos y observa el orden en que se ejecutan.

<details><summary>Mostrar solución</summary>

#### **Archivo: `example.component.ts`**

```ts
import { Component, OnInit } from "@angular/core";

@Component({
  selector: "app-example",
  templateUrl: "./example.component.html",
})
export class ExampleComponent implements OnInit {
  message: string;

  constructor() {
    console.log("Constructor ejecutado");
    this.message = "Mensaje desde el constructor";
  }

  ngOnInit(): void {
    console.log("ngOnInit ejecutado");
    this.message = "Mensaje desde ngOnInit";
  }
}
```

</details>

---

### **Ejercicio 4: Prueba con un retardo en `ngOnInit`**

Simula una carga de datos retardada utilizando `setTimeout()` dentro de `ngOnInit`.

<details><summary>Mostrar solución</summary>

#### **Archivo: `example.component.ts`**

```ts
import { Component, OnInit } from "@angular/core";

@Component({
  selector: "app-example",
  templateUrl: "./example.component.html",
})
export class ExampleComponent implements OnInit {
  message: string = "Cargando...";

  constructor() {}

  ngOnInit(): void {
    setTimeout(() => {
      this.message = "Datos cargados después de 3 segundos";
    }, 3000);
  }
}
```

#### **Archivo: `example.component.html`**

```html
<p>{{ message }}</p>
```

</details>

---

### Ejercicio 5. Lee la entrada inicial

El padre pasa `nombre="Mar"`. Prepara un saludo una sola vez cuando el valor de entrada ya esté disponible.

<details><summary>Mostrar solución</summary>

Declara `@Input() nombre = ''; saludo = '';` y en `ngOnInit()` asigna `this.saludo = 'Hola, ' + this.nombre`. Se verá «Hola, Mar».

</details>

---

### Ejercicio 6. Distingue creación y cambio

El padre cambia el nombre anterior a «Luz» después de crear el hijo. Predice si vuelve a ejecutarse `ngOnInit`.

<details><summary>Mostrar solución</summary>

Se ejecuta una sola vez por instancia. Una interpolación directa de `nombre` recogerá «Luz». El saludo guardado en la inicialización seguiría con «Mar».

</details>

---

### Ejercicio 7. Cuenta instancias

Coloca dos instancias de una ficha y registra un mensaje en cada `ngOnInit`. ¿Cuántos mensajes habrá tras la primera carga?

<details><summary>Mostrar solución</summary>

Uno por instancia, dos en total. Si eliminas y vuelves a crear una ficha con `@if` aparecerá otro mensaje.

</details>

---

### Ejercicio 8. Inyecta antes de usar

Un componente necesita un servicio `Agenda` y debe consultar el día inicial al crearse. Reparte las dos responsabilidades.

<details><summary>Mostrar solución</summary>

Inyecta `Agenda` en el constructor, por ejemplo `constructor(private agenda: Agenda) {}`. En `ngOnInit` llama a `this.agenda.diaInicial()` y guarda el resultado.

</details>

---

### Ejercicio 9. Interpreta el orden

Añade una marca «crear» en el constructor y «iniciar» en `ngOnInit`. Anota el orden para una instancia.

<details><summary>Mostrar solución</summary>

`console.log('crear')` precede a `console.log('iniciar')`. La segunda marca ocurre después de asignar las entradas iniciales.

</details>

---

### Ejercicio 10. Declara el contrato del hook

Un compañero escribió `ngOninit`. Haz visible la errata al comprobar los tipos.

<details><summary>Mostrar solución</summary>

Importa `OnInit`, declara `implements OnInit` y escribe `ngOnInit(): void`. La interfaz permite detectar el nombre mal escrito.

</details>
