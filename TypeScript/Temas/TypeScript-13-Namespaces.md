# Tema 13. Espacios de nombres

En un plano, `formato` puede convertir unas coordenadas en texto. En un reloj, ese mismo nombre puede dar formato a una hora. En un script clásico, declarar dos funciones globales con el mismo nombre causa problemas. Un **espacio de nombres** o `namespace` permite que el nombre de la operación indique también a qué grupo pertenece.

[![Espacios de nombres](https://img.youtube.com/vi/r7WFGpw0BsY/0.jpg)](https://www.youtube.com/watch?v=r7WFGpw0BsY&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/13-namespaces)

## Probar un script clásico

En este plano, un punto con coordenadas 2 y 4 debe mostrarse como «2, 4 m». Para el reloj, el número 9 debe mostrarse como «9 h». Las dos funciones se llamarán `formato`. Al leer las llamadas de la última línea, observa cómo `Plano` y `Reloj` indican qué dato espera cada función y qué texto devolverá.

Usa la configuración del tema 2 y un archivo `src/main.ts` sin importaciones de nivel superior. Compila con `npx tsc`. Para este ejemplo puedes leer la salida con `node public/main.js`. Si lo cargas en el HTML, usa `<script defer src="./main.js"></script>`.

```ts
namespace Plano {
  const unidad = "m";
  export interface Punto { x: number; y: number }

  export function formato(punto: Punto): string {
    return punto.x + ", " + punto.y + " " + unidad;
  }
}

namespace Reloj {
  export function formato(hora: number): string { return hora + " h"; }
}

console.log(Plano.formato({ x: 2, y: 4 }), Reloj.formato(9)); // 2, 4 m 9 h
```

Al leer `Plano.formato({ x: 2, y: 4 })`, el primer nombre selecciona el grupo y el segundo selecciona la función dentro de él. `Reloj.formato(9)` usa otra función. El punto evita que las dos reciban el mismo nombre en el ámbito exterior.

Fíjate en lo que lleva `export`. Desde fuera puedes escribir `Plano.Punto` como tipo y `Plano.formato(...)` como llamada. `unidad` se puede leer dentro de `Plano`, aunque `Plano.unidad` no está disponible para los llamantes. Prueba esa expresión en el editor y borra la línea después de leer el aviso. Si la unidad pasara de metros a centímetros, el cambio se haría en el lugar que construye la etiqueta.

## Leer una ruta con varios niveles

Vamos a guardar la clase `Regla` dentro de `Medidas` y a reunir las medidas bajo el nombre `Taller`. Para crear una regla recorrerás esos nombres de fuera hacia dentro. Su constructor recibirá la longitud y la guardará en el objeto para que puedas consultarla después.

```ts
namespace Taller {
  export namespace Medidas {
    export class Regla {
      constructor(public readonly longitud: number) {}
    }
  }
}

const regla = new Taller.Medidas.Regla(30);
console.log(regla.longitud); // 30
```

Aquí `Taller` expone `Medidas`, que a su vez expone `Regla`. Solo la parte final de `new Taller.Medidas.Regla(30)` es el constructor. Quita provisionalmente `export` delante de `namespace Medidas` y mira hasta qué parte de la expresión llega el autocompletado. Luego recupéralo.

Si abres el JavaScript compilado, encontrarás código que construye los grupos y añade las funciones que deben estar disponibles. La interfaz `Punto` ha desaparecido porque solo se usaba para comprobar tipos. Al trabajar con un proyecto antiguo, esta inspección te ayuda a averiguar qué nombre puedes consultar en la consola.

## Cuándo encontrarás cada organización

En el tema 12 un `import` permitía al navegador localizar el archivo del catálogo. Un `namespace` agrupa nombres dentro de código que ya se ha cargado. Si un script clásico usa un espacio de nombres definido en otro archivo, tendrás que cargar primero el archivo que lo define. Esta diferencia explica por qué los módulos simplifican la organización por archivos y por qué conviene reconocer los espacios de nombres al mantener proyectos que exponen una biblioteca bajo un nombre global.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-13-Namespaces.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-13-Namespaces)
