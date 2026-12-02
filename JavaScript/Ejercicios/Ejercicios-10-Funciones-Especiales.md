# **Ejercicios - Tema 10: Funciones Especiales en JavaScript**

A continuación, encontrarás 10 ejercicios prácticos sobre las funciones especiales en JavaScript.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Retrasar la ejecución de un mensaje con `setTimeout()`**

Escribe una función que muestre el mensaje "Hola, después de 3 segundos" en la consola después de 3 segundos.

<details><summary>Mostrar solución</summary>

```js
function delayedMessage() {
  setTimeout(() => {
    console.log("Hola, después de 3 segundos");
  }, 3000);
}

delayedMessage();
```

</details>

---

### **Ejercicio 2: Contador con `setInterval()`**

Crea una función que inicie un contador en la consola que muestre "Contador: X" cada segundo, y se detenga después de 5 segundos.

<details><summary>Mostrar solución</summary>

```js
function startCounter() {
  let count = 1;
  const intervalId = setInterval(() => {
    console.log(`Contador: ${count}`);
    count++;
    if (count > 5) {
      clearInterval(intervalId);
      console.log("Contador detenido");
    }
  }, 1000);
}

startCounter();
```

</details>

---

### **Ejercicio 3: Cancelar un `setTimeout()` antes de que ocurra**

Escribe un código que inicie un `setTimeout()` para mostrar un mensaje después de 4 segundos, pero que lo cancele en 2 segundos.

<details><summary>Mostrar solución</summary>

```js
function cancelTimeout() {
  const timeoutId = setTimeout(() => {
    console.log("Este mensaje no debería aparecer");
  }, 4000);

  setTimeout(() => {
    clearTimeout(timeoutId);
    console.log("Tiempo cancelado antes de que ocurra");
  }, 2000);
}

cancelTimeout();
```

</details>

---

### **Ejercicio 4: Uso de `requestAnimationFrame()` para una animación simple**

Crea una función que use `requestAnimationFrame()` para incrementar un número en la consola hasta que llegue a 10.

<details><summary>Mostrar solución</summary>

```js
function animateCounter(counter = 1) {
  if (counter > 10) return;
  console.log(`Frame: ${counter}`);
  requestAnimationFrame(() => animateCounter(counter + 1));
}

animateCounter();
```

</details>

---

### **Ejercicio 5: `debounce()` para evitar múltiples llamadas seguidas**

Crea una función `debounce()` que evite que una función se ejecute múltiples veces en un corto período de tiempo. Úsala con una función que imprima un mensaje cuando el usuario "escriba".

<details><summary>Mostrar solución</summary>

```js
function debounce(func, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => func(...args), delay);
  };
}

const onType = debounce(() => console.log("Usuario terminó de escribir"), 500);

onType();
onType();
onType(); // Solo este último se ejecutará después de 500ms
```

</details>

---

### Ejercicio 6. Predice el orden de un temporizador

Entre dos mensajes síncronos programa otro con retardo cero. ¿En qué orden aparecerán?

<details><summary>Mostrar solución</summary>

`console.log("A"); setTimeout(() => console.log("B"), 0); console.log("C");` imprime A, C y después B.

</details>

---

### Ejercicio 7. Cancela un cierre automático

Programa el cierre de un aviso mediante `cerrar` y evita que se cierre si la persona pulsa «Mantener».

<details><summary>Mostrar solución</summary>

Guarda `const id = setTimeout(cerrar, 3000);`. En el manejador de «Mantener» usa `clearTimeout(id)` antes de que transcurran los tres segundos.

</details>

---

### Ejercicio 8. Detén un intervalo por condición

Haz sonar un aviso en consola exactamente tres veces y detén su temporizador.

<details><summary>Mostrar solución</summary>

`let n = 0; const id = setInterval(() => { console.log(++n); if (n === 3) clearInterval(id); }, 100);`.

</details>

---

### Ejercicio 9. Cancela un fotograma pendiente

Programa un dibujo para el siguiente fotograma y cancélalo antes de que se ejecute.

<details><summary>Mostrar solución</summary>

`const id = requestAnimationFrame(dibujar); cancelAnimationFrame(id);`. La función `dibujar` puede registrar un mensaje para comprobar que no apareció.

</details>

---

### Ejercicio 10. Elige entre debounce y throttle

Un buscador debe esperar a que dejen de escribir y un visor debe actualizar su posición durante el desplazamiento. Asigna una técnica a cada caso.

<details><summary>Mostrar solución</summary>

Usa debounce al escribir para reiniciar la espera con cada tecla. Usa throttle al desplazarte para limitar la frecuencia y seguir informando mientras dura el gesto.

</details>
