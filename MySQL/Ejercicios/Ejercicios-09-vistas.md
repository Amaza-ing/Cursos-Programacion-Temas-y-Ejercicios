# **Ejercicios - Tema 9: Crear y Gestionar Vistas (VIEW)**

A continuación, encontrarás 10 ejercicios prácticos para trabajar con vistas en MySQL. Estos ejercicios te ayudarán a simplificar consultas complejas y reutilizarlas de forma eficiente.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Crear una vista con datos filtrados**

Crea una vista llamada `clientes_suscritos` que muestre únicamente los clientes que están suscritos al boletín (`newsletter_subscribed = TRUE`), incluyendo sus nombres y fechas de registro.

<details><summary>Mostrar Solución</summary>

```sql
CREATE VIEW clientes_suscritos AS
SELECT first_name, last_name, signup_date
FROM customers
WHERE newsletter_subscribed = TRUE;
```

</details>

---

### **Ejercicio 2: Crear una vista con datos combinados**

Crea una vista llamada `resumen_pedidos` que muestre para cada pedido el ID del pedido, el nombre del cliente y la fecha del pedido.

<details><summary>Mostrar Solución</summary>

```sql
CREATE VIEW resumen_pedidos AS
SELECT o.id AS order_id, c.first_name, c.last_name, o.created_at
FROM orders o
JOIN customers c ON o.customer_id = c.id;
```

</details>

---

### **Ejercicio 3: Consultar una vista con condiciones adicionales**

Utiliza la vista `resumen_pedidos` para obtener los pedidos realizados a partir del 1 de abril de 2025.

<details><summary>Mostrar Solución</summary>

```sql
SELECT * FROM resumen_pedidos
WHERE created_at >= '2025-04-01';
```

</details>

---

### **Ejercicio 4: Modificar una vista existente**

Actualiza la vista `clientes_suscritos` para que además muestre la ciudad del cliente (campo `city`).

<details><summary>Mostrar Solución</summary>

```sql
CREATE OR REPLACE VIEW clientes_suscritos AS
SELECT first_name, last_name, city, signup_date
FROM customers
WHERE newsletter_subscribed = TRUE;
```

</details>

---

### **Ejercicio 5: Eliminar una vista**

Elimina la vista `resumen_pedidos` de la base de datos.

<details><summary>Mostrar Solución</summary>

```sql
DROP VIEW resumen_pedidos;
```

</details>

---

Usa una base de práctica. Crea `CREATE TABLE ejemplares_demo (id INT PRIMARY KEY, sala VARCHAR(20), libre BOOLEAN);` y carga `INSERT INTO ejemplares_demo VALUES (1,'Norte',1),(2,'Sur',0),(3,'Norte',1);`.

### Ejercicio 6. Nombra las columnas expuestas

Prepara una vista que exponga el id como `codigo` y solo la sala de los ejemplares libres.

<details><summary>Mostrar solución</summary>

`CREATE VIEW libres_demo AS SELECT id AS codigo,sala FROM ejemplares_demo WHERE libre=1;`. `SELECT codigo FROM libres_demo ORDER BY codigo;` devuelve 1 y 3.

</details>

---

### Ejercicio 7. Sigue los datos de la tabla

Marca el ejemplar 3 como ocupado y comprueba la vista anterior sin volver a crearla.

<details><summary>Mostrar solución</summary>

`UPDATE ejemplares_demo SET libre=0 WHERE id=3;`. La consulta de `libres_demo` ahora devuelve solo el código 1.

</details>

---

### Ejercicio 8. Revisa la definición guardada

Recupera el SQL que define `libres_demo` e identifica la condición que elimina los ocupados.

<details><summary>Mostrar solución</summary>

`SHOW CREATE VIEW libres_demo;` muestra la consulta registrada, incluida la comparación de `libre` con 1.

</details>

---

### Ejercicio 9. Cuenta por sala desde una vista

Resume la cantidad total de ejemplares por sala y ordena usando la consulta que consume la vista.

<details><summary>Mostrar solución</summary>

`CREATE VIEW totales_demo AS SELECT sala,COUNT(*) AS total FROM ejemplares_demo GROUP BY sala;`. `SELECT * FROM totales_demo ORDER BY sala;` devuelve Norte con 2 y Sur con 1.

</details>

---

### Ejercicio 10. Protege el filtro al escribir

Crea una vista actualizable sobre los libres que impida escribir a través de ella una fila ya ocupada.

<details><summary>Mostrar solución</summary>

`CREATE VIEW altas_libres AS SELECT id,sala,libre FROM ejemplares_demo WHERE libre=1 WITH CHECK OPTION;`. Insertar `(9,'Sur',0)` a través de esa vista se rechaza.

</details>
