# Ejercicios · Ejecutar un proyecto Spring MVC con Tomcat usando IntelliJ gratuito

Usa la aplicación de ejemplo del anexo o una copia local cuyo artefacto puedas llamar `turnos.war`. Las prácticas se refieren a una instalación local de Tomcat.

## Ejercicio 1. Relaciona Jakarta y Tomcat

Tu aplicación usa `jakarta.servlet`. ¿Qué revisarías en el servidor antes de copiar el WAR?

<details><summary>Mostrar solución</summary>

Comprueba la versión de Tomcat y la versión de Servlet que implementa. La aplicación del curso está preparada para la combinación Jakarta y Tomcat indicada en el anexo.

</details>

---

## Ejercicio 2. Encuentra el Java efectivo

El IDE usa un JDK y Tomcat parece usar otro. Identifica el Java realmente empleado por el servidor.

<details><summary>Mostrar solución</summary>

Consulta las líneas de arranque sobre la JVM y `Java Home` en la consola o los registros de Tomcat. Contrástalas con el JDK configurado en el proyecto.

</details>

---

## Ejercicio 3. Nombra el artefacto

Haz que el empaquetado Maven genere `turnos.war`, sin incluir la versión en el nombre.

<details><summary>Mostrar solución</summary>

En `build` usa `<finalName>turnos</finalName>` con `<packaging>war</packaging>`. Ejecuta `mvn package` o la tarea `package` del IDE y revisa `target`.

</details>

---

## Ejercicio 4. Inspecciona la distribución

Comprueba que el WAR contiene clases y recursos web antes de desplegarlo.

<details><summary>Mostrar solución</summary>

Desde el proyecto ejecuta `jar tf target/turnos.war`. Busca `WEB-INF/classes/` y las vistas incluidas por tu proyecto.

</details>

---

## Ejercicio 5. Deduce el contexto

Copia `turnos.war` en `webapps` de un Tomcat que escucha en 8080. Construye la URL para un controlador que atiende `/salas`.

<details><summary>Mostrar solución</summary>

Con el despliegue convencional por nombre de WAR, la URL es `http://localhost:8080/turnos/salas`.

</details>

---

## Ejercicio 6. Distingue dos fallos

Una URL da «conexión rechazada» y otra devuelve un 404 de Tomcat. Explica qué comprobarías primero en cada caso.

<details><summary>Mostrar solución</summary>

En el primero comprueba proceso y puerto. En el segundo el servidor sí respondió, por lo que corresponde revisar despliegue, contexto y ruta del controlador.

</details>

---

## Ejercicio 7. Sigue un arranque en primer plano

Inicia la instalación de prueba de forma que puedas leer el error de despliegue en la propia terminal.

<details><summary>Mostrar solución</summary>

Desde `bin` usa `catalina.bat run` en Windows o `./catalina.sh run` en un sistema Unix. Busca el mensaje del despliegue de `turnos.war`.

</details>

---

## Ejercicio 8. Comprueba que se desplegó la edición nueva

Cambia un texto visible en una JSP y verifica que Tomcat sirve el WAR regenerado.

<details><summary>Mostrar solución</summary>

Empaqueta de nuevo, vuelve a desplegar el WAR en tu instalación de prueba y revisa el registro de despliegue. Abre la ruta y comprueba el nuevo texto.

</details>

---

## Ejercicio 9. Corrige un puerto ocupado

En tu instalación de práctica, el conector HTTP no puede abrir 8080 porque ya está en uso. Prueba con 8081.

<details><summary>Mostrar solución</summary>

Cambia el puerto del `Connector` HTTP correspondiente en `conf/server.xml`, reinicia esa instancia y visita `http://localhost:8081/turnos/salas`.

</details>

---

## Ejercicio 10. Reconoce el origen de una vista ausente

Un controlador se ejecuta y devuelve el nombre de una vista, pero falla la JSP. ¿Qué revisarías dentro del WAR?

<details><summary>Mostrar solución</summary>

Comprueba la ruta que forman el prefijo, el nombre de vista y el sufijo del resolutor. Por ejemplo, con `/WEB-INF/views/`, `salas` y `.jsp` debe existir `WEB-INF/views/salas.jsp`.

</details>

---

[Volver al tema](../Temas/Tema-01b-Anexo-Tomcat.md)
