# Tema 4. Uniones, intersecciones y alias de tipo

Un catálogo tiene dos generaciones de carnés. Los antiguos llevan un número y los nuevos un código con letras. En ambos casos quieres imprimir un identificador. En vez de escribir dos funciones, vas a describir qué datos admite una sola y qué debe hacer con cada uno.

[![Uniones, intersecciones y alias de tipo](https://img.youtube.com/vi/9waJtVbNSqA/0.jpg)](https://www.youtube.com/watch?v=9waJtVbNSqA&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/04-advanced-types)

## Una unión admite alternativas

Para preparar la etiqueta de un carné, `imprimirCodigo` recibirá un solo dato. Si es un número, devolverá un texto de al menos cuatro caracteres, con ceros a la izquierda cuando hagan falta. Si ya es texto, pondrá sus letras en mayúsculas. En ambos casos `console.log` podrá mostrar la cadena que devuelva la función.

```ts
type Codigo = number | string;

function imprimirCodigo(codigo: Codigo): string {
  if (typeof codigo === "number") {
    return codigo.toString().padStart(4, "0");
  }
  return codigo.toUpperCase();
}

console.log(imprimirCodigo(27), imprimirCodigo("a27")); // 0027 A27
```

`type Codigo` da un nombre al tipo escrito a la derecha del signo igual. No crea una variable ni transforma los datos. `number | string` significa que en una llamada concreta el valor puede ser un número o una cadena. Antes de comprobarlo puedes usar las operaciones que ambos tipos admiten. Para llamar a `toUpperCase()` necesitas saber que estás en la rama de texto.

Sigue el recorrido del `27`. `typeof codigo` devuelve la cadena `"number"`. La comparación `===` comprueba si el valor coincide con el de la derecha sin convertirlo a otro tipo. En este caso se cumple la condición y el programa entra en el `if`. `toString()` produce `"27"` y `padStart(4, "0")` añade ceros a la izquierda hasta llegar a cuatro caracteres. `return` termina la llamada con `"0027"`. En cambio, `"a27"` pasa directamente a la última línea y sale como `"A27"`. TypeScript reconoce qué posibilidades quedan en cada punto. A este razonamiento se le llama *narrowing* o estrechamiento de tipos.

## Cuando conoces todos los valores permitidos

La biblioteca registra si cada ejemplar está disponible, prestado o en reparación. Vamos a reunir esas tres opciones bajo el nombre `Estado`. Así podremos guardar los estados de dos ejemplares pendientes y el editor podrá avisarnos si escribimos mal alguno.

```ts
type Estado = "disponible" | "prestado" | "en reparación";
const pendientes: Estado[] = ["prestado", "en reparación"];
console.log(pendientes.length); // 2
```

Al escribir los propios textos entre comillas en la definición, cada uno se convierte en un **tipo literal**. Prueba a añadir `"perdido"` con `pendientes.push`. El editor indica que ese texto no pertenece a `Estado`. Si la biblioteca decide admitirlo, basta con añadirlo a la definición y los lugares que usan `Estado` reconocerán el cambio.

Observa dónde están los corchetes. `Estado[]` es una lista en la que cada posición puede contener uno de los estados. En una unión escrita en el propio array necesitas paréntesis para que `[]` se aplique a todas las alternativas, como en `(string | number)[]`.

## Una intersección reúne requisitos

Ahora queremos localizar una copia concreta de un libro. Su ficha necesita el título y el autor de la obra, además del código y la ubicación de esa copia. Llamaremos `Ejemplar` al tipo que reúne esos datos para poder consultar el título y el estante en una misma ficha.

```ts
type Obra = { titulo: string; autor: string };
type Inventario = { codigo: number; ubicacion: string };
type Ejemplar = Obra & Inventario;

const libro: Ejemplar = {
  titulo: "La isla", autor: "A. Mar", codigo: 27, ubicacion: "Estante 4"
};
console.log(libro.titulo, libro.ubicacion); // La isla Estante 4
```

El signo `&` en `Obra & Inventario` exige que el objeto `libro` tenga las propiedades de ambos tipos. Prueba a quitar `ubicacion` del objeto. La compilación señalará el dato que falta incluso si la línea que imprime el libro solo consulta el título.

La elección entre los dos operadores depende de la pregunta. Para decidir qué hacer según el formato de un carné, usaste `|`. Para describir todo lo que debe tener un ejemplar, usaste `&`. Si una intersección exige que la misma propiedad sea simultáneamente `string` y `number`, esa propiedad acaba en `never`. Es una señal de que las dos definiciones se contradicen.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-04-Tipos-avanzados.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-04-Tipos-avanzados)
