# Ramas, uniones, conflictos y tags

## Ramas

Una **rama** en *GIT* no es más que una línea de tiempo de commits, las ramas nos ayudarán cuando queramos agregar funcionalidades a nuestro sistema que eventualmente puede ser que esos cambios se unan a la rama principal u otras ramas o descartar dichos cambios.

## Merge - Uniones
Cuando queremos unir una rama con otra, *GIT* lo va a intentar hacer por nosotros de los cuales podrían ocurrer 3 posibles escenarios que pueden suceder de un merge:

### Fast-foward
*GIT* detecta que no hay problemas de reintegrar los cambios de la rama secundaria.

Cada uno de los commits formarán parte de la rama principal como si nunca se hubiesen separado.

### Uniones automáticas.
*GIT* detecta que en la rama principal hay un cambio que la rama secundaria desconoce pero que no hubo conflictos entre archivos.

### Unión manual
*GIT* no puede unir los cambios de la rama secundaria a la principal de manera automática por problemas en los archivos, asi que se necesita hacer la unión de manera manual y crear un nuevo commit (conocido como *merge commit*) una vez resuelto los problemas.

## Tags.
Los **tags** (*etiquetas*) con una referencia a un commit específico en el tiempo.

Los *tags* son usados para marcar versiones o *releases* de nuestros sistemas.

## Comandos para ramas y uniones
```
git branch <NOMBRE DE LA RAMA>
```
> Creamos una nueva rama en GIT
---

```
git branch
```
> Visualiza todas las ramas creadas en el repositorio
---

```
git checkout <NOMBRE DE LA RAMA>
```
>Nos ayuda a movernos a una rama existente en nuestro repositorio.
---

```
git merge <NOMBRE DE LA RAMA>
```
> Vamos a unir los cambios de la rama, con la rama donde estamos actualmente parados.
---

```
git branch -d <NOMBRE DE LA RAMA>
```
> Eliminamos la rama del repositorio
---

```
git checkout -b <NOMBRE DE LA RAMA>
```
> Crea una rama y se mueve automáticamente a la rama creada.
---

## Comandos para los tags

```
git tag <NOMBRE DEL TAG>
```
> Generar un tag en el repositorio
---

```
git tag
```
> Muestra el listado de los tags creados en el repositorio
---

```
git tag -d <NOMBRE DEL TAG>
```
> Elimina un tag del repositorio
---

```
git tag -a <NOMBRE DEL TAG> -M "<MENSAJE PARA EL TAG>"
```
> Generamos un tag con un mensaje para que sea más específico.
---

```
git tag - <NOMBRE DEL TAG> <ID DEL COMMIT> -m "<MENSAJE DEL TAG>"
```
> Generamos un tag a partir de un ID del commit
---

```
git show <NOMBRE DEL TAG>
```
> Muestra con más detalle la información del tag.
---