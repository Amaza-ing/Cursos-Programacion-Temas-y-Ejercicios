# **Ejercicios - Tema 3: Claves Primarias y Foráneas**

A continuación, encontrarás 10 ejercicios prácticos para crear relaciones entre tablas y aplicar restricciones de integridad con claves primarias y foráneas en MySQL.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Crear una tabla con clave primaria simple**

Crea una tabla llamada `categories` con los campos:

- `id`: entero, clave primaria.
- `name`: texto de hasta 40 caracteres.

<details><summary>Mostrar Solución</summary>

```sql
CREATE TABLE categories (
  id INT PRIMARY KEY,
  name VARCHAR(40)
);
```

</details>

---

### **Ejercicio 2: Crear una tabla con clave foránea**

Crea una tabla `products` con los siguientes campos:

- `id`: entero, clave primaria.
- `name`: texto de hasta 100 caracteres.
- `category_id`: entero, clave foránea hacia `categories(id)`.

<details><summary>Mostrar Solución</summary>

```sql
CREATE TABLE products (
  id INT PRIMARY KEY,
  name VARCHAR(100),
  category_id INT,
  FOREIGN KEY (category_id) REFERENCES categories(id)
);
```

</details>

---

### **Ejercicio 3: Crear clave primaria compuesta**

Crea una tabla `student_courses` que almacene la relación entre estudiantes y cursos, con los siguientes campos:

- `student_id`: entero.
- `course_id`: entero.
- Clave primaria compuesta entre `student_id` y `course_id`.

<details><summary>Mostrar Solución</summary>

```sql
CREATE TABLE student_courses (
  student_id INT,
  course_id INT,
  PRIMARY KEY (student_id, course_id)
);
```

</details>

---

### **Ejercicio 4: Definir múltiples claves foráneas**

Añade claves foráneas a la tabla `student_courses` creada en el ejercicio anterior, apuntando a `students(id)` y `courses(id)`.

<details><summary>Mostrar Solución</summary>

```sql
ALTER TABLE student_courses
ADD CONSTRAINT fk_student FOREIGN KEY (student_id) REFERENCES students(id),
ADD CONSTRAINT fk_course FOREIGN KEY (course_id) REFERENCES courses(id);
```

</details>

---

### **Ejercicio 5: Aplicar restricción ON DELETE SET NULL**

Crea una tabla `posts` con los campos:

- `id`: entero, clave primaria.
- `author_id`: entero, clave foránea hacia `users(id)` con la condición de que si el usuario se elimina, `author_id` quede en `NULL`.

<details><summary>Mostrar Solución</summary>

```sql
CREATE TABLE posts (
  id INT PRIMARY KEY,
  author_id INT,
  FOREIGN KEY (author_id) REFERENCES users(id) ON DELETE SET NULL
);
```

</details>

---

### **Ejercicio 6: Ver claves de una tabla**

Consulta las claves y restricciones definidas en la tabla `products`.

<details><summary>Mostrar Solución</summary>

```sql
SHOW CREATE TABLE products;
```

</details>

---

Usa una base de práctica con InnoDB. Las cuatro actividades pueden hacerse en orden.

### Ejercicio 7. Separa clave y etiqueta

Crea salas con una clave primaria numérica y un nombre obligatorio único.

<details><summary>Mostrar solución</summary>

`CREATE TABLE recintos (id INT PRIMARY KEY, nombre VARCHAR(40) NOT NULL UNIQUE) ENGINE=InnoDB;`. Dos ids distintos no podrán reutilizar el mismo nombre.

</details>

---

### Ejercicio 8. Evita dobles reservas

En una sala solo cabe una reserva por día. Haz que el par sala y fecha identifique una reserva, manteniendo la relación con `recintos`.

<details><summary>Mostrar solución</summary>

`CREATE TABLE reservas_dia (sala INT, dia DATE, PRIMARY KEY (sala,dia), FOREIGN KEY (sala) REFERENCES recintos(id)) ENGINE=InnoDB;`.

</details>

---

### Ejercicio 9. Comprueba la referencia

Inserta la sala 7 y reserva esa sala. Intenta reservar otra sala que todavía no existe.

<details><summary>Mostrar solución</summary>

`INSERT INTO recintos VALUES (7,'Patio'); INSERT INTO reservas_dia VALUES (7,'2026-06-08');`. La misma inserción con sala 99 falla por la clave foránea.

</details>

---

### Ejercicio 10. Interpreta una baja rechazada

Intenta retirar la sala 7 mientras siga existiendo la reserva. Explica qué requisito evita dejar datos huérfanos.

<details><summary>Mostrar solución</summary>

`DELETE FROM recintos WHERE id=7;` falla con la referencia activa. Para darla de baja en esta práctica, retira primero la reserva correspondiente.

</details>
