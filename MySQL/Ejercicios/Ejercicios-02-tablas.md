# **Ejercicios - Tema 2: Creación y Modificación de Tablas en MySQL**

A continuación, encontrarás 10 ejercicios prácticos sobre la creación y modificación de tablas, y el uso de tipos de datos en MySQL.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Crear una tabla `customers`**

Crea una tabla llamada `customers` con los siguientes campos:

- `customer_id`: número entero, clave primaria, auto incremental.
- `first_name`: texto de hasta 50 caracteres.
- `last_name`: texto de hasta 50 caracteres.
- `signup_date`: fecha.
- `newsletter_subscribed`: booleano.

<details><summary>Mostrar Solución</summary>

```sql
CREATE TABLE customers (
  customer_id INT AUTO_INCREMENT PRIMARY KEY,
  first_name VARCHAR(50),
  last_name VARCHAR(50),
  signup_date DATE,
  newsletter_subscribed BOOLEAN
);
```

</details>

---

### **Ejercicio 2: Crear una tabla `orders` con clave foránea**

Crea una tabla `orders` con los siguientes campos:

- `order_id`: clave primaria.
- `customer_id`: clave foránea que referencia `customers(customer_id)`.
- `total_amount`: número decimal con 2 decimales.
- `created_at`: fecha y hora.

<details><summary>Mostrar Solución</summary>

```sql
CREATE TABLE orders (
  order_id INT PRIMARY KEY,
  customer_id INT,
  total_amount DECIMAL(10,2),
  created_at DATETIME,
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

</details>

---

### **Ejercicio 3: Agregar una columna a la tabla `customers`**

Añade una columna llamada `phone_number` del tipo `VARCHAR(20)` a la tabla `customers`.

<details><summary>Mostrar Solución</summary>

```sql
ALTER TABLE customers ADD COLUMN phone_number VARCHAR(20);
```

</details>

---

### **Ejercicio 4: Modificar un tipo de dato**

Modifica el campo `phone_number` para que pueda almacenar hasta 30 caracteres.

<details><summary>Mostrar Solución</summary>

```sql
ALTER TABLE customers MODIFY COLUMN phone_number VARCHAR(30);
```

</details>

---

### **Ejercicio 5: Crear una tabla con un campo `ENUM`**

Crea una tabla `feedback` con los siguientes campos:

- `id`: clave primaria.
- `customer_id`: clave foránea hacia `customers`.
- `rating`: valor enumerado que puede ser `'excellent'`, `'good'`, `'average'`, `'poor'`.

<details><summary>Mostrar Solución</summary>

```sql
CREATE TABLE feedback (
  id INT PRIMARY KEY,
  customer_id INT,
  rating ENUM('excellent', 'good', 'average', 'poor'),
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

</details>

---

Realiza estas actividades en una base de prácticas que puedas modificar. Los cambios sobre `taquillas` se siguen en orden.

### Ejercicio 6. Elige un tipo exacto

Crea `taquillas` con un id entero primario y una tarifa que conserve dos decimales.

<details><summary>Mostrar solución</summary>

`CREATE TABLE taquillas (id INT PRIMARY KEY, tarifa DECIMAL(7,2) NOT NULL);`. Comprueba los tipos con `DESCRIBE taquillas;`.

</details>

---

### Ejercicio 7. Establece un valor inicial

Añade a `taquillas` la columna `disponible` para que una fila nueva comience disponible si se omite ese campo.

<details><summary>Mostrar solución</summary>

`ALTER TABLE taquillas ADD disponible BOOLEAN NOT NULL DEFAULT TRUE;`. Inserta `(1, 2.50)` indicando las columnas `id, tarifa` y consulta la fila.

</details>

---

### Ejercicio 8. Renombra una columna

La tarifa corresponde a un día. Cambia su nombre a `tarifa_dia` sin perder el dato existente.

<details><summary>Mostrar solución</summary>

En MySQL 8 usa `ALTER TABLE taquillas RENAME COLUMN tarifa TO tarifa_dia;`. `SELECT tarifa_dia FROM taquillas WHERE id=1;` conserva 2.50.

</details>

---

### Ejercicio 9. Permite un dato desconocido

Añade una fecha de próxima revisión que pueda quedar pendiente. Comprueba la fila creada antes de añadir la columna.

<details><summary>Mostrar solución</summary>

`ALTER TABLE taquillas ADD proxima_revision DATE NULL;`. Para el id 1, `proxima_revision IS NULL` da verdadero.

</details>

---

### Ejercicio 10. Inspecciona la definición real

Recupera en una sola salida los tipos, la clave primaria y los valores predeterminados que conserva MySQL.

<details><summary>Mostrar solución</summary>

`SHOW CREATE TABLE taquillas;` muestra la definición. Localiza `PRIMARY KEY` y el valor predeterminado de `disponible`.

</details>
