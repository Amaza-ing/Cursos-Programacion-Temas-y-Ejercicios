# **Ejercicios - Tema 5: Colores y Fondos en CSS**

## **Instrucciones:**

A continuación, encontrarás 10 ejercicios prácticos sobre colores y fondos en CSS.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Aplicar color a un texto**

Crea un párrafo con el color de texto rojo.

<details><summary>Mostrar solución</summary>

```css
p {
  color: red;
}
```

```html
<p>Este es un texto en color rojo.</p>
```

</details>

---

### **Ejercicio 2: Usar un color hexadecimal**

Crea un encabezado `<h1>` con color de texto azul utilizando un código hexadecimal.

<details><summary>Mostrar solución</summary>

```css
h1 {
  color: #0000ff;
}
```

```html
<h1>Este título es azul.</h1>
```

</details>

---

### **Ejercicio 3: Aplicar una imagen de fondo**

Crea un `div` con una imagen de fondo llamada `fondo.jpg`.

<details><summary>Mostrar solución</summary>

```css
div {
  background-image: url("fondo.jpg");
  width: 300px;
  height: 200px;
}
```

```html
<div>Este es un contenedor con una imagen de fondo.</div>
```

</details>

---

### **Ejercicio 4: Crear un degradado de fondo**

Crea un `div` con un fondo degradado de rojo a azul de izquierda a derecha.

<details><summary>Mostrar solución</summary>

```css
div {
  background: linear-gradient(to right, red, blue);
  width: 300px;
  height: 200px;
}
```

```html
<div>Este es un contenedor con un fondo degradado.</div>
```

</details>

---

### **Ejercicio 5: Fijar una imagen de fondo**

Crea un `div` con una imagen de fondo que permanezca fija al hacer scroll.

<details><summary>Mostrar solución</summary>

```css
div {
  background-image: url("fondo.jpg");
  background-attachment: fixed;
  width: 100%;
  height: 300px;
}
```

```html
<div>Este es un contenedor con una imagen de fondo fija.</div>
```

</details>

---

### Ejercicio 6. Colorea solo la superficie

Aplica un fondo azul al 50 % sobre blanco conservando el texto negro completamente opaco.

<details><summary>Mostrar solución</summary>

`.cartel { background-color: rgb(0 80 200 / 50%); color: black; }`. La transparencia afecta únicamente al fondo.

</details>

---

### Ejercicio 7. Repite una trama horizontal

Usa la imagen local `puntos.png` como franja repetida solo a lo ancho de una cabecera.

<details><summary>Mostrar solución</summary>

`.cabecera { background-image: url("puntos.png"); background-repeat: repeat-x; }`.

</details>

---

### Ejercicio 8. Ajusta una foto completa

En una caja cuadrada muestra completa una foto rectangular sin deformarla.

<details><summary>Mostrar solución</summary>

`background-size: contain; background-position: center; background-repeat: no-repeat;` conserva la proporción. Puede quedar espacio a los lados o arriba y abajo.

</details>

---

### Ejercicio 9. Cubre un panel

El mismo panel debe quedar cubierto incluso si se recortan los extremos de la imagen. ¿Qué propiedad cambiarías?

<details><summary>Mostrar solución</summary>

Sustituye `contain` por `cover`. Con `background-position: center` el recorte se reparte alrededor del centro.

</details>

---

### Ejercicio 10. Comprueba el color alternativo

Una banda con imagen debe seguir distinguiéndose si no carga el archivo. Prepara la hoja y prueba una ruta inexistente.

<details><summary>Mostrar solución</summary>

Declara `background-color: navy; color: white;` junto a `background-image`. Al fallar la imagen quedan el fondo marino y el texto blanco.

</details>
