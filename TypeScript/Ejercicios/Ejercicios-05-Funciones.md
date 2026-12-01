# Ejercicios · Funciones

Prueba las llamadas que propone cada enunciado. Si el resultado debe servir para otra operación, devuélvelo con `return` y deja la impresión para el llamante.

## Ejercicio 1. Calcula minutos completos de trayecto

Una ruta se recorre a 80 metros por minuto, salvo que indiques otro ritmo. Escribe una función que devuelva el número entero de minutos que debes reservar. Redondea hacia arriba con `Math.ceil`. Comprueba 200 metros al ritmo habitual y al de 100.

<details><summary>Mostrar solución</summary>

```ts
function reservarMinutos(metros: number, metrosPorMinuto = 80): number {
  return Math.ceil(metros / metrosPorMinuto);
}
console.log(reservarMinutos(200), reservarMinutos(200, 100)); // 3 2
```

En la primera llamada, 2,5 minutos de recorrido requieren reservar 3.

</details>

---

## Ejercicio 2. Añade un andén opcional

Crea una función que reciba un destino y un andén opcional. Para `"Vigo"` devuelve `"Vigo"`. Para `"Vigo", 0` devuelve `"Vigo · andén 0"`.

<details><summary>Mostrar solución</summary>

```ts
function cartel(destino: string, anden?: number): string {
  if (anden === undefined) return destino;
  return destino + " · andén " + anden;
}
console.log(cartel("Vigo"), cartel("Vigo", 0));
```

Comparar con `undefined` conserva el andén cero.

</details>

---

## Ejercicio 3. Inyecta el criterio de selección

Define el tipo de una función que recibe una duración y devuelve un booleano. Úsala para filtrar `[8, 15, 22]` y quedarte con las duraciones de al menos 15 minutos.

<details><summary>Mostrar solución</summary>

```ts
type Criterio = (minutos: number) => boolean;
function seleccionar(lista: number[], criterio: Criterio): number[] {
  return lista.filter(criterio);
}
console.log(seleccionar([8, 15, 22], minutos => minutos >= 15)); // [15, 22]
```

</details>

---

## Ejercicio 4. Devuelve el resultado

Una función con firma `(a: number, b: number) => number` solo hace `console.log(a + b)`. Arréglala para que el resultado de sumar 2 y 4 pueda multiplicarse por 3.

<details><summary>Mostrar solución</summary>

```ts
function sumar(a: number, b: number): number {
  return a + b;
}
console.log(sumar(2, 4) * 3); // 18
```

`console.log` muestra el valor y devuelve `undefined`. El llamante necesita recibir la suma.

</details>

---

## Ejercicio 5. Controla un divisor cero

Escribe `porPersona(total, personas)`. Para 12 entre 3 debe devolver 4 y para un grupo vacío debe devolver `undefined`. Indica ambas posibilidades en la firma.

<details><summary>Mostrar solución</summary>

```ts
function porPersona(total: number, personas: number): number | undefined {
  if (personas <= 0) return undefined;
  return total / personas;
}
console.log(porPersona(12, 3), porPersona(12, 0)); // 4 undefined
```

</details>

---

## Ejercicio 6. Distingue dos posiciones

Diseña `recortar(texto, limite)` para devolver los primeros caracteres de un texto. Usa `slice(0, limite)` y prueba `"martes"` con límite 3 y con límite 0.

<details><summary>Mostrar solución</summary>

```ts
function recortar(texto: string, limite: number): string {
  return texto.slice(0, limite);
}
console.log(recortar("martes", 3)); // mar
console.log(recortar("martes", 0).length); // 0
```

La firma permite detectar que se hayan intercambiado texto y límite al llamar.

</details>

---

## Ejercicio 7. Nombra una función flecha

Asigna a una constante una función que convierta horas en minutos. Usa un alias para la firma y prueba una hora y media.

<details><summary>Mostrar solución</summary>

```ts
type Conversion = (horas: number) => number;
const aMinutos: Conversion = horas => horas * 60;
console.log(aMinutos(1.5)); // 90
```

La anotación de la constante ya proporciona el tipo de `horas`.

</details>

---

## Ejercicio 8. Emite dos avisos

Escribe una función que reciba un callback `(mensaje: string) => void` y lo invoque con `"Inicio"` y `"Fin"`. Desde fuera, guarda ambos mensajes para comprobar el orden.

<details><summary>Mostrar solución</summary>

```ts
function anunciar(escribir: (mensaje: string) => void): void {
  escribir("Inicio");
  escribir("Fin");
}
const registro: string[] = [];
anunciar(mensaje => { registro.push(mensaje); });
console.log(registro.join(" / ")); // Inicio / Fin
```

</details>

---

## Ejercicio 9. Ordena según una regla externa

Sin modificar el array original `[7, 2, 9]`, devuelve una copia ordenada. Recibe el comparador como argumento y pruébalo para ordenar de mayor a menor.

<details><summary>Mostrar solución</summary>

```ts
function ordenar(lista: number[], comparar: (a: number, b: number) => number): number[] {
  return lista.slice().sort(comparar);
}
const puestos = [7, 2, 9];
console.log(ordenar(puestos, (a, b) => b - a)); // [9, 7, 2]
console.log(puestos); // [7, 2, 9]
```

`slice()` copia el array antes de que `sort` ordene sus elementos.

</details>

---

## Ejercicio 10. Combina dos transformaciones

Escribe una función que reciba un número y dos operaciones numéricas. Aplica la primera y después la segunda. Con 3, sumar 2 y duplicar, debe devolver 10.

<details><summary>Mostrar solución</summary>

```ts
type Operacion = (valor: number) => number;
function aplicarEnOrden(valor: number, primera: Operacion, segunda: Operacion): number {
  const intermedio = primera(valor);
  return segunda(intermedio);
}
console.log(aplicarEnOrden(3, n => n + 2, n => n * 2)); // 10
```

</details>

---

[Volver al tema](../Temas/TypeScript-05-Funciones.md)
