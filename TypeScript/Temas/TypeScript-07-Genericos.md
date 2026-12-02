# Tema 7. Genéricos

Supón que quieres obtener el primer elemento de una lista. La operación es idéntica para una lista de turnos y para una lista de ciudades. Lo que cambia es el resultado que necesitas después. Con el turno puedes hacer una cuenta y con la ciudad puedes trabajar con texto. Un **genérico** permite expresar esa relación en una sola función.

[![Genéricos](https://img.youtube.com/vi/w8LLQuuGvvk/0.jpg)](https://www.youtube.com/watch?v=w8LLQuuGvvk&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/07-generics)

## Una letra que conecta la entrada con la salida

Vamos a escribir `primero` para consultar la primera posición de cualquier lista. Si le das los turnos, recuperarás el primer número. Si le das las ciudades, recuperarás el primer nombre. También probaremos una lista vacía, para la que la función devolverá `undefined`.

```ts
function primero<T>(lista: readonly T[]): T | undefined {
  return lista[0];
}

const turno = primero([4, 8]);              // number | undefined
const ciudad = primero(["Huesca", "Soria"]); // string | undefined
console.log(turno, ciudad?.toUpperCase());   // 4 HUESCA
console.log(primero<string>([]));            // undefined
```

Lee `<T>` como «el tipo de los elementos que reciba en esta llamada». Puedes llamar a ese parámetro `Elemento` en lugar de `T`, siempre que cambies todas sus apariciones. `lista: readonly T[]` indica que vamos a consultar la lista y que la función no puede añadir ni reemplazar elementos. `return lista[0]` pide la primera posición. Un array vacío carece de ella y JavaScript devuelve `undefined`, de modo que lo incluimos en el retorno.

| Llamada | Qué deduce TypeScript sobre la lista | Qué se puede hacer después |
| --- | --- | --- |
| `primero([4, 8])` | Sus elementos son números | Comprobar si hay un resultado antes de sumarle uno |
| `primero(["Huesca", "Soria"])` | Sus elementos son cadenas | Usar `?.toUpperCase()` para obtener `HUESCA` |
| `primero<string>([])` | Le indicamos que la lista es de cadenas | Contemplar que está vacía y devuelve `undefined` |

La inferencia ocurre al comprobar el programa. Durante la ejecución se lee la misma posición en los tres casos. Si el retorno fuera `any`, el editor aceptaría `toUpperCase()` incluso para el turno numérico. Con `T`, la llamada conserva la información que traía su lista.

## Darle distintos contenidos a una misma estructura

Un centro quiere mostrar su aforo y los nombres de sus salas. Cada ficha tendrá una etiqueta de texto y un valor cuyo tipo dependerá del dato que guarde. Usaremos `Ficha<T>` para guardar un número en la ficha de aforo y una lista de nombres en la de salas. Al final calcularemos el doble del aforo y contaremos las salas.

```ts
type Ficha<T> = { etiqueta: string; valor: T };

const aforo: Ficha<number> = { etiqueta: "Aforo", valor: 40 };
const salas: Ficha<string[]> = { etiqueta: "Salas", valor: ["Norte", "Sur"] };
console.log(aforo.valor * 2, salas.valor.length); // 80 2
```

Para averiguar el tipo de `valor`, sustituye mentalmente la `T` por el dato entre los signos `< >`. En `Ficha<number>` resulta `valor: number`. En `Ficha<string[]>`, `valor` contiene una lista de textos. Prueba a asignar `"cuarenta"` al valor de `aforo` y observa en qué propiedad aparece el aviso.

## Pedir una propiedad y conservar las demás

Para saber cuántas personas caben en la mesa `m2`, primero hay que encontrar su ficha. A `porId` le darás una lista y el identificador que buscas. Si hay una coincidencia, te devolverá el primer objeto con ese identificador, con todas sus propiedades. Si no la hay, recibirás `undefined`.

```ts
function porId<T extends { id: string }>(lista: T[], id: string): T | undefined {
  return lista.find(elemento => elemento.id === id);
}

const mesa = porId([{ id: "m2", plazas: 6 }], "m2");
console.log(mesa?.plazas); // 6
```

Para comparar identificadores, la función necesita saber que cada elemento tiene `id`. Con `T extends { id: string }` le pedimos ese mínimo a la entrada. El objeto de la mesa tiene también `plazas`. Como el resultado conserva `T`, el editor sigue ofreciendo `plazas` después de la búsqueda. Si pides `"m3"`, `find` devuelve `undefined` y el acceso opcional evita leer una propiedad ausente.

Ya viste un genérico en el tema anterior. En `querySelector<HTMLInputElement>` indicas el tipo de elemento que esperas recuperar. Aquí, cuando los argumentos proporcionan suficiente información, TypeScript puede deducirlo por sí mismo.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-07-Genericos.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-07-Genericos)
