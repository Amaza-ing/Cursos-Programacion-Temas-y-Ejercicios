# **Ejercicios - Tema 7: Posicionamiento en CSS**

## **Instrucciones:**

A continuación, encontrarás 10 ejercicios prácticos sobre el posicionamiento en CSS.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Crear un elemento con `position: relative`**

Crea un `div` con un ancho de 150px, un alto de 100px y color de fondo verde. Luego, desplázalo 30px hacia abajo y 40px hacia la derecha usando `position: relative`.

<details><summary>Mostrar solución</summary>

```css
.box {
  width: 150px;
  height: 100px;
  background-color: green;
  position: relative;
  top: 30px;
  left: 40px;
}
```

```html
<div class="box"></div>
```

</details>

---

### **Ejercicio 2: Crear un contenedor con un elemento `absolute`**

Define un `div` padre con `position: relative` y dentro de él coloca otro `div` con `position: absolute`, que se posicione en la esquina inferior derecha del contenedor.

<details><summary>Mostrar solución</summary>

```css
.container {
  width: 300px;
  height: 200px;
  background-color: lightgray;
  position: relative;
}

.child {
  width: 80px;
  height: 50px;
  background-color: red;
  position: absolute;
  bottom: 0;
  right: 0;
}
```

```html
<div class="container">
  <div class="child"></div>
</div>
```

</details>

---

### **Ejercicio 3: Crear un menú de navegación fijo (`fixed`)**

Crea una barra de navegación de 100% de ancho con color de fondo azul y posición fija en la parte superior de la página.

<details><summary>Mostrar solución</summary>

```css
.navbar {
  width: 100%;
  height: 50px;
  background-color: blue;
  position: fixed;
  top: 0;
  left: 0;
  color: white;
  text-align: center;
  line-height: 50px;
}
```

```html
<div class="navbar">Menú de navegación</div>
```

</details>

---

### **Ejercicio 4: Crear un elemento con `sticky`**

Crea un encabezado `<h2>` que permanezca pegado en la parte superior de la página cuando el usuario haga scroll.

<details><summary>Mostrar solución</summary>

```css
.header {
  background-color: yellow;
  padding: 10px;
  position: sticky;
  top: 0;
}
```

```html
<h2 class="header">Encabezado adhesivo</h2>
<p>Texto de prueba para hacer scroll...</p>
```

</details>

---

### **Ejercicio 5: Centrar un elemento con `absolute` y `transform`**

Crea un `div` de 100x100px con fondo naranja y posiciónalo en el centro exacto de la pantalla usando `position: absolute` y `transform`.

<details><summary>Mostrar solución</summary>

```css
.center-box {
  width: 100px;
  height: 100px;
  background-color: orange;
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}
```

```html
<div class="center-box"></div>
```

</details>

---

### Ejercicio 6. Fija una insignia a la foto

Coloca una etiqueta a 8 px del borde superior derecho de una foto dentro de `figure`.

<details><summary>Mostrar solución</summary>

Usa `figure { position: relative; }` y `.etiqueta { position: absolute; top: 8px; right: 8px; }`.

</details>

---

### Ejercicio 7. Conserva el hueco

Desplaza un aviso 10 px hacia abajo sin desplazar a sus hermanos.

<details><summary>Mostrar solución</summary>

`.aviso { position: relative; top: 10px; }` conserva el espacio original del aviso en el flujo.

</details>

---

### Ejercicio 8. Explica un sticky inmóvil

Un título tiene `position: sticky` y nunca se pega al borde superior al desplazar su contenedor. Falta el umbral.

<details><summary>Mostrar solución</summary>

Añade `top: 0` y prueba dentro de un contenedor con recorrido vertical suficiente.

</details>

---

### Ejercicio 9. Superpone dos tarjetas

Dos tarjetas posicionadas se solapan dentro del mismo contexto de apilamiento. Sitúa delante la tarjeta seleccionada.

<details><summary>Mostrar solución</summary>

Con `position: relative` en las dos, usa `.seleccionada { z-index: 1; }` y deja la otra en `auto`.

</details>

---

### Ejercicio 10. Sitúa una ayuda en la ventana

Añade un enlace que permanezca a 1 rem de la esquina inferior izquierda al desplazarte por una página larga.

<details><summary>Mostrar solución</summary>

`.ayuda { position: fixed; bottom: 1rem; left: 1rem; }`. Colócalo directamente en el cuerpo de la página para usar la ventana como referencia.

</details>
