# Ejercicios · Implementar interfaces en clases

Escribe primero el contrato y luego intenta usar la clase a través de él. Si el código que llama depende de un detalle concreto de la clase, prueba qué ocurre al cambiar la implementación.

## Ejercicio 1. Implementa un contrato

Define una interfaz `Medible` con un método `medir(): number`. Implementa un tramo cuya longitud sea la diferencia entre final e inicio. Para 12 y 20 debe devolver 8.

<details><summary>Mostrar solución</summary>

```ts
interface Medible { medir(): number }
class Tramo implements Medible {
  constructor(private inicio: number, private final: number) {}
  medir(): number { return this.final - this.inicio; }
}
console.log(new Tramo(12, 20).medir()); // 8
```

</details>

---

## Ejercicio 2. Intercambia implementaciones

Añade al ejercicio anterior una medida fija y suma un tramo de 8 y una medida fija de 5 desde una función que reciba `Medible[]`.

<details><summary>Mostrar solución</summary>

```ts
class MedidaFija implements Medible {
  constructor(private valor: number) {}
  medir(): number { return this.valor; }
}

function sumarMedidas(medidas: Medible[]): number {
  return medidas.reduce((total, medida) => total + medida.medir(), 0);
}
console.log(sumarMedidas([new Tramo(12, 20), new MedidaFija(5)])); // 13
```

</details>

---

## Ejercicio 3. Cumple dos contratos

Una lámpara puede apagarse y tiene una etiqueta legible. Define una interfaz para cada capacidad e implementa ambas en una clase. Comprueba el estado antes y después de apagarla.

<details><summary>Mostrar solución</summary>

```ts
interface Apagable { apagar(): void }
interface Etiquetada { readonly etiqueta: string }

class Lampara implements Apagable, Etiquetada {
  encendida = true;
  constructor(public readonly etiqueta: string) {}
  apagar(): void { this.encendida = false; }
}

const flexo = new Lampara("Mesa 3");
console.log(flexo.encendida); // true
flexo.apagar();
console.log(flexo.etiqueta, flexo.encendida); // Mesa 3 false
```

</details>

---

## Ejercicio 4. Prueba un dispositivo sin una clase

Diseña una interfaz `Timbre` con el método `sonar()`. Una función debe hacerlo sonar dos veces. Pruébala con un objeto literal que cuente las llamadas.

<details><summary>Mostrar solución</summary>

```ts
interface Timbre { sonar(): void }
function llamar(timbre: Timbre): void {
  timbre.sonar();
  timbre.sonar();
}
let veces = 0;
llamar({ sonar() { veces++; } });
console.log(veces); // 2
```

</details>

---

## Ejercicio 5. Detecta un miembro que falta

Una interfaz `Reiniciable` pide `reiniciar(): void`. Crea una clase con un valor público que al principio sea 5. Observa el diagnóstico al escribir `implements` sin el método y complétalo para poner el valor a cero.

<details><summary>Mostrar solución</summary>

```ts
interface Reiniciable { reiniciar(): void }
class Temporizador implements Reiniciable {
  valor = 5;
  reiniciar(): void { this.valor = 0; }
}
const reloj = new Temporizador();
reloj.reiniciar();
console.log(reloj.valor); // 0
```

</details>

---

## Ejercicio 6. Expón un contador de solo lectura

Un dispositivo tiene un número de usos que se puede consultar, pero solo debe cambiar al registrarse un uso. Cumple una interfaz con una propiedad `readonly usos` mediante un getter.

<details><summary>Mostrar solución</summary>

```ts
interface Registrable { readonly usos: number; registrar(): void }
class Torno implements Registrable {
  private cuenta = 0;
  get usos(): number { return this.cuenta; }
  registrar(): void { this.cuenta++; }
}
const torno: Registrable = new Torno();
torno.registrar();
console.log(torno.usos); // 1
```

</details>

---

## Ejercicio 7. Recibe una dependencia en el constructor

Define una fuente que devuelva el texto de un saludo. Una clase `Pantalla` recibirá esa fuente al construirse. Pásale una fuente de prueba que siempre devuelva `"Buenas tardes"`.

<details><summary>Mostrar solución</summary>

```ts
interface Fuente { leer(): string }
class Pantalla {
  constructor(private fuente: Fuente) {}
  linea(): string { return this.fuente.leer(); }
}
const pantalla = new Pantalla({ leer: () => "Buenas tardes" });
console.log(pantalla.linea()); // Buenas tardes
```

</details>

---

## Ejercicio 8. Cuenta los que pueden abrirse

Una interfaz `Acceso` tiene un método `abrir(): boolean`. Crea una puerta libre y otra con llave que inicialmente no la tenga. Recorre las dos como accesos y cuenta las aperturas.

<details><summary>Mostrar solución</summary>

```ts
interface Acceso { abrir(): boolean }
class Libre implements Acceso { abrir(): boolean { return true; } }
class ConLlave implements Acceso {
  constructor(private tieneLlave: boolean) {}
  abrir(): boolean { return this.tieneLlave; }
}
const accesos: Acceso[] = [new Libre(), new ConLlave(false)];
console.log(accesos.filter(acceso => acceso.abrir()).length); // 1
```

</details>

---

## Ejercicio 9. Divide responsabilidades

Un panel muestra la temperatura y una sonda permite recalibrarse. Define un contrato de lectura y otro de calibración. Escribe una función para el panel que acepte también un lector fijo de 18 grados.

<details><summary>Mostrar solución</summary>

```ts
interface Lector { leer(): number }
interface Calibrable { calibrar(grados: number): void }
class Sonda implements Lector, Calibrable {
  private grados = 0;
  leer(): number { return this.grados; }
  calibrar(grados: number): void { this.grados = grados; }
}
function etiqueta(lector: Lector): string { return lector.leer() + " °C"; }
console.log(etiqueta({ leer: () => 18 })); // 18 °C
```

</details>

---

## Ejercicio 10. Combina herencia e implementación

Parte de una clase `DocumentoBase` que guarde un título. Una factura debe heredar el título y cumplir `Exportable`, cuyo método `exportar` devuelve texto. Prueba la exportación desde una variable de tipo `Exportable`.

<details><summary>Mostrar solución</summary>

```ts
interface Exportable { exportar(): string }
class DocumentoBase {
  constructor(protected titulo: string) {}
}
class Factura extends DocumentoBase implements Exportable {
  exportar(): string { return "Factura | " + this.titulo; }
}
const documento: Exportable = new Factura("Junio");
console.log(documento.exportar()); // Factura | Junio
```

</details>

---

[Volver al tema](../Temas/TypeScript-11-Implementar-interfaces.md)
