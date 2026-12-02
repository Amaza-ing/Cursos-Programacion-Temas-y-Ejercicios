# **Ejercicios - Tema 7: Paso por valor y referencias a objetos**

A continuación, encontrarás 10 ejercicios prácticos sobre el paso por valor y las referencias a objetos en JavaScript.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Paso por Valor con Variables Primitivas**

Crea dos variables `x` e `y`, asignando a `y` el valor de `x`. Luego, cambia el valor de `y` y verifica si `x` ha cambiado.

<details><summary>Mostrar solución</summary>

```js
let x = 42;
let y = x;
y = 100;

console.log(x); // Salida: 42
console.log(y); // Salida: 100
```

</details>

---

### **Ejercicio 2: Modificación de un objeto compartido**

Crea un objeto `car` con propiedades `brand` y `year`. Luego, asigna este objeto a una nueva variable `carCopy` y modifica `year` en `carCopy`. ¿Qué sucede con `car`?

<details><summary>Mostrar solución</summary>

```js
const car = { brand: "Toyota", year: 2020 };
const carCopy = car;
carCopy.year = 2025;

console.log(car.year); // Salida: 2025
console.log(carCopy.year); // Salida: 2025
```

</details>

---

### **Ejercicio 3: Crear una Copia Independiente de un Objeto**

Dado el siguiente objeto `user`, crea una copia independiente y modifica solo la propiedad `age` en la copia sin afectar el objeto original.

<details><summary>Mostrar solución</summary>

```js
const user = { name: "Elena", age: 30 };
const userCopy = { ...user };
userCopy.age = 35;

console.log(user.age); // Salida: 30
console.log(userCopy.age); // Salida: 35
```

</details>

---

### **Ejercicio 4: Copiar un Array sin Modificar el Original**

Dado un array `numbers`, crea una copia del array y añade un nuevo número a la copia sin afectar el original.

<details><summary>Mostrar solución</summary>

```js
const numbers = [10, 20, 30];
const numbersCopy = [...numbers];
numbersCopy.push(40);

console.log(numbers); // Salida: [10, 20, 30]
console.log(numbersCopy); // Salida: [10, 20, 30, 40]
```

</details>

---

### **Ejercicio 5: Copia Profunda de un Objeto con Objetos Anidados**

Dado el siguiente objeto `student`, realiza una copia profunda y modifica la propiedad `grade` sin afectar el original.

```js
const student = {
  name: "Pedro",
  info: {
    grade: "A",
    age: 21,
  },
};
```

<details><summary>Mostrar solución</summary>

```js
const student = {
  name: "Pedro",
  info: {
    grade: "A",
    age: 21,
  },
};

const studentCopy = JSON.parse(JSON.stringify(student));
studentCopy.info.grade = "B";

console.log(student.info.grade); // Salida: A
console.log(studentCopy.info.grade); // Salida: B
```

</details>

---

### Ejercicio 6. Distingue reasignar de modificar

Una función recibe un objeto y ejecuta `x = { saldo: 0 }`. Predice el saldo del objeto original si era 8.

<details><summary>Mostrar solución</summary>

Sigue en 8. El parámetro recibe una copia de la referencia y la asignación cambia solo a qué objeto apunta ese parámetro.

</details>

---

### Ejercicio 7. Observa dos alias

Tras `const a = [1]; const b = a;`, añade un 2 con `b.push(2)`. ¿Qué muestran las dos longitudes?

<details><summary>Mostrar solución</summary>

Ambas valen 2 porque los dos nombres se refieren al mismo array.

</details>

---

### Ejercicio 8. Comprueba una copia superficial

Copia con spread `{ sede: { nombre: "Sol" } }` y cambia `copia.sede.nombre`. Explica qué verá el original.

<details><summary>Mostrar solución</summary>

Ambos verán el cambio. El objeto exterior es nuevo y `sede` sigue siendo la misma referencia.

</details>

---

### Ejercicio 9. Actualiza solo una rama

Cambia a «Luna» la sede de la copia anterior sin modificar el original.

<details><summary>Mostrar solución</summary>

`const nueva = { ...original, sede: { ...original.sede, nombre: "Luna" } };`. El original conserva «Sol».

</details>

---

### Ejercicio 10. Compara dos fechas copiadas

Clona con `structuredClone` una ficha que contenga una fecha y verifica su tipo y su independencia.

<details><summary>Mostrar solución</summary>

`const c = structuredClone(ficha);`. `c.fecha instanceof Date` es verdadero y `c.fecha !== ficha.fecha`. Ambas fechas tienen inicialmente el mismo `getTime()`.

</details>
