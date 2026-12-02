# **Ejercicios - Tema 3: El Modelo de Caja en CSS**

## **Instrucciones:**

A continuación, encontrarás 10 ejercicios prácticos sobre el modelo de caja en CSS.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Definir márgenes y padding**

Crea un `div` con un fondo gris, un margen de 20 píxeles y un padding de 10 píxeles.

<details><summary>Mostrar solución</summary>

```css
.box {
  background-color: gray;
  margin: 20px;
  padding: 10px;
}
```

```html
<div class="box">Este es un contenedor con margen y padding.</div>
```

</details>

---

### **Ejercicio 2: Usar `box-sizing: border-box`**

Define un `div` con un ancho de 200 píxeles, un borde de 5 píxeles y activa la propiedad `box-sizing: border-box`.

<details><summary>Mostrar solución</summary>

```css
.container {
  width: 200px;
  border: 5px solid black;
  box-sizing: border-box;
}
```

```html
<div class="container">Este contenedor usa box-sizing.</div>
```

</details>

---

### **Ejercicio 3: Aplicar diferentes márgenes**

Crea un `div` con diferentes márgenes: 10 píxeles arriba, 20 píxeles a la derecha, 30 píxeles abajo y 40 píxeles a la izquierda.

<details><summary>Mostrar solución</summary>

```css
.margin-box {
  margin: 10px 20px 30px 40px;
}
```

```html
<div class="margin-box">Este es un contenedor con márgenes diferentes.</div>
```

</details>

---

### **Ejercicio 4: Crear un borde redondeado**

Define un `div` con un borde de 2 píxeles sólido negro y esquinas redondeadas de 15 píxeles.

<details><summary>Mostrar solución</summary>

```css
.rounded-box {
  border: 2px solid black;
  border-radius: 15px;
}
```

```html
<div class="rounded-box">Este es un contenedor con bordes redondeados.</div>
```

</details>

---

### **Ejercicio 5: Crear un efecto de sombra**

Crea un `div` con un fondo azul y una sombra de 5 píxeles de desplazamiento en los ejes X e Y, con una opacidad de 0.5.

<details><summary>Mostrar solución</summary>

```css
.shadow-box {
  background-color: blue;
  box-shadow: 5px 5px 10px rgba(0, 0, 0, 0.5);
}
```

```html
<div class="shadow-box">Este es un contenedor con sombra.</div>
```

</details>

---

### Ejercicio 6. Calcula el ancho exterior

Una caja `content-box` mide 180 px de ancho, con 12 px de relleno y 2 px de borde por lado. Calcula su anchura hasta el borde.

<details><summary>Mostrar solución</summary>

Suma `180 + 2 × 12 + 2 × 2`. El inspector debe indicar 208 px de borde a borde.

</details>

---

### Ejercicio 7. Ajusta el contenido a un hueco

Una etiqueta de 160 px en `border-box` tiene 10 px de relleno y 2 px de borde por lado. Averigua qué ancho queda para el texto.

<details><summary>Mostrar solución</summary>

Quedan `160 − 20 − 4 = 136` px. Compruébalo en la representación de la caja del inspector.

</details>

---

### Ejercicio 8. Centra una ficha

Centra un bloque de 16 rem dentro de una columna más ancha sin mover su texto al centro.

<details><summary>Mostrar solución</summary>

Usa `.ficha { width: 16rem; margin-inline: auto; }`. El espacio libre se reparte entre los dos márgenes.

</details>

---

### Ejercicio 9. Compara dos márgenes verticales

Coloca dos bloques en el flujo normal con márgenes contiguos de 18 y 26 px. Predice la separación si los márgenes colapsan.

<details><summary>Mostrar solución</summary>

Sin bordes u otros factores que impidan el colapso, el espacio entre bloques es 26 px. Mídelo entre los bordes de sus cajas.

</details>

---

### Ejercicio 10. Amplía un botón

Aumenta en 8 px por lado la superficie pulsable de un botón sin alejarlo mediante márgenes.

<details><summary>Mostrar solución</summary>

Añade `padding: 8px;`. El relleno forma parte del botón y responde al clic. Un margen sería espacio exterior.

</details>
