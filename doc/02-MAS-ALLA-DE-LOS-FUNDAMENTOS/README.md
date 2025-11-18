# Mas allá de los fundamentos de GIT

## Cambios en los archivos
```
git diff
```
> Muestra todas las modificaciones de los archivos a los que GIT le da seguimiento que están abajo del Stage
---

```
git diff --staged
```
> Muestra todas las modificaciones de los archivos a los que GIT le da seguimiento que están arriba del Stage
---

## Actualizar mensaje del commit y revertir commits
```
git commit --amend -m "<MENSAJE>"
```
> Cambiamos el mensaje del último commit realizado
---

```
git reset --soft HEAD^
```
> Elimina el último commit, pero dejando las modificaciones en el stage
---

```
git reset --soft <HEAD^<NUMERO DE COMMIT>> | <ID DEL COMMIT>
```
> Elimina el número de commits mas recientes si usaste `HEAD^<NUMERO DE COMMIT>`, si usaste el **ID del commit**, entonces GIT te redireccionará hasta ese punto de la historia, pero dejando las modificaciones en el staged.
>
> Si estas usan la **PowerShell** de Windows entonces necesitas el comando `git reset --soft <HEAD~<NUMERO DE COMMIT>> | <ID DEL COMMIT>`
---

```
git reset --mixed <HEAD^<NUMERO DE COMMIT>> | <ID DEL COMMIT>
```
> Elimina el número de commits mas recientes si usaste `HEAD^<NUMERO DE COMMIT>`, si usaste el **ID del commit**, entonces GIT te redireccionará hasta ese punto de la historia, pero dejando las modificaciones abajo del stage.
---

```
git reset --hard <HEAD^<NUMERO DE COMMIT>> | <ID DEL COMMIT>
```
> Elimina el número de commits mas recientes si usaste `HEAD^<NUMERO DE COMMIT>`, si usaste el **ID del commit**, entonces GIT te redireccionará hasta ese punto de la historia, pero eliminando todos los archivos y/o modificaciones realizados.
---

```
git reflog
```
> Es una referencia de todo lo que ha sucesido en orden cronologico en nuestro repositorio.

## Cambiando el nombre y eliminando archivos mediante GIT
```
git mv <ACTUAL NOMBRE DEL ARCHIVO.EXTENSION> <NUEVO NOMBRE DEL ARCHIVO.EXTENSION>
```
>Con este comando podemos renombrar archivos con GIT, por ejemplo:

> `git mv destruir-mundo.md salvar-mundo.md`
>
> Con este comando renombrar el archivo `destruir-mundo.md` a `salvar-mundo.md`
---

```
git rm <NOMBRE DEL ARCHIVO.EXTENSION>
```
> Con este comando podemos eliminar archivos con GIT, por ejemplo:
>
> `git rm salvar-mundo.md`
>
> Vamos a eliminar el `salvar-mundo.md` para poder realizar un commit para el historial de cambios.
---

## Ignorando archivos que no deseamos
Para ignorar archivos que no deseamos, tenemos crear un archivo llamado `.gitignore` agregando los archivos y directorios a los que git no quieres que les de seguimiento, por ejemplo:

```
logs/
node_modules/
.env
```
> No les dará seguimientos a los directorios **logs** y **node_modules** y al archivo **.env**