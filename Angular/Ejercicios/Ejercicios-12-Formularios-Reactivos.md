# **Ejercicios - Tema 12: Gestión de Formularios Reactivos con `FormGroup` y `FormControl`**

## **Instrucciones:**

A continuación, encontrarás ejercicios sobre cómo gestionar formularios reactivos en Angular.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Crear un Formulario Reactivo con `FormGroup`**

Crea un formulario reactivo con los campos `name` y `email` y muestra los datos ingresados en la consola al enviar el formulario.

<details><summary>Mostrar solución</summary>

#### **Archivo: `form.component.ts`**

```ts
import { ReactiveFormsModule, FormGroup, FormControl } from "@angular/forms";

@Component({
  imports: [ReactiveFormsModule],
})
export class FormComponent {
  userForm = new FormGroup({
    name: new FormControl(""),
    email: new FormControl(""),
  });

  submitForm() {
    console.log("Datos del formulario:", this.userForm.value);
  }
}
```

#### **Archivo: `form.component.html`**

```html
<form [formGroup]="userForm" (ngSubmit)="submitForm()">
  <label for="username">Nombre:</label>
  <input type="text" id="username" formControlName="name" />

  <label for="email">Email:</label>
  <input type="email" id="email" formControlName="email" />

  <button type="submit">Enviar</button>
</form>
```

</details>

---

### **Ejercicio 2: Agregar Validaciones a un Formulario**

Añade validaciones para que el campo `name` sea obligatorio y tenga al menos 3 caracteres, y para que el campo `email` sea obligatorio y tenga formato de correo.

<details><summary>Mostrar solución</summary>

#### **Archivo: `form.component.ts`**

```ts
import { Validators } from "@angular/forms";

export class FormComponent {
  userForm = new FormGroup({
    name: new FormControl("", [Validators.required, Validators.minLength(3)]),
    email: new FormControl("", [Validators.required, Validators.email]),
  });
}
```

#### **Archivo: `form.component.html`**

```html
<form [formGroup]="userForm" (ngSubmit)="submitForm()">
  <label>Nombre:</label>
  <input type="text" formControlName="name" />
  @if (userForm.controls['name'].invalid && userForm.controls['name'].touched) {
  <div>El nombre debe tener al menos 3 caracteres.</div>
  }

  <label>Email:</label>
  <input type="email" formControlName="email" />
  @if (userForm.controls['email'].invalid && userForm.controls['email'].touched)
  {
  <div>Ingresa un email válido.</div>
  }

  <button type="submit" [disabled]="userForm.invalid">Enviar</button>
</form>
```

</details>

---

### **Ejercicio 3: Detectar Cambios en Tiempo Real**

Muestra en la consola los valores del formulario cada vez que el usuario realice un cambio.

<details><summary>Mostrar solución</summary>

#### **Archivo: `form.component.ts`**

```ts
export class FormComponent {
  userForm = new FormGroup({
    name: new FormControl(""),
    email: new FormControl(""),
  });

  constructor() {
    this.userForm.valueChanges.subscribe((value) => {
      console.log("Cambio detectado:", value);
    });
  }
}
```

</details>

---

### Ejercicio 4. Crea un valor no nulo

Declara un campo reactivo de texto que vuelva a «Norte» al reiniciarlo.

<details><summary>Mostrar solución</summary>

`const sala = new FormControl('Norte', { nonNullable: true });`. Tras `sala.setValue('Sur'); sala.reset();` el valor vuelve a «Norte».

</details>

---

### Ejercicio 5. Añade un mínimo numérico

Un formulario reactivo de reserva admite una cantidad mínima de una plaza. Comprueba cero y uno.

<details><summary>Mostrar solución</summary>

Usa `new FormControl(1, { validators: [Validators.required, Validators.min(1)] })`. Con 0 falla `min` y con 1 el control es válido.

</details>

---

### Ejercicio 6. Actualiza un solo campo

El grupo `ficha` contiene `alias` y `sala`. Cambia la sala sin volver a indicar el alias.

<details><summary>Mostrar solución</summary>

`ficha.patchValue({ sala: 'Norte' });` modifica solo esa propiedad. Consulta `ficha.value`.

</details>

---

### Ejercicio 7. Examina un error concreto

Un campo tiene errores por vacío o por correo incorrecto. Distingue ambos mensajes.

<details><summary>Mostrar solución</summary>

Usa `correo.hasError('required')` para el vacío y `correo.hasError('email')` para un valor mal formado, con ambos validadores registrados.

</details>

---

### Ejercicio 8. Desactiva un campo

Desactiva `codigo` en un grupo habilitado y comprueba si el valor se incluye al obtener todos los datos.

<details><summary>Mostrar solución</summary>

`ficha.controls.codigo.disable();`. `ficha.value` omite el campo y `ficha.getRawValue()` lo incluye.

</details>

---

### Ejercicio 9. Marca los campos pendientes

Al intentar enviar un formulario inválido deben mostrarse errores incluso en campos que aún no se visitaron.

<details><summary>Mostrar solución</summary>

Comprueba `formulario.invalid` y llama a `formulario.markAllAsTouched()` antes de salir del manejador. Usa el estado `touched` en los avisos.

</details>

---

### Ejercicio 10. Conecta el nombre correcto

El grupo declara `telefono` y la plantilla usa `formControlName="tel"`. Corrige el enlace y prueba a escribir.

<details><summary>Mostrar solución</summary>

En el formulario enlazado con `[formGroup]` usa `formControlName="telefono"`. Verifica los cambios con `formulario.controls.telefono.value`.

</details>
