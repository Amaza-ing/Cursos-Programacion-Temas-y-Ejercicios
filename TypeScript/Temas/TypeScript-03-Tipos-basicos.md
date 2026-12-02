# Tema 3. Tipos de datos básicos

Una aplicación de reservas tiene que distinguir el nombre del taller, las plazas disponibles y si está abierta la inscripción. Con un número puedes restar una plaza. Con una cadena puedes escribir el nombre en mayúsculas. El **tipo** le dice al editor qué operaciones tienen sentido para cada dato.

[![Tipos de datos básicos](https://img.youtube.com/vi/r7HrKb2-nDk/0.jpg)](https://www.youtube.com/watch?v=r7HrKb2-nDk&list=PLzA2VyZwsq__tcg5_rW6Ozp4hLYzrtXGX)

[Código del vídeo](https://github.com/Amaza-ing/AMazaing-TypeScript-Course/tree/03-basic-types)

## De dónde sale el tipo de una variable

Prueba los bloques por separado en `src/main.ts` con la configuración del tema 2. `let plazas = 8` permite actualizar la variable. Aunque no escribas una anotación, TypeScript **infiere** `number` porque el valor inicial es un número. Si luego intentas `plazas = "ocho"`, el editor te indicará en qué asignación se rompe esa regla. En JavaScript la misma variable podría recibir ambos valores.

Con `const` mantienes la misma referencia o el mismo valor asignado al nombre. Una anotación como `: string` resulta especialmente útil si todavía no has escrito los datos, por ejemplo al preparar una lista vacía.

## Texto, números y valores lógicos dentro de una ficha

Piensa en la ficha de un taller de cerámica. Alguien reserva una plaza y el taller añade un turno de noche. Vamos a descontar la plaza y a usar `push` para añadir ese turno al final de la lista. La última línea mostrará los datos de la ficha después de ambos cambios.

```ts
const taller: string = "Cerámica";
let plazas = 8;
const abierto: boolean = true;
const turnos: string[] = ["mañana", "tarde"];
const sede: { ciudad: string; sala: number } = { ciudad: "Lugo", sala: 2 };

plazas -= 1;
turnos.push("noche");
console.log(taller, plazas, abierto, turnos.length, sede.ciudad); // Cerámica 7 true 3 Lugo
```

Lee las tres primeras líneas como datos sueltos. `string` representa texto, `number` sirve para enteros y decimales, y `boolean` admite `true` y `false`. `plazas -= 1` equivale a `plazas = plazas - 1`. Por eso la consola muestra siete plazas después de descontar una.

`turnos` es un **array**, una lista ordenada de valores. `turnos[0]` es la primera posición. `string[]` y `Array<string>` significan «array de cadenas». `turnos.length` indica cuántos turnos hay después de añadir el de noche. Aunque se declaró con `const`, la lista admite un tercer turno porque seguimos usando el mismo array.

`sede` es un **objeto** con dos propiedades. La expresión `sede.ciudad` lee una de ellas por su nombre. Si anotas la variable únicamente como `object`, el editor sabrá que contiene un valor no primitivo, pero no conocerá el nombre ni el tipo de sus propiedades. La forma que figura en el ejemplo permite detectar una errata como `sede.ciudda`.

## Qué hacer si falta el dato

Al gestionar reservas puedes encontrarte con dos situaciones distintas. Primero buscaremos con `find` un aula cuyo nombre empiece por R. Si ninguna cumple esa condición, queremos mostrar «Sin aula». Después usaremos una variable para registrar que una reserva sigue pendiente hasta que alguien le asigna el aula Verde.

```ts
const aulas = ["Azul", "Verde"];
const elegida = aulas.find(aula => aula.startsWith("R"));
console.log(elegida?.toUpperCase() ?? "Sin aula"); // Sin aula

let reserva: string | null = null;
reserva = "Verde";
console.log(reserva); // Verde
```

`find` recorre la lista y entrega el primer elemento que cumple la condición. En `aula => aula.startsWith("R")`, `aula` toma el nombre de cada sala por turno. La expresión a la derecha de la flecha devuelve `true` si ese nombre empieza por R. Como ninguno de los dos nombres coincide, `find` devuelve `undefined`. En `elegida?.toUpperCase()`, el signo `?.` permite llamar al método solo si hay una cadena. `??` usa `"Sin aula"` si el resultado es `null` o `undefined`. Cambia la R por una V y predice qué verás antes de ejecutar.

En `reserva` hemos elegido `null` para indicar que aún no se ha asignado un aula. La barra `|` permite los dos estados del dato, ausencia o texto. En el tema siguiente usarás esa misma sintaxis para describir varias posibilidades.

## Por qué importa la elección de any

Imagina que escribes `let dato: any = 3` y después `dato.toUpperCase()`. El compilador te deja continuar y la ejecución falla porque un número carece de ese método. Con `let dato = 3` el aviso aparece justo al escribir la llamada. Si necesitas convertir el número para mostrarlo, `String(dato)` produce la cadena `"3"`. Elige el tipo según la operación que vas a hacer con el valor.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-03-Tipos-basicos.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/TypeScript/Temas/TypeScript-03-Tipos-basicos)
