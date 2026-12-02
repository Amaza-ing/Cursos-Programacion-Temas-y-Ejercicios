# **Ejercicios - Tema 8: Imágenes en HTML y optimización para la web**

## **Instrucciones:**

A continuación, encontrarás 10 ejercicios prácticos sobre imágenes en HTML.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Insertar una imagen básica**

Crea un documento HTML que muestre una imagen ubicada en la misma carpeta que el archivo HTML.

<details><summary>Mostrar solución</summary>

```html
<img src="imagen.jpg" alt="Descripción de la imagen" />
```

</details>

---

### **Ejercicio 2: Definir tamaño de una imagen**

Modifica el código del ejercicio anterior para que la imagen tenga un ancho de 400 píxeles y una altura de 300 píxeles.

<details><summary>Mostrar solución</summary>

```html
<img
  src="imagen.jpg"
  width="400"
  height="300"
  alt="Imagen con tamaño definido"
/>
```

</details>

---

### **Ejercicio 3: Aplicar carga diferida (`loading="lazy"`)**

Añade el atributo `loading="lazy"` a la imagen para que solo se cargue cuando el usuario la vea en pantalla.

<details><summary>Mostrar solución</summary>

```html
<img src="imagen.jpg" alt="Imagen con carga diferida" loading="lazy" />
```

</details>

---

### **Ejercicio 4: Usar diferentes formatos de imagen**

Crea un documento HTML que muestre una imagen en formato `.webp` y otra en formato `.svg`.

<details><summary>Mostrar solución</summary>

```html
<img src="imagen.webp" alt="Imagen en formato WebP" />
<img src="logo.svg" alt="Logotipo en formato SVG" />
```

</details>

---

### **Ejercicio 5: Imagen con enlace**

Haz que una imagen actúe como un enlace a otra página web.

<details><summary>Mostrar solución</summary>

```html
<a href="https://www.ejemplo.com">
  <img src="imagen.jpg" alt="Imagen con enlace" />
</a>
```

</details>

---

### Ejercicio 6. Oculta un adorno a la lectura asistida

Una pequeña onda separa dos secciones y no aporta información. Escribe su imagen con un texto alternativo adecuado.

<details><summary>Mostrar solución</summary>

`<img src="onda.svg" alt="">` permite omitir el adorno en la lectura.

</details>

---

### Ejercicio 7. Nombra una acción con imagen

Un enlace de vuelta a la portada contiene únicamente un icono de casa. Dale un nombre que explique el destino.

<details><summary>Mostrar solución</summary>

`<a href="index.html"><img src="casa.svg" alt="Volver a la portada"></a>`.

</details>

---

### Ejercicio 8. Reserva el espacio correcto

Una fotografía mide 1200 por 800. Indica esas dimensiones y permite que se reduzca en una pantalla estrecha.

<details><summary>Mostrar solución</summary>

Usa `width="1200" height="800"` en `img` y `max-width: 100%; height: auto;` en CSS. La proporción se mantiene.

</details>

---

### Ejercicio 9. Añade un pie visible

Acompaña una foto del puente con «Puente del sur, 1982» debajo y distingue el pie de la descripción visual.

<details><summary>Mostrar solución</summary>

Usa `<figure><img src="puente.jpg" alt="Arco de piedra sobre el río"><figcaption>Puente del sur, 1982</figcaption></figure>`.

</details>

---

### Ejercicio 10. Corrige una ruta de imagen

Desde `noticias/hoy.html` carga `fotos/patio.jpg`, donde `noticias` y `fotos` son carpetas hermanas.

<details><summary>Mostrar solución</summary>

`<img src="../fotos/patio.jpg" alt="Patio del centro">`. Comprueba en Red que la petición devuelve la imagen.

</details>
