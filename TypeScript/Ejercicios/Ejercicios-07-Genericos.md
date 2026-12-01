# Ejercicios · Genéricos

En cada ejercicio usa la misma función con al menos dos tipos de dato cuando tenga sentido. Pasa el puntero por las variables de resultado para comprobar qué ha inferido el editor.

## Ejercicio 1. Devuelve el último elemento

Escribe una sola función que devuelva el último elemento de `[3, 5]` o de `["sur"]` y tenga en cuenta una lista vacía.

<details><summary>Mostrar solución</summary>

```ts
function ultimo<T>(lista: readonly T[]): T | undefined {
  return lista[lista.length - 1];
}
console.log(ultimo([3, 5]), ultimo(["sur"]), ultimo<number>([])); // 5 sur undefined
```

</details>

---

## Ejercicio 2. Construye una ficha

Crea `conEtiqueta` para devolver un objeto que conserve el tipo del valor que recibe. Comprueba que la ficha de `true` tiene un booleano y la de `"a"` admite `toUpperCase()`.

<details><summary>Mostrar solución</summary>

```ts
function conEtiqueta<T>(etiqueta: string, valor: T): { etiqueta: string; valor: T } {
  return { etiqueta, valor };
}
const visible = conEtiqueta("Visible", true);
console.log(visible.valor, conEtiqueta("Fila", "a").valor.toUpperCase()); // true A
```

</details>

---

## Ejercicio 3. Conserva el objeto completo

Escribe una búsqueda por título para un array de objetos con `titulo: string`. Si buscas `"Atlas"` en una lista de libros con número de páginas, debes poder leer las páginas del resultado.

<details><summary>Mostrar solución</summary>

```ts
function porTitulo<T extends { titulo: string }>(lista: T[], titulo: string): T | undefined {
  return lista.find(elemento => elemento.titulo === titulo);
}
const libros = [{ titulo: "Atlas", paginas: 90 }];
console.log(porTitulo(libros, "Atlas")?.paginas, porTitulo(libros, "Mapa")); // 90 undefined
```

</details>

---

## Ejercicio 4. Relaciona dos tipos

Crea `transformar` para recorrer un array y devolver otro cuyo tipo dependa del callback. Convierte `["sol", "luna"]` en `[3, 4]`.

<details><summary>Mostrar solución</summary>

```ts
function transformar<T, U>(lista: T[], convertir: (valor: T) => U): U[] {
  return lista.map(convertir);
}
console.log(transformar(["sol", "luna"], texto => texto.length)); // [3, 4]
```

</details>

---

## Ejercicio 5. Repite un valor sin perder el tipo

Construye `dosCopias` para devolver un array con dos copias del mismo valor. Pruébala con `false` y con `"sur"`.

<details><summary>Mostrar solución</summary>

```ts
function dosCopias<T>(valor: T): T[] {
  return [valor, valor];
}
console.log(dosCopias(false), dosCopias("sur")); // [false, false] ["sur", "sur"]
```

</details>

---

## Ejercicio 6. Usa un valor de reserva

Crea `primeroO` para recibir una lista y un valor del mismo tipo. Si la lista está vacía devuelve la reserva. Prueba con `[]` y `"libre"` y con `[0]` y `99`.

<details><summary>Mostrar solución</summary>

```ts
function primeroO<T>(lista: readonly T[], reserva: T): T {
  return lista.length > 0 ? lista[0] : reserva;
}
console.log(primeroO([], "libre"), primeroO([0], 99)); // libre 0
```

Mirar la longitud permite que un cero sea un resultado válido.

</details>

---

## Ejercicio 7. Empareja datos diferentes

Define una estructura genérica con dos parámetros de tipo. Úsala para asociar el código numérico 4 al nombre `"Archivo"`.

<details><summary>Mostrar solución</summary>

```ts
type Pareja<A, B> = { clave: A; dato: B };
const sala: Pareja<number, string> = { clave: 4, dato: "Archivo" };
console.log(sala.clave, sala.dato.toUpperCase()); // 4 ARCHIVO
```

</details>

---

## Ejercicio 8. Exige una longitud

Escribe una función genérica que admita cualquier valor con `length: number` e indique si está vacío. Pruébala con un array vacío y con la palabra `"mar"`.

<details><summary>Mostrar solución</summary>

```ts
function estaVacio<T extends { length: number }>(valor: T): boolean {
  return valor.length === 0;
}
console.log(estaVacio([]), estaVacio("mar")); // true false
```

El número `3` no cumple la restricción porque carece de `length`.

</details>

---

## Ejercicio 9. Conserva los elementos seleccionados

Filtra una colección con un predicado que reciba el tipo de sus elementos. En una lista de productos, conserva solo los disponibles y lee el precio del primero.

<details><summary>Mostrar solución</summary>

```ts
function conservar<T>(lista: T[], cumple: (valor: T) => boolean): T[] {
  return lista.filter(cumple);
}
const productos = [{ precio: 8, disponible: false }, { precio: 12, disponible: true }];
console.log(conservar(productos, p => p.disponible)[0]?.precio); // 12
```

</details>

---

## Ejercicio 10. Compara con una función elegida por el llamante

Crea `contiene` para decidir si una lista incluye un valor según un comparador `(a, b) => boolean`. Busca `"ana"` en `["Ana", "Luis"]` sin distinguir mayúsculas.

<details><summary>Mostrar solución</summary>

```ts
function contiene<T>(lista: T[], buscado: T, iguales: (a: T, b: T) => boolean): boolean {
  return lista.some(elemento => iguales(elemento, buscado));
}
const nombres = ["Ana", "Luis"];
console.log(contiene(nombres, "ana", (a, b) => a.toLowerCase() === b.toLowerCase())); // true
```

`some` devuelve verdadero en cuanto un elemento cumple el criterio.

</details>

---

[Volver al tema](../Temas/TypeScript-07-Genericos.md)
