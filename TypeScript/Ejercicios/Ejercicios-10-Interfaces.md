# Ejercicios · Interfaces

Trabaja con objetos pequeños. Decide qué datos son obligatorios, cuáles pueden faltar y qué parte de cada objeto necesita realmente la función.

## Ejercicio 1. Define una ficha

Una ficha de película tiene un título y una duración en minutos. Escribe una función que reciba esa interfaz y devuelva una etiqueta como `"Niebla (80 min)"`.

<details><summary>Mostrar solución</summary>

```ts
interface Pelicula { titulo: string; minutos: number }

function cartel(pelicula: Pelicula): string {
  return pelicula.titulo + " (" + pelicula.minutos + " min)";
}
console.log(cartel({ titulo: "Niebla", minutos: 80 }));
```

</details>

---

## Ejercicio 2. Trata una propiedad opcional

Un puesto del mercado tiene un nombre y puede tener un número de mesa. Muestra `"sin asignar"` si falta la mesa y conserva el número cero si está presente.

<details><summary>Mostrar solución</summary>

```ts
interface Puesto { nombre: string; mesa?: number }
function ubicacion(puesto: Puesto): string {
  return puesto.nombre + " · " + (puesto.mesa ?? "sin asignar");
}
console.log(ubicacion({ nombre: "Pan" }));          // Pan · sin asignar
console.log(ubicacion({ nombre: "Pan", mesa: 0 })); // Pan · 0
```

</details>

---

## Ejercicio 3. Amplía una reserva

Parte de una interfaz `Reserva` con identificador de solo lectura y crea `ReservaGuiada`, que también exige un idioma. Utiliza ambas con la misma función de identificación.

<details><summary>Mostrar solución</summary>

```ts
interface Reserva { readonly id: number }
interface ReservaGuiada extends Reserva { idioma: string }
function identificar(reserva: Reserva): number { return reserva.id; }

const visita: ReservaGuiada = { id: 9, idioma: "es" };
console.log(identificar(visita)); // 9
```

</details>

---

## Ejercicio 4. Elige una representación

Una incidencia tiene un asunto y un nivel que solo puede ser `"bajo"` o `"alto"`. Combina una interfaz para la ficha con un alias para el nivel.

<details><summary>Mostrar solución</summary>

```ts
type Nivel = "bajo" | "alto";
interface Incidencia { asunto: string; nivel: Nivel }
const incidencia: Incidencia = { asunto: "Falta una silla", nivel: "bajo" };
console.log(incidencia.nivel); // bajo
```

</details>

---

## Ejercicio 5. Describe una lista dentro de una ficha

Una receta tiene un nombre y varios ingredientes. Escribe la interfaz y una función que devuelva el número de ingredientes. Una receta con sal y agua debe dar 2.

<details><summary>Mostrar solución</summary>

```ts
interface Receta { nombre: string; ingredientes: string[] }
function cantidad(receta: Receta): number { return receta.ingredientes.length; }
console.log(cantidad({ nombre: "Salmuera", ingredientes: ["sal", "agua"] })); // 2
```

</details>

---

## Ejercicio 6. Pide solo lo que vas a leer

Una función necesita únicamente `minutos` para convertir una sesión a segundos. Pásale una variable que también tenga nombre y ponente.

<details><summary>Mostrar solución</summary>

```ts
interface ConDuracion { minutos: number }
function segundos(sesion: ConDuracion): number { return sesion.minutos * 60; }
const charla = { nombre: "Mapas", ponente: "Paz", minutos: 5 };
console.log(segundos(charla)); // 300
```

</details>

---

## Ejercicio 7. Detecta una propiedad desconocida

Anota un objeto con una interfaz que exija `calle` y `numero`. Escribe por error `nunero` y corrige el diagnóstico sin quitar la anotación.

<details><summary>Mostrar solución</summary>

```ts
interface Direccion { calle: string; numero: number }
const oficina: Direccion = { calle: "Mayor", numero: 8 };
console.log(oficina.numero); // 8
```

Si usas `nunero`, el literal introduce una propiedad desconocida y falta la que pide la interfaz.

</details>

---

## Ejercicio 8. Combina dos interfaces existentes

Todo vehículo del taller tiene matrícula. Todo objeto inspeccionado tiene una fecha de revisión. Crea una interfaz que extienda ambas y añade el nombre del mecánico.

<details><summary>Mostrar solución</summary>

```ts
interface Vehiculo { matricula: string }
interface Inspeccionado { fecha: string }
interface Revision extends Vehiculo, Inspeccionado { mecanico: string }
const ficha: Revision = { matricula: "AB-7", fecha: "2026-03-10", mecanico: "Ivo" };
console.log(ficha.matricula, ficha.mecanico); // AB-7 Ivo
```

</details>

---

## Ejercicio 9. Separa un dato anidado

Una visita tiene un lugar y un horario con hora de inicio y de fin. Define dos interfaces y calcula cuántas horas dura una visita de 10 a 12 del mismo día.

<details><summary>Mostrar solución</summary>

```ts
interface Horario { inicio: number; fin: number }
interface Visita { lugar: string; horario: Horario }
function duracion(visita: Visita): number {
  return visita.horario.fin - visita.horario.inicio;
}
console.log(duracion({ lugar: "Museo", horario: { inicio: 10, fin: 12 } })); // 2
```

</details>

---

## Ejercicio 10. Actualiza una ficha conservando su identificador

Un asiento tiene fila inmutable y una observación opcional. Escribe una función que devuelva una copia con la observación actualizada. Comprueba también la observación de la ficha original.

<details><summary>Mostrar solución</summary>

```ts
interface Asiento { readonly fila: number; observacion?: string }
function anotar(asiento: Asiento, texto: string): Asiento {
  return { ...asiento, observacion: texto };
}
const original: Asiento = { fila: 4 };
console.log(anotar(original, "Pasillo").observacion, original.observacion); // Pasillo undefined
```

`...asiento` copia las propiedades en un objeto nuevo.

</details>

---

[Volver al tema](../Temas/TypeScript-10-Interfaces.md)
