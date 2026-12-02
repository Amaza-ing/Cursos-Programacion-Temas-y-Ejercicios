# **Ejercicios - Tema 1: Introducción a MySQL**

A continuación, encontrarás 10 ejercicios prácticos para afianzar los conceptos del Tema 1.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Instalar MySQL y acceder al cliente de línea de comandos**

Instala MySQL en tu sistema operativo e intenta acceder al cliente de MySQL como usuario root.

<details><summary>Mostrar Solución</summary>

```sh
mysql -u root -p
```

Luego introduce la contraseña establecida durante la instalación.

</details>

---

### **Ejercicio 2: Crear una base de datos llamada `library`**

Usando el cliente MySQL, crea una base de datos llamada `library` y confírmalo listando las bases existentes.

<details><summary>Mostrar Solución</summary>

```sql
CREATE DATABASE library;
SHOW DATABASES;
```

</details>

---

### **Ejercicio 3: Crear una tabla `books` dentro de `library`**

Crea una tabla llamada `books` con los siguientes campos:

- `id`: número entero, clave primaria, auto incremental
- `title`: texto de hasta 100 caracteres
- `author`: texto de hasta 100 caracteres

<details><summary>Mostrar Solución</summary>

```sql
USE library;

CREATE TABLE books (
  id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(100),
  author VARCHAR(100)
);
```

</details>

---

### **Ejercicio 4: Insertar datos en la tabla `books`**

Inserta tres libros en la tabla `books` con los títulos y autores que prefieras.

<details><summary>Mostrar Solución</summary>

```sql
INSERT INTO books (title, author)
VALUES ('1984', 'George Orwell'),
       ('Cien años de soledad', 'Gabriel García Márquez'),
       ('El Principito', 'Antoine de Saint-Exupéry');
```

</details>

---

### **Ejercicio 5: Consultar todos los libros registrados**

Haz una consulta para mostrar todos los libros de la tabla `books`.

<details><summary>Mostrar Solución</summary>

```sql
SELECT * FROM books;
```

</details>

---

### Ejercicio 6. Consulta el servidor

Desde una conexión abierta averigua qué versión de MySQL está contestando.

<details><summary>Mostrar solución</summary>

Ejecuta `SELECT VERSION();`. El resultado corresponde al servidor de esa conexión.

</details>

---

### Ejercicio 7. Identifica la base activa

Comprueba qué base recibirá una consulta sin prefijo y qué devuelve la consulta si aún no elegiste ninguna.

<details><summary>Mostrar solución</summary>

`SELECT DATABASE();` muestra el nombre activo o `NULL`. Repite después de `USE library;` si creaste esa base en el ejercicio anterior.

</details>

---

### Ejercicio 8. Distingue nombres y literales

Muestra la palabra «sala» en una columna llamada `etiqueta` sin crear tablas.

<details><summary>Mostrar solución</summary>

`SELECT 'sala' AS etiqueta;` devuelve una fila con el texto solicitado.

</details>

---

### Ejercicio 9. Calcula sin tabla

Una biblioteca prepara tres cajas de ocho ejemplares. Usa SQL para presentar el total con el título `ejemplares`.

<details><summary>Mostrar solución</summary>

`SELECT 3 * 8 AS ejemplares;` devuelve 24.

</details>

---

### Ejercicio 10. Reconoce dos sesiones

Abre dos conexiones simultáneas al mismo servidor y averigua si comparten identificador.

<details><summary>Mostrar solución</summary>

Ejecuta `SELECT CONNECTION_ID();` en ambas. Cada conexión activa recibe un identificador distinto aunque use la misma cuenta.

</details>
