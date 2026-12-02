# **Ejercicios - Tema 8: Operadores Avanzados en JavaScript**

A continuación, encontrarás 10 ejercicios prácticos sobre los operadores avanzados en JavaScript.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Uso del Spread Operator (`...`) con Arrays**

Crea un array `numbers` con los valores `[5, 10, 15]` y otro array `moreNumbers` que contenga los valores de `numbers` más `20` y `25`. Muestra el resultado en consola.

<details><summary>Mostrar solución</summary>

```js
const numbers = [5, 10, 15];
const moreNumbers = [...numbers, 20, 25];
console.log(moreNumbers); // Salida: [5, 10, 15, 20, 25]
```

</details>

---

### **Ejercicio 2: Uso del Rest Operator (`...`) en Funciones**

Crea una función `multiplyAll` que acepte un número `factor` y un número variable de argumentos. La función debe devolver un array con cada número multiplicado por `factor`.

<details><summary>Mostrar solución</summary>

```js
function multiplyAll(factor, ...numbers) {
  return numbers.map((num) => num * factor);
}

console.log(multiplyAll(2, 3, 4, 5)); // Salida: [6, 8, 10]
```

</details>

---

### **Ejercicio 3: Uso del Optional Chaining (`?.`)**

Dado el siguiente objeto `person`, accede a la propiedad `address.city` de forma segura usando `?.`. Si no existe, muestra "Ciudad no disponible".

```js
const person = {
  name: "Elena",
  address: null,
};
```

<details><summary>Mostrar solución</summary>

```js
console.log(person.address?.city ?? "Ciudad no disponible"); // Salida: "Ciudad no disponible"
```

</details>

---

### **Ejercicio 4: Uso de Nullish Coalescing (`??`)**

Declara una variable `discount` que pueda ser `null` o `0`. Usa `??` para asignarle un valor por defecto de `10` solo si es `null` o `undefined`, pero manteniendo el `0` si es su valor.

<details><summary>Mostrar solución</summary>

```js
let discount = 0;
const finalDiscount = discount ?? 10;
console.log(finalDiscount); // Salida: 0
```

</details>

---

### **Ejercicio 5: Uso del Operador Ternario (`? :`)**

Crea una variable `temperature` y usa un operador ternario para asignar "Calor" si es mayor a 30, "Frío" si es menor a 15, y "Templado" en cualquier otro caso.

<details><summary>Mostrar solución</summary>

```js
const temperature = 22;
const weather =
  temperature > 30 ? "Calor" : temperature < 15 ? "Frío" : "Templado";
console.log(weather); // Salida: "Templado"
```

</details>

---

### Ejercicio 6. Respeta un descuento cero

Conserva el descuento 0 y usa 5 solo cuando falte el dato.

<details><summary>Mostrar solución</summary>

`const descuento = dato ?? 5;`. Con `0` da 0 y con `undefined` da 5.

</details>

---

### Ejercicio 7. Lee una primera parada opcional

Recupera el nombre de la primera parada si existen tanto la lista como esa parada.

<details><summary>Mostrar solución</summary>

`ruta.paradas?.[0]?.nombre ?? "Sin parada"` cubre una lista ausente o vacía.

</details>

---

### Ejercicio 8. Combina opciones con prioridad

Une `{ color: "azul", filas: 4 }` y `{ filas: 7 }` de forma que prevalezca la opción elegida por la persona.

<details><summary>Mostrar solución</summary>

`const opciones = { ...base, ...elegidas };` conserva «azul» y fija `filas` en 7.

</details>

---

### Ejercicio 9. Separa la cabecera

Extrae el primer destino y conserva el resto como otro array de `["Sol", "Mar", "Valle"]`.

<details><summary>Mostrar solución</summary>

`const [primero, ...resto] = destinos;` produce «Sol» y `["Mar", "Valle"]`.

</details>

---

### Ejercicio 10. Invoca un aviso opcional

Una ficha puede llevar una función `alCerrar`. Llámala con el id 3 solo cuando esté definida.

<details><summary>Mostrar solución</summary>

`ficha.alCerrar?.(3)` evita la llamada si la propiedad es `null` o `undefined`. Cuando existe debe contener una función.

</details>
