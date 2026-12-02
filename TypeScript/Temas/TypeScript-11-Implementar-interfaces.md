# Tema 11. Implementar interfaces en clases

Un aviso puede acabar en la consola o quedar guardado en un historial. La función que emite el aviso necesita pedir «escribe este mensaje». Cómo se escribe y dónde se guarda son decisiones del objeto que lo recibe. Vamos a dar un nombre a esa operación compartida.

[![Implementar interfaces en clases](https://img.youtube.com/vi/PiP4BjZ7dts/0.jpg)](https://www.youtube.com/watch?v=PiP4BjZ7dts&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/11-interfaces-and-classes)

## Describir una capacidad

`avisar` recibirá un destino y le enviará el texto «Turno disponible» mediante el método `escribir`. Vamos a llamarla con dos objetos. `Consola` mostrará el mensaje en cuanto lo reciba. `Historial` lo añadirá a una lista que podremos consultar más tarde.

```ts
interface Destino {
  escribir(mensaje: string): void;
}

class Consola implements Destino {
  escribir(mensaje: string): void { console.log(mensaje); }
}

class Historial implements Destino {
  readonly mensajes: string[] = [];
  escribir(mensaje: string): void { this.mensajes.push(mensaje); }
}

function avisar(destino: Destino): void {
  destino.escribir("Turno disponible");
}

const historial = new Historial();
avisar(new Consola()); // Turno disponible
avisar(historial);
console.log(historial.mensajes.length); // 1
```

`Destino` exige un método público llamado `escribir` que acepte una cadena. `void` indica que quien llama puede ignorar el resultado. La expresión `class Historial implements Destino` hace que TypeScript compruebe esa promesa al declarar la clase. La implementación de `escribir` y el tipo de su parámetro los aporta la clase. Borra provisionalmente el método de `Historial` y observa dónde aparece el error.

La última línea muestra `1`. Aunque `avisar(historial)` ya haya terminado, la variable `historial` sigue apuntando al objeto que guardó el mensaje. Prueba a llamarla una segunda vez con ese mismo objeto antes de consultar `mensajes.length`.

`readonly mensajes` impide asignar otro array a esa propiedad. El método sí puede añadir un mensaje con `push`. Si una función solo recibe el tipo `Destino`, el editor le permitirá llamar a `escribir`, pero desconoce que algunos destinos tienen un array llamado `mensajes`.

## Usar dos capacidades en un mismo objeto

Una tarjeta lleva un identificador y también puede preparar el texto que se imprimiría en ella. Separaremos esos requisitos en dos interfaces y crearemos una `Tarjeta` que cumpla ambas. Su método `imprimir()` devolverá una cadena, como «Tarjeta A1», que en este ejemplo mostraremos en la consola.

```ts
interface Identificado { readonly id: string }
interface Imprimible { imprimir(): string }

class Tarjeta implements Identificado, Imprimible {
  constructor(public readonly id: string) {}

  imprimir(): string { return "Tarjeta " + this.id; }
}

const tarjeta = new Tarjeta("A1");
console.log(tarjeta.imprimir()); // Tarjeta A1
```

`Identificado` describe un dato y `Imprimible` describe una operación. La tarjeta cumple los dos contratos. Un lector de identificadores podría aceptar un `Identificado` y consultar solo `id`. Una impresora podría pedir un `Imprimible` y llamar a `imprimir()`. Ninguno de los dos necesita conocer todos los detalles de `Tarjeta`.

## Qué elegir cuando dos clases se parecen

Vuelve a comparar `EnvioUrgente extends Envio` del tema anterior con `Historial implements Destino`. La clase de envío hereda un cuerpo de método que puede invocar con `super`. El historial recibe una comprobación sobre la forma que debe tener y aporta su propio código. Esta diferencia ayuda a decidir si quieres compartir una implementación o permitir que dos objetos distintos sirvan para la misma tarea.

También puedes pasar un objeto literal compatible. Por ejemplo, si una prueba necesita contar cuántas veces se escribe un aviso, basta con un objeto cuyo método `escribir` incremente un contador. Esa posibilidad será útil cuando llegues a las pruebas con Jest.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-11-Implementar-interfaces.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-11-Implementar-interfaces)
