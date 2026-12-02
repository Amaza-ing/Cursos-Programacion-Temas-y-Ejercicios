# **Ejercicios - Tema 1: Empezar con React**

A continuación, encontrarás **10 ejercicios prácticos** sobre los contenidos del Tema 1.

Intenta resolverlos antes de consultar la solución.

---

## **Ejercicio 1: Crear un proyecto con Vite**

Crea un proyecto de React con Vite llamado `react-starter`.

**Requisitos:**

- Usa Vite para generar el proyecto.
- Entra en la carpeta.
- Instala dependencias.

<details><summary>Mostrar Solución</summary>

```sh
npm create vite@latest react-starter
cd react-starter
npm install
```

</details>

---

## **Ejercicio 2: Levantar el servidor y localizar la URL**

Levanta el servidor de desarrollo del proyecto y escribe la URL local donde se verá la app.

**Pista:** el comando es el script de desarrollo y Vite suele usar el puerto `5173`.

<details><summary>Mostrar Solución</summary>

```sh
npm run dev
```

La app se verá normalmente en:

```
http://localhost:5173
```

</details>

---

## **Ejercicio 3: Modificar `App.jsx` para mostrar datos dinámicos**

Edita `src/App.jsx` para que:

- Muestre un título con el texto **"React Starter"**.
- Muestre un párrafo con el año actual (por ejemplo: `2025`) usando una variable llamada `currentYear`.

<details><summary>Mostrar Solución</summary>

```js
function App() {
  const currentYear = new Date().getFullYear();

  return (
    <div>
      <h1>React Starter</h1>
      <p>Año actual: {currentYear}</p>
    </div>
  );
}

export default App;
```

</details>

---

## **Ejercicio 4: Entender el punto de entrada (`main.jsx`)**

Responde:

1. ¿En qué archivo se “monta” React en el DOM?
2. ¿Qué id tiene el elemento del HTML donde se renderiza la aplicación?
3. ¿Qué componente se renderiza como raíz?

<details><summary>Mostrar Solución</summary>

1. En `src/main.jsx`.
2. El id es `root` (está en `index.html`).
3. El componente raíz es `App`.

</details>

---

## **Ejercicio 5: JSX con condiciones simples (sin renderizado condicional avanzado)**

Sin usar todavía renderizado condicional (eso se verá más adelante), crea en `App.jsx` lo siguiente:

- Una variable `userName` con tu nombre.
- Un `h2` que diga: **"Hola, {userName}"**.
- Un `p` que muestre el resultado de `2 + 3` dentro de JSX.

<details><summary>Mostrar Solución</summary>

```js
function App() {
  const userName = "Sara";

  return (
    <div>
      <h2>Hola, {userName}</h2>
      <p>2 + 3 = {2 + 3}</p>
    </div>
  );
}

export default App;
```

</details>

---

## Ejercicio 6. Prueba una compilación local

Con la aplicación de Vite en marcha ya ves la portada. Genera ahora una versión para distribuir y localiza su entrada.

<details><summary>Mostrar solución</summary>

Ejecuta `npm run build` desde la raíz. La configuración inicial de Vite escribe `dist/index.html` y los archivos que carga.

</details>

---

## Ejercicio 7. Compara dos puertos

Arranca el proyecto en el puerto 4301 y averigua qué dirección debes abrir.

<details><summary>Mostrar solución</summary>

Usa `npm run dev -- --port 4301` y abre la URL indicada por la terminal. Si ese puerto está ocupado, consulta el que asigne Vite.

</details>

---

## Ejercicio 8. Distingue el texto literal

En `App.jsx`, muestra el valor de `const sala = "Norte"` y, debajo, la palabra literal «sala».

<details><summary>Mostrar solución</summary>

Devuelve `<><p>{sala}</p><p>sala</p></>`. El primer párrafo dice «Norte» y el segundo «sala».

</details>

---

## Ejercicio 9. Encuentra el nodo raíz

Cambia el id del contenedor de `index.html` a `agenda` y adapta el punto de entrada para volver a ver la aplicación.

<details><summary>Mostrar solución</summary>

En `main.jsx` recupera `document.getElementById('agenda')` para `createRoot`. Los dos nombres deben coincidir.

</details>

---

## Ejercicio 10. Muestra una operación

En una etiqueta JSX muestra el doble de 14 sin guardar 28 como texto fijo.

<details><summary>Mostrar solución</summary>

`const plazas = 14;` y `<p>{plazas * 2} plazas</p>` producen «28 plazas».

</details>
