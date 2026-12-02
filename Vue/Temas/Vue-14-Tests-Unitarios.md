# **Tema 14: Realizar Tests Unitarios en Vue 3 usando Vitest**

## **1. Introducción**

Las pruebas unitarias son una herramienta clave para garantizar que los componentes funcionan correctamente de forma aislada. En un proyecto Vue 3 con Vite, la mejor opción para realizar tests es **Vitest**, una librería rápida y compatible con Vite.

En este tema aprenderemos:

- Configurar Vitest en un proyecto Vue 3.
- Escribir tests para componentes usando `@vue/test-utils`.
- Simular eventos y comprobar el comportamiento esperado.

---

## **2. Configuración básica de Vitest**

Antes de empezar a hacer tests unitarios con Vitest debemos instalar las dependencias:

```sh
npm install vitest @vue/test-utils jsdom -D
```

El archivo `package.json` debe incluir Vitest como dependencia y añadir un script para ejecutar los tests:

**package.json:**

```json
{
  "scripts": {
    "test": "vitest"
  }
}
```

En el archivo `vite.config.js`, se debe configurar Vitest para que utilice el entorno `jsdom`, lo cual es necesario para probar componentes Vue.

**vite.config.js:**

```javascript
import { defineConfig } from "vitest/config";
import vue from "@vitejs/plugin-vue";

export default defineConfig({
  plugins: [vue()],
  test: {
    globals: true,
    environment: "jsdom",
  },
});
```

---

## **3. Creación de un test básico**

Guarda estos dos archivos en la misma carpeta. El componente empieza con el contador a 1 y lo incrementa cuando se pulsa el botón. La primera prueba comprueba el título y la siguiente se ocupa del botón.

**Home.vue**

```vue
<script setup>
import { ref } from "vue";
const counter = ref(1);
</script>

<template>
  <h1>Welcome to the Home Page</h1>
  <p id="counter">Counter: {{ counter }}</p>
  <button id="counter-btn" @click="counter++">Incrementar</button>
</template>
```

**Home.test.js:**

```javascript
import { mount } from "@vue/test-utils";
import { describe, it, expect } from "vitest";
import Home from "./Home.vue";

describe("Home", () => {
  it("renderiza correctamente", () => {
    const wrapper = mount(Home);
    expect(wrapper.find("h1").text()).toBe("Welcome to the Home Page");
  });
});
```

---

## **4. Simular interacciones**

Añade esta prueba al mismo `Home.test.js`. `trigger` simula el clic y `await` espera a que Vue actualice el DOM antes de comprobar el valor.

```javascript
it("incrementa el contador al hacer clic", async () => {
  const wrapper = mount(Home);

  expect(wrapper.find("#counter").text()).toContain("Counter: 1");

  await wrapper.find("#counter-btn").trigger("click");

  expect(wrapper.find("#counter").text()).toContain("Counter: 2");
});
```

---

## **5. Mock de Stores o Módulos**

Si el componente depende de un store de Pinia o de otros módulos externos, se pueden **mockear** esas dependencias para que el test sea controlado.

```javascript
vi.mock("../stores/user", () => ({
  useUserStore: () => ({
    user: "aaa",
    getUser: () => {},
  }),
}));
```

Esto asegura que el test no falla por causas externas, como la implementación real del store.

---

## **6. Ejecución de tests**

Para ejecutar todos los tests:

```sh
npm run test
```

Vitest mostrará un resumen de tests ejecutados, fallos y resultados.

---

## Resumen

| Herramienta     | Uso                                        |
| --------------- | ------------------------------------------ |
| Vitest          | Ejecutar y gestionar los tests             |
| @vue/test-utils | Montar componentes y simular interacciones |
| jsdom           | Simular el DOM en entorno de test          |
| vi.mock()       | Simular dependencias externas              |

---

[![Test unitarios en Vue.js con Vitest](https://img.youtube.com/vi/JtMYK2gKtMU/0.jpg)](https://www.youtube.com/watch?v=JtMYK2gKtMU&list=PLzA2VyZwsq_92Fnb4JEUnXUhSYfNHtcKx)

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-14-Tests-Unitarios.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/Vue/Temas/Vue-14-Tests-Unitarios)
