# Presentación del curso

Puedes empezar este curso aunque nunca hayas escrito un programa. En esta primera lección vas a darle al ordenador unas instrucciones, ver su resultado y cambiar una de ellas. Solo necesitas el navegador.

[![Presentación del curso](https://img.youtube.com/vi/5XUAQqlYMw0/0.jpg)](https://www.youtube.com/watch?v=5XUAQqlYMw0&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

## Escribir y ejecutar tus primeras líneas

Tienes tres cajas con cuatro tazas en cada una. Para saber cuántas tazas hay, vamos a guardar las dos cantidades por separado, multiplicarlas y pedirle a `console.log` que muestre el resultado.

Abre el [Playground de TypeScript](https://www.typescriptlang.org/play). Sustituye el contenido del editor de la izquierda por estas tres líneas. Pulsa **Run** y busca el número en **Logs**, el panel de salida.

```ts
const cajas = 3;
const tazasPorCaja = 4;
console.log(cajas * tazasPorCaja);
```

Deberías ver `12`. `const cajas = 3` le da un nombre al valor `3`. Cuando el programa llega a la tercera línea, ya conoce las dos cantidades. El signo `*` indica que debe multiplicarlas antes de mostrar el resultado. Cambia las cajas a `5` y vuelve a pulsar **Run**. Ahora verás `20`.

Un número se escribe sin comillas. Un texto, como `"tazas"`, se escribe entre comillas. Si escribes `console.log("cajas")` verás la palabra *cajas*. Si quitas las comillas, leerás el valor asociado a ese nombre. Esta distinción te ayudará a interpretar muchos mensajes del editor.

## De una cuenta a una función

¿Cuánto dura un taller de tres sesiones de 25 minutos? Podrías volver a escribir una multiplicación para cada taller. Con una **función**, escribes la cuenta una vez y le das un nombre. La llamaremos `minutosTotales`. Recibirá el número de sesiones y los minutos que dura cada una, y devolverá la duración total en minutos. Sustituye el código del editor por este ejemplo.

```ts
function minutosTotales(sesiones: number, minutos: number) {
  return sesiones * minutos;
}

console.log(minutosTotales(3, 25)); // 75
```

Lee primero la última línea. Al escribir `minutosTotales(3, 25)`, le das a `sesiones` el valor `3` y a `minutos` el valor `25`. Las llaves delimitan las instrucciones de la función. `return` devuelve `75` al lugar desde el que se hizo la llamada, y ahí `console.log` lo muestra. La parte que empieza por `//` es un comentario para quien lee el código.

## Qué añade TypeScript

Fíjate en `sesiones: number`. Es una **anotación de tipo** que indica qué valores admite ese parámetro. Cambia `25` por `"25"` y pasa el puntero sobre el subrayado. El editor avisa antes de ejecutar porque has escrito texto donde se espera un número. Quita las comillas y observa cómo desaparece el aviso.

Abre la pestaña **JS**. A la izquierda están tus anotaciones y a la derecha está el JavaScript que se puede ejecutar. Aún puedes reconocer la multiplicación, el `return` y la llamada. En el siguiente tema harás esa conversión en tu ordenador. Si quieres practicar más la sintaxis básica, tienes también el [curso de JavaScript](../../JavaScript/). [Diapositivas de la presentación](https://docs.google.com/presentation/d/1iMZ_sL5aHUwYXjKoema2HS0dedMZagdrRv5yktB6hMg/edit?usp=sharing)

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-00-Presentacion.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-00-Presentacion)
