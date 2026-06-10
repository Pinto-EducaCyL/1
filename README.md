# Entrega 4: GIT
## ¿Qué es git?
Git es un sistema de control de versiones distribuido y de código abierto, diseñado para rastrear cambios en el código fuente durante el desarrollo de software.

Permite a múltiples desarrolladores trabajar simultáneamente en un mismo proyecto, registrando el historial, facilitando la colaboración.

_Fue creado por Linus Torvalds en 2005._

## Flujo de trabajo 
Un flujo de trabajo de Git es una estrategia recomendada para gestionar ramas, cambios y la colaboración en el desarrollo.

 ### _Los flujos de trabajo comunes son:_

* lista con *
* Git Flow: muchas ramas, control estricto 
* GitHub Flow: simple y moderno, ramas cortas 
* GitLab Flow: mezcla entre Git Flow y GitHub Flow 
* Trunk-Based Development: todos integran rápido en main, requiere automatización y pruebas
* Forking Workflow: cada persona trabaja en un fork

## Comandos
+ git add: añade cambios al área de preparación .
+ git commit: guarda los cambios en el historial local.
+ git push: envía commits al repositorio remoto.
+ git pull: descarga y fusiona cambios del remoto.
+ git fetch: descarga cambios del remoto sin fusionarlos.
+ git merge: combina ramas o cambios en una sola rama.

## Conflicto
Un conflicto de Git ocurre cuando dos cambios no pueden combinarse automáticamente, normalmente porque modifican la misma parte de un archivo.

### solución:
1. Revisar el conflicto (git status) 
2. Editar el archivo manualmente 
3. Guardar y ejecutar
