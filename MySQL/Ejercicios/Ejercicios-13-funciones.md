# **Ejercicios - Tema 13: Funciones en MySQL**

A continuación, encontrarás 10 ejercicios prácticos para crear y usar **funciones** en MySQL, aplicando también la comparación con procedimientos almacenados.

Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Función para calcular el doble de un número**

Crea una función `doble_valor` que reciba un número y devuelva su valor multiplicado por 2.

<details><summary>Mostrar Solución</summary>

```sql
DELIMITER $$
CREATE FUNCTION doble_valor(p_num DECIMAL(10,2))
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
  RETURN p_num * 2;
END $$
DELIMITER ;

SELECT doble_valor(15.50) AS resultado;
```

</details>

---

### **Ejercicio 2: Función para calcular el descuento**

Crea una función `precio_con_descuento` que reciba el precio y un porcentaje de descuento, y devuelva el precio final.

<details><summary>Mostrar Solución</summary>

```sql
DELIMITER $$
CREATE FUNCTION precio_con_descuento(p_precio DECIMAL(10,2), p_descuento DECIMAL(5,2))
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
  RETURN p_precio - (p_precio * p_descuento / 100);
END $$
DELIMITER ;

SELECT precio_con_descuento(200, 15) AS precio_final;
```

</details>

---

### **Ejercicio 3: Función con validación de texto**

Crea una función `formatear_nombre` que reciba un nombre y lo devuelva en mayúsculas con espacios eliminados al inicio y al final.

<details><summary>Mostrar Solución</summary>

```sql
DELIMITER $$
CREATE FUNCTION formatear_nombre(p_nombre VARCHAR(100))
RETURNS VARCHAR(100)
DETERMINISTIC
BEGIN
  RETURN UPPER(TRIM(p_nombre));
END $$
DELIMITER ;

SELECT formatear_nombre('  maria lopez  ') AS nombre_formateado;
```

</details>

---

### **Ejercicio 4: Función para clasificar clientes por gasto**

Crea una función `clasificar_cliente` que reciba el total gastado y devuelva 'ALTO', 'MEDIO' o 'BAJO' según:

- `>= 1000` → ALTO
- `>= 500 y < 1000` → MEDIO
- `< 500` → BAJO

<details><summary>Mostrar Solución</summary>

```sql
DELIMITER $$
CREATE FUNCTION clasificar_cliente(p_total DECIMAL(12,2))
RETURNS VARCHAR(10)
DETERMINISTIC
BEGIN
  IF p_total >= 1000 THEN
    RETURN 'ALTO';
  ELSEIF p_total >= 500 THEN
    RETURN 'MEDIO';
  ELSE
    RETURN 'BAJO';
  END IF;
END $$
DELIMITER ;

SELECT clasificar_cliente(750) AS categoria;
```

</details>

---

### **Ejercicio 5: Función en combinación con una consulta**

Crea una función `edad_en_meses` que reciba una edad en años y devuelva la edad en meses. Úsala para mostrar el nombre y la edad en meses de los clientes.

<details><summary>Mostrar Solución</summary>

```sql
DELIMITER $$
CREATE FUNCTION edad_en_meses(p_edad INT)
RETURNS INT
DETERMINISTIC
BEGIN
  RETURN p_edad * 12;
END $$
DELIMITER ;

SELECT first_name, edad_en_meses(age) AS meses
FROM customers;
```

</details>

---

### Ejercicio 6. Convierte minutos restantes

Define una función que devuelva los minutos que sobran después de contar horas completas. Pruébala con 75.

<details><summary>Mostrar solución</summary>

`CREATE FUNCTION resto_hora(m INT) RETURNS INT DETERMINISTIC RETURN MOD(m,60);`. `SELECT resto_hora(75);` devuelve 15.

</details>

---

### Ejercicio 7. Devuelve una etiqueta de sala

Una función recibe un número y devuelve una cadena como «Sala 7».

<details><summary>Mostrar solución</summary>

`CREATE FUNCTION etiqueta_sala(n INT) RETURNS VARCHAR(30) DETERMINISTIC RETURN CONCAT('Sala ',n);`. Prueba `SELECT etiqueta_sala(7);`.

</details>

---

### Ejercicio 8. Examina una entrada nula

Predice el resultado de `etiqueta_sala(NULL)` con la definición del ejercicio anterior.

<details><summary>Mostrar solución</summary>

`CONCAT` devuelve `NULL` si recibe un argumento nulo. `SELECT etiqueta_sala(NULL) IS NULL;` devuelve 1.

</details>

---

### Ejercicio 9. Calcula una media exacta

Crea una función para la media de dos enteros, con dos decimales de salida. Comprueba 2 y 3.

<details><summary>Mostrar solución</summary>

`CREATE FUNCTION media_dos(a INT,b INT) RETURNS DECIMAL(12,2) DETERMINISTIC RETURN (a+b)/2;`. `SELECT media_dos(2,3);` devuelve 2.50.

</details>

---

### Ejercicio 10. Revisa el contrato de retorno

Recupera la definición de `media_dos` y verifica qué tipo ofrece a las consultas que la utilizan.

<details><summary>Mostrar solución</summary>

Usa `SHOW CREATE FUNCTION media_dos;` y localiza `RETURNS decimal(12,2)`.

</details>
