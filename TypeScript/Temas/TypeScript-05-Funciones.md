# Tema 5. Funciones

Una función permite darle un nombre a una operación y repetirla con datos distintos. Su **firma** describe qué recibe y qué entrega. Piensa en una compra. El importe que devuelve una función puede convertirse en el dato que otra necesita para preparar el recibo.

[![Funciones](https://img.youtube.com/vi/HRLP7be3mqw/0.jpg)](https://www.youtube.com/watch?v=HRLP7be3mqw&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/05-functions)

## Seguir los datos hasta el retorno

Una entrada cuesta 250 céntimos. Para calcular lo que paga cada cliente, `total` multiplicará el precio de una entrada por el número de unidades y devolverá el importe en céntimos. Fíjate en las dos llamadas del final. Si solo le das el precio, la función contará una entrada.

```ts
function total(precioCentimos: number, unidades = 1): number {
  return precioCentimos * unidades;
}

console.log(total(250), total(250, 3)); // 250 750
```

Al evaluar `total(250, 3)`, el primer argumento ocupa el parámetro `precioCentimos` y el segundo ocupa `unidades`. Los nombres sirven dentro de la función. `return` entrega `750` al lugar donde se llamó. Al evaluar `total(250)`, se usa el valor por defecto de `unidades` y el resultado es `250`. Guarda el resultado en una constante si quieres utilizarlo en otra cuenta.

La anotación `: number` después del paréntesis corresponde al resultado. Si sustituyes `return precioCentimos * unidades` por `console.log(precioCentimos * unidades)`, seguirás viendo una cifra al ejecutar, pero el llamante habrá perdido el valor que necesitaba. Con un retorno numérico declarado, el compilador señala esa función.

## Elegir qué se puede omitir

Con el importe calculado, podemos preparar un recibo. `recibo` convertirá el importe en una línea de texto y le pondrá una etiqueta. Si no le indicas el concepto, usará «Compra». Una segunda función, `mostrar`, recibirá la línea ya preparada y la escribirá en la consola.

```ts
function recibo(importe: number, concepto?: string): string {
  return (concepto ?? "Compra") + " · " + importe + " céntimos";
}

function mostrar(linea: string): void {
  console.log(linea);
}

mostrar(recibo(750)); // Compra · 750 céntimos
```

`concepto?: string` indica que el último argumento es opcional. Al ejecutar `recibo(750)`, dentro de la función `concepto` vale `undefined` y `??` elige `"Compra"`. Con `recibo(750, "Entrada")` se conserva el concepto recibido. En el ejemplo anterior sí había una cantidad que usar en cuanto faltasen las unidades. Esa es una buena ocasión para escribir un valor por defecto.

Para leer `mostrar(recibo(750))`, empieza por los paréntesis interiores. En cuanto `recibo(750)` devuelve `"Compra · 750 céntimos"`, esa cadena ocupa el lugar del argumento de `mostrar`. El tipo `void` indica que la llamada a `mostrar` termina sin entregar otro valor que usar.

## Dejar que el llamante elija la operación

La tienda anuncia un descuento del 50 %. Para calcularlo, `recalcular` recibirá la lista de precios y una función que divide cada precio entre dos. Devolverá otra lista con los importes rebajados, de modo que podrás seguir consultando los originales.

```ts
type Ajuste = (precio: number) => number;

function recalcular(precios: number[], ajustar: Ajuste): number[] {
  return precios.map(ajustar);
}

console.log(recalcular([200, 400], precio => precio / 2)); // [100, 200]
```

`map` construye una lista nueva. Visita el primer precio, aplica la función `ajustar` y guarda el resultado en la primera posición de la nueva lista. Después repite con el segundo. La expresión `precio => precio / 2` es una **función flecha**. Recibe un precio y devuelve su mitad. Al pasar una función como argumento para que se la invoque después, la llamamos *callback*.

Lee `Ajuste` de izquierda a derecha. Entre paréntesis va el precio numérico que recibirá el callback. Después de la flecha va el tipo del valor que debe devolver. Prueba a sustituir la mitad por `precio + 10`. La lista de salida será `[210, 410]`. La función `recalcular` puede seguir igual porque el nuevo cálculo conserva la misma firma.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-05-Funciones.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-05-Funciones)
