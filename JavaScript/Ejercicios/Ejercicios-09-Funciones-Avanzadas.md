# **Ejercicios - Tema 9: Funciones Avanzadas en JavaScript**

A continuación, encontrarás 10 ejercicios prácticos sobre funciones avanzadas en JavaScript.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Función de Orden Superior**

Crea una función llamada `applyOperation` que reciba dos números y una función como parámetros. La función debe aplicar la operación dada a los dos números.

<details><summary>Mostrar solución</summary>

```js
function applyOperation(a, b, operation) {
  return operation(a, b);
}

function add(x, y) {
  return x + y;
}

function multiply(x, y) {
  return x * y;
}

console.log(applyOperation(5, 3, add)); // Salida: 8
console.log(applyOperation(5, 3, multiply)); // Salida: 15
```

</details>

---

### **Ejercicio 2: Closure**

Crea una función `createMultiplier` que acepte un número como argumento y devuelva otra función que multiplique cualquier número por el número dado.

<details><summary>Mostrar solución</summary>

```js
function createMultiplier(factor) {
  return function (number) {
    return number * factor;
  };
}

const double = createMultiplier(2);
console.log(double(5)); // Salida: 10
```

</details>

---

### **Ejercicio 3: Currying**

Convierte la función `sum` en una función curried que permita sumar números en llamadas separadas.

<details><summary>Mostrar solución</summary>

```js
function sum(a) {
  return function (b) {
    return a + b;
  };
}

const addFive = sum(5);
console.log(addFive(3)); // Salida: 8
```

</details>

---

### **Ejercicio 4: Modularización con `import` y `export`**

Crea un módulo `math.js` que exporte dos funciones (`add` y `subtract`). Luego, impórtalas y úsalas en otro archivo.

<details><summary>Mostrar solución</summary>

**math.js**

```js
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}
```

**main.js**

```js
import { add, subtract } from "./math.js";

console.log(add(10, 5)); // Salida: 15
console.log(subtract(10, 5)); // Salida: 5
```

</details>

---

### **Ejercicio 5: Recursión**

Crea una función recursiva `factorial` que calcule el factorial de un número.

<details><summary>Mostrar solución</summary>

```js
function factorial(n) {
  if (n === 0) return 1;
  return n * factorial(n - 1);
}

console.log(factorial(5)); // Salida: 120
```

</details>

---

### Ejercicio 6. Crea contadores independientes

Dos mostradores usan la misma fábrica de contadores. Haz que uno registre dos visitas sin cambiar el otro.

<details><summary>Mostrar solución</summary>

`function contador() { let n = 0; return () => ++n; }`. Con `const a = contador(), b = contador();` las llamadas `a(), a(), b()` dan 1, 2 y 1.

</details>

---

### Ejercicio 7. Configura una tarifa por etapas

Crea una función que reciba el precio por hora y devuelva otra que calcule el coste según las horas.

<details><summary>Mostrar solución</summary>

`const tarifa = precio => horas => precio * horas;`. `tarifa(8)(3)` devuelve 24.

</details>

---

### Ejercicio 8. Evita un efecto lateral

Una función debe añadir una sala a la lista sin modificar la lista recibida.

<details><summary>Mostrar solución</summary>

`const agregar = (salas, sala) => [...salas, sala];`. Con una lista vacía, el resultado tiene una sala y la entrada sigue vacía.

</details>

---

### Ejercicio 9. Localiza el caso base

Calcula la suma de los enteros desde 1 hasta un `n` entero no negativo mediante recursión.

<details><summary>Mostrar solución</summary>

`function suma(n) { return n === 0 ? 0 : n + suma(n - 1); }`. Prueba 0 y 3, que producen 0 y 6.

</details>

---

### Ejercicio 10. Compón dos operaciones

Una etiqueta necesita quitar espacios exteriores y después convertir a minúsculas. Reúne las dos operaciones sin repetirlas.

<details><summary>Mostrar solución</summary>

`const componer = (f, g) => x => g(f(x)); const etiqueta = componer(s => s.trim(), s => s.toLowerCase());`. `etiqueta("  SOL ")` da «sol».

</details>
