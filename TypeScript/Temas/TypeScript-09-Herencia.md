# Tema 9. Herencia de clases

Un envío ordinario y uno urgente comparten destino y etiqueta. La entrega urgente necesita también una hora límite. Queremos que una lista de reparto pueda imprimir ambos envíos sin preguntar de qué clase es cada uno. La **herencia** permite partir de una clase y definir una versión más especializada.

[![Herencia de clases](https://img.youtube.com/vi/Mhype-5Eawc/0.jpg)](https://www.youtube.com/watch?v=Mhype-5Eawc&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/09-inheritance)

## Seguir la construcción de un envío urgente

Prepararemos dos etiquetas para una ruta. En `Envio`, el método `etiqueta()` devolverá un texto con el destino. `EnvioUrgente` aprovechará ese mismo texto y le añadirá la hora límite. Fíjate en el bucle del final. Le pide una etiqueta a cada envío y deja que cada uno decida qué texto devolver.

```ts
class Envio {
  constructor(protected destino: string) {}

  etiqueta(): string {
    return "Entrega en " + this.destino;
  }
}

class EnvioUrgente extends Envio {
  constructor(destino: string, private horaLimite: number) {
    super(destino);
  }

  override etiqueta(): string {
    return super.etiqueta() + " antes de las " + this.horaLimite;
  }
}

const ruta: Envio[] = [new Envio("Potes"), new EnvioUrgente("Llanes", 12)];
for (const envio of ruta) console.log(envio.etiqueta());
// Entrega en Potes
// Entrega en Llanes antes de las 12
```

Empieza por `new EnvioUrgente("Llanes", 12)`. El constructor recibe los dos argumentos. `super(destino)` llama al constructor de `Envio` y le pasa `"Llanes"`. La propiedad `horaLimite` pertenece a la parte especializada y queda inicializada con `12`. El resultado es un solo objeto con lo necesario para ambas partes.

La clase derivada usa `extends Envio` para heredar sus miembros. En un constructor derivado que usa `this` hay que llamar antes a `super(...)`. Si la clase hija no necesita un constructor propio, puedes omitirlo y dejar que se usen los argumentos de la base.

## De dónde sale cada parte de la etiqueta

Al llamar a `etiqueta()` en un envío urgente, la primera implementación que se encuentra es la de `EnvioUrgente`. Dentro, `super.etiqueta()` pide la versión de la base. Esa versión lee el destino del mismo objeto y devuelve `"Entrega en Llanes"`. La derivada añade la hora límite y devuelve la frase completa. Si llamases a `this.etiqueta()` dentro de ese método sin una condición de salida, volverías a entrar en él una y otra vez.

`override` le indica al compilador que esperas encontrar un miembro con ese nombre en la clase base. Sirve para detectar una errata o un cambio de nombre en la base. `protected` deja que las clases derivadas consulten `destino` directamente. El código que usa un envío lee su etiqueta a través del método público.

## Por qué basta un solo bucle

El array se declara como `Envio[]`. Cada elemento cumple al menos las operaciones de `Envio`. En la primera vuelta, `envio.etiqueta()` usa el método ordinario. En la segunda, la misma expresión utiliza la versión urgente. Este comportamiento se llama **polimorfismo**. Prueba a invertir los dos elementos. Cambiará el orden de las líneas y cada uno conservará su modo de imprimir la etiqueta.

Un buen criterio para usar `extends` es leer el parámetro como una promesa al llamante. Si alguien espera un `Envio`, puede recibir uno urgente y seguir usando `etiqueta()`. Si una nueva clase solo necesita **contener** un envío, como una orden de reparto, guardarlo en una propiedad expresa mejor esa relación.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-09-Herencia.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-09-Herencia)
