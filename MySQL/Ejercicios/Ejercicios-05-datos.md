# **Ejercicios - Tema 5: Insertar, Actualizar y Eliminar Datos en MySQL**

A continuación, encontrarás 10 ejercicios prácticos para practicar la inserción, actualización y eliminación de datos con SQL.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Insertar un nuevo cliente**

Añade un cliente con los siguientes datos en la tabla `customers`:

- Nombre: Marcos
- Apellido: Díaz
- Fecha de registro: 2025-04-15
- Suscripción al boletín: TRUE

<details><summary>Mostrar Solución</summary>

```sql
INSERT INTO customers (first_name, last_name, signup_date, newsletter_subscribed)
VALUES ('Marcos', 'Díaz', '2025-04-15', TRUE);
```

</details>

---

### **Ejercicio 2: Insertar múltiples clientes**

Agrega los siguientes dos clientes:

1. Julia Romero, 2025-04-16, FALSE
2. Sergio López, 2025-04-17, TRUE

<details><summary>Mostrar Solución</summary>

```sql
INSERT INTO customers (first_name, last_name, signup_date, newsletter_subscribed)
VALUES
('Julia', 'Romero', '2025-04-16', FALSE),
('Sergio', 'López', '2025-04-17', TRUE);
```

</details>

---

### **Ejercicio 3: Insertar un pedido vinculado**

Crea un pedido en la tabla `orders` para el `customer_id = 1` con:

- `order_id`: 101
- `total_amount`: 89.99
- `created_at`: 2025-04-15 09:45:00

<details><summary>Mostrar Solución</summary>

```sql
INSERT INTO orders (order_id, customer_id, total_amount, created_at)
VALUES (101, 1, 89.99, '2025-04-15 09:45:00');
```

</details>

---

### **Ejercicio 4: Actualizar un registro existente**

Cambia el estado de suscripción al boletín del cliente con `customer_id = 3` a `TRUE`.

<details><summary>Mostrar Solución</summary>

```sql
UPDATE customers
SET newsletter_subscribed = TRUE
WHERE customer_id = 3;
```

</details>

---

### **Ejercicio 5: Actualizar múltiples campos**

Actualiza el nombre y apellido del cliente con `customer_id = 2` a:

- `first_name`: Carla
- `last_name`: Navarro

<details><summary>Mostrar Solución</summary>

```sql
UPDATE customers
SET first_name = 'Carla', last_name = 'Navarro'
WHERE customer_id = 2;
```

</details>

---

### **Ejercicio 6: Eliminar un pedido**

Elimina el pedido con `order_id = 101`.

<details><summary>Mostrar Solución</summary>

```sql
DELETE FROM orders
WHERE order_id = 101;
```

</details>

---

### **Ejercicio 7: Borrar todos los registros de prueba**

Elimina todos los registros de la tabla `feedback` si existe.

<details><summary>Mostrar Solución</summary>

```sql
DELETE FROM feedback;
```

</details>

---

Prepara en una base de práctica `CREATE TEMPORARY TABLE cajas (id INT PRIMARY KEY, unidades INT NOT NULL);` y dos filas con `INSERT INTO cajas VALUES (1,8),(2,0);`. Trabaja en la misma conexión.

### Ejercicio 8. Incrementa sin sustituir el saldo

Añade tres unidades a la caja 1 conservando el saldo anterior.

<details><summary>Mostrar solución</summary>

`UPDATE cajas SET unidades=unidades+3 WHERE id=1;`. `SELECT unidades FROM cajas WHERE id=1;` devuelve 11.

</details>

---

### Ejercicio 9. Retira solo las cajas vacías

Comprueba qué fila se eliminará y retírala sin tocar la caja con unidades.

<details><summary>Mostrar solución</summary>

`SELECT id FROM cajas WHERE unidades=0;` identifica el id 2. Usa la misma condición en `DELETE FROM cajas WHERE unidades=0;`.

</details>

---

### Ejercicio 10. Copia un saldo a otra fila

Crea la caja 3 con las unidades que tenga la caja 1, sin copiar el valor a mano.

<details><summary>Mostrar solución</summary>

`INSERT INTO cajas (id,unidades) SELECT 3,unidades FROM cajas WHERE id=1;` deja saldos iguales en las cajas 1 y 3.

</details>
