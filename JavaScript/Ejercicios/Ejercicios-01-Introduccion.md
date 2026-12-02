# **Ejercicios - Tema 1: Introducción a JavaScript**

A continuación, encontrarás 10 ejercicios prácticos sobre los fundamentos de JavaScript.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Hola Mundo**

Crea un programa que muestre el mensaje "¡Hola, mundo!" en la consola.

<details><summary>Mostrar solución</summary>

```js
console.log("¡Hola, mundo!");
```

</details>

---

### **Ejercicio 2: Declaración de Variables**

Declara dos variables llamadas `firstName` y `lastName`, asígnales tus nombres y apellidos, y muestra el mensaje "Hola, [firstName] [lastName]!" en la consola.

<details><summary>Mostrar solución</summary>

```js
const firstName = "Sara";
const lastName = "Martín";

console.log("Hola, " + firstName + " " + lastName + "!");
```

</details>

---

### **Ejercicio 3: Condicionales**

Crea un programa que verifique si una persona es mayor de edad. Pide al usuario su edad (usa `prompt`) y muestra un mensaje indicando si es mayor o menor de edad.

<details><summary>Mostrar solución</summary>

```js
const age = prompt("Introduce tu edad:");

if (age >= 18) {
  console.log("Eres mayor de edad.");
} else {
  console.log("Eres menor de edad.");
}
```

</details>

---

### **Ejercicio 4: Bucle For**

Muestra en la consola los números del 1 al 10 utilizando un bucle `for`.

<details><summary>Mostrar solución</summary>

```js
for (let i = 1; i <= 10; i++) {
  console.log(i);
}
```

</details>

---

### Ejercicio 5. Distingue texto y número

Guarda el número de una sala como `"08"` y como `8`. Muestra ambos y comprueba su tipo.

<details><summary>Mostrar solución</summary>

`const codigo = "08"; const numero = 8; console.log(typeof codigo, typeof numero);` muestra `string number`. El código de texto conserva el cero.

</details>

---

### Ejercicio 6. Actualiza un saldo

Parte de 12 plazas y registra dos inscripciones sin volver a declarar la variable.

<details><summary>Mostrar solución</summary>

`let libres = 12; libres -= 2; console.log(libres);` muestra 10.

</details>

---

### Ejercicio 7. Construye una etiqueta

Usa el nombre «Río» y el número 4 para imprimir «Río, sala 4».

<details><summary>Mostrar solución</summary>

`const sede = "Río"; const sala = 4; console.log(sede + ", sala " + sala);`.

</details>

---

### Ejercicio 8. Compara dos ejecuciones

Ejecuta `console.log(2 + 3 * 4)` y modifica los paréntesis para que el resultado pase de 14 a 20.

<details><summary>Mostrar solución</summary>

`console.log((2 + 3) * 4);` calcula primero la suma.

</details>

---

### Ejercicio 9. Localiza una errata de nombre

Una constante se llama `turno` y la consola intenta imprimir `Turno`. Identifica el error y corrige la llamada.

<details><summary>Mostrar solución</summary>

JavaScript distingue mayúsculas. Usa `const turno = "tarde"; console.log(turno);`. El nombre con T mayúscula daría `ReferenceError` si no está declarado.

</details>

---

### Ejercicio 10. Comprueba una afirmación

Guarda en un booleano si quedan plazas a partir de `libres = 0`. Predice qué mostrará la consola.

<details><summary>Mostrar solución</summary>

`const libres = 0; const quedan = libres > 0; console.log(quedan);` muestra `false`.

</details>
