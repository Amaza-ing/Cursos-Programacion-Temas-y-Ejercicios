# Ejercicios · Uniones, intersecciones y alias de tipo

Elige qué valores admite cada dato antes de escribir la operación. Para las uniones, prueba al menos un valor de cada alternativa.

## Ejercicio 1. Normaliza dos formatos

Una etiqueta puede llegar como `7` o como `" b-7 "`. Devuelve una cadena sin espacios exteriores y en mayúsculas. Comprueba ambos formatos.

<details><summary>Mostrar solución</summary>

```ts
type Etiqueta = string | number;

function normalizar(etiqueta: Etiqueta): string {
  return typeof etiqueta === "string" ? etiqueta.trim().toUpperCase() : String(etiqueta);
}

console.log(normalizar(7), normalizar(" b-7 ")); // 7 B-7
```

</details>

---

## Ejercicio 2. Restringe los turnos

Acepta solo `"mañana"` y `"tarde"` al reservar turno. Prueba las dos entradas y explica por qué el editor marca `"noche"`.

<details><summary>Mostrar solución</summary>

```ts
type Turno = "mañana" | "tarde";
function reservar(turno: Turno): string {
  return "Reserva de " + turno;
}
console.log(reservar("mañana"), reservar("tarde"));
```

`"noche"` queda fuera de la unión de valores admitidos.

</details>

---

## Ejercicio 3. Combina dos fichas

Un concierto tiene sala y fecha. Una entrada tiene fila y precio. Reúne las cuatro propiedades con `&` sin repetirlas en la definición final.

<details><summary>Mostrar solución</summary>

```ts
type Concierto = { sala: string; fecha: string };
type Localidad = { fila: number; precio: number };
type Entrada = Concierto & Localidad;

const entrada: Entrada = { sala: "Oeste", fecha: "12 de mayo", fila: 3, precio: 18 };
console.log(entrada.sala, entrada.fila); // Oeste 3
```

</details>

---

## Ejercicio 4. Distingue dos listas

Decide entre `(number | string)[]` y `number[] | string[]` para guardar `[2, "A3"]`. Explica qué listas acepta el otro tipo.

<details><summary>Mostrar solución</summary>

```ts
const codigos: (number | string)[] = [2, "A3"];
console.log(codigos.length); // 2
```

En `number[] | string[]` cada lista es homogénea. Puedes asignar `[2, 3]` o `["A2", "A3"]`. La primera forma permite que cada elemento elija su propio tipo.

</details>

---

## Ejercicio 5. Interpreta una lectura de sensor

Un sensor devuelve un número o el literal `"sin señal"`. Si hay número, añade la unidad `" °C"`. Si falta señal, devuelve `"Revisar sensor"`. Prueba también el cero.

<details><summary>Mostrar solución</summary>

```ts
type Lectura = number | "sin señal";
function mostrarLectura(dato: Lectura): string {
  if (dato === "sin señal") return "Revisar sensor";
  return dato + " °C";
}
console.log(mostrarLectura(0), mostrarLectura("sin señal")); // 0 °C Revisar sensor
```

</details>

---

## Ejercicio 6. Usa literales numéricos

Una máquina admite monedas de 1, 2 o 5 unidades. Define el tipo `Moneda` y escribe una función que reciba dos monedas y sume su valor. ¿Dónde detectaría el editor una moneda de 3?

<details><summary>Mostrar solución</summary>

```ts
type Moneda = 1 | 2 | 5;
function cobrar(a: Moneda, b: Moneda): number { return a + b; }
console.log(cobrar(2, 5)); // 7
```

El aviso aparece en la llamada que pase `3`.

</details>

---

## Ejercicio 7. Identifica qué propiedad es común

Un archivo tiene `nombre` y `bytes`. Una carpeta tiene `nombre` y `hijos`. Escribe una función que pueda leer el nombre de cualquiera de los dos.

<details><summary>Mostrar solución</summary>

```ts
type Archivo = { nombre: string; bytes: number };
type Carpeta = { nombre: string; hijos: number };
function nombreVisible(elemento: Archivo | Carpeta): string { return elemento.nombre; }

console.log(nombreVisible({ nombre: "fotos", hijos: 3 })); // fotos
```

`nombre` existe en ambos miembros de la unión.

</details>

---

## Ejercicio 8. Distingue dos formas de entrega

Un pedido se recoge en tienda o se envía a una dirección. Da a cada opción un campo literal `modo` y su propio dato. Devuelve el nombre de la tienda o la dirección según corresponda.

<details><summary>Mostrar solución</summary>

```ts
type Entrega = { modo: "recogida"; tienda: string } | { modo: "envío"; direccion: string };
function destino(entrega: Entrega): string {
  return entrega.modo === "recogida" ? entrega.tienda : entrega.direccion;
}
console.log(destino({ modo: "envío", direccion: "Calle Sur 4" })); // Calle Sur 4
```

Comparar `modo` permite saber qué propiedad existe.

</details>

---

## Ejercicio 9. Repara una intersección imposible

Dos fichas describen la misma propiedad `serie`, una como número y otra como texto. Quieres conservar los dos valores de un aparato. Rediseña los nombres y crea una intersección que admita ambos.

<details><summary>Mostrar solución</summary>

```ts
type Fabricacion = { numeroSerie: number };
type Etiquetado = { codigoImpreso: string };
type Aparato = Fabricacion & Etiquetado;
const radio: Aparato = { numeroSerie: 7, codigoImpreso: "007-A" };
console.log(radio.codigoImpreso, radio.numeroSerie); // 007-A 7
```

Los dos datos pueden ser distintos y ahora tienen propiedades independientes.

</details>

---

## Ejercicio 10. Modela un resultado que puede fallar

Una consulta de aforo debe devolver plazas disponibles o un mensaje de error. Construye una unión que impida devolver un éxito sin la cifra. Muestra `"Quedan 0"` para un éxito con cero plazas.

<details><summary>Mostrar solución</summary>

```ts
type Consulta = { ok: true; plazas: number } | { ok: false; motivo: string };
function informar(resultado: Consulta): string {
  if (!resultado.ok) return resultado.motivo;
  return "Quedan " + resultado.plazas;
}
console.log(informar({ ok: true, plazas: 0 })); // Quedan 0
console.log(informar({ ok: false, motivo: "Sala cerrada" })); // Sala cerrada
```

</details>

---

[Volver al tema](../Temas/TypeScript-04-Tipos-avanzados.md)
