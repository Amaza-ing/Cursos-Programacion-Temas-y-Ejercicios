# **Ejercicios - Tema 13: Metadatos en HTML y SEO básico**

## **Instrucciones:**

A continuación, encontrarás 10 ejercicios prácticos sobre metadatos en HTML y SEO básico.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Agregar una meta descripción**

Agrega una meta descripción adecuada para una página web sobre desarrollo web.

<details><summary>Mostrar solución</summary>

```html
<meta
  name="description"
  content="Aprende desarrollo web con HTML, CSS y JavaScript desde cero. Recursos y tutoriales gratuitos."
/>
```

</details>

---

### **Ejercicio 2: Configurar Open Graph para una vista previa en redes sociales**

Escribe las etiquetas Open Graph necesarias para mejorar la apariencia de una página de blog en redes sociales.

<details><summary>Mostrar solución</summary>

```html
<meta property="og:title" content="10 Consejos para Mejorar tu Código HTML" />
<meta
  property="og:description"
  content="Descubre los mejores trucos y consejos para escribir código HTML más limpio y eficiente."
/>
<meta property="og:image" content="https://ejemplo.com/img/consejos-html.jpg" />
<meta property="og:url" content="https://ejemplo.com/consejos-html" />
<meta property="og:type" content="article" />
```

</details>

---

### **Ejercicio 3: Definir una etiqueta `robots`**

Especifica una metaetiqueta que impida que los motores de búsqueda indexen la página.

<details><summary>Mostrar solución</summary>

```html
<meta name="robots" content="noindex, nofollow" />
```

</details>

---

### **Ejercicio 4: Configurar el título de la página**

Escribe una etiqueta `<title>` efectiva para una tienda en línea de ropa deportiva.

<details><summary>Mostrar solución</summary>

```html
<title>
  Compra Ropa Deportiva | Descuentos Exclusivos en Zapatillas y Equipamiento
</title>
```

</details>

---

### **Ejercicio 5: Establecer la configuración de viewport para móviles**

Agrega la metaetiqueta adecuada para hacer que una página web sea responsive en dispositivos móviles.

<details><summary>Mostrar solución</summary>

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

</details>

---

### Ejercicio 6. Distingue páginas parecidas

Dos fichas del mismo museo usan el título genérico «Colección». Redacta títulos que identifiquen cada sala.

<details><summary>Mostrar solución</summary>

Usa «Cerámica romana | Museo del Valle» y «Grabados del siglo XIX | Museo del Valle» en sus respectivos `title`.

</details>

---

### Ejercicio 7. Describe una ficha concreta

Redacta una descripción de la ficha de un taller de encuadernación indicando quién puede asistir y qué encontrará.

<details><summary>Mostrar solución</summary>

Un ejemplo es «Taller de encuadernación para principiantes. Consulta materiales, horario y plazas disponibles». Sitúalo en `meta name="description"`.

</details>

---

### Ejercicio 8. Unifica una URL duplicada

La página `/agenda` también se abre con parámetros de campaña. Indica la dirección preferida para la indexación.

<details><summary>Mostrar solución</summary>

En `head` coloca `<link rel="canonical" href="https://example.org/agenda">` en las variantes que presentan el mismo contenido.

</details>

---

### Ejercicio 9. Prepara la imagen social

Un enlace se compartirá en redes. Indica una dirección absoluta para su imagen de vista previa y una descripción.

<details><summary>Mostrar solución</summary>

Usa `<meta property="og:image" content="https://example.org/cartel.jpg">` y `<meta property="og:image:alt" content="Cartel de la feria de junio">`.

</details>

---

### Ejercicio 10. Comprueba una portada publicada

El resultado de búsqueda muestra un texto distinto de tu descripción. Explica qué comprobarías en el HTML y qué decide el buscador.

<details><summary>Mostrar solución</summary>

Revisa que la página publicada tenga la descripción correcta y accesible en `head`. El buscador puede elegir otro fragmento del contenido según la búsqueda.

</details>
