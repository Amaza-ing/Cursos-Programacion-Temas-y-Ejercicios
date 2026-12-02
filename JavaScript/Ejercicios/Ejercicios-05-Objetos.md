# **Ejercicios - Tema 5: Objetos en JavaScript**

A continuación, encontrarás 10 ejercicios prácticos sobre el uso de objetos en JavaScript.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Crear un objeto simple**

Crea un objeto llamado `book` que tenga las siguientes propiedades: `title`, `author` y `year`. Muestra el objeto en la consola.

<details><summary>Mostrar solución</summary>

```js
const book = {
  title: "Cien años de soledad",
  author: "Gabriel García Márquez",
  year: 1967,
};

console.log(book);
```

</details>

---

### **Ejercicio 2: Acceso a propiedades**

Usando el objeto `book` del ejercicio anterior, muestra en la consola el título y el autor utilizando tanto la notación del punto como la notación de corchetes.

<details><summary>Mostrar solución</summary>

```js
// Notación del punto
console.log(book.title); // Salida: Cien años de soledad
console.log(book.author); // Salida: Gabriel García Márquez

// Notación de corchetes
console.log(book["title"]); // Salida: Cien años de soledad
console.log(book["author"]); // Salida: Gabriel García Márquez
```

</details>

---

### **Ejercicio 3: Agregar un método a un objeto**

Agrega un método llamado `getSummary` al objeto `book` que retorne una cadena con el formato: "[title] fue escrito por [author] en [year]".

<details><summary>Mostrar solución</summary>

```js
book.getSummary = function () {
  return `${this.title} fue escrito por ${this.author} en ${this.year}`;
};

console.log(book.getSummary()); // Salida: Cien años de soledad fue escrito por Gabriel García Márquez en 1967
```

</details>

---

### **Ejercicio 4: Crear un constructor de objetos**

Crea una función constructora llamada `Movie` que reciba `title`, `director` y `year` como parámetros y cree un objeto con esas propiedades. Luego, crea una instancia llamada `myMovie`.

<details><summary>Mostrar solución</summary>

```js
function Movie(title, director, year) {
  this.title = title;
  this.director = director;
  this.year = year;
}

const myMovie = new Movie("El Padrino", "Francis Ford Coppola", 1972);
console.log(myMovie);
```

</details>

---

### **Ejercicio 5: Desestructuración de objetos**

Usa la desestructuración para extraer las propiedades `title` y `author` del objeto `book` y muéstralas en la consola.

<details><summary>Mostrar solución</summary>

```js
const { title, author } = book;
console.log(title); // Salida: Cien años de soledad
console.log(author); // Salida: Gabriel García Márquez
```

</details>

---

### Ejercicio 6. Lee una clave variable

Obtén el horario de `{ lunes: 9, martes: 11 }` cuando el día llega en una variable.

<details><summary>Mostrar solución</summary>

`const dia = "martes"; console.log(horarios[dia]);` muestra 11. `horarios.dia` buscaría la clave literal «dia».

</details>

---

### Ejercicio 7. Enumera solo las claves

De `{ sala: "A", planta: 2 }` obtén la lista de nombres de propiedad.

<details><summary>Mostrar solución</summary>

`Object.keys(ficha)` devuelve `["sala", "planta"]` para ese objeto.

</details>

---

### Ejercicio 8. Distingue propiedad ausente y cero

Una ficha tiene `plazas: 0`. Comprueba si la propiedad existe sin interpretar su valor como falso.

<details><summary>Mostrar solución</summary>

`Object.hasOwn(ficha, "plazas")` devuelve `true` y también distingue una ficha vacía.

</details>

---

### Ejercicio 9. Conserva el receptor

Crea un objeto con `titulo` y un método que devuelva ese mismo título mediante `this`.

<details><summary>Mostrar solución</summary>

`const sala = { titulo: "Patio", leer() { return this.titulo; } };`. `sala.leer()` devuelve «Patio».

</details>

---

### Ejercicio 10. Renombra al extraer

Extrae la propiedad `nombre` de `{ nombre: "Norte" }` usando una variable llamada `destino`.

<details><summary>Mostrar solución</summary>

`const { nombre: destino } = ficha;` guarda «Norte» en `destino` sin cambiar el objeto.

</details>
