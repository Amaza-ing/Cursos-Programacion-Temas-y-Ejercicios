# **Ejercicios - Temas 1 y 2**

<a id="tema-01"></a>

## **Ejercicios del Tema 1: Introducción a Angular y Configuración del Entorno**

Los diez primeros ejercicios cubren la instalación y la estructura del proyecto. Los diez siguientes se centran en los componentes.

Intenta resolverlos antes de consultar la solución.

### **Ejercicio 1: Instalación de Angular CLI**

Instala la versión 19 de Angular CLI y comprueba la versión instalada.

<details><summary>Mostrar solución</summary>

```sh
npm install -g @angular/cli@19
ng version
```

</details>

---

### **Ejercicio 2: Creación de un nuevo proyecto Angular**

Crea un nuevo proyecto en Angular llamado `mi-proyecto-angular` utilizando Angular CLI.

<details><summary>Mostrar solución</summary>

```sh
ng new mi-proyecto-angular
```

</details>

---

### **Ejercicio 3: Estructura del proyecto**

Explica brevemente la función de los siguientes archivos:

- `src/app/app.component.ts`
- `src/main.ts`
- `angular.json`
- `package.json`
<details><summary>Mostrar solución</summary>

- `src/app/app.component.ts`: Define la lógica del componente principal de la aplicación.
- `src/main.ts`: Punto de entrada de la aplicación.
- `angular.json`: Configuración del proyecto Angular.
- `package.json`: Lista de dependencias y scripts del proyecto.

</details>

---

### **Ejercicio 4: Servidor de desarrollo**

Inicia el servidor de desarrollo y explica qué ocurre cuando cambias `app.component.html`.

<details><summary>Mostrar solución</summary>

```sh
ng serve
```

Cualquier cambio en `app.component.html` se reflejará automáticamente en el navegador sin necesidad de recargar la página.

</details>

---

### **Ejercicio 5: Modificación del template inicial**

Modifica `app.component.html` para mostrar un mensaje personalizado.

<details><summary>Mostrar solución</summary>

```html
<h1>Bienvenido a mi aplicación en Angular</h1>
```

</details>

---

### Ejercicio 6. Localiza la raíz del proyecto

Encuentra el directorio desde el que debes ejecutar los comandos del proyecto `agenda`. ¿Qué archivos te permiten reconocerlo?

<details><summary>Mostrar solución</summary>

Abre la carpeta que contiene `angular.json` y `package.json`. Desde allí, `npx ng version` muestra la CLI y los paquetes del proyecto.

</details>

---

### Ejercicio 7. Abre otro puerto

Ya hay una aplicación en el puerto 4200. Arranca la agenda en el 4300 sin detener la primera.

<details><summary>Mostrar solución</summary>

Desde la raíz, ejecuta `npx ng serve --port 4300`. Abre la dirección que termina en `:4300` indicada por la terminal.

</details>

---

### Ejercicio 8. Identifica la página que compilas

Cambia el título de la pestaña a «Agenda de sala» y comprueba el resultado en el navegador.

<details><summary>Mostrar solución</summary>

Modifica `<title>` en `src/index.html`, guarda y mira la pestaña de la aplicación que sirve esa terminal.

</details>

---

### Ejercicio 9. Distingue servidor y compilación

Genera la distribución de la agenda para comprobar que puedes prepararla sin dejar un servidor abierto.

<details><summary>Mostrar solución</summary>

Ejecuta `npx ng build`. La orden termina y muestra el directorio de salida, normalmente dentro de `dist`.

</details>

---

### Ejercicio 10. Reproduce el entorno

Recibes una copia del proyecto con `package-lock.json` y sin dependencias instaladas. Indica cómo arrancarla.

<details><summary>Mostrar solución</summary>

Desde esa copia ejecuta `npm ci` y después `npx ng serve`. Abre la dirección que indique el servidor.

</details>

---

<a id="tema-02"></a>

## **Ejercicios del Tema 2: Componentes en Angular**

### **Ejercicio 11: Creación de un componente**

Crea un componente `header` dentro de la carpeta `components`.

<details><summary>Mostrar solución</summary>

```sh
ng generate component components/header
```

Este comando genera los archivos necesarios: `.ts`, `.html`, `.css` y `.spec.ts`.

</details>

---

### **Ejercicio 12: Uso de un componente**

Añade el componente `header` dentro de `app.component.html`.

<details><summary>Mostrar solución</summary>

```html
<app-header></app-header>
```

</details>

---

### **Ejercicio 13: Interpolación**

Define una variable `title` en el componente `header` y muéstrala en su plantilla.

<details><summary>Mostrar solución</summary>

```ts
export class HeaderComponent {
  title = "Bienvenido a mi aplicación";
}
```

```html
<h1>{{ title }}</h1>
```

</details>

---

### **Ejercicio 14: Binding de propiedades**

Crea un input con `placeholder` dinámico basado en una variable.

<details><summary>Mostrar solución</summary>

```ts
export class HeaderComponent {
  placeholderText = "Introduce tu nombre";
}
```

```html
<input [placeholder]="placeholderText" />
```

</details>

---

### **Ejercicio 15: Componentes dentro de componentes**

Crea un componente `footer` que contenga otros tres componentes internos.

<details><summary>Mostrar solución</summary>

```sh
ng generate component components/footer
ng generate component components/footer/info
ng generate component components/footer/social
ng generate component components/footer/contact
```

```html
<app-info></app-info>
<app-social></app-social>
<app-contact></app-contact>
```

</details>

---

### Ejercicio 16. Comprueba el selector

Un componente tiene `selector: 'app-turno'` y el padre escribe `<app-turnos>`. Haz que se vea el turno.

<details><summary>Mostrar solución</summary>

Importa la clase del hijo en `imports` del padre standalone y usa `<app-turno></app-turno>`. El selector debe coincidir.

</details>

---

### Ejercicio 17. Calcula una etiqueta

Un componente tiene `plazas = 4` y `ocupadas = 1`. Muestra las plazas que quedan sin guardar una tercera propiedad.

<details><summary>Mostrar solución</summary>

En su plantilla escribe `<p>Libres: {{ plazas - ocupadas }}</p>`. La vista muestra «Libres: 3».

</details>

---

### Ejercicio 18. Distingue texto y propiedad

Un componente declara `cerrada = false`. Vincula ese valor al estado de un botón de inscripción.

<details><summary>Mostrar solución</summary>

`<button [disabled]="cerrada">Inscribirme</button>`. Con `false` se puede pulsar y con `true` se desactiva.

</details>

---

### Ejercicio 19. Aísla un estilo

Dos componentes distintos contienen un `h2`. Pon un borde al título de la ficha sin afectar al de la agenda con la encapsulación predeterminada.

<details><summary>Mostrar solución</summary>

En la hoja del componente ficha escribe `h2 { border-bottom: 1px solid; }`. Comprueba los dos títulos en pantalla.

</details>

---

### Ejercicio 20. Reutiliza una instancia visual

Coloca dos instancias del componente de aviso debajo de la agenda y comprueba que aparecen dos elementos.

<details><summary>Mostrar solución</summary>

Tras importar el componente en el padre, escribe `<app-aviso></app-aviso>` dos veces en su plantilla. En el inspector habrá dos elementos `app-aviso`.

</details>
