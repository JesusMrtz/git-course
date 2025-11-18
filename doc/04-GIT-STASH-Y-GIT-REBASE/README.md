# GIT Stash y GIT Rebase - Para realizar los cambios de emergencia.

## Stash

### Introducción al Stash
El stash en Git es una herramienta para guardar temporalmente tus cambios sin hacer commit, permitiéndote cambiar de contexto sin perder tu trabajo.
Cuando estás trabajando en una rama y necesitas cambiar a otra sin haber terminado tus modificaciones, puedes usar **git stash** para guardar esos cambios de forma segura.

### Comandos del git stash

```git
git stash
```
> Guarda en el *stash* aquellas modificaciones realizadas a los archivos que **GIT les dá seguimiento**
---

```
git stash list
```
> Muestra todos los *stash* guardados en GIT
---

```
git stash pop
```
> Se recuperará el *stash* mas actual de la lista para recuperar los cambios realizados en los archivos para continuar trabajando o generar un commit y elimina el stash recuperado de la lista.
---

```
git stash clear
```
> Elimina por completo el listado de stash
---

```
git stash apply <INDEX | ID DEL COMMIT>
```
> Recupera el stash por el indice o el ID del commit, pero no lo elimina del listado
---

```
git stash drop <INDEX>
```
> Elimina el stash seleccionado por el índice del listado del stash.
---

```
git stash show <INDEX>
```
> Muestra los archivos modificados según el stash seleccionado del listado.
---

```
git stash save -m "<MENSAJE>"
```
> Agregamos al stash los archivos que GIT les dá seguimiento, pero con un mensaje significativo para poder diferenciarlo en el listado de stash.
---

## Rebase
**git rebase** es un comando que permite mover o reescribir el historial de commits para integrar cambios de una rama en otra de forma más lineal y limpia que **git merge**. Normalmente usamos el *rebase* para:

* Ordenar commits.
* Corregir mensajes de los commits.
* Unir commits.
* Separar commits.


### Introducción de GT Rebase



### Comandos de GIT Rebase