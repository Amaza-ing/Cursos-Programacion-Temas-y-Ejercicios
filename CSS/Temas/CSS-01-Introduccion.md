# **Tema 1: Introducción a CSS**

## **1. ¿Qué es CSS y para qué sirve?**

CSS (_Cascading Style Sheets_ o Hojas de Estilo en Cascada) es un lenguaje utilizado para definir el diseño y la presentación de documentos HTML. Permite mejorar la apariencia de una página web, separando la estructura del contenido del diseño visual.

### **Características clave de CSS:**

- Permite personalizar el estilo de una página web.
- Separa el contenido (HTML) de la presentación.
- Facilita el mantenimiento y la reutilización de estilos.
- Mejora la accesibilidad y la experiencia del usuario.
- Compatible con todos los navegadores modernos.

---

## **2. ¿Cómo funciona CSS?**

CSS trabaja aplicando reglas de estilo a los elementos HTML. Estas reglas pueden definirse de distintas formas y en diferentes ubicaciones dentro del código.

### **Estructura de una regla CSS:**

```css
selector {
  propiedad: valor;
}
```

### **Ejemplo de una regla CSS:**

```css
p {
  color: blue;
  font-size: 16px;
}
```

En este caso:

- `p` es el **selector**, que indica que se aplicará el estilo a todos los párrafos (`<p>`).
- `color` y `font-size` son **propiedades**.
- `blue` y `16px` son los **valores** de esas propiedades.

---

## **3. Formas de aplicar CSS**

Existen tres maneras principales de incluir CSS en un documento HTML:

### **1. CSS en línea (inline CSS)**

Se aplica directamente en la etiqueta HTML mediante el atributo `style`.

```html
<p style="color: red; font-size: 18px;">
  Este es un párrafo con estilo en línea.
</p>
```

✔ Rápido para pequeños cambios, pero difícil de mantener en proyectos grandes. No está recomendado usarlo si hay alternativa.

### **2. CSS interno (internal CSS)**

Se coloca dentro de la etiqueta `<style>` en el `<head>` del documento HTML.

```html
<!DOCTYPE html>
<html>
  <head>
    <style>
      p {
        color: green;
        font-size: 20px;
      }
    </style>
  </head>
  <body>
    <p>Este es un párrafo con CSS interno.</p>
  </body>
</html>
```

✔ Útil para páginas pequeñas sin necesidad de múltiples archivos CSS.

### **3. CSS externo (external CSS)**

Se guarda en un archivo separado (`.css`) y se enlaza desde el HTML con `<link>`.

**Archivo `styles.css`**:

```css
h1 {
  color: purple;
  text-align: center;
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

✔ La mejor práctica para proyectos grandes y escalables.

---

## **4. Cascada y especificidad en CSS**

El nombre "Cascading Style Sheets" proviene del concepto de **cascada**, que determina el orden de prioridad de las reglas de estilo.

### **Orden de aplicación de estilos:**

Un `<link>` y un bloque `<style>` pueden definir reglas del mismo origen y prioridad. Entre reglas normales del autor, en la misma capa, gana el selector más específico. Si empatan, gana la declaración que aparece después. Puedes comprobarlo intercambiando en el HTML un `<link>` y un `<style>` que asignen colores distintos a `p`.

Los estilos en línea prevalecen frente a esas reglas normales. La declaración `!important` cambia el nivel de prioridad y se evalúa antes que la especificidad.

### **Ejemplo de prioridad:**

```css
p {
  color: blue !important; /* Se aplicará este color */
}

p {
  color: red;
}
```

El párrafo queda azul porque esa declaración es importante y la roja es normal. Entre declaraciones importantes también cuentan el origen y la capa. Por ejemplo, una declaración importante del usuario tiene prioridad sobre una importante del autor.

---

[![Cómo empezar con CSS](https://img.youtube.com/vi/4SHxtVj5NL4/0.jpg)](https://www.youtube.com/watch?v=4SHxtVj5NL4&list=PLzA2VyZwsq_9hRcJ0nEDQkoI1aK5V74y-)

---

## **5. Buenas prácticas en CSS**

- Usar archivos CSS externos para mantener el código organizado.
- Evitar el uso excesivo de estilos en línea.
- Mantener una estructura clara con comentarios en el código.
- Reutilizar clases y evitar IDs cuando sea posible.
- Optimizar el código evitando reglas innecesarias.

---

En el próximo tema, exploraremos **selectores y especificidad en CSS**, fundamentales para aplicar estilos de manera efectiva en una página web.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-01-Introducción.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/CSS/Temas/CSS-01-Introduccion)
