# **Ejercicios - Tema 11: Creación y Validación de Formularios con `ngModel`**

## **Instrucciones:**

A continuación, encontrarás ejercicios sobre el uso de `ngModel` en formularios Angular.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Capturar Datos con `ngModel`**

Crea un formulario simple con un campo de texto y un botón que muestre el valor ingresado en consola.

<details><summary>Mostrar solución</summary>

#### **Archivo: `form.component.ts`**

```ts
import { FormsModule } from "@angular/forms";

@Component({
  selector: "app-form",
  imports: [FormsModule],
})
export class FormComponent {
  userName: string = "";

  submitForm() {
    console.log("Nombre ingresado:", this.userName);
  }
}
```

#### **Archivo: `form.component.html`**

```html
<form (ngSubmit)="submitForm()">
  <label for="username">Nombre:</label>
  <input
    type="text"
    id="username"
    [(ngModel)]="userName"
    name="name"
    required
  />
  <button type="submit">Enviar</button>
</form>
```

</details>

---

### **Ejercicio 2: Validar Edad con una Restricción Personalizada**

Crea un formulario donde la edad mínima permitida sea 18 años.

<details><summary>Mostrar solución</summary>

#### **Archivo: `form.component.ts`**

```ts
export class FormComponent {
  userAge: number | null = null;
}
```

#### **Archivo: `form.component.html`**

```html
<label>Edad:</label>
<input type="number" [(ngModel)]="userAge" name="age" required min="18" />
@if (userAge < 18) {
<div>Debes ser mayor de 18 años.</div>
}
```

</details>

---

### **Ejercicio 3: Capturar y Mostrar Datos en Pantalla**

Crea un formulario donde el usuario ingrese su nombre y edad, y se muestren en tiempo real en pantalla.

<details><summary>Mostrar solución</summary>

#### **Archivo: `form.component.ts`**

```ts
userName: string: "";
userAge: number: "";
```

#### **Archivo: `form.component.html`**

```html
<form>
  <label for="username">Nombre:</label>
  <input type="text" id="username" [(ngModel)]="userName" name="name" />

  <label for="userAge">Edad:</label>
  <input type="number" id="userAge" [(ngModel)]="userAge" name="age" />
</form>

<p>Nombre: {{ userName }}</p>
<p>Edad: {{ userAge }}</p>
```

</details>

---

### Ejercicio 4. Registra el campo de un formulario

Un campo con `[(ngModel)]` dentro de `form` debe registrarse como `alias`. ¿Qué atributo añadirías?

<details><summary>Mostrar solución</summary>

Con `FormsModule` importado, usa `<input name="alias" [(ngModel)]="alias">`. En `ngForm.value` aparecerá la clave `alias`.

</details>

---

### Ejercicio 5. Exige aceptación

Impide enviar una inscripción hasta que se marque una casilla obligatoria.

<details><summary>Mostrar solución</summary>

Usa `<form #f="ngForm">` con `<input type="checkbox" name="acepto" ngModel required>` y `<button [disabled]="f.invalid">Enviar</button>`.

</details>

---

### Ejercicio 6. Muestra un aviso tras salir

Muestra «Falta el nombre» cuando un campo requerido esté vacío y ya haya perdido el foco.

<details><summary>Mostrar solución</summary>

Declara `<input name="nombre" ngModel required #n="ngModel">` y escribe `@if (n.invalid && n.touched) { <p>Falta el nombre</p> }`.

</details>

---

### Ejercicio 7. Fija una longitud mínima

Un código admite al menos cuatro caracteres. Distingue «sol» de «luna».

<details><summary>Mostrar solución</summary>

Configura `required minlength="4"` en el campo registrado con `ngModel`. «sol» provoca el error `minlength` y «luna» cumple la regla.

</details>

---

### Ejercicio 8. Elige el valor de una opción

Muestra «Sala Norte» pero guarda únicamente «N» en una propiedad `sala`.

<details><summary>Mostrar solución</summary>

`<select name="sala" [(ngModel)]="sala"><option value="N">Sala Norte</option></select>` conserva el código como valor.

</details>

---

### Ejercicio 9. Restablece el formulario

Tras un envío válido, vacía los campos y haz que dejen de figurar como tocados.

<details><summary>Mostrar solución</summary>

Con `#f="ngForm"`, llama a `f.resetForm()` después de procesar el envío. El formulario vuelve a su estado inicial de interacción.

</details>

---

### Ejercicio 10. Lee todos los datos

Un formulario registra `nombre` y `sala`. Entrega ambos valores a `guardar` con un único argumento al enviarlo.

<details><summary>Mostrar solución</summary>

`<form #f="ngForm" (ngSubmit)="guardar(f.value)">` pasa un objeto con ambas claves si los dos controles tienen `name`.

</details>
