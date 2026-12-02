# **Ejercicios - Tema 6: Arrays en JavaScript**

A continuación, encontrarás 10 ejercicios prácticos sobre el uso de arrays en JavaScript.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Acceder a elementos de un array**

Crea un array llamado `colors` con los siguientes valores: `"rojo"`, `"verde"`, `"azul"`. Luego, muestra en consola el segundo elemento del array.

<details><summary>Mostrar solución</summary>

```js
const colors = ["rojo", "verde", "azul"];
console.log(colors[1]); // Salida: verde
```

</details>

---

### **Ejercicio 2: Agregar y eliminar elementos**

Crea un array llamado `fruits` con los valores `"manzana"` y `"banana"`. Luego:

- Agrega `"naranja"` al final del array.
- Elimina el primer elemento del array.
- Muestra el array actualizado en consola.

<details><summary>Mostrar solución</summary>

```js
const fruits = ["manzana", "banana"];
fruits.push("naranja");
fruits.shift();
console.log(fruits); // Salida: ["banana", "naranja"]
```

</details>

---

### **Ejercicio 3: Recorrer un array con `forEach`**

Crea un array llamado `numbers` con los valores `[1, 2, 3, 4, 5]`. Luego, usa `forEach` para imprimir cada número multiplicado por 2.

<details><summary>Mostrar solución</summary>

```js
const numbers = [1, 2, 3, 4, 5];
numbers.forEach((num) => console.log(num * 2));
```

</details>

---

### **Ejercicio 4: Filtrar elementos de un array**

Crea un array llamado `ages` con los valores `[12, 25, 18, 30, 16]`. Luego, usa `filter` para crear un nuevo array con solo los valores mayores o iguales a 18 y muéstralo en consola.

<details><summary>Mostrar solución</summary>

```js
const ages = [12, 25, 18, 30, 16];
const adults = ages.filter((age) => age >= 18);
console.log(adults); // Salida: [25, 18, 30]
```

</details>

---

### **Ejercicio 5: Crear un nuevo array con `map`**

Crea un array llamado `prices` con los valores `[10, 20, 30]`. Luego, usa `map` para crear un nuevo array con los precios incrementados en un 10% y muéstralo en consola.

<details><summary>Mostrar solución</summary>

```js
const prices = [10, 20, 30];
const updatedPrices = prices.map((price) => price * 1.1);
console.log(updatedPrices); // Salida: [11, 22, 33]
```

</details>

---

### Ejercicio 6. Encuentra una coincidencia

Busca el primer turno posterior a las 12 en `[9, 14, 18]`.

<details><summary>Mostrar solución</summary>

`turnos.find(h => h > 12)` devuelve 14. Si todos son de mañana devuelve `undefined`.

</details>

---

### Ejercicio 7. Calcula un total inicial

Suma los importes de `[3, 5, 2]` y haz que la misma operación pueda recibir una lista vacía.

<details><summary>Mostrar solución</summary>

`importes.reduce((suma, n) => suma + n, 0)` da 10 y devuelve 0 para `[]`.

</details>

---

### Ejercicio 8. Copia un tramo

Extrae martes y miércoles de `["lun", "mar", "mié", "jue"]` sin cambiar la lista original.

<details><summary>Mostrar solución</summary>

`dias.slice(1, 3)` devuelve `["mar", "mié"]`. El límite derecho queda fuera.

</details>

---

### Ejercicio 9. Ordena cantidades

Ordena numéricamente `[12, 3, 20]` conservando la lista inicial para otra consulta.

<details><summary>Mostrar solución</summary>

`[...cantidades].sort((a, b) => a - b)` devuelve `[3, 12, 20]` en la copia.

</details>

---

### Ejercicio 10. Comprueba si todos cumplen

Averigua si todos los tamaños de `[3, 4, 0]` son positivos y si al menos uno es cero.

<details><summary>Mostrar solución</summary>

`tamanos.every(n => n > 0)` devuelve falso y `tamanos.some(n => n === 0)` verdadero.

</details>
