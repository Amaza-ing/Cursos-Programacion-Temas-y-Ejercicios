# Tema 8. Clases y encapsulamiento

Un bono de biblioteca tiene un titular y un número de préstamos disponibles. Puedes guardarlos en un objeto, pero alguien tendrá que decidir cuándo descontar un uso y qué ocurre al llegar a cero. Vamos a poner esa decisión junto a los datos que protege.

[![Clases y encapsulamiento](https://img.youtube.com/vi/Po7hwgofiM0/0.jpg)](https://www.youtube.com/watch?v=Po7hwgofiM0&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/08-classes)

## Construir el primer bono

Una **clase** describe qué datos guarda cada bono y qué puedes hacer con él. Cada bono concreto es una **instancia**. En `src/main.ts` vamos a crear uno para Ana con un solo préstamo disponible.

Al crear el bono se ejecutará una función especial, el **constructor**, que guardará el titular y los usos iniciales. Después llamaremos a `canjear()` dos veces. Si queda algún uso, el método descontará uno y devolverá `true`. Cuando se hayan agotado, devolverá `false`. Entre los dos intentos consultaremos `restantes` para ver el saldo.

```ts
class Bono {
  public readonly titular: string;
  private usos: number;

  constructor(titular: string, usos: number) {
    this.titular = titular;
    this.usos = usos;
  }

  canjear(): boolean {
    if (this.usos <= 0) return false;
    this.usos--;
    return true;
  }

  get restantes(): number {
    return this.usos;
  }
}

const bono = new Bono("Ana", 1);
console.log(bono.canjear(), bono.restantes, bono.canjear()); // true 0 false
```

`new Bono("Ana", 1)` crea un objeto y ejecuta su constructor una vez. Los nombres entre paréntesis son los valores que llegan desde fuera. En `this.usos = usos`, la parte izquierda es el dato que se guardará en el objeto recién creado y la derecha es el argumento que recibe el constructor. Al terminar el constructor, el objeto conserva sus datos para la siguiente llamada.

## Seguir un cambio de estado

Un **método** es una función asociada a un objeto. Para seguir el método `canjear()` en la última línea, recorre los argumentos de `console.log` de izquierda a derecha. Ese es el orden en que se evalúan.

| Expresión | Usos después de evaluarla | Valor que se imprime |
| --- | --- | --- |
| Primer `bono.canjear()` | Baja de 1 a 0 | `true` |
| `bono.restantes` | Sigue en 0 | `0` |
| Segundo `bono.canjear()` | Sigue en 0 | `false` |

La comprobación del primer `if` impide descontar dos veces el único préstamo. `get restantes()` declara una propiedad de lectura calculada. Por eso se consulta con `bono.restantes`, sin paréntesis. Si creas otro bono con `new`, las operaciones de cada uno trabajan con su propio `this`.

## Decidir qué puede tocar el código que usa la clase

`titular` es público y `readonly`. Puedes consultar el nombre desde fuera y el compilador impedirá reasignarlo después de inicializarlo. `usos` es `private`. El código externo puede pedir un canje y consultar cuántos quedan. La cuenta y la decisión de aceptar el canje están reunidas en el mismo sitio. A esa forma de organizar el acceso al estado se la llama **encapsulamiento**.

Prueba en el editor `bono.usos = 20`, lee el diagnóstico y retira la línea. El modificador `private` aplica una comprobación de TypeScript. JavaScript tiene además la sintaxis `#usos` para un campo privado en ejecución. En esta clase basta con las comprobaciones que has visto.

En ejemplos breves encontrarás `constructor(public readonly titular: string) {}`. Es la forma abreviada que declara una propiedad y le asigna el argumento del mismo nombre. La versión larga del bono permite ver por separado esos dos pasos.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-08-Clases.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-08-Clases)
