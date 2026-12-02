# Ejercicios · Workflows y estrategias de ramas en Git

El equipo publica un calendario web. En cada caso elige un flujo y explica cómo distinguirías una propuesta de la versión publicada.

## Ejercicio 1. Organiza un cambio pequeño

Dos personas añaden un enlace y pueden publicar tras revisarlo. Propón un recorrido corto.

<details><summary>Mostrar solución</summary>

Crear una rama desde `main`, añadir el enlace, revisar el cambio en una solicitud de incorporación, integrarlo y publicar la versión comprobada.

</details>

---

## Ejercicio 2. Pon límites a una rama

El mismo colaborador quiere corregir un enlace roto y rediseñar el calendario. ¿Cómo facilitarías la revisión?

<details><summary>Mostrar solución</summary>

Abre dos ramas desde una base estable. La reparación se puede revisar y publicar por separado mientras se decide el rediseño.

</details>

---

## Ejercicio 3. Define la integración

En desarrollo basado en tronco, una mejora ocupará cuatro días. ¿Cómo evitarías mantener una rama aislada durante todo ese tiempo?

<details><summary>Mostrar solución</summary>

Divide la mejora en partes comprobables. Integra la preparación por separado y mantén la función incompleta desactivada hasta que pueda usarse.

</details>

---

## Ejercicio 4. Dibuja una entrega programada

Un equipo sigue Git Flow y mantiene `develop` y `main`. ¿Desde dónde estabilizarías la versión de otoño?

<details><summary>Mostrar solución</summary>

Crea la rama de entrega desde `develop`. Tras probarla, integra en `main`, etiqueta la versión e incorpora las correcciones también a `develop`.

</details>

---

## Ejercicio 5. Atiende una urgencia

En esa organización, producción necesita hoy una corrección que no puede esperar al próximo calendario.

<details><summary>Mostrar solución</summary>

Abre una rama de corrección desde la versión publicada, prueba el arreglo, intégralo en `main` y llévalo también a la línea de desarrollo.

</details>

---

## Ejercicio 6. Distingue rama y entorno

Una rama se llama `produccion`. ¿Qué dato consultarías para saber qué versión está sirviendo realmente el sitio?

<details><summary>Mostrar solución</summary>

Consulta el identificador del commit o de la etiqueta registrado en el despliegue. El nombre de la rama por sí solo no acredita una publicación.

</details>

---

## Ejercicio 7. Revisa una propuesta

Redacta el contenido mínimo de una solicitud de incorporación que cambia la hora de cierre de una actividad.

<details><summary>Mostrar solución</summary>

Indica el horario anterior y el nuevo, la página afectada y cómo probarla. Adjunta el resultado de comprobar una hora antes y otra después del límite.

</details>

---

## Ejercicio 8. Coordina dos equipos

Diseño y contenidos editan el mismo encabezado. Decide en qué orden combinarías los cambios.

<details><summary>Mostrar solución</summary>

Acuerda el texto con ambos equipos, integra primero una propuesta, actualiza la otra sobre el resultado y comprueba el encabezado final antes de publicarla.

</details>

---

## Ejercicio 9. Relaciona fallo y recuperación

Una versión ya publicada falla al cambiar de mes. Describe cómo volver a dar servicio y dejar constancia.

<details><summary>Mostrar solución</summary>

Recupera el despliegue conocido que funciona, identifica el cambio causante y registra su reversión o corrección en el historial compartido. Prueba el cambio de mes.

</details>

---

## Ejercicio 10. Justifica un flujo para un equipo pequeño

Una sola persona mantiene una guía y publica cada mejora comprobada. Elige un flujo y una condición de publicación.

<details><summary>Mostrar solución</summary>

Una rama principal estable y ramas breves para cambios con revisión pendiente bastan. Una condición concreta es que los enlaces de la guía funcionen antes de publicar.

</details>

---

[Volver al tema](../Temas/Git-13-Workflows.md)
