# **Ejercicios - Tema 1: Introducción a CSS**

## **Instrucciones:**

A continuación, encontrarás 10 ejercicios prácticos sobre la introducción a CSS.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Aplicar un estilo en línea**

Crea un párrafo en HTML que tenga el color de texto rojo utilizando CSS en línea.

<details><summary>Mostrar solución</summary>

```html
<p style="color: red;">Este es un párrafo con CSS en línea.</p>
```

</details>

---

### **Ejercicio 2: Usar CSS interno**

Crea un documento HTML que defina un estilo CSS en la etiqueta `<style>` para que todos los párrafos tengan color azul.

<details><summary>Mostrar solución</summary>

```html
<!DOCTYPE html>
<html>
  <head>
    <style>
      p {
        color: blue;
      }
    </style>
  </head>
  <body>
    <p>Este es un párrafo con CSS interno.</p>
  </body>
</html>
```

</details>

---

### **Ejercicio 3: Aplicar un estilo desde un archivo externo**

Crea un archivo CSS externo llamado `styles.css` y aplícalo a un documento HTML para que los títulos `<h1>` tengan color verde.

<details><summary>Mostrar solución</summary>

**Archivo `styles.css`**:

```css
h1 {
  color: green;
}
```

**Archivo `index.html`**:

```html
<!DOCTYPE html>
<html>
  <head>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <h1>Este es un título con CSS externo.</h1>
  </body>
</html>
```

</details>

---

### **Ejercicio 4: Modificar el tamaño del texto**

Usa CSS para cambiar el tamaño del texto de un párrafo a 20 píxeles.

<details><summary>Mostrar solución</summary>

```html
<!DOCTYPE html>
<html>
  <head>
    <style>
      p {
        font-size: 20px;
      }
    </style>
  </head>
  <body>
    <p>Este es un párrafo con tamaño de texto de 20px.</p>
  </body>
</html>
```

</details>

---

### **Ejercicio 5: Usar múltiples propiedades CSS**

Crea un párrafo con CSS que tenga color de texto rojo, tamaño de fuente de 18px y alineación centrada.

<details><summary>Mostrar solución</summary>

```html
<!DOCTYPE html>
<html>
  <head>
    <style>
      p {
        color: red;
        font-size: 18px;
        text-align: center;
      }
    </style>
  </head>
  <body>
    <p>Este es un párrafo con múltiples propiedades CSS.</p>
  </body>
</html>
```

</details>

---

### Ejercicio 6. Repara una ruta de estilos

Con `index.html` en la raíz y `tema.css` dentro de `css`, enlaza ambos archivos y comprueba la carga.

<details><summary>Mostrar solución</summary>

Escribe `<link rel="stylesheet" href="css/tema.css">` en el `head`. Una regla `body { color: navy; }` debe cambiar el texto.

</details>

---

### Ejercicio 7. Sigue la cascada

En la misma hoja escribe dos reglas `p` que den colores distintos al texto. Predice qué color se verá al invertirlas.

<details><summary>Mostrar solución</summary>

Con `p { color: teal; }` seguido de `p { color: navy; }` gana el azul marino. Al invertir las reglas gana el verde azulado.

</details>

---

### Ejercicio 8. Observa la herencia

Asigna un color a un `article` que contenga un párrafo y un enlace. Averigua qué color hereda el párrafo.

<details><summary>Mostrar solución</summary>

`article { color: maroon; }` hace que el párrafo use granate salvo que tenga una regla propia. Inspecciona el valor calculado de `color`.

</details>

---

### Ejercicio 9. Comparte una hoja

Haz que dos páginas del mismo directorio muestren el mismo color de fondo. Cambia el color desde un solo archivo.

<details><summary>Mostrar solución</summary>

Enlaza ambas páginas con `<link rel="stylesheet" href="tema.css">`. Cambia en esa hoja `body { background-color: ivory; }` y recarga las dos.

</details>

---

### Ejercicio 10. Encuentra una declaración ignorada

Un aviso usa `color: ocean;` y el navegador conserva el color anterior. Corrige el valor y comprueba qué sucede.

<details><summary>Mostrar solución</summary>

Usa un color CSS válido, por ejemplo `color: teal;`. En el inspector deja de aparecer la advertencia y cambia el color calculado.

</details>
