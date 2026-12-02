# **Ejercicios - Tema 2: Componentes en Vue.js**

A continuación, encontrarás 10 ejercicios prácticos sobre los componentes en Vue.

Intenta resolverlos antes de consultar la solución.

## **Ejercicio 1: Crear un componente básico**

Crea un componente llamado `WelcomeMessage.vue` que muestre un mensaje de bienvenida. Recuerda seguir la estructura: `<script setup>`, `<template>`, `<style>`.

<details><summary>Mostrar Solución</summary>

`WelcomeMessage.vue`

```vue
<script setup>
import { ref } from "vue";

const welcomeText = ref("¡Bienvenido al curso de Vue 3!");
</script>

<template>
  <h1>{{ welcomeText }}</h1>
</template>

<style scoped>
h1 {
  color: teal;
  font-weight: bold;
}
</style>
```

</details>

---

## **Ejercicio 2: Componente de botón**

Crea un componente llamado `BaseButton.vue` que reciba un texto como una variable y lo muestre dentro de un botón.

<details><summary>Mostrar Solución</summary>

`BaseButton.vue`

```vue
<script setup>
import { ref } from "vue";

const label = ref("Click me!");
</script>

<template>
  <button>{{ label }}</button>
</template>

<style scoped>
button {
  padding: 10px 20px;
  background-color: #42b983;
  color: white;
  border: none;
  cursor: pointer;
}
</style>
```

</details>

---

## **Ejercicio 3: Componente padre-hijo**

Crea un componente `ParentComponent.vue` que muestre el componente `WelcomeMessage.vue`.

<details><summary>Mostrar Solución</summary>

`ParentComponent.vue`

```vue
<script setup>
import WelcomeMessage from "./WelcomeMessage.vue";
</script>

<template>
  <div>
    <WelcomeMessage />
  </div>
</template>

<style scoped>
div {
  border: 1px solid #ddd;
  padding: 16px;
}
</style>
```

</details>

---

## Ejercicio 4. Coloca la lógica en su bloque

Un archivo `Sede.vue` debe mostrar una constante «Lugo». ¿Dónde declararías el dato y dónde lo leerías?

<details><summary>Mostrar solución</summary>

Declara `const sede = 'Lugo'` en `<script setup>` y usa `<template><p>{{ sede }}</p></template>`.

</details>

---

## Ejercicio 5. Reutiliza dos tarjetas

Inserta dos veces el componente `Ficha.vue` en una página sin copiar su plantilla.

<details><summary>Mostrar solución</summary>

En `<script setup>` importa `Ficha` y en `template` escribe `<Ficha /><Ficha />`. Habrá dos instancias.

</details>

---

## Ejercicio 6. Aísla el color del componente

Dos componentes tienen un párrafo. Aplica color verde únicamente al del componente `Huerto`.

<details><summary>Mostrar solución</summary>

En `Huerto.vue` usa `<style scoped>p { color: green; }</style>`. Comprueba el otro párrafo en un componente hermano.

</details>

---

## Ejercicio 7. Repara la ruta de un hijo

Desde `src/App.vue` importa `src/components/Turno.vue`. La compilación falla con `./component/turno.vue`.

<details><summary>Mostrar solución</summary>

Usa `import Turno from './components/Turno.vue'`. Deben coincidir tanto la carpeta como las mayúsculas del archivo.

</details>

---

## Ejercicio 8. Compón un panel

Una página debe mostrar una tarjeta dentro de una sección con un título, y esa sección se reutilizará. Reparte las piezas.

<details><summary>Mostrar solución</summary>

Crea `Panel.vue` con su `section` y `h2`, importa `Ficha.vue` dentro de `Panel.vue` y usa `<Panel />` desde `App.vue`.

</details>

---

## Ejercicio 9. Calcula dentro de la plantilla

Un componente tiene `const plazas = 9` y `const ocupadas = 4`. Haz que se vean las plazas disponibles.

<details><summary>Mostrar solución</summary>

En su plantilla escribe `<p>Libres: {{ plazas - ocupadas }}</p>`. Debe verse «Libres: 5».

</details>

---

## Ejercicio 10. Localiza qué hay que editar

Una frase está en la plantilla del hijo y se ve en dos páginas que lo importan. Cambia la frase en un solo sitio.

<details><summary>Mostrar solución</summary>

Edita el texto del hijo compartido. Al abrir cada página se verá la frase nueva porque las dos renderizan ese mismo componente.

</details>
