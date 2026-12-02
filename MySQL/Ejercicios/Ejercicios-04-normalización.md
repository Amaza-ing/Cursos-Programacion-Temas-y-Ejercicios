# **Ejercicios - Tema 4: Normalización de Tablas en MySQL**

A continuación, encontrarás 10 ejercicios prácticos sobre normalización de bases de datos. Intenta resolverlos antes de consultar la solución.

---

### **Ejercicio 1: Detectar violaciones de 1NF**

Analiza la siguiente tabla y explica por qué no está en Primera Forma Normal (1NF). Luego, propón una versión normalizada.

| id  | nombre | correos                 |
| --- | ------ | ----------------------- |
| 1   | Elena  | elena@mail.com; e@x.com |

<details><summary>Mostrar Solución</summary>

La columna `correos` contiene múltiples valores en una sola celda, lo cual viola la 1NF.

**Solución (normalizada):**

| id  | nombre | correo         |
| --- | ------ | -------------- |
| 1   | Elena  | elena@mail.com |
| 1   | Elena  | e@x.com        |

</details>

---

### **Ejercicio 2: Separar datos según 2NF**

Observa la siguiente tabla:

| profesor_id | curso_id | profesor_nombre |
| ----------- | -------- | --------------- |
| 1           | 101      | Juan Ortega     |
| 1           | 102      | Juan Ortega     |

¿Viola la Segunda Forma Normal? Si es así, normaliza la estructura.

<details><summary>Mostrar Solución</summary>

Sí. `profesor_nombre` depende solo de `profesor_id`, no del conjunto `(profesor_id, curso_id)`.

**Solución:**

**Tabla `teachers`:**
| profesor_id | profesor_nombre |
|-------------|------------------|
| 1 | Juan Ortega |

**Tabla `teaching`:**
| profesor_id | curso_id |
|-------------|-----------|
| 1 | 101 |
| 1 | 102 |

</details>

---

### **Ejercicio 3: Eliminar dependencia transitiva (3NF)**

Analiza esta tabla:

| cliente_id | nombre_cliente | ciudad_id | ciudad    | país   |
| ---------- | -------------- | --------- | --------- | ------ |
| 1          | Ana Rivas      | 1         | Madrid    | España |
| 2          | Laura Vázquez  | 2         | Barcelona | España |

En este catálogo, cada `ciudad_id` identifica una localidad concreta.

¿Qué problema de 3NF puedes identificar? Propón la normalización.

<details><summary>Mostrar Solución</summary>

El nombre de la ciudad y el país dependen de `ciudad_id`. Un cliente determina su `ciudad_id`, que a su vez determina esos dos datos. Puedes separar la localidad aunque existan otras ciudades con el mismo nombre.

**Solución:**

**Tabla `cities`:**
| ciudad_id | ciudad | país |
|-----------|-----------|---------|
| 1 | Madrid | España |
| 2 | Barcelona | España |

**Tabla `customers`:**
| cliente_id | nombre_cliente | ciudad_id |
|------------|----------------|-----------|
| 1 | Ana Rivas | 1 |
| 2 | Laura Vázquez | 2 |

</details>

---

### **Ejercicio 4: Normalizar una tabla de pedidos**

Dada la siguiente tabla:

| pedido_id | cliente     | producto   | cantidad | precio_unitario |
| --------- | ----------- | ---------- | -------- | --------------- |
| 1         | Pedro Núñez | Bolígrafo  | 3        | 0.75            |
| 2         | Pedro Núñez | Carpeta A4 | 2        | 1.50            |

Diseña un modelo normalizado en al menos tres tablas.

<details><summary>Mostrar Solución</summary>

**Tabla `customers`:**
| id | nombre |
|----|--------------|
| 1 | Pedro Núñez |

**Tabla `products`:**
| id | nombre | precio_unitario |
|----|--------------|------------------|
| 1 | Bolígrafo | 0.75 |
| 2 | Carpeta A4 | 1.50 |

**Tabla `orders`:**
| id | customer_id |
|----|-------------|
| 1 | 1 |
| 2 | 1 |

**Tabla `order_details`:**
| order_id | product_id | cantidad |
|----------|------------|----------|
| 1 | 1 | 3 |
| 2 | 2 | 2 |

</details>

---

### Ejercicio 5. Detecta un grupo repetido

Una ficha tiene `telefono1`, `telefono2` y `telefono3`. Propón un diseño que permita añadir un cuarto teléfono sin otra columna.

<details><summary>Mostrar solución</summary>

Guarda la ficha en `contactos(id, nombre)` y una fila por teléfono en `telefonos(contacto_id, numero)`. El par puede ser clave si cada contacto solo registra una vez cada número.

</details>

---

### Ejercicio 6. Analiza una clave compuesta

En `asistencia(alumno, sesion, nombre_alumno, presente)` la clave es alumno y sesión. Identifica qué atributo depende solo de una parte.

<details><summary>Mostrar solución</summary>

`nombre_alumno` depende de `alumno`. Llévalo a una tabla de alumnos y conserva en asistencia el par y `presente`.

</details>

---

### Ejercicio 7. Evita una anomalía de actualización

Cada sesión guarda el nombre y la dirección de su sala. ¿Cuántas filas deberían cambiar al mudar una sala con veinte sesiones?

<details><summary>Mostrar solución</summary>

Con `salas(id, direccion)` y `sesiones(id, sala_id)` basta con una fila en salas. Veinte copias de la dirección podrían quedar desincronizadas.

</details>

---

### Ejercicio 8. Conserva una relación muchos a muchos

Un libro puede tener varios traductores y uno de ellos puede trabajar en varios libros. Diseña las claves de la tabla intermedia.

<details><summary>Mostrar solución</summary>

Crea `libro_traductor(libro_id, traductor_id)` con clave primaria compuesta y dos claves foráneas hacia las tablas de libros y traductores.

</details>

---

### Ejercicio 9. Distingue un dato histórico

Un artículo cuesta hoy 6 €, pero una compra lo facturó a 5 €. ¿Qué precio debe conservar la línea de esa compra?

<details><summary>Mostrar solución</summary>

Guarda en la línea el precio facturado. Describe un hecho de esa transacción y puede diferir del precio actual del catálogo.

</details>

---

### Ejercicio 10. Reconstruye la ficha

Con `talleres(id,nombre,sala_id)` y `salas(id,direccion)` recupera taller y dirección de su sala.

<details><summary>Mostrar solución</summary>

`SELECT t.nombre, s.direccion FROM talleres AS t JOIN salas AS s ON s.id=t.sala_id;` reúne los datos mediante la referencia.

</details>
