# **Ejercicios - Tema 16: Uso de PARTITION BY en MySQL**

A continuación, encontrarás 10 ejercicios prácticos para trabajar con **PARTITION BY** y funciones de ventana en MySQL.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Contar registros por categoría**

En la tabla `products(id, category_id, name, price)`, muestra todos los productos junto con el **número total de productos** que hay en su misma categoría.

<details><summary>Mostrar Solución</summary>

```sql
SELECT id,
       category_id,
       name,
       COUNT(*) OVER (PARTITION BY category_id) AS total_categoria
FROM products;
```

</details>

---

### **Ejercicio 2: Calcular promedio por departamento**

En la tabla `employees(id, department_id, salary)`, muestra cada empleado, su salario y el **salario promedio** de su departamento.

<details><summary>Mostrar Solución</summary>

```sql
SELECT id,
       department_id,
       salary,
       AVG(salary) OVER (PARTITION BY department_id) AS salario_promedio
FROM employees;
```

</details>

---

### **Ejercicio 3: Ranking de ventas por vendedor**

En la tabla `sales(id, seller_id, amount)`, asigna un **número de ranking** a cada venta dentro de cada vendedor, de mayor a menor `amount`.

<details><summary>Mostrar Solución</summary>

```sql
SELECT seller_id,
       id AS sale_id,
       amount,
       RANK() OVER (PARTITION BY seller_id ORDER BY amount DESC) AS ranking
FROM sales;
```

</details>

---

### **Ejercicio 4: Acumulado de ingresos por mes**

En la tabla `invoices(id, customer_id, total_amount, invoice_date)`, calcula el **acumulado** de `total_amount` para cada cliente, ordenado por `invoice_date`.

<details><summary>Mostrar Solución</summary>

```sql
SELECT customer_id,
       id AS invoice_id,
       invoice_date,
       total_amount,
       SUM(total_amount) OVER (PARTITION BY customer_id ORDER BY invoice_date) AS acumulado_cliente
FROM invoices;
```

</details>

---

### **Ejercicio 5: Diferencia con la venta más alta del vendedor**

En la tabla `sales(id, seller_id, amount)`, muestra cada venta junto con la **diferencia** respecto a la venta más alta del mismo vendedor.

<details><summary>Mostrar Solución</summary>

```sql
SELECT seller_id,
       id AS sale_id,
       amount,
       MAX(amount) OVER (PARTITION BY seller_id) - amount AS diferencia_maxima
FROM sales;
```

</details>

---

Define la tabla `CREATE TEMPORARY TABLE marcas (id INT PRIMARY KEY, grupo CHAR(1), puntos INT);` e inserta `(1,'A',9),(2,'A',9),(3,'A',5),(4,'B',6)`. Estas consultas usan MySQL 8.

### Ejercicio 6. Numera sin perder filas

Numera las filas de cada grupo por id empezando por 1.

<details><summary>Mostrar solución</summary>

`SELECT id,ROW_NUMBER() OVER (PARTITION BY grupo ORDER BY id) AS pos FROM marcas ORDER BY id;` devuelve las posiciones 1, 2, 3 y 1.

</details>

---

### Ejercicio 7. Compara con la fila anterior

Muestra junto a cada marca los puntos de la fila anterior del mismo grupo según el id.

<details><summary>Mostrar solución</summary>

`SELECT id,LAG(puntos) OVER (PARTITION BY grupo ORDER BY id) AS anterior FROM marcas ORDER BY id;` devuelve NULL, 9, 9 y NULL.

</details>

---

### Ejercicio 8. Explica un empate

Compara `RANK` y `DENSE_RANK` para los puntos del grupo A en orden descendente.

<details><summary>Mostrar solución</summary>

`SELECT id,RANK() OVER (ORDER BY puntos DESC) r,DENSE_RANK() OVER (ORDER BY puntos DESC) d FROM marcas WHERE grupo='A' ORDER BY id;`. Para el id 3 aparecen 3 y 2.

</details>

---

### Ejercicio 9. Suma una fila cada vez

Obtén el acumulado por grupo en orden de id e indica el marco de filas explícitamente.

<details><summary>Mostrar solución</summary>

`SELECT id,SUM(puntos) OVER (PARTITION BY grupo ORDER BY id ROWS UNBOUNDED PRECEDING) AS acum FROM marcas ORDER BY id;` da 9, 18, 23 y 6.

</details>

---

### Ejercicio 10. Filtra después de numerar

Devuelve una sola fila por grupo, la de más puntos, eligiendo el menor id en caso de empate.

<details><summary>Mostrar solución</summary>

`WITH t AS (SELECT id,ROW_NUMBER() OVER (PARTITION BY grupo ORDER BY puntos DESC,id) AS pos FROM marcas) SELECT id FROM t WHERE pos=1 ORDER BY id;` devuelve 1 y 4.

</details>
