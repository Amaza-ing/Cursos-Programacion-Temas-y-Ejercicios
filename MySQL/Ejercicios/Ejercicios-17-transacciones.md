# **Ejercicios - Tema 17: Transacciones en MySQL**

A continuación, encontrarás 10 ejercicios prácticos para trabajar con **transacciones** en MySQL.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Transferencia entre cuentas con control de errores**

En una tabla InnoDB `accounts(id, balance)`, con `id` como clave primaria, transfiere 250 de la cuenta 3 a la cuenta 4. Revierte todos los cambios si falta una cuenta, si el saldo es insuficiente o si falla alguna actualización.

<details><summary>Mostrar Solución</summary>

```sql
DELIMITER //
CREATE PROCEDURE transferir_250()
BEGIN
  DECLARE EXIT HANDLER FOR SQLEXCEPTION
  BEGIN
    ROLLBACK;
    RESIGNAL;
  END;

  START TRANSACTION;
  UPDATE accounts SET balance = balance - 250 WHERE id = 3 AND balance >= 250;
  IF ROW_COUNT() <> 1 THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Origen inexistente o saldo insuficiente';
  END IF;
  UPDATE accounts SET balance = balance + 250 WHERE id = 4;
  IF ROW_COUNT() <> 1 THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Destino inexistente';
  END IF;
  COMMIT;
END//
DELIMITER ;

CALL transferir_250();
```

</details>

---

### **Ejercicio 2: Uso de SAVEPOINT para revertir parcialmente**

En la tabla `orders(id, status)`, actualiza primero el pedido `id = 10` a `status = 'SHIPPED'` y guarda un punto de control llamado `sp1`. Después actualiza el pedido `id = 11` a `status = 'SHIPPED'`, pero revierte solo esta última actualización usando `SAVEPOINT`.

<details><summary>Mostrar Solución</summary>

```sql
START TRANSACTION;
UPDATE orders SET status = 'SHIPPED' WHERE id = 10;
SAVEPOINT sp1;
UPDATE orders SET status = 'SHIPPED' WHERE id = 11;
ROLLBACK TO sp1;
COMMIT;
```

</details>

---

### **Ejercicio 3: Ajuste de inventario con validación**

En `inventory(product_id, quantity)`, resta 5 unidades del producto con `product_id = 7` solo si la cantidad disponible es mayor o igual a 5. Si no, revierte la transacción.

<details><summary>Mostrar Solución</summary>

```sql
START TRANSACTION;
UPDATE inventory
SET quantity = quantity - 5
WHERE product_id = 7 AND quantity >= 5;

SELECT ROW_COUNT() AS filas_actualizadas;
```

Ejecuta estas sentencias en la misma conexión. Si el resultado es `1`, ejecuta `COMMIT;`. Si es `0`, el producto no existe o quedan menos de cinco unidades. Ejecuta `ROLLBACK;` y comunica que no se ha podido reservar el lote.

</details>

---

### **Ejercicio 4: Cambio de nivel de aislamiento**

Configura el nivel de aislamiento a `READ COMMITTED` y luego inserta un nuevo cliente en `customers`. Asegúrate de confirmar la transacción.

<details><summary>Mostrar Solución</summary>

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
START TRANSACTION;
INSERT INTO customers(first_name, last_name, email)
VALUES ('Laura', 'Martínez', 'laura.martinez@example.com');
COMMIT;
```

</details>

---

### **Ejercicio 5: Múltiples operaciones con confirmación final**

En `products(id, price)` y `suppliers(id, city)`, actualiza el precio del producto `id = 5` a 19.99 y cambia la ciudad del proveedor `id = 2` a `'Barcelona'` en una misma transacción. Confirma solo si ambas operaciones se ejecutan correctamente.

<details><summary>Mostrar Solución</summary>

```sql
START TRANSACTION;
UPDATE products SET price = 19.99 WHERE id = 5;
UPDATE suppliers SET city = 'Barcelona' WHERE id = 2;
```

Ejecuta las sentencias una a una en la misma conexión. Verifica que ambos registros existen y tienen los valores pedidos antes de ejecutar `COMMIT;`. Si falta alguno o la sesión devuelve un error durante las actualizaciones, ejecuta `ROLLBACK;`.

</details>

---

Usa `CREATE TABLE cupos_demo (id INT PRIMARY KEY, libres INT) ENGINE=InnoDB;` y `INSERT INTO cupos_demo VALUES (1,5);` en una base de práctica. Empieza con la inserción confirmada.

### Ejercicio 6. Cancela un descuento

Resta una plaza y consulta el saldo dentro de la transacción. Después recupera el saldo inicial.

<details><summary>Mostrar solución</summary>

`START TRANSACTION; UPDATE cupos_demo SET libres=libres-1 WHERE id=1; SELECT libres FROM cupos_demo; ROLLBACK;`. Dentro verás 4 y al repetir el SELECT verás 5.

</details>

---

### Ejercicio 7. Compara dos conexiones

Con aislamiento READ COMMITTED, deja un cambio de 5 a 3 pendiente en A. ¿Qué lee B antes y después de confirmar A?

<details><summary>Mostrar solución</summary>

A ejecuta `START TRANSACTION; UPDATE cupos_demo SET libres=3 WHERE id=1;`. En B, con autocommit, un SELECT lee 5. Tras `COMMIT` en A, una nueva consulta en B lee 3.

</details>

---

### Ejercicio 8. Verifica la actualización condicional

Partiendo de 3 plazas, intenta reservar 4 mediante un único UPDATE condicionado y consulta las filas afectadas.

<details><summary>Mostrar solución</summary>

`UPDATE cupos_demo SET libres=libres-4 WHERE id=1 AND libres>=4; SELECT ROW_COUNT();` devuelve 0 y el saldo queda en 3.

</details>

---

### Ejercicio 9. Libera un punto de guardado

Dentro de una transacción crea y libera un punto llamado `revision`. ¿Sigue disponible para un retroceso parcial?

<details><summary>Mostrar solución</summary>

`START TRANSACTION; SAVEPOINT revision; RELEASE SAVEPOINT revision;`. Un posterior `ROLLBACK TO SAVEPOINT revision` falla porque ya se liberó. Termina con `ROLLBACK`.

</details>

---

### Ejercicio 10. Separa definición y transacción

Quieres ensayar una baja reversible. Explica por qué prepararías la tabla antes de iniciar la transacción de datos.

<details><summary>Mostrar solución</summary>

Un `CREATE TABLE` ordinario produce una confirmación implícita. Prepara la estructura y después usa `START TRANSACTION`, `DELETE` y `ROLLBACK` sobre filas de InnoDB.

</details>
