# **Tema 5: Signals y Reactividad en Angular 19**

## **1. Introducción**

Angular cuenta con un mecanismo de reactividad basado en **Signals**, que llegó en Angular 16 como versión preliminar (*developer preview*) y es estable desde Angular 17. Una señal expone un valor actual y registra qué consumidores lo leen. Puede usarse en un componente con `OnPush` y junto a flujos de RxJS.

En este tema, aprenderás:

- Qué son las Signals y por qué se han introducido.
- Cómo utilizarlas para gestionar el estado en Angular.
- Comparación entre Signals y otros métodos de reactividad.
- Casos de uso y buenas prácticas.

---

## **2. ¿Qué son las Signals en Angular?**

Las **Signals** son un nuevo modelo de reactividad en Angular que permiten un control más granular sobre el flujo de datos en la aplicación. Se leen llamándolas como funciones. Una señal escribible conserva su valor actual y permite:

- **Propagar cambios automáticamente** sin necesidad de `ChangeDetection` manual.
- **Minimizar el impacto en el rendimiento** evitando cambios innecesarios en la UI.
- **Simplificar la gestión del estado** sin necesidad de suscripciones complejas.

Ejemplo básico de Signal en Angular:

```ts
import { signal } from "@angular/core";

export class CounterComponent {
  count = signal(0);

  increment() {
    this.count.set(this.count() + 1);
  }
}
```

```html
<p>{{ count() }}</p>
```

En este ejemplo:

- `signal(0)` crea un valor reactivo con un estado inicial de `0`.
- `.set()` actualiza el valor de la Signal.
- `this.count()` permite acceder al valor actual de la Signal.
- `{{ count() }}` muestra el valor en el documento HTML

---

## **3. Operaciones con Signals**

### **3.1. Lectura y Escritura**

- **Lectura**: Se accede al valor de una Signal llamándola como una función `count()`.
- **Escritura**: Se puede actualizar el valor con `.set(nuevoValor)` o modificarlo con `.update(fn)`.

Ejemplo de actualización:

```ts
this.count.set(10); // Fija el valor en 10
this.count.update((value) => value + 1); // Incrementa en 1
```

### **3.2. Computed Signals**

Una señal calculada recuerda su último resultado. Cuando cambia una dependencia, Angular marca ese resultado como pendiente y lo recalcula la próxima vez que se lee.

Ejemplo:

```ts
import { signal, computed } from "@angular/core";

export class CartComponent {
  price = signal(100);
  quantity = signal(2);
  total = computed(() => this.price() * this.quantity());
}
```

En este caso, `total()` siempre reflejará la multiplicación de `price` y `quantity`, sin necesidad de lógica adicional.

### **3.3. Effects en Signals**

Los **Effects** permiten ejecutar código cuando una Signal cambia de valor. Son útiles para efectos secundarios como peticiones HTTP o manipulación del DOM.

Ejemplo:

```ts
import { effect, signal } from "@angular/core";

export class LoggerComponent {
  message = signal("Inicializando...");

  constructor() {
    effect(() => {
      console.log(`Mensaje cambiado: ${this.message()}`);
    });
  }
}
```

Cada vez que `message` cambia, el efecto se ejecuta automáticamente.

---

## **4. Comparación: Signals vs. RxJS vs. ChangeDetection**

| Herramienta | Qué resuelve |
| --- | --- |
| `signal` y `computed` | Guardan un valor actual y calculan otros valores a partir de él. |
| Un observable de RxJS | Emite valores a lo largo del tiempo y permite combinar, filtrar o cancelar flujos. |
| `OnPush` | Determina cuándo comprueba Angular una vista. Una señal leída en esa plantilla puede marcarla para su actualización. |

---

## **5. Buenas prácticas y recomendaciones**

1. **Usar Signals para datos que cambian frecuentemente** en la UI (por ejemplo, contadores, formularios dinámicos).
2. **No mezclar Signals y RxJS sin necesidad**. Usa uno u otro dependiendo del caso de uso.
3. **Optimizar con `computed()`** para evitar cálculos innecesarios.
4. **Evitar efectos secundarios dentro de Computed Signals**. Usa `computed()` para derivar valores y `effect()` para acciones como escribir un registro.

---

## **6. Conclusión**

- Las **Signals** en Angular 19 ofrecen un modelo de reactividad más eficiente y claro.
- Son una alternativa ligera a `RxJS` para gestionar el estado.
- En una plantilla con `OnPush`, leer una señal permite a Angular saber qué vista debe actualizar.
- Facilitan la gestión del estado sin necesidad de suscripciones manuales.

---

En el próximo tema, exploraremos **la comunicación entre componentes padre-hijo con input y output**.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-05-signals.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/Angular/Temas/Angular-05-Signals)
