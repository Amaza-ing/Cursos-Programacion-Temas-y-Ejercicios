# **Ejercicios - Tema 12: Media Queries y Diseño Responsivo**

## **Instrucciones:**

A continuación, encontrarás 10 ejercicios prácticos sobre media queries y diseño responsivo en CSS.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Cambiar el color de fondo en pantallas pequeñas**

Crea una media query que cambie el color de fondo del `<body>` a azul cuando el ancho de la pantalla sea menor a 600 píxeles.

<details><summary>Mostrar solución</summary>

```css
@media (max-width: 600px) {
  body {
    background-color: blue;
  }
}
```

</details>

---

### **Ejercicio 2: Adaptar el tamaño de fuente en diferentes dispositivos**

Haz que los párrafos tengan un tamaño de fuente de 14px en móviles (menos de 600px), 16px en tabletas (entre 600px y 1024px) y 18px en pantallas grandes (más de 1024px).

<details><summary>Mostrar solución</summary>

```css
/* Móviles */
@media (max-width: 600px) {
  p {
    font-size: 14px;
  }
}

/* Tabletas */
@media (min-width: 601px) and (max-width: 1024px) {
  p {
    font-size: 16px;
  }
}

/* Pantallas grandes */
@media (min-width: 1025px) {
  p {
    font-size: 18px;
  }
}
```

</details>

---

### **Ejercicio 3: Ocultar un elemento en dispositivos móviles**

Crea una media query que oculte un menú de navegación (`.nav`) en pantallas menores a 768 píxeles.

<details><summary>Mostrar solución</summary>

```css
@media (max-width: 768px) {
  .nav {
    display: none;
  }
}
```

</details>

---

### **Ejercicio 4: Cambiar el diseño de una galería de imágenes**

Crea una galería de imágenes que muestre las imágenes en una sola columna en dispositivos móviles y en tres columnas en pantallas grandes.

<details><summary>Mostrar solución</summary>

```css
.gallery {
  display: grid;
  grid-template-columns: 1fr;
  gap: 10px;
}

@media (min-width: 768px) {
  .gallery {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

```html
<div class="gallery">
  <img src="img1.jpg" alt="Imagen 1" />
  <img src="img2.jpg" alt="Imagen 2" />
  <img src="img3.jpg" alt="Imagen 3" />
</div>
```

</details>

---

### **Ejercicio 5: Cambiar la alineación del texto en modo horizontal**

Usa media queries para que el texto de un párrafo esté alineado al centro en orientación vertical y alineado a la izquierda en orientación horizontal.

<details><summary>Mostrar solución</summary>

```css
/* Orientación vertical */
@media (orientation: portrait) {
  p {
    text-align: center;
  }
}

/* Orientación horizontal */
@media (orientation: landscape) {
  p {
    text-align: left;
  }
}
```

</details>

---

### Ejercicio 6. Prueba un umbral exacto

Una barra cambia de una a dos columnas al llegar a 48 rem. Comprueba qué ocurre justo en el límite.

<details><summary>Mostrar solución</summary>

Define una columna por defecto y usa `@media (min-width: 48rem) { .barra { grid-template-columns: 1fr 1fr; } }` con `display: grid`. En el límite ya hay dos columnas.

</details>

---

### Ejercicio 7. Adapta la impresión

Oculta el menú al imprimir pero conserva las instrucciones del artículo.

<details><summary>Mostrar solución</summary>

`@media print { nav { display: none; } }`. Comprueba la vista previa de impresión.

</details>

---

### Ejercicio 8. Distingue contenedor y ventana

Una ficha aparece en un lateral estrecho incluso en escritorio. Cambia su distribución cuando su contenedor alcance 30 rem.

<details><summary>Mostrar solución</summary>

Declara `container-type: inline-size` en el envoltorio y `@container (min-width: 30rem) { .ficha { display: flex; } }`. Estrecha solo el lateral.

</details>

---

### Ejercicio 9. Haz que la foto quepa

Una foto de 1000 px desborda una tarjeta de 280 px. Evita el desbordamiento conservando su proporción.

<details><summary>Mostrar solución</summary>

`.tarjeta img { max-width: 100%; height: auto; }` limita el ancho a la tarjeta.

</details>

---

### Ejercicio 10. Ajusta los controles táctiles

Aumenta el relleno de un botón cuando el dispositivo indique un puntero principal de poca precisión.

<details><summary>Mostrar solución</summary>

`@media (pointer: coarse) { button { padding: .8rem 1rem; } }`. Comprueba el cambio con la emulación de entrada táctil.

</details>
