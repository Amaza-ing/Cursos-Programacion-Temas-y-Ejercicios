# Ejercicios · HTML y eventos

Prepara el marcado indicado en cada práctica. Usa el proyecto de Webpack y prueba con teclado además de con el ratón cuando la acción sea enviar un formulario.

## Ejercicio 1. Cuenta caracteres al escribir

Añade al HTML un `<output id="cuenta">0</output>`. En un ejercicio independiente, usa el campo `#mensaje` para actualizar el número en cada pulsación. Con `"hola"` debe mostrar `4`.

<details><summary>Mostrar solución</summary>

```ts
const campo = document.querySelector("#mensaje");
const cuenta = document.querySelector("#cuenta");
if (campo instanceof HTMLInputElement && cuenta) {
  campo.addEventListener("input", () => { cuenta.textContent = String(campo.value.length); });
}
```

</details>

---

## Ejercicio 2. Cuenta pulsaciones de un botón

Añade `<button id="voto">Votar</button><output id="votos">0</output>`. Incrementa el número por cada clic. Con dos clics debe verse 2.

<details><summary>Mostrar solución</summary>

```ts
const voto = document.querySelector("#voto");
const votos = document.querySelector("#votos");
let total = 0;
if (voto && votos) {
  voto.addEventListener("click", () => {
    total++;
    votos.textContent = String(total);
  });
}
```

</details>

---

## Ejercicio 3. Limpia el filtro con Escape

En `<input id="filtro">`, escucha `keydown`. Vacía el campo únicamente al pulsar Escape. Comprueba que escribir la letra E no lo borra.

<details><summary>Mostrar solución</summary>

```ts
const filtro = document.querySelector("#filtro");
if (filtro instanceof HTMLInputElement) {
  filtro.addEventListener("keydown", evento => {
    if (evento.key === "Escape") filtro.value = "";
  });
}
```

</details>

---

## Ejercicio 4. Valida la longitud al enviar

Prepara `<form id="alta"><input id="alias"><button>Alta</button></form><p id="aviso"></p>`. Al enviar, un alias debe tener al menos tres caracteres después de quitar los espacios. Muestra `"Demasiado corto"` o `"Aceptado"`.

<details><summary>Mostrar solución</summary>

```ts
const alta = document.querySelector("#alta");
const alias = document.querySelector("#alias");
const aviso = document.querySelector("#aviso");
if (alta instanceof HTMLFormElement && alias instanceof HTMLInputElement && aviso) {
  alta.addEventListener("submit", evento => {
    evento.preventDefault();
    aviso.textContent = alias.value.trim().length < 3 ? "Demasiado corto" : "Aceptado";
  });
}
```

Prueba `"  a "` y `"  Ana "` enviando con Intro.

</details>

---

## Ejercicio 5. Refleja una casilla

Crea una casilla `#silencio` y un párrafo `#modo`. Haz que el párrafo cambie a `"Silencio"` cuando se marque y a `"Sonido"` cuando se desmarque. Sincroniza también el texto inicial.

<details><summary>Mostrar solución</summary>

```ts
const silencio = document.querySelector("#silencio");
const modo = document.querySelector("#modo");
if (silencio instanceof HTMLInputElement && modo) {
  const dibujar = () => { modo.textContent = silencio.checked ? "Silencio" : "Sonido"; };
  silencio.addEventListener("change", dibujar);
  dibujar();
}
```

</details>

---

## Ejercicio 6. Recibe una opción seleccionada

Prepara un `select` con id `idioma` y opciones de valor `es` y `en`. Al cambiar, escribe el valor en un `output` con id `elegido`.

<details><summary>Mostrar solución</summary>

```ts
const idioma = document.querySelector("#idioma");
const elegido = document.querySelector("#elegido");
if (idioma instanceof HTMLSelectElement && elegido) {
  idioma.addEventListener("change", () => { elegido.textContent = idioma.value; });
}
```

Cambia de opción dos veces. El resultado debe seguir la selección actual.

</details>

---

## Ejercicio 7. Retira un manejador

Un botón `#sorteo` debe mostrar `"Participación registrada"` una sola vez aunque se pulse tres. Usa la opción `once` de `addEventListener` y compruébalo en la consola.

<details><summary>Mostrar solución</summary>

```ts
const sorteo = document.querySelector("#sorteo");
sorteo?.addEventListener("click", () => {
  console.log("Participación registrada");
}, { once: true });
```

El navegador retira ese manejador después de la primera invocación.

</details>

---

## Ejercicio 8. Usa el botón que registró el evento

Prepara `<button id="activar"><span>Activar</span></button>`. Al pulsar incluso sobre el `span`, desactiva el botón con `evento.currentTarget`.

<details><summary>Mostrar solución</summary>

```ts
const activar = document.querySelector("#activar");
activar?.addEventListener("click", evento => {
  const origen = evento.currentTarget;
  if (origen instanceof HTMLButtonElement) origen.disabled = true;
});
```

`currentTarget` identifica el elemento en el que registraste el manejador.

</details>

---

## Ejercicio 9. Crea una lista desde un formulario

Un formulario `#cola` contiene `input#persona` y un botón de envío. Añade cada nombre válido como `li` a `ul#personas` sin borrar las filas anteriores. Prueba con dos nombres y un campo en blanco.

<details><summary>Mostrar solución</summary>

```ts
const cola = document.querySelector("#cola");
const persona = document.querySelector("#persona");
const personas = document.querySelector("#personas");
if (cola instanceof HTMLFormElement && persona instanceof HTMLInputElement && personas) {
  cola.addEventListener("submit", evento => {
    evento.preventDefault();
    const nombre = persona.value.trim();
    if (!nombre) return;
    const fila = document.createElement("li");
    fila.textContent = nombre;
    personas.append(fila);
    cola.reset();
  });
}
```

</details>

---

## Ejercicio 10. Coordina dos botones con el mismo estado

Coloca botones `#sumar` y `#restar` y un `output#cantidad`. Empieza en 0. Cada botón cambia la cantidad en uno y el de restar se desactiva al llegar a cero.

<details><summary>Mostrar solución</summary>

```ts
const sumar = document.querySelector("#sumar");
const restar = document.querySelector("#restar");
const cantidad = document.querySelector("#cantidad");
if (sumar instanceof HTMLButtonElement && restar instanceof HTMLButtonElement && cantidad) {
  let valor = 0;
  const pintar = () => {
    cantidad.textContent = String(valor);
    restar.disabled = valor === 0;
  };
  sumar.addEventListener("click", () => { valor++; pintar(); });
  restar.addEventListener("click", () => { if (valor > 0) valor--; pintar(); });
  pintar();
}
```

Pulsa dos veces Sumar y luego dos veces Restar. La cantidad vuelve a cero y el botón de restar queda desactivado.

</details>

---

[Volver al tema](../Temas/TypeScript-16-HTML-y-eventos.md)
