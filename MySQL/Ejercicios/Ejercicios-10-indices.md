# **Ejercicios - Tema 10: Índices en MySQL**

A continuación, encontrarás 10 ejercicios prácticos para crear, gestionar y eliminar índices en MySQL.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Crear un índice simple en una columna de búsqueda frecuente**

Crea un índice llamado `idx_city` en la columna `city` de la tabla `customers`.

<details><summary>Mostrar Solución</summary>

```sql
CREATE INDEX idx_city ON customers(city);
```

</details>

---

### **Ejercicio 2: Crear un índice único para asegurar datos sin duplicados**

En la tabla `suppliers`, crea un índice único en la columna `tax_id` para que no se repita.

<details><summary>Mostrar Solución</summary>

```sql
CREATE UNIQUE INDEX idx_tax_id ON suppliers(tax_id);
```

</details>

---

### **Ejercicio 3: Crear un índice compuesto**

En la tabla `orders`, crea un índice llamado `idx_customer_date` que incluya las columnas `customer_id` y `created_at`.

<details><summary>Mostrar Solución</summary>

```sql
CREATE INDEX idx_customer_date ON orders(customer_id, created_at);
```

</details>

---

### **Ejercicio 4: Ver los índices existentes en una tabla**

Consulta todos los índices creados en la tabla `products`.

<details><summary>Mostrar Solución</summary>

```sql
SHOW INDEX FROM products;
```

</details>

---

### **Ejercicio 5: Eliminar un índice existente**

Elimina el índice `idx_city` de la tabla `customers`.

<details><summary>Mostrar Solución</summary>

```sql
DROP INDEX idx_city ON customers;
```

</details>

---

Crea `CREATE TABLE lecturas_demo (id INT PRIMARY KEY, sala INT, dia DATE, valor INT);` en una base de práctica. Los ejercicios usan la misma tabla.

### Ejercicio 6. Ordena un índice compuesto

Las consultas habituales buscan una sala y un intervalo de fechas. Crea un índice adecuado.

<details><summary>Mostrar solución</summary>

`CREATE INDEX ix_sala_dia ON lecturas_demo(sala,dia);` coloca primero la igualdad sobre sala y después el rango por fecha.

</details>

---

### Ejercicio 7. Lee las posiciones

Averigua qué columna aparece en primera posición dentro del índice anterior.

<details><summary>Mostrar solución</summary>

`SHOW INDEX FROM lecturas_demo;`. Para `ix_sala_dia`, `Seq_in_index` vale 1 en `sala` y 2 en `dia`.

</details>

---

### Ejercicio 8. Explica un plan

Inspecciona cómo resolvería MySQL una consulta de la sala 2 desde el 1 de junio de 2026.

<details><summary>Mostrar solución</summary>

`EXPLAIN SELECT valor FROM lecturas_demo WHERE sala=2 AND dia>='2026-06-01';`. Compara `possible_keys` con `key`. Con pocos datos puede elegir recorrer la tabla.

</details>

---

### Ejercicio 9. Reconoce el prefijo izquierdo

Decide para qué filtro ofrece una búsqueda directa más natural el índice `(sala,dia)`, `sala=2` o solo `dia='2026-06-01'`.

<details><summary>Mostrar solución</summary>

La primera condición aprovecha la columna inicial. Compara los planes con `EXPLAIN` antes de añadir un índice separado para la fecha.

</details>

---

### Ejercicio 10. Distingue índice y restricción

¿Permite el índice anterior dos lecturas de la misma sala en el mismo día? Compruébalo con ids distintos.

<details><summary>Mostrar solución</summary>

`INSERT INTO lecturas_demo VALUES (1,2,'2026-06-01',6),(2,2,'2026-06-01',9);` funciona. `ix_sala_dia` es un índice ordinario.

</details>
