# **Tema 12: Uso de accesibilidad en HTML**

## **1. Introducción**

La accesibilidad en HTML es fundamental para garantizar que todas las personas, incluidas aquellas con discapacidades visuales, auditivas o cognitivas, puedan interactuar con los sitios web de manera efectiva. El uso de etiquetas semánticas y atributos específicos mejora la usabilidad y la experiencia del usuario.

---

## **2. Importancia de la accesibilidad en la web**

- Permite que las personas con discapacidades utilicen tecnologías asistivas como lectores de pantalla.
- Mejora la experiencia de usuario para todos los visitantes.
- Permite cubrir criterios de accesibilidad, por ejemplo, que cada control tenga un nombre y se pueda usar con teclado.
- Beneficia el posicionamiento SEO y la estructura del código.

---

## **3. Atributos de accesibilidad en HTML**

### **3.1. Uso de `aria-label`**

El atributo `aria-label` proporciona un nombre accesible de un elemento cuando no hay un texto visible adecuado.

**Ejemplo:**

```html
<button aria-label="Enviar formulario">📩</button>
```

En este caso, un lector de pantalla leerá "Enviar formulario", aunque el botón solo muestra un ícono.

---

### **3.2. Uso de `aria-labelledby`**

Este atributo enlaza un elemento con otro que actúa como su etiqueta.

**Ejemplo:**

```html
<label for="username" id="label-name">Nombre:</label>
<input type="text" id="username" aria-labelledby="label-name" />
```

---

### **3.3. Uso de `aria-describedby`**

Proporciona información adicional sobre un elemento enlazándolo con una descripción.

**Ejemplo:**

```html
<label for="user">Nombre de usuario</label>
<input type="text" id="user" minlength="6" aria-describedby="user-help" />
<p id="user-help">Debe contener al menos 6 caracteres.</p>
```

---

## **4. Buenas prácticas para mejorar la accesibilidad**

### **4.1. Uso correcto de etiquetas semánticas**

Emplear etiquetas como `<header>`, `<nav>`, `<main>`, `<article>` y `<footer>` ayuda a la estructura y comprensión del contenido.

### **4.2. Uso de `alt` en imágenes**

El atributo `alt` es esencial para describir el contenido de las imágenes.

**Ejemplo:**

```html
<img src="paisaje.jpg" alt="Imagen de un paisaje montañoso al atardecer" />
```

### **4.3. Navegación accesible con `tabindex`**

Los enlaces con `href` ya reciben el foco al pulsar Tab. Colócalos en el orden de lectura que necesita la página. Los valores positivos de `tabindex` se recorren antes que los controles normales y pueden separar el foco de su posición visual.

**Ejemplo:**

```html
<a href="index.html">Inicio</a>
<a href="servicios.html">Servicios</a>
<a href="contacto.html">Contacto</a>
```

### **4.4. Uso de `role` para definir elementos**

Usa una etiqueta nativa cuando ya represente el propósito del elemento. `nav` proporciona el rol de navegación por sí misma. Un nombre permite distinguir esta navegación de otra en la misma página.

**Ejemplo:**

```html
<nav aria-label="Principal">
  <ul>
    <li><a href="#">Inicio</a></li>
    <li><a href="#">Blog</a></li>
  </ul>
</nav>
```

---

[![Accesibilidad & Lighthouse](https://img.youtube.com/vi/z8KEdAktCQQ/0.jpg)](https://www.youtube.com/watch?v=z8KEdAktCQQ&list=PLzA2VyZwsq_9NPG0g7N4fo6lw50rWnWPc)

---

## **5. Consideraciones finales**

- **Evitar el uso exclusivo de colores** para transmitir información.
- **Garantizar suficiente contraste** entre texto y fondo.
- **Probar accesibilidad** con herramientas como Lighthouse o el validador de W3C.

---

En el próximo tema, exploraremos **cómo optimizar el seo y uso correcto de los metadatos**.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-12-Accesibilidad.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/HTML/Temas/HTML-12-Accesibilidad)
