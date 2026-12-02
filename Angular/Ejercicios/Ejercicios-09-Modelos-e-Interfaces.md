# **Ejercicios - Tema 9: Modelos e Interfaces en Angular**

## **Instrucciones:**

A continuación, encontrarás ejercicios sobre el uso de interfaces y modelos en Angular.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Crear un Modelo para un objeto que represente a un Producto**

Define una interfaz `Product` con los siguientes atributos:

- `id: number`
- `name: string`
- `price: number`
- `isAvailable: boolean`

<details><summary>Mostrar solución</summary>

#### **Archivo: `Product.ts`**

```ts
export interface Product {
  id: number;
  name: string;
  price: number;
  isAvailable: boolean;
}
```

</details>

---

### **Ejercicio 2: Usar una Interface en un Componente**

Crea un método en un componente que retorne un producto basado en la interfaz `Product`.

<details><summary>Mostrar solución</summary>

#### **Archivo: `product.component.ts`**

```ts
import { Product } from "../models/Product";

export class ProductComponent {
  getProduct(): Product {
    return {
      id: 1,
      name: "Computer",
      price: 1000,
      isAvailable: true,
    };
  }
}
```

</details>

---

### Ejercicio 3. Modela una sesión

Define una ficha de sesión con código numérico y sala de texto. Crea la sesión 4 de la sala Sur.

<details><summary>Mostrar solución</summary>

`interface Sesion { codigo: number; sala: string }` y `const tarde: Sesion = { codigo: 4, sala: 'Sur' };`.

</details>

---

### Ejercicio 4. Permite omitir el aula

Añade una propiedad opcional `aula` a una inscripción y crea un valor que aún no tenga aula asignada.

<details><summary>Mostrar solución</summary>

`interface Inscripcion { nombre: string; aula?: string }` acepta `{ nombre: 'Inés' }`.

</details>

---

### Ejercicio 5. Protege el código

Haz que el identificador de un asiento se pueda leer pero que TypeScript avise al intentar reasignarlo.

<details><summary>Mostrar solución</summary>

`interface Asiento { readonly id: number }`. Con `const a: Asiento = { id: 8 };`, la asignación `a.id = 9` genera un diagnóstico.

</details>

---

### Ejercicio 6. Tipa una colección vacía

Un componente comienza sin paradas y luego añade `{ nombre: 'Puerto' }`. Declara el tipo de la lista.

<details><summary>Mostrar solución</summary>

Define `interface Parada { nombre: string }` y la propiedad `paradas: Parada[] = [];`. Después acepta `this.paradas.push({ nombre: 'Puerto' })`.

</details>

---

### Ejercicio 7. Representa dos estados

Restringe el estado de una ficha a «libre» u «ocupada» y comprueba que «cerrada» produce un diagnóstico.

<details><summary>Mostrar solución</summary>

`interface Ficha { estado: 'libre' | 'ocupada' }`. La variable `const f: Ficha = { estado: 'libre' };` no acepta `f.estado = 'cerrada'`.

</details>

---

### Ejercicio 8. Comparte una forma

Dos componentes usan la misma forma de sala. Indica dónde declararla y cómo importarla sin duplicar la interfaz.

<details><summary>Mostrar solución</summary>

Guarda `export interface Sala { planta: number }` en `sala.ts` e importa `import type { Sala } from './sala';` desde los archivos situados en su mismo directorio.

</details>

---

### Ejercicio 9. Acepta un campo adicional

Una variable incluye `nombre` y `planta`. Pásala a una función que solo necesita `nombre`.

<details><summary>Mostrar solución</summary>

`function etiqueta(s: { nombre: string }) { return s.nombre; }` acepta `const sala = { nombre: 'Mar', planta: 2 }; etiqueta(sala);`.

</details>

---

### Ejercicio 10. Elige una clase con comportamiento

Un contador debe crearse con saldo cero y responder a `sumar()`. Escribe una clase que funcione en ejecución.

<details><summary>Mostrar solución</summary>

`class Contador { saldo = 0; sumar() { this.saldo++; } }`. Tras `const c = new Contador(); c.sumar();` su saldo es 1.

</details>
