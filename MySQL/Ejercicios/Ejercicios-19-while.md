# **Ejercicios - Tema 19: Uso de WHILE en MySQL**

A continuación, encontrarás 10 ejercicios prácticos para trabajar con **bucles WHILE** en MySQL.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Insertar múltiplos de 3**

Crea un procedimiento `insertar_multiplos_tres` que inserte en la tabla `numbers(value)` los números múltiplos de 3 desde 3 hasta 30.

<details><summary>Mostrar Solución</summary>

```sql
DELIMITER $$
CREATE PROCEDURE insertar_multiplos_tres()
BEGIN
  DECLARE v_num INT DEFAULT 3;

  WHILE v_num <= 30 DO
    INSERT INTO numbers(value) VALUES (v_num);
    SET v_num = v_num + 3;
  END WHILE;
END $$
DELIMITER ;
```

</details>

---

### **Ejercicio 2: Rellenar tabla de fechas**

Crea un procedimiento `rellenar_fechas` que inserte en la tabla `dates_list(fecha)` las fechas desde `'2025-01-01'` hasta `'2025-01-10'`.

<details><summary>Mostrar Solución</summary>

```sql
DELIMITER $$
CREATE PROCEDURE rellenar_fechas()
BEGIN
  DECLARE v_fecha DATE DEFAULT '2025-01-01';

  WHILE v_fecha <= '2025-01-10' DO
    INSERT INTO dates_list(fecha) VALUES (v_fecha);
    SET v_fecha = DATE_ADD(v_fecha, INTERVAL 1 DAY);
  END WHILE;
END $$
DELIMITER ;
```

</details>

---

### **Ejercicio 3: Reducir inventario paso a paso**

Crea un procedimiento `vender_producto` que reciba `p_id INT` y `p_cantidad INT`. Reste 1 del inventario de `products_stock(product_id, quantity)` hasta vender `p_cantidad` unidades.

<details><summary>Mostrar Solución</summary>

```sql
DELIMITER $$
CREATE PROCEDURE vender_producto(IN p_id INT, IN p_cantidad INT)
BEGIN
  DECLARE v_contador INT DEFAULT 0;

  WHILE v_contador < p_cantidad DO
    UPDATE products_stock
    SET quantity = quantity - 1
    WHERE product_id = p_id AND quantity > 0;
    SET v_contador = v_contador + 1;
  END WHILE;
END $$
DELIMITER ;
```

</details>

---

### **Ejercicio 4: Insertar potencias de 2**

Crea un procedimiento `insertar_potencias_dos` que inserte en `numbers(value)` las potencias de 2 desde 1 hasta 1024.

<details><summary>Mostrar Solución</summary>

```sql
DELIMITER $$
CREATE PROCEDURE insertar_potencias_dos()
BEGIN
  DECLARE v_valor INT DEFAULT 1;

  WHILE v_valor <= 1024 DO
    INSERT INTO numbers(value) VALUES (v_valor);
    SET v_valor = v_valor * 2;
  END WHILE;
END $$
DELIMITER ;
```

</details>

---

### **Ejercicio 5: Aumentar sueldos hasta un tope**

Crea un procedimiento `incrementar_sueldos` que incremente en 50 el sueldo (`salary`) de todos los empleados en `employees` cuyo salario sea menor de 1000, repitiendo el aumento hasta que todos tengan al menos 1000.

<details><summary>Mostrar Solución</summary>

```sql
DELIMITER $$
CREATE PROCEDURE incrementar_sueldos()
BEGIN
  DECLARE v_min_salary DECIMAL(10,2);

  SELECT MIN(salary) INTO v_min_salary FROM employees;

  WHILE v_min_salary < 1000 DO
    UPDATE employees
    SET salary = salary + 50
    WHERE salary < 1000;

    SELECT MIN(salary) INTO v_min_salary FROM employees;
  END WHILE;
END $$
DELIMITER ;
```

</details>

---

### **Ejercicio 6: Contador regresivo**

Crea un procedimiento `contador_regresivo` que empiece en `p_inicio INT` y vaya insertando valores decrecientes en la tabla `numbers(value)` hasta llegar a 1.

<details><summary>Mostrar Solución</summary>

```sql
DELIMITER $$
CREATE PROCEDURE contador_regresivo(IN p_inicio INT)
BEGIN
  DECLARE v_num INT;
  SET v_num = p_inicio;

  WHILE v_num >= 1 DO
    INSERT INTO numbers(value) VALUES (v_num);
    SET v_num = v_num - 1;
  END WHILE;
END $$
DELIMITER ;
```

</details>

---

Para probar cuerpos de procedimientos en el cliente `mysql`, usa `DELIMITER //`, crea la rutina con `BEGIN … END//` y recupera `DELIMITER ;` antes de llamarla.

### Ejercicio 7. Reconoce cero iteraciones

Diseña `vueltas(n)` para contar de cero a `n` sin entrar en el bucle cuando `n` sea cero.

<details><summary>Mostrar solución</summary>

`CREATE PROCEDURE vueltas(IN n INT) BEGIN DECLARE i INT DEFAULT 0; WHILE i<n DO SET i=i+1; END WHILE; SELECT i; END`. Pruébalo con 0 y 3.

</details>

---

### Ejercicio 8. Divide hasta una unidad

Comienza con 16 y divide por dos mientras el valor supere 1. Cuenta las divisiones en una rutina.

<details><summary>Mostrar solución</summary>

Declara `v INT DEFAULT 16` y `pasos INT DEFAULT 0`. El cuerpo es `WHILE v>1 DO SET v=v DIV 2; SET pasos=pasos+1; END WHILE; SELECT pasos;`. El resultado es 4.

</details>

---

### Ejercicio 9. Suma solo los pares

Usa `WHILE` para sumar los enteros pares del 2 al 8 dentro de una rutina.

<details><summary>Mostrar solución</summary>

Declara `i INT DEFAULT 2` y `total INT DEFAULT 0`. Ejecuta `WHILE i<=8 DO SET total=total+i; SET i=i+2; END WHILE; SELECT total;`. Debe devolver 20.

</details>

---

### Ejercicio 10. Corrige un bucle que no avanza

En `WHILE i<4 DO SET total=total+1; END WHILE` el contador `i` empieza en 0. Corrígelo antes de ejecutarlo.

<details><summary>Mostrar solución</summary>

Añade `SET i=i+1;` dentro del cuerpo. Con `total` inicialmente en 0, el bucle termina con `i=4` y `total=4`.

</details>
