# Ejercicios · Herencia de clases

En estas prácticas vas a decidir qué comportamiento pertenece a la base y qué cambia al especializarla. Los ejercicios que continúan uno anterior indican la clase que debes conservar.

## Ejercicio 1. Hereda sin repetir un constructor

Una herramienta tiene un nombre y un método `ficha` que lo devuelve. Crea una `Brocha` que herede ese comportamiento sin añadir nuevos datos. Construye una brocha llamada `"Fina"`.

<details><summary>Mostrar solución</summary>

```ts
class Herramienta {
  constructor(public readonly nombre: string) {}
  ficha(): string { return this.nombre; }
}
class Brocha extends Herramienta {}
console.log(new Brocha("Fina").ficha()); // Fina
```

</details>

---

## Ejercicio 2. Pasa datos al constructor padre

Una entrada ordinaria tiene un precio. Una entrada con suplemento añade una cantidad fija. Construye ambas clases y calcula un total de 15 a partir de 12 y 3.

<details><summary>Mostrar solución</summary>

```ts
class Tarifa {
  constructor(private precio: number) {}
  total(): number { return this.precio; }
}

class TarifaConSuplemento extends Tarifa {
  constructor(precio: number, private suplemento: number) { super(precio); }
  override total(): number { return super.total() + this.suplemento; }
}
console.log(new TarifaConSuplemento(12, 3).total()); // 15
```

</details>

---

## Ejercicio 3. Usa el tipo común

Con las dos clases del ejercicio anterior, suma una tarifa de 8 y una de 12 con suplemento de 3. Recorre un único array.

<details><summary>Mostrar solución</summary>

```ts
const tarifas: Tarifa[] = [new Tarifa(8), new TarifaConSuplemento(12, 3)];
const suma = tarifas.reduce((acumulado, tarifa) => acumulado + tarifa.total(), 0);
console.log(suma); // 23
```

El tipo del array permite llamar a `total` y cada objeto aplica su propio cálculo.

</details>

---

## Ejercicio 4. Detecta un cambio de nombre

En la clase derivada del segundo ejercicio, cambia solo el nombre de `override total` a `override importe`. ¿Dónde aparece el error y qué arreglo conserva el comportamiento del array?

<details><summary>Mostrar solución</summary>

El diagnóstico aparece en `importe` porque la base carece de un método con ese nombre. Recupera `override total()` para que los elementos derivados sigan incluyendo el suplemento cuando el array invoque `total()`.

</details>

---

## Ejercicio 5. Usa un dato protegido

Una ruta base tiene una distancia en kilómetros accesible a sus derivadas. Crea `RutaIdaYVuelta` con un método que duplique esa distancia. Prueba 6 km.

<details><summary>Mostrar solución</summary>

```ts
class Ruta {
  constructor(protected kilometros: number) {}
}
class RutaIdaYVuelta extends Ruta {
  total(): number { return this.kilometros * 2; }
}
console.log(new RutaIdaYVuelta(6).total()); // 12
```

</details>

---

## Ejercicio 6. Asegura el orden de inicialización

Una actividad tiene título y un taller tiene, además, un número de mesas. Inicializa ambas propiedades en la clase adecuada y comprueba que puedes leer el título desde la instancia derivada.

<details><summary>Mostrar solución</summary>

```ts
class Actividad {
  constructor(public readonly titulo: string) {}
}
class Taller extends Actividad {
  readonly mesas: number;
  constructor(titulo: string, mesas: number) {
    super(titulo);
    this.mesas = mesas;
  }
}
const torno = new Taller("Torno", 4);
console.log(torno.titulo, torno.mesas); // Torno 4
```

El constructor base recibe el título antes de que la derivada utilice `this`.

</details>

---

## Ejercicio 7. Personaliza solo una parte del cálculo

Un billete cuesta 8 y un billete infantil aplica el 50 % al precio base. Reutiliza el cálculo base con `super`. Cambia después la base a 10 y comprueba el precio infantil.

<details><summary>Mostrar solución</summary>

```ts
class Billete {
  precio(): number { return 8; }
}
class BilleteInfantil extends Billete {
  override precio(): number { return super.precio() / 2; }
}
console.log(new BilleteInfantil().precio()); // 4
```

Si la base devuelve `10`, la misma derivada devuelve `5`.

</details>

---

## Ejercicio 8. Mantén la firma prometida

Una clase base ofrece `medir(): number`. Una derivada intenta devolver `"3 metros"`. Propón dos métodos que permitan obtener el número prometido y también su representación en texto.

<details><summary>Mostrar solución</summary>

```ts
class Medidor {
  medir(): number { return 0; }
}
class Regla extends Medidor {
  override medir(): number { return 3; }
  etiqueta(): string { return this.medir() + " metros"; }
}
const regla = new Regla();
console.log(regla.medir(), regla.etiqueta()); // 3 3 metros
```

</details>

---

## Ejercicio 9. Añade un subtipo a una colección

Con la clase `Tarifa` del ejercicio 2, crea una tarifa gratuita y colócala en un array con una de 8. Usa `total()` en ambas y comprueba que la suma sigue siendo 8.

<details><summary>Mostrar solución</summary>

Conserva `Tarifa` del ejercicio 2.

```ts
class TarifaGratuita extends Tarifa {
  constructor() { super(0); }
}
const precios: Tarifa[] = [new TarifaGratuita(), new Tarifa(8)];
console.log(precios.reduce((suma, precio) => suma + precio.total(), 0)); // 8
```

La gratuita también es una tarifa válida desde el punto de vista de quien llama.

</details>

---

## Ejercicio 10. Reconoce una relación de composición

Un pedido contiene una ruta de ida y vuelta del ejercicio 5. Modela el pedido de manera que pueda consultar los kilómetros sin convertirse en una ruta. Comprueba un recorrido de 4 km por sentido.

<details><summary>Mostrar solución</summary>

Añade esta clase después de `RutaIdaYVuelta`.

```ts
class Pedido {
  constructor(private ruta: RutaIdaYVuelta) {}
  recorrido(): number { return this.ruta.total(); }
}
console.log(new Pedido(new RutaIdaYVuelta(4)).recorrido()); // 8
```

El pedido guarda la ruta en una propiedad y le pide la distancia cuando la necesita.

</details>

---

[Volver al tema](../Temas/TypeScript-09-Herencia.md)
