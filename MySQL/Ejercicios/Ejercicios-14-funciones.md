# **Ejercicios - Tema 14: Booleanos y Fechas en MySQL**

A continuación, encontrarás 10 ejercicios prácticos para trabajar con columnas y variables **booleanas** y de **fecha** en MySQL.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Actualizar un booleano según una condición de fecha**

En la tabla `subscriptions(user_id, expires_at DATE, is_active BOOLEAN)`, marca como inactivos (`is_active = FALSE`) los registros cuya fecha `expires_at` sea **anterior a hoy**.

<details><summary>Mostrar Solución</summary>

```sql
UPDATE subscriptions
SET is_active = FALSE
WHERE expires_at < CURDATE();
```

</details>

---

### **Ejercicio 2: Calcular días restantes para un evento**

En la tabla `events(id, name, event_date DATE)`, muestra `name` y los **días que faltan** para cada evento (pueden salir valores negativos si ya pasó).

<details><summary>Mostrar Solución</summary>

```sql
SELECT name,
       DATEDIFF(event_date, CURDATE()) AS days_to_event
FROM events;
```

</details>

---

### **Ejercicio 3: Filtrar por rango de fechas y ordenar**

Obtén los registros de `orders(id, created_at DATETIME, total_amount)` realizados **entre el 1 y el 15 de mayo de 2025** (inclusive) y ordénalos del más reciente al más antiguo.

<details><summary>Mostrar Solución</summary>

```sql
SELECT id, created_at, total_amount
FROM orders
WHERE created_at BETWEEN '2025-05-01 00:00:00' AND '2025-05-15 23:59:59'
ORDER BY created_at DESC;
```

</details>

---

### **Ejercicio 4: Formatear fecha y mostrar estado booleano**

Muestra de `customers(id, first_name, signup_date DATE, is_active BOOLEAN)` el `first_name`, la `signup_date` con formato `DD/MM/YYYY` y un campo calculado `status` con valor `'ACTIVE'` cuando `is_active = 1` y `'INACTIVE'` en caso contrario.

<details><summary>Mostrar Solución</summary>

```sql
SELECT first_name,
       DATE_FORMAT(signup_date, '%d/%m/%Y') AS signup_date_formatted,
       CASE WHEN is_active = 1 THEN 'ACTIVE' ELSE 'INACTIVE' END AS status
FROM customers;
```

</details>

---

### **Ejercicio 5: Procedimiento con variables booleanas y de fecha**

Crea un procedimiento `deactivate_old_posts(days_back INT)` que desactive (`is_published = 0`) en `posts(id, published_at DATETIME, is_published TINYINT(1))` las entradas **publicadas hace más de** `days_back` días.

<details><summary>Mostrar Solución</summary>

```sql
DELIMITER $$
CREATE PROCEDURE deactivate_old_posts(IN days_back INT)
BEGIN
  DECLARE v_cutoff DATETIME;
  SET v_cutoff = DATE_SUB(NOW(), INTERVAL days_back DAY);

  UPDATE posts
  SET is_published = 0
  WHERE published_at < v_cutoff;
END $$
DELIMITER ;

CALL deactivate_old_posts(30);
```

</details>

---

### Ejercicio 6. Cruza un fin de mes

Calcula el día posterior al 28 de febrero de 2024 sin construir la fecha como texto.

<details><summary>Mostrar solución</summary>

`SELECT DATE_ADD('2024-02-28', INTERVAL 1 DAY);` devuelve el 29 de febrero del año bisiesto.

</details>

---

### Ejercicio 7. Compara dos instantes

Mide los minutos entre las 23:50 de un día y las 00:10 del siguiente.

<details><summary>Mostrar solución</summary>

`SELECT TIMESTAMPDIFF(MINUTE,'2026-06-01 23:50:00','2026-06-02 00:10:00');` devuelve 20.

</details>

---

### Ejercicio 8. Distingue falso y desconocido

Compara `FALSE` con `NULL` usando `IS FALSE` y `IS NULL`.

<details><summary>Mostrar solución</summary>

`SELECT FALSE IS FALSE, NULL IS FALSE, NULL IS NULL;` devuelve 1, 0 y 1.

</details>

---

### Ejercicio 9. Filtra un día completo

Una columna `inicio` es `DATETIME`. Recupera todas las citas del 4 de junio de 2026, incluidas las de la tarde.

<details><summary>Mostrar solución</summary>

Usa `WHERE inicio >= '2026-06-04' AND inicio < '2026-06-05'`. El límite superior excluye la medianoche del día siguiente.

</details>

---

### Ejercicio 10. Calcula el último día de un mes

A partir del 12 de abril de 2026 obtén la fecha límite del mes.

<details><summary>Mostrar solución</summary>

`SELECT LAST_DAY('2026-04-12');` devuelve `2026-04-30`.

</details>
