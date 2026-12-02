# **Tema 1: ¿Qué es HTML y cómo funciona?**

## **1. Introducción a HTML**

HTML (_HyperText Markup Language_) es el lenguaje de marcado utilizado para estructurar el contenido en la web. No es un lenguaje de programación, sino un sistema basado en etiquetas que define la organización del contenido de una página web.

### **Características clave de HTML:**

- Define la **estructura** de una página web.
- Utiliza un sistema de **etiquetas** para marcar el contenido.
- Trabaja junto con **CSS** (diseño) y **JavaScript** (interactividad).
- Es interpretado por los **navegadores web**.
- Compatible con todos los dispositivos y plataformas.

---

## **2. Funcionamiento de HTML**

Cuando escribimos HTML, creamos un documento con diferentes etiquetas que indican al navegador cómo mostrar el contenido.

### **Pasos de funcionamiento:**

1. El navegador recibe un archivo HTML desde un servidor o localmente.
2. Interpreta las etiquetas HTML y genera el **DOM** (Document Object Model).
3. Renderiza el contenido en pantalla según la estructura definida.

Los documentos HTML están compuestos por elementos como:

- **Encabezados** (`h1` a `h6`)
- **Párrafos** (`p`)
- **Imágenes** (`img`)
- **Enlaces** (`a`)
- **Listas** (`ul`, `ol`, `li`)
- **Tablas** (`table`, `tr`, `td`)
- **Formularios** (`form`, `input`, `button`)

---

[![Cómo empezar con HTML](https://img.youtube.com/vi/hkWMQFWgm34/0.jpg)](https://www.youtube.com/watch?v=hkWMQFWgm34&list=PLzA2VyZwsq_9NPG0g7N4fo6lw50rWnWPc)

---

## **3. Primer documento HTML**

Un documento HTML sigue una estructura básica que siempre debe incluir ciertas etiquetas obligatorias.

### **Estructura básica de HTML:**

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Mi primera página</title>
  </head>
  <body>
    <h1>Hola, mundo</h1>
    <p>Este es mi primer documento HTML.</p>
  </body>
</html>
```

### **Explicación de las etiquetas:**

- `<!DOCTYPE html>`: Indica la versión de HTML utilizada (HTML5).
- `<html>`: Elemento raíz que envuelve todo el contenido.
- `<head>`: Contiene metadatos y configuraciones de la página.
- `<title>`: Define el título de la página en la pestaña del navegador.
- `<body>`: Contiene el contenido visible de la página.
- `<h1>`: Encabezado principal.
- `<p>`: Párrafo de texto.

---

## **4. Versiones de HTML**

A lo largo del tiempo, HTML ha evolucionado. La versión más actual es **HTML5**, que añadió nuevas etiquetas semánticas y mejor soporte para multimedia.

### **Principales versiones de HTML:**

- **HTML 1.0 (1993)** - Primera versión básica.
- **HTML 4.01 (1999)** - Amplia compatibilidad con CSS y JavaScript.
- **XHTML (2000)** - Variante más estricta de HTML.
- **HTML5 (2014 - Actualidad)** - Soporte para audio, video, gráficos y mayor accesibilidad.

---

## **5. Navegadores y compatibilidad**

Los navegadores web interpretan el código HTML y muestran el contenido en pantalla. Cada navegador puede tener pequeñas diferencias en la forma en que procesa el HTML.

### **Navegadores más utilizados:**

- **Google Chrome**
- **Mozilla Firefox**
- **Microsoft Edge**
- **Safari**
- **Opera**

### **Buenas prácticas para compatibilidad:**

- Seguir los estándares de HTML5.
- Usar etiquetas semánticas correctamente.
- Validar el código HTML con herramientas como el [Validador W3C](https://validator.w3.org/).

---

## **Comandos y herramientas útiles**

### **Crear un archivo HTML**

Para crear un archivo HTML en tu computadora:

1. Abre un editor de texto (Visual Studio Code, Notepad++, Sublime Text).
2. Guarda el archivo con la extensión `.html` (Ejemplo: `index.html`).
3. Escribe la estructura básica de HTML.
4. Abre el archivo en un navegador web.

> Nota: Si estás utilizando Visual Studio Code es muy recomendable instalar la extensión `Live Server` desde el menú de extensiones. Una vez instalada podrás abrir cualquier documento HTML haciendo click en el botón _Go Live_ que encontrarás abajo a la derecha.

---

En el próximo tema, aprenderemos sobre la **estructura básica de un documento HTML** y su importancia en la creación de sitios web.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-01-Introduccion.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/HTML/Temas/HTML-01-Introduccion)
