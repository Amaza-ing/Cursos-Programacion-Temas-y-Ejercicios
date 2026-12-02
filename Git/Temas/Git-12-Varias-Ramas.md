# **Tema 12: Clonar todas las ramas de un repositorio y actualizar un archivo en todas las ramas**

## **1. Introducción**

Cuando trabajamos con múltiples ramas en un repositorio, es posible que necesitemos clonar todas las ramas o realizar actualizaciones en un archivo específico, como el `README.md`, en todas ellas. Git ofrece comandos para facilitar ambas tareas.

---

## **2. Clonar todas las ramas de un repositorio remoto**

Un `git clone` normal trae las referencias de las ramas del remoto y deja una rama local activa, la predeterminada de ese repositorio. Usa las dos primeras órdenes para ver la diferencia. Si quieres trabajar en otra rama, crea su rama local de seguimiento. Sustituye `ediciones/otono` por un nombre que aparezca en la lista.

```bash
git branch
git branch --remotes
git switch --track origin/ediciones/otono
```

La última orden conserva el nombre completo `ediciones/otono`, incluida la carpeta en el nombre. Si ya existe la rama local, basta con `git switch ediciones/otono`. La opción `--single-branch` al clonar sí restringe las ramas que se traen.

---

[![Clonar todas las Ramas](https://img.youtube.com/vi/WxJ8JDsjy24/0.jpg)](https://www.youtube.com/watch?v=WxJ8JDsjy24&list=PLzA2VyZwsq_8nVw1G6L9PehvqSoGjTjsX)

---

## **3. Actualizar el `README.md` (o cualquier otro archivo) en todas las ramas**

Si cada edición tiene su propio README, puedes compartir una corrección sin reemplazar el archivo entero. Haz que el commit de origen contenga solo esa corrección. En este ejemplo las ramas de destino ya existen localmente y el árbol de trabajo está limpio.

```bash
git switch main
git add README.md
git commit -m "Corrige el horario de consulta"
git log -1 --oneline
```

Anota el identificador de ese commit. Cambia a la primera edición, aplícalo y revisa cómo queda su README. En la orden siguiente, sustituye `abc1234` por el identificador que acabas de anotar.

```bash
git switch ediciones/otono
git cherry-pick abc1234
git show --stat HEAD
```

Si dos ediciones modificaron la misma línea, revisa el conflicto en esa rama antes de continuar. `git cherry-pick --continue` termina la incorporación después de resolver el conflicto y preparar el archivo con `git add README.md`. Para abandonar el intento, usa `git cherry-pick --abort`. Repite la operación en las demás ramas que necesiten la corrección. Puedes publicar cada rama revisada con `git push` si ya tiene un remoto de seguimiento.

---

[![Actualizar un archivo en Todas las Ramas](https://img.youtube.com/vi/Bn1h8oDIwGU/0.jpg)](https://www.youtube.com/watch?v=Bn1h8oDIwGU&list=PLzA2VyZwsq_8nVw1G6L9PehvqSoGjTjsX)

---

## **4. Buenas prácticas**

- Antes de aplicar cambios en todas las ramas, asegurarse de que no hay conflictos importantes.
- Probar los cambios primero en una rama de prueba antes de aplicarlos globalmente.
- Consulta el nombre real de la rama principal con `git remote show origin`. En el ejemplo se llama `main`.

---

En el próximo tema, exploraremos **cómo trabajar con diferentes workflows y estrategias de ramas en Git**.

---

[Resolver los ejercicios](../Ejercicios/Ejercicios-12-Varias-Ramas.md)

[<img src="https://raw.githubusercontent.com/Amaza-ing/images/master/AMazaing/logo_AMazaing_Code.png" width="48" height="48" align="middle" alt=""> Leer en **AMazaing Academy**](https://www.amazaing.com/academy/Git/Temas/Git-12-Varias-Ramas)
