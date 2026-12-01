# Ejercicios · Clases y encapsulamiento

Crea los objetos con `new` y comprueba el estado después de llamar a sus métodos. Cuando compares dos instancias, asegúrate de operar sobre la que querías modificar.

## Ejercicio 1. Inicializa una instancia

Define una clase `Sala` con nombre y capacidad. Su método `cabe` debe aceptar un grupo de hasta esa capacidad. Prueba un grupo justo en el límite y otro mayor.

<details><summary>Mostrar solución</summary>

```ts
class Sala {
  constructor(public readonly nombre: string, private capacidad: number) {}

  cabe(personas: number): boolean {
    return personas >= 0 && personas <= this.capacidad;
  }
}
const sala = new Sala("Sur", 12);
console.log(sala.cabe(12), sala.cabe(13)); // true false
```

Los modificadores en los parámetros del constructor declaran e inicializan las propiedades con esos mismos nombres.

</details>

---

## Ejercicio 2. Protege un contador

Un marcador empieza en cero. Permite sumar un punto y consultar el total sin que el llamante pueda asignarlo directamente.

<details><summary>Mostrar solución</summary>

```ts
class Marcador {
  private puntos = 0;

  anotar(): void { this.puntos++; }
  get total(): number { return this.puntos; }
}
const partido = new Marcador();
partido.anotar();
console.log(partido.total); // 1
```

`puntos` es privado y `total` solo tiene un getter.

</details>

---

## Ejercicio 3. Separa dos contadores

Usa `Marcador` del ejercicio 2 para dos equipos. Suma dos puntos al local y uno al visitante. Comprueba los dos totales y explica dónde guarda cada objeto sus puntos.

<details><summary>Mostrar solución</summary>

Añade estas líneas después de la clase `Marcador` de ese ejercicio.

```ts
const local = new Marcador();
const visitante = new Marcador();
local.anotar();
local.anotar();
visitante.anotar();
console.log(local.total, visitante.total); // 2 1
```

Cada llamada a `new` crea un estado independiente.

</details>

---

## Ejercicio 4. Conserva la identidad

Crea una clase `Taquilla` con número inmutable y una etiqueta que sí pueda cambiar. Asigna una etiqueta nueva a la taquilla 5.

<details><summary>Mostrar solución</summary>

```ts
class Taquilla {
  constructor(public readonly numero: number, public etiqueta: string) {}
}
const taquilla = new Taquilla(5, "Libre");
taquilla.etiqueta = "Ocupada";
console.log(taquilla.numero, taquilla.etiqueta); // 5 Ocupada
```

Intenta reasignar `taquilla.numero` en el editor para ver el diagnóstico de `readonly`.

</details>

---

## Ejercicio 5. Calcula al leer

Un rectángulo tiene base y altura. Define un getter `area` que devuelva el producto. Con base 3 y altura 4, comprueba el área y vuelve a leerla tras cambiar la base a 5.

<details><summary>Mostrar solución</summary>

```ts
class Rectangulo {
  constructor(public base: number, public altura: number) {}
  get area(): number { return this.base * this.altura; }
}
const marco = new Rectangulo(3, 4);
console.log(marco.area); // 12
marco.base = 5;
console.log(marco.area); // 20
```

</details>

---

## Ejercicio 6. Impide una retirada excesiva

Crea una hucha con 10 euros iniciales. Su método `retirar` debe rechazar cantidades negativas, cero y cantidades superiores al saldo. Tras retirar 4 e intentar retirar 9, deben quedar 6.

<details><summary>Mostrar solución</summary>

```ts
class Hucha {
  constructor(private saldo: number) {}
  retirar(cantidad: number): boolean {
    if (cantidad <= 0 || cantidad > this.saldo) return false;
    this.saldo -= cantidad;
    return true;
  }
  get disponible(): number { return this.saldo; }
}
const viaje = new Hucha(10);
console.log(viaje.retirar(4), viaje.retirar(9), viaje.disponible); // true false 6
```

</details>

---

## Ejercicio 7. Parte de un estado conocido

Una puerta nueva empieza cerrada. Escribe un método `abrir` que indique si consiguió cambiarla de estado. La primera llamada debe devolver `true` y la segunda `false`.

<details><summary>Mostrar solución</summary>

```ts
class Puerta {
  private abierta = false;
  abrir(): boolean {
    if (this.abierta) return false;
    this.abierta = true;
    return true;
  }
}
const patio = new Puerta();
console.log(patio.abrir(), patio.abrir()); // true false
```

</details>

---

## Ejercicio 8. Guarda un historial privado

Un termómetro guarda lecturas numéricas. Permite añadir y consultar la última sin exponer el array completo. Antes de registrar nada debe devolver `undefined`.

<details><summary>Mostrar solución</summary>

```ts
class Termometro {
  private lecturas: number[] = [];
  registrar(grados: number): void { this.lecturas.push(grados); }
  get ultima(): number | undefined { return this.lecturas.at(-1); }
}
const patio = new Termometro();
console.log(patio.ultima); // undefined
patio.registrar(0);
console.log(patio.ultima); // 0
```

`at(-1)` consulta el último elemento con el entorno ES2022 del proyecto.

</details>

---

## Ejercicio 9. Reconoce dos referencias al mismo objeto

Crea una `Taquilla` del ejercicio 4. Guarda la instancia en otra constante, cambia la etiqueta desde la segunda y predice qué leerás desde la primera.

<details><summary>Mostrar solución</summary>

Añade el bloque donde ya has definido `Taquilla`.

```ts
const principal = new Taquilla(2, "Libre");
const copiaDelEnlace = principal;
copiaDelEnlace.etiqueta = "Asignada";
console.log(principal.etiqueta); // Asignada
```

Solo se ejecutó una vez `new`. Los dos nombres se refieren a la misma instancia.

</details>

---

## Ejercicio 10. Valida el estado inicial

Una caja de archivo debe tener una capacidad entera positiva desde el momento de crearla. Haz que el constructor rechace 0 y 2,5 con `RangeError`. Comprueba que 3 es una capacidad válida.

<details><summary>Mostrar solución</summary>

```ts
class CajaArchivo {
  constructor(public readonly capacidad: number) {
    if (!Number.isInteger(capacidad) || capacidad <= 0) {
      throw new RangeError("Capacidad inválida");
    }
  }
}
console.log(new CajaArchivo(3).capacidad); // 3
```

Prueba por separado `new CajaArchivo(0)` y `new CajaArchivo(2.5)`. Ambas llamadas lanzan el error antes de entregar una instancia.

</details>

---

[Volver al tema](../Temas/TypeScript-08-Clases.md)
