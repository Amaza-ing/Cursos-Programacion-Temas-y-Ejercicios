# Tema 10. Interfaces

Una agenda puede guardar el nombre, el teléfono y la ciudad de cada contacto. Para imprimir una etiqueta solo hacen falta algunos de esos datos. Una **interfaz** permite escribir qué propiedades necesita la función y darle un nombre a esa descripción.

[![Interfaces](https://img.youtube.com/vi/wl4fvad0YgY/0.jpg)](https://www.youtube.com/watch?v=wl4fvad0YgY&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/10-interfaces)

## Leer la forma de un objeto

Vamos a preparar una etiqueta para Ada. La interfaz `Contacto` indicará qué datos debe tener su ficha y cuáles pueden faltar. La función `etiqueta` recibirá esa ficha y devolverá un texto con el nombre y el teléfono. Como aún no tenemos el número de Ada, en su etiqueta deberá aparecer «sin teléfono».

```ts
interface Contacto {
  readonly id: number;
  nombre: string;
  telefono?: string;
}

function etiqueta(contacto: Contacto): string {
  return contacto.nombre + " · " + (contacto.telefono ?? "sin teléfono");
}

const ada = { id: 1, nombre: "Ada", ciudad: "Cádiz" };
console.log(etiqueta(ada)); // Ada · sin teléfono
```

Dentro de `interface Contacto`, cada línea describe una propiedad que podrás consultar. `id` y `nombre` son obligatorios. El signo de interrogación en `telefono?` permite entregar un contacto sin ese campo. Cuando `etiqueta` lo lea, obtendrá una cadena o `undefined`. Con `??` se elige qué imprimir si falta.

Al llamar a `etiqueta(ada)`, TypeScript compara los miembros que necesita la función con los que tiene esa variable. `ada` aporta tanto el identificador como el nombre. Su ciudad no interfiere. Este criterio se llama **tipado estructural** y permite usar objetos que se crearon antes de que escribieras la interfaz.

Prueba ahora a escribir `etiqueta({ id: 2, nombre: "Luz", telefno: "123" })`. Al pasar directamente un objeto recién escrito, el compilador avisa de esa propiedad desconocida. Es una ayuda para detectar la errata en `telefono`. La marca `readonly` del identificador actúa cuando accedes al dato a través del tipo `Contacto`.

## Ampliar una descripción

En un mapa, dos coordenadas bastan para situar un punto. Para señalar una parada de transporte también hace falta su nombre. Vamos a definir `Punto` una vez y a aprovechar sus coordenadas en `Parada`. La estación Mercado servirá para comprobar que una parada permite consultar tanto su nombre como su posición.

```ts
interface Punto {
  x: number;
  y: number;
}

interface Parada extends Punto {
  nombre: string;
}

const estacion: Parada = { x: 2, y: 4, nombre: "Mercado" };
console.log(estacion.nombre, estacion.x); // Mercado 2
```

En `Parada extends Punto`, `extends` incorpora las propiedades `x` e `y` a la descripción de una parada. Por eso el editor las exige al crear `estacion`, aunque en el cuerpo de `Parada` solo hayas escrito `nombre`. Una función que solo use `x` e `y` puede recibir `estacion`. Una función que necesite el nombre requerirá la forma más completa.

Las interfaces se eliminan al compilar. El objeto `estacion`, en cambio, sí aparece en el JavaScript. Por eso un dato recibido desde un servidor necesitará una comprobación en ejecución si quieres saber qué contiene. Lo verás en el tema de `fetch`.

## Elegir entre interface y type

Para describir un objeto pequeño puedes usar cualquiera de los dos. Si estás nombrando alternativas como `type Dia = "sábado" | "domingo"`, un alias expresa los valores permitidos. Si quieres que otra parte del programa amplíe una descripción de objeto, una interfaz también permite reunir varias declaraciones del mismo nombre en el mismo ámbito.

Vuelve a `Contacto` y piensa qué pasaría si `telefono` fuera obligatorio. La llamada con `ada` dejaría de compilar aunque la función supiera mostrar el texto alternativo. Marcar un dato como opcional debe reflejar qué permiten realmente los datos del programa.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-10-Interfaces.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-10-Interfaces)
