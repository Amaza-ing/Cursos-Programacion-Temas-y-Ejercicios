# Ejercicios - Tema 01: Introducción a la IA generativa y Copilot

A continuación, encontrarás ejercicios prácticos sobre IA generativa, prompts, límites de Copilot y formas de utilizar la herramienta de manera eficaz.

## Ejercicio 1: Identificar tareas adecuadas para IA generativa

Lee las siguientes tareas e indica cuáles son adecuadas para pedir ayuda a Copilot o a una IA generativa y cuáles deberían hacerse con especial supervisión humana.

1. Resumir un documento largo para obtener sus ideas principales.
2. Decidir automáticamente si una persona debe ser contratada o no.
3. Generar una primera versión de un correo profesional.
4. Inventar datos de ventas para completar un informe real.
5. Proponer una estructura inicial para una presentación.
6. Sustituir completamente la revisión de seguridad de una aplicación.

<details>
<summary><strong>Mostrar solución</strong></summary>

1. **Adecuada**, siempre que se revise el resumen y se compruebe que no omite información importante.
2. **No adecuada como decisión automática**, porque implica una decisión sensible sobre una persona. La IA podría ayudar a ordenar información, pero la decisión debe ser humana.
3. **Adecuada**, porque puede ayudar a crear un borrador que después se revise.
4. **No adecuada**, porque inventar datos para un informe real sería incorrecto y poco ético.
5. **Adecuada**, porque puede servir como punto de partida.
6. **No adecuada como sustitución completa**, porque la revisión de seguridad requiere comprobaciones técnicas, pruebas y supervisión profesional.

</details>

## Ejercicio 2: Mejorar un prompt demasiado general

Observa este prompt:

```text
Hazme una explicación sobre Copilot.
```

Reescríbelo para que sea más útil en un contexto de formación para alumnos que están empezando.

<details>
<summary><strong>Mostrar solución</strong></summary>

Una versión mejorada podría ser:

```text
Explícame qué es Copilot para alumnos que están empezando en el uso de herramientas de IA.
Incluye una definición sencilla, tres casos de uso habituales, dos limitaciones importantes y un ejemplo práctico de cómo podría ayudar en una tarea diaria.
Usa un tono claro y evita tecnicismos innecesarios.
```

Este prompt es mejor porque incluye:

- Público destinatario.
- Nivel de dificultad.
- Estructura esperada.
- Tipo de lenguaje.
- Contenido concreto que debe aparecer.

</details>

## Ejercicio 3: Distinguir entre búsqueda y generación

Indica si en cada caso sería más apropiado usar una búsqueda tradicional, una IA generativa o ambas opciones.

1. Comprobar la fecha oficial de lanzamiento de una herramienta.
2. Pedir una explicación sencilla de qué es un modelo de lenguaje.
3. Crear una primera versión de una guía de uso interno.
4. Verificar si una función concreta está disponible actualmente en una aplicación.
5. Reformular un texto para hacerlo más claro.

<details>
<summary><strong>Mostrar solución</strong></summary>

1. **Búsqueda tradicional o fuente oficial**, porque se necesita un dato verificable y actualizado.
2. **IA generativa**, porque se busca una explicación adaptada al nivel del usuario.
3. **IA generativa**, aunque después conviene revisar y contrastar la información.
4. **Búsqueda tradicional o documentación oficial**, porque las funciones pueden cambiar con el tiempo.
5. **IA generativa**, porque es una tarea de transformación de texto.

En muchos casos se pueden combinar ambas opciones: buscar primero la información fiable y después usar IA generativa para resumirla, organizarla o adaptarla.

</details>

## Ejercicio 4: Detectar posibles riesgos en una respuesta de IA

Una persona pide a Copilot:

```text
Escribe una política de privacidad completa para mi empresa. La voy a publicar directamente en la web.
```

Explica qué problema tiene esta petición y cómo debería reformularse.

<details>
<summary><strong>Mostrar solución</strong></summary>

El problema principal es que se está pidiendo a la IA que genere un documento legal para publicarlo directamente, sin revisión profesional. Una política de privacidad depende de la legislación aplicable, del tipo de datos recogidos, de los servicios usados, de la ubicación de la empresa y de otros factores específicos.

Una versión más adecuada sería:

```text
Ayúdame a preparar un borrador inicial de política de privacidad para una web educativa.
Hazme primero una lista de apartados habituales que debería revisar con un profesional legal.
No inventes datos de la empresa y señala qué información tendría que completar manualmente.
```

Así la IA se usa como apoyo inicial, no como sustituto de una revisión legal.

</details>

## Ejercicio 5: Crear un flujo de trabajo con IA

Imagina que tienes que preparar una breve presentación sobre los usos de la IA generativa en una empresa. Ordena los siguientes pasos en un flujo lógico:

- Revisar manualmente el contenido generado.
- Pedir a Copilot una primera estructura.
- Comprobar los datos importantes en fuentes fiables.
- Preparar la versión final.
- Dar a Copilot el contexto y el público destinatario.
- Pedir mejoras de claridad y estilo.

<details>
<summary><strong>Mostrar solución</strong></summary>

Un orden lógico sería:

1. Dar a Copilot el contexto y el público destinatario.
2. Pedir a Copilot una primera estructura.
3. Revisar manualmente el contenido generado.
4. Comprobar los datos importantes en fuentes fiables.
5. Pedir mejoras de claridad y estilo.
6. Preparar la versión final.

La idea importante es que Copilot puede ayudar durante el proceso, pero no debe sustituir la revisión, la verificación ni la decisión final de la persona.

</details>

---

## Ejercicio 6. Extrae un dato comprobable

Da al asistente esta nota ficticia: «La sala abre el lunes a las 9 y el martes a las 11». Pide el horario del martes y comprueba la respuesta.

<details><summary>Mostrar solución</summary>

Un prompt posible es «Responde solo con el día y la hora indicados para el martes». La respuesta debe decir martes, 11. Contrástala con la segunda parte de la nota.

</details>

---

## Ejercicio 7. Detecta un dato ausente

A partir de la misma nota, pide la hora del domingo y define de antemano qué respuesta aceptarías.

<details><summary>Mostrar solución</summary>

Pide señalar expresamente las ausencias. «La nota no indica el horario del domingo» es comprobable. Cualquier hora concreta necesita otra fuente.

</details>

---

## Ejercicio 8. Cambia el público

Explica la frase «Se suspenden los préstamos por inventario» a una persona que visita la biblioteca por primera vez.

<details><summary>Mostrar solución</summary>

Pide una frase breve que conserve el motivo. Por ejemplo, «Mientras contamos los libros, no podemos prestarlos». Comprueba que no se inventa una fecha de reapertura.

</details>

---

## Ejercicio 9. Compara dos borradores

Genera dos carteles para una sesión gratuita el jueves a las 17. Elige uno usando dos condiciones observables.

<details><summary>Mostrar solución</summary>

Acepta el borrador que conserve «jueves a las 17» y «gratuita». Descarta una versión que añada una reserva obligatoria sin que figure en el encargo.

</details>

---

## Ejercicio 10. Reconoce una transformación

Pasa una lista de tres salas a una tabla manteniendo el orden y las grafías Norte, Río, Sur. ¿Cómo verificarías la salida?

<details><summary>Mostrar solución</summary>

Pide una columna «Sala» y cuenta tres filas de datos. Compara los nombres uno a uno, incluida la tilde de «Río».

</details>
