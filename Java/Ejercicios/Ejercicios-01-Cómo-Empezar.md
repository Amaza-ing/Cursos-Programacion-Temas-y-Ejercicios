# Ejercicios - Tema 1: Qué es Java y primer programa con IntelliJ

A continuación, encontrarás **10 ejercicios prácticos** relacionados con el primer contacto con Java, el entorno IntelliJ y la estructura básica de un programa.

Intenta resolverlos antes de consultar la solución.

---

## Ejercicio 1: Identificar los elementos de un programa Java

Observa el siguiente código:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

Indica:

- El nombre de la clase
- El nombre del método principal
- Qué línea muestra texto por consola

No modifiques el código, solo analízalo.

<details><summary>Mostrar Solución</summary>

- La clase se llama `Main`.
- El método principal es `main`.
- La línea que muestra texto por consola es:

```java
System.out.println("Hello, Java!");
```

</details>

---

## Ejercicio 2: Cambiar el texto que se muestra por consola

Partiendo de este programa:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

Modifica el texto para que muestre el mensaje:

```
My first Java program
```

<details><summary>Mostrar Solución</summary>

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("My first Java program");
    }
}
```

</details>

---

## Ejercicio 3: Mostrar varios mensajes por consola

Escribe un programa que muestre **tres líneas distintas** por consola:

- Tu nombre
- El nombre del lenguaje (`Java`)
- El mensaje `Learning programming`

Cada mensaje debe aparecer en una línea diferente.

<details><summary>Mostrar Solución</summary>

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Alex");
        System.out.println("Java");
        System.out.println("Learning programming");
    }
}
```

</details>

---

## Ejercicio 4: Reconocer errores básicos

Este código no es correcto. Léelo y responde:

```java
public class main {
    public static void Main(String args) {
        system.out.println("Hello");
    }
}
```

Indica **al menos tres errores** que impedirían que el programa se ejecute correctamente.

<details><summary>Mostrar Solución</summary>

Errores del código:

1. El nombre de la clase debe empezar por mayúscula: `Main`.
2. El método principal debe llamarse exactamente `main` (minúsculas).
3. La firma correcta es `public static void main(String[] args)`.
4. `System` debe escribirse con mayúscula.
5. Falta `[]` en `String[] args`.

Una versión corregida sería:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello");
    }
}
```

</details>

---

## Ejercicio 5. Distingue editor y JDK

Desde la terminal comprueba que puedes compilar y ejecutar Java. ¿Qué dos órdenes usarías?

<details><summary>Mostrar solución</summary>

Ejecuta `javac -version` y `java -version`. La primera corresponde al compilador y la segunda al entorno que ejecuta los programas.

</details>

---

## Ejercicio 6. Haz coincidir clase y archivo

Guarda `public class Cartel` en un archivo llamado `Aviso.java`. Prueba a compilar y corrige el diagnóstico.

<details><summary>Mostrar solución</summary>

Renombra el archivo a `Cartel.java` y ejecuta `javac Cartel.java`. Debe aparecer `Cartel.class`.

</details>

---

## Ejercicio 7. Ejecuta una clase compilada

Crea `Saludo.java` con una clase pública del mismo nombre y un `main` que imprima «Buenos días». Ejecútala desde su carpeta.

<details><summary>Mostrar solución</summary>

Dentro de la clase escribe `public static void main(String[] args) { System.out.println("Buenos días"); }`. Ejecuta `javac Saludo.java` y después `java Saludo`.

</details>

---

## Ejercicio 8. Predice dos salidas en una línea

Escribe «Sala » con `print` y después «Norte» con `println`. ¿Cuántas líneas ocupa el mensaje completo?

<details><summary>Mostrar solución</summary>

`System.out.print("Sala ");` y `System.out.println("Norte");` producen una sola línea, «Sala Norte». El salto ocurre al final.

</details>

---

## Ejercicio 9. Muestra comillas en la consola

Haz que el programa imprima `Turno "B"`, incluidas las comillas que rodean la letra.

<details><summary>Mostrar solución</summary>

Usa `System.out.println("Turno \"B\"");` dentro de `main`. Los caracteres de escape indican qué comillas forman parte del texto.

</details>

---

## Ejercicio 10. Comprueba qué clase ejecutas

Crea `Manana` y `Tarde`, cada una en su archivo y con un `main` que imprima su nombre. Ejecuta únicamente `Tarde`.

<details><summary>Mostrar solución</summary>

Compila con `javac Manana.java Tarde.java` y ejecuta `java Tarde`. Solo debes ver «Tarde».

</details>
