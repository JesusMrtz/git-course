# Fundamentos de GIT

## ¿Porqué nos interesa saber GIT o un sistema de control de versiones?
Cuando usamos un *Sistema de Control de Versiones* nuestro proyecto se vuelve un repositorio y se convierte como una especie de máquina del tiempo ya que podemos movernos a cualquier estapa del proyecto donde se haya marcado algo significativo.

Hay dos maneras como se manejan los repositorios:

### Repositorio central
![Repositorio central](./../../assets/doc/images/001.png)

Nuestro equipo de desarrollo trabaja directamente en un servidor. Es poco común ya que se necesita realizar respaldos periodicamente ante cualquier falla del servidor.

### Repositorio distribuido
![Repositorio distribuido](./../../assets/doc/images/002.png)

Es la manera en como trabaja **GIT**, ya que todo el equipo de desarrollo tiene una copia del repositorio, también hay un repositorio central donde el equipo de desarrollo sube los cambios y a su vez reciben los cambios de los demás integrantes del equipo.


## Primeros comandos de GIT
```git
git --version
```
> Muestra la versión de GIT instalada en la computadora
----

```
git --help
```
> Aparece la ayuda de GIT
---

```
git config --global user.name "<YOUR NAME>"
```
> Establece el nombre para llevar el registro de los cambios 
---

```
git config --global user.email "<YOUR EMAIL>"
```
> Establece el correo electrónico para llevar el registro de los cambios
---

```
git config --global -e
```
> Muestra las configuraciones globales de GIT en modo escritura
---

```
git config --global -l
```
> Muestra las configuraciones globales de GIT en modo lectura

## Nuestro primer repositorio
```
git init
```
> Inicializa un repositorio en GIT
---

```
git status
```
> Nos da información sobre el estado del repositorio, por ejemplo:
> * Si hay archivos que nos seguidos por GIT.
> * Commits que hemos realizado.
> * la rama donde estamos trabajando.
---

```
git add <NOMBRE DEL ARCHIVO>
```
> Subimos el archivo al stage
----

```git
git add .
```
> Subimos todos los archivos modificados al stage
---

```
git add *.html
```
> Subimos todos los archivos .html al Stage para que sean parte del commit
---

```
git add <NOMBRE DEL DIRECTORIO>/
```
>Agregamos los archivos de un directorio en específico al Stage para que sean parte del commit
---

```
git reset <NOMBRE DEL ARCHIVO>
```
> Bajamos del stage el archivo seleccionado
---

```
git reset *.*
```
> Bajamos todos los archivos del Stage para que no sean parte del commit
---

```
git reset <NOMBREDELDIRECTORIO>/
```
> Bajamos los archivos de un directorio del stage para que no sean parte del commit
---

```
git reset *.html
```
> Bajamos todos los archivos .html del Stage para que no sean parte del commit
---
```
git commit -m "<MENSAJE>"
```
> Creamos un commit agregando un mensaje
---

```
git commit -am "<MENSAJE>"
```
> Es un atajo a los comandos `git add .` y `git commit -m "<MENSAJE>"` al mismo tiempo
---

```
git log
```
> Muestra los commits realizados con anterioridad
---

## ¿Que hace GIT por nosotros?
Podemos tener el respaldo de como estaba el repositorio en un *commit* específico con el comando 
```
git checkout -- .
```
> Reconstruye el proyecto a como estaba el último commit de todos los archivos al que se le están dando seguimiento

## Cambiar la rama de 'Master' a 'Main'
```
git branch -m <NOMBRE DE LA RAMA ACTUAL> <NUEVO NOMBRE DE LA RAMA>
```
> Sirve para renombrar una rama de GIT, por ejemplo:
> 
> `git branch -m master main`
---

```
git config --global init.defaultBranch <NOMBRE DE LA RAMA>
```
> Sirve para renombrar la rama principal cuando se hace un nuevo repositorio, por ejemplo:
> 
> `git config --global init.defaultBranch main`
---

## Creando Alias en GIT
Los alias sirven para acortar los comando de GIT con el siguiente comando:
```
git config --global alias.<NOMBRE DEL ALIAS> "<COMANDO A ENGLOBAR>"
```
> Con este comando creamos un **alias** en GIT para poder acortar los comando, como por ejemplo:
>
> `git config --global alias.s "status --short"`
>
> Ahora con `git s` se realizar implicitamente el comando `git status --short`