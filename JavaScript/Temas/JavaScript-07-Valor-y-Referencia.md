# **Tema 7: Paso por valor y referencias a objetos en JavaScript**

## **1. Introducción**

JavaScript pasa los argumentos por valor. Con un número se copia el número. Con un objeto se copia una referencia al mismo objeto. Para ver la diferencia, fíjate en dos acciones distintas, modificar un dato del objeto y asignar otro objeto al parámetro.

---

## **2. Paso por Valor**

Estos son los tipos primitivos cuyos valores puedes asignar o pasar a una función:

- Números (`Number`)
- Cadenas (`String`)
- Booleanos (`Boolean`)
- `null`, `undefined`
- `Symbol`
- `BigInt`

Cada vez que una variable de tipo primitivo se asigna a otra variable, se crea una **copia independiente** del valor original.

### **Ejemplo de Paso por Valor**

```js
let a = 10;
let b = a; // Se copia el valor de 'a' en 'b'

b = 20; // Modificamos 'b', pero 'a' sigue siendo 10

console.log(a); // Salida: 10
console.log(b); // Salida: 20
```

> **Nota:** La variable `b` obtiene una copia del valor de `a`, por lo que modificar `b` no afecta a `a`.

---

## **3. Compartir la referencia a un objeto**

Al asignar o pasar un objeto, un array o una función, el valor que se copia es la referencia. Dos variables pueden así acceder al mismo objeto.

### **Modificar una propiedad compartida**

```js
let person1 = { name: "Ana", age: 25 };
let person2 = person1; // Ambas variables apuntan al mismo objeto

person2.age = 30; // Modificamos 'person2', pero también afecta a 'person1'

console.log(person1.age); // Salida: 30
console.log(person2.age); // Salida: 30
```

Si haces `person2 = { name: "Luis", age: 18 }` después de este ejemplo, `person1.age` sigue valiendo 30. Ocurre lo mismo con el parámetro de una función. Reasignar el parámetro solo cambia su referencia local.

---

[![Paso por Valor vs Referencia](https://img.youtube.com/vi/tPcA6iDA5yc/0.jpg)](https://www.youtube.com/watch?v=tPcA6iDA5yc&list=PLzA2VyZwsq__JeA3Xa02uWT08Ljji931m)

---

## **4. Copiar Objetos y Arrays sin modificar el original**

Para evitar modificaciones no deseadas en objetos y arrays, es necesario hacer **copias independientes**.

### **4.1. Copia superficial (Shallow Copy) con `Object.assign()`**

```js
const original = { name: "Carlos", age: 40 };
const copy = Object.assign({}, original);

copy.age = 45;
console.log(original.age); // Salida: 40 (no se modifica)
```

### **4.2. Copia superficial con el operador Spread (`...`)**

```js
const copy2 = { ...original };
copy2.age = 50;
console.log(original.age); // Salida: 40
```

### **4.3. Copia profunda (Deep Copy) con `JSON.parse(JSON.stringify())`**

Si el objeto tiene anidaciones, `Object.assign()` y `spread` **no** copian los objetos internos.

```js
const nestedObject = {
  name: "Laura",
  details: {
    age: 30,
  },
};
const deepCopy = JSON.parse(JSON.stringify(nestedObject));

deepCopy.details.age = 35;
console.log(nestedObject.details.age); // Salida: 30 (no se modifica)
```

> **Nota:** `JSON.stringify()` no funciona bien con funciones o valores `undefined`.

### **4.4. Copia profunda con `structuredClone()`**

```js
const deepClone = structuredClone(nestedObject);
deepClone.details.age = 40;
console.log(nestedObject.details.age); // Salida: 30
```

> **Nota:** `structuredClone()` no forma parte de ECMAScript (el estándar del lenguaje): es una función global que te ofrecen los navegadores y también Node.js desde la versión 17.

---

[![Copia de Objetos](https://img.youtube.com/vi/nxcXzZzdXKU/0.jpg)](https://www.youtube.com/watch?v=nxcXzZzdXKU&list=PLzA2VyZwsq__JeA3Xa02uWT08Ljji931m)

---

## **5. Copiando Arrays**

### **5.1. Copia superficial con `slice()`**

```js
const numbers = [1, 2, 3, 4];
const numbersCopy = numbers.slice();
numbersCopy.push(5);

console.log(numbers); // [1, 2, 3, 4]
console.log(numbersCopy); // [1, 2, 3, 4, 5]
```

### **5.2. Copia superficial con el operador Spread (`...`)**

```js
const newNumbers = [...numbers];
```

### **5.3. Copia superficial con `map()`**

```js
const newNumbers = numbers.map((number) => number);
```

### **5.4. Copia profunda con `JSON.parse(JSON.stringify())`**

```js
const nestedArray = [
  [1, 2],
  [3, 4],
];
const deepArrayCopy = JSON.parse(JSON.stringify(nestedArray));
deepArrayCopy[0][0] = 99;

console.log(nestedArray[0][0]); // Salida: 1 (no se modifica)
```

### **5.5. Copia profunda con `structuredClone()`**

```js
const originalArray = [
  [1, 2],
  [3, 4],
];

const deepCopyArray = structuredClone(originalArray);
deepCopyArray[0][0] = 99;

console.log(originalArray[0][0]); // 1 (no se modifica)
console.log(deepCopyArray[0][0]); // 99 (copia independiente)
```

---

[![Copia de Arrays](https://img.youtube.com/vi/V727GTGDvv0/0.jpg)](https://www.youtube.com/watch?v=V727GTGDvv0&list=PLzA2VyZwsq__JeA3Xa02uWT08Ljji931m)

---

## **6. Buenas Prácticas**

- Para cambiar una propiedad de la copia sin alterar el original, copia también el nivel anidado en el que vas a escribir.
- `structuredClone()` crea copias profundas de valores compatibles. La conversión a JSON sirve para datos representables en ese formato. Por ejemplo, al serializar una fecha pasa a ser texto.

---

## **7. Conclusión**

Dos objetos con las mismas propiedades pueden tener referencias distintas. Si una operación debe conservar el original, comprueba tanto su contenido como el de la copia después del cambio.

En el siguiente tema veremos algunos operadores menos conocidos, como spread operator, optional chaining y otros.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-07-Valor-y-Referencia.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/JavaScript/Temas/JavaScript-07-Valor-y-Referencia)
