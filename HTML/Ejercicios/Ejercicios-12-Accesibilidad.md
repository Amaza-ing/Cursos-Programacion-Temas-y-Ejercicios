# **Ejercicios - Tema 12: Accesibilidad en HTML**

## **Instrucciones:**

A continuación, encontrarás 10 ejercicios prácticos sobre accesibilidad en HTML.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Agregar `aria-label` a un botón con ícono**

Crea un botón que contenga solo un ícono (por ejemplo, un sobre de correo) y usa `aria-label` para describir su función.

<details><summary>Mostrar solución</summary>

```html
<button aria-label="Enviar mensaje">📩</button>
```

</details>

---

### **Ejercicio 2: Mejorar accesibilidad con `aria-labelledby`**

Corrige el siguiente código para que el campo de entrada esté correctamente etiquetado con `aria-labelledby`.

```html
<input type="text" id="username" /> <label for="username">Nombre</label>
```

<details><summary>Mostrar solución</summary>

```html
<label for="username" id="label-name">Nombre</label>
<input type="text" id="username" aria-labelledby="label-name" />
```

</details>

---

### **Ejercicio 3: Agregar `alt` a una imagen**

Corrige el siguiente código para que la imagen tenga un texto alternativo adecuado.

```html
<img src="paisaje.jpg" />
```

<details><summary>Mostrar solución</summary>

```html
<img src="paisaje.jpg" alt="Imagen de un paisaje montañoso al atardecer" />
```

</details>

---

### **Ejercicio 4: Comprobar el orden del foco con teclado**

Haz que Tab recorra Inicio, Servicios y Contacto en el orden de lectura, sin asignar posiciones numéricas.

```html
<ul>
  <li><a href="#">Inicio</a></li>
  <li><a href="#">Servicios</a></li>
  <li><a href="#">Contacto</a></li>
</ul>
```

<details><summary>Mostrar solución</summary>

```html
<ul>
  <li><a href="index.html">Inicio</a></li>
  <li><a href="servicios.html">Servicios</a></li>
  <li><a href="contacto.html">Contacto</a></li>
</ul>
```

</details>

---

### **Ejercicio 5: Usar `role` para definir elementos**

Añade el atributo `role` al siguiente código para indicar que la navegación es un menú.

```html
<nav>
  <ul>
    <li><a href="#">Inicio</a></li>
    <li><a href="#">Blog</a></li>
  </ul>
</nav>
```

<details><summary>Mostrar solución</summary>

```html
<nav role="navigation">
  <ul>
    <li><a href="#">Inicio</a></li>
    <li><a href="#">Blog</a></li>
  </ul>
</nav>
```

</details>

---

### Ejercicio 6. Salta el menú con teclado

Añade el primer enlace de una página para que permita ir directamente a las noticias.

<details><summary>Mostrar solución</summary>

`<a href="#noticias">Saltar a las noticias</a>` apunta a `<main id="noticias">`. Pruébalo con Tab e Intro.

</details>

---

### Ejercicio 7. Asocia una ayuda de formato

Un campo de socio necesita una etiqueta y la indicación «Seis cifras». Relaciona ambos textos con el campo.

<details><summary>Mostrar solución</summary>

`<label for="socio">Número de socio</label><input id="socio" aria-describedby="ayuda"><p id="ayuda">Seis cifras</p>`.

</details>

---

### Ejercicio 8. Elige un control de acción

Un texto pulsable abre un panel. Sustituye el `span` que imitaba un botón por un control con teclado.

<details><summary>Mostrar solución</summary>

Usa `<button type="button">Abrir panel</button>` y conecta el manejador al botón. Prueba con Tab, Intro y Espacio.

</details>

---

### Ejercicio 9. Conserva el orden de tabulación

Tres enlaces aparecen en orden visual A, B y C, pero tienen `tabindex` positivos en orden inverso. Recupera el orden del documento.

<details><summary>Mostrar solución</summary>

Quita los `tabindex` positivos. Los enlaces con `href` ya se recorren con Tab en su orden natural.

</details>

---

### Ejercicio 10. Describe un grupo de opciones

Tres radios eligen mañana, tarde o noche. Añade un nombre para el grupo que los lectores de pantalla puedan anunciar.

<details><summary>Mostrar solución</summary>

Agrúpalos en `<fieldset><legend>Turno de visita</legend>…</fieldset>`. Cada radio conserva su propia etiqueta y comparte el atributo `name`.

</details>
