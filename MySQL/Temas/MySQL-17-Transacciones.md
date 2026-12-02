# **Tema 17: Transacciones en MySQL**

En este tema aprenderemos a:

- Comprender qué es una transacción y su utilidad.
- Usar transacciones para garantizar la integridad de los datos.
- Controlar el inicio, confirmación y cancelación de transacciones.
- Conocer las propiedades ACID.

---

## **1. ¿Qué es una transacción?**

Una **transacción** es un conjunto de operaciones SQL que se ejecutan como una unidad indivisible. Esto significa que **o se ejecutan todas correctamente o no se ejecuta ninguna**.

---

## **2. Propiedades ACID**

Las transacciones se rigen por cuatro propiedades conocidas como **ACID**:

- **Atomicidad**: Todas las operaciones se completan o ninguna se aplica.
- **Consistencia**: La base de datos pasa de un estado válido a otro.
- **Aislamiento** controla qué cambios de otras transacciones puede observar cada sesión. El resultado depende del nivel configurado.
- **Durabilidad**: Los cambios confirmados persisten incluso ante fallos.

---

## **3. Sintaxis básica de transacciones**

```sql
START TRANSACTION;
-- operaciones SQL
COMMIT; -- confirma los cambios
```

Mientras la transacción siga abierta puedes elegir `ROLLBACK` en lugar de `COMMIT`. Una vez confirmado el trabajo, un `ROLLBACK` posterior ya no lo deshace.

```sql
ROLLBACK; -- revierte la transacción
```

---

## **4. Ejemplo básico**

Prepara dos cuentas ficticias en la misma conexión. La tabla temporal usa InnoDB. Partirás de saldos de 300 y 40 para poder comprobar ambos movimientos.

```sql
CREATE TEMPORARY TABLE cuentas_practica (
  id INT PRIMARY KEY,
  saldo DECIMAL(10,2) NOT NULL
) ENGINE=InnoDB;
INSERT INTO cuentas_practica VALUES (1,300.00),(2,40.00);
```

Inicia la transferencia y comprueba enseguida cuántas filas cambió cada orden. Si alguna falla o devuelve cero filas, ejecuta `ROLLBACK` y da por terminado ese intento. Ejecuta las órdenes una a una.

```sql
START TRANSACTION;
UPDATE cuentas_practica SET saldo = saldo - 100 WHERE id = 1 AND saldo >= 100;
SELECT ROW_COUNT() AS cuentas_cargadas;
UPDATE cuentas_practica SET saldo = saldo + 100 WHERE id = 2;
SELECT ROW_COUNT() AS cuentas_abonadas;
```

Si ambos recuentos valen uno, `COMMIT` confirma el traspaso. Los saldos pasan a 200 y 140 y conservan la suma inicial de 340. Con `ROLLBACK` antes de confirmar recuperarías 300 y 40.

---

## **5. Uso de SAVEPOINT**

Un **savepoint** es un punto de guardado intermedio dentro de una transacción:

```sql
START TRANSACTION;
SAVEPOINT antes_del_traspaso;
UPDATE cuentas_practica SET saldo = saldo - 50 WHERE id = 1;
UPDATE cuentas_practica SET saldo = saldo + 50 WHERE id = 2;
ROLLBACK TO SAVEPOINT antes_del_traspaso; -- deshace ambos movimientos
COMMIT;
```

---

## **6. Aislamiento de transacciones**

MySQL permite ajustar el nivel de aislamiento para controlar cómo interactúan las transacciones concurrentes:

- `READ UNCOMMITTED`
- `READ COMMITTED`
- `REPEATABLE READ` (por defecto)
- `SERIALIZABLE`

Ejemplo para cambiarlo:

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

---

[![Transacciones](https://img.youtube.com/vi/3wDnXYfvI8o/0.jpg)](https://www.youtube.com/watch?v=3wDnXYfvI8o&list=PLzA2VyZwsq__lL586xdEFPJtV-gmYhP4N)

---

## **7. Buenas prácticas**

- Iniciar la transacción lo más cerca posible de las operaciones críticas.
- Confirmar (`COMMIT`) o revertir (`ROLLBACK`) lo antes posible.
- Evitar mantener transacciones abiertas demasiado tiempo para no bloquear recursos.

---

## **8. Conclusión**

- Las transacciones permiten garantizar que un conjunto de operaciones se ejecute de forma segura y consistente.
- Las propiedades ACID aseguran la fiabilidad en la manipulación de datos.
- Herramientas como `SAVEPOINT` y niveles de aislamiento ofrecen mayor control sobre su ejecución.

---

En el siguiente tema aprenderemos a **usar el IF en consultas y en procedimientos almacenados**.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-17-transacciones.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/MySQL/Temas/MySQL-17-Transacciones)
