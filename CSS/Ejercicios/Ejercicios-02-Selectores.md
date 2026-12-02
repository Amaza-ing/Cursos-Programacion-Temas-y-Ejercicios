# **Ejercicios - Tema 2: Selectores y especificidad en CSS**

## **Instrucciones:**

A continuación, encontrarás 10 ejercicios prácticos sobre selectores y especificidad en CSS.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Usar un selector de etiqueta**

Aplica un color de fondo amarillo a todos los párrafos (`<p>`) de una página web.

<details><summary>Mostrar solución</summary>

```css
p {
  background-color: yellow;
}
```

</details>

---

### **Ejercicio 2: Usar un selector de clase**

Crea una clase llamada `.danger` y úsala para hacer que el texto de los elementos a los que se aplique sea rojo y en negrita.

<details><summary>Mostrar solución</summary>

```css
.danger {
  color: red;
  font-weight: bold;
}
```

```html
<p class="danger">Este es un párrafo importante.</p>
```

</details>

---

### **Ejercicio 3: Usar un selector de ID**

Crea un ID llamado `#some-title` y úsalo para centrar el texto de un encabezado `<h1>`.

<details><summary>Mostrar solución</summary>

```css
#some-title {
  text-align: center;
}
```

```html
<h1 id="some-title">Este es un título centrado</h1>
```

</details>

---

### **Ejercicio 4: Usar un selector de descendencia**

Selecciona todos los enlaces (`<a>`) que estén dentro de un párrafo (`<p>`) y cambia su color a azul.

<details><summary>Mostrar solución</summary>

```css
p a {
  color: blue;
}
```

```html
<p>Visita <a href="#">este enlace</a> para más información.</p>
```

</details>

---

### **Ejercicio 5: Usar la especificidad**

Aplica diferentes estilos a un párrafo usando un selector de tipo, un selector de clase y un selector de ID. Observa cuál tiene prioridad.

<details><summary>Mostrar solución</summary>

```css
p {
  color: black;
}
.special {
  color: green;
}
#some-id {
  color: red;
}
```

```html
<p id="some-id" class="special">
  Este párrafo tendrá color rojo por la especificidad del ID.
</p>
```

</details>

---

### Ejercicio 6. Selecciona hijos directos

En una lista con sublistas, marca solo los elementos que cuelgan directamente de `.menu`.

<details><summary>Mostrar solución</summary>

Usa `.menu > li { border-left: 2px solid teal; }`. Los `li` de la sublista quedan sin ese borde.

</details>

---

### Ejercicio 7. Marca el párrafo contiguo

Destaca únicamente el primer párrafo que siga inmediatamente a un `h2`.

<details><summary>Mostrar solución</summary>

`h2 + p { font-weight: bold; }` selecciona el hermano siguiente. Un segundo párrafo seguido conserva su peso.

</details>

---

### Ejercicio 8. Filtra por atributo

Pon un borde a los campos de correo sin afectar a los de texto.

<details><summary>Mostrar solución</summary>

`input[type="email"] { border: 2px solid navy; }` coincide con el tipo indicado. Compruébalo junto a un `input type="text"`.

</details>

---

### Ejercicio 9. Combina dos clases

En un calendario hay celdas `dia` y elementos `activo`. Colorea solo las celdas que tienen ambas clases.

<details><summary>Mostrar solución</summary>

Usa `.dia.activo { background: gold; }`. Un espacio entre las clases buscaría un descendiente y cambiaría la selección.

</details>

---

### Ejercicio 10. Resuelve un empate

Dos reglas de clase asignan colores distintos a `<p class="nota urgente">`. ¿Influye invertir las clases en el HTML?

<details><summary>Mostrar solución</summary>

Con igual especificidad y las mismas condiciones de cascada, gana la última regla de la hoja. Cambiar `nota urgente` por `urgente nota` mantiene el resultado.

</details>
