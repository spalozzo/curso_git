# Comandos de Git

## Generales

`git init`  
Inicializa el repositorio de git en una nueva carpeta.  
  
`git add <archivos>`  
Agrega los archivos nuevos al trackeo de git o si ya estan trackeados, pone los cambios en el stage.  
  
`git status`  
Muestra el estado actual del repositorio incluyendo archivos sin agregar y cambios realizados para commitear.  

`git log`  
Muestra la cronologia del repositorio incluyendo los commits realizados.  

`git diff`  
Ver los cambios realizados en archivos del repositorio.  

  `git checkout -- .`  
Descarta todos los cambios **NO** stageados del repositorio.  

  `git checkout -- <archivo>`  
Descarta todos los cambios **NO** stageados de un archivo en particular.  

`git branch`  
Ver las ramas existentes en el repositorio además de indicar cual es la rama actual.  

`git branch -m <nombre_viejo> <nombre_nuevo>`  
Modificar el nombre de una de las ramas.  

### Tags

`git tag`  
Muestra tags existentes en orden cronologico.  

`git tag <nombre_tag>`  
Agrega un tag a la version actual del repositorio (HEAD) o sea el commit vigente.  

`git tag -a <nombre_tag> -m <descripcion_tag>`  
Crea un tag con anotacion, que lleva un nombre y su mensaje.  

`git tag -a <nombre_tag> <ref_commit> -m <descripcion_tag>`  
Crea un tag con anotacion para un commit especifico indicado por `ref_commit`. La referencia puede ser el HASH corto, largo o usando `HEAD^n`.  

`git show`  
Muestra la informacion del ultimo tag creado incluyendo su descripción.  

`git show <nombre_tag>`  
Muestra la informacion de un tag especifico.  

`git tag -d <nombre_tag>`  
Elimina un tag.  

## Git Config

`git config <opciones>`  
Sirve para modificar las configuraciones de git en la PC. **Opciones**:

- `--list`: muestra las configuraciones actuales.  
- `global <variable> <valor>`: modifica globalmente una variable de configuracion (ejemplos: user.email, user.name)
  - `core.autocrlf true`: elimina el warning por CRLF al añadir archivos por primera vez a un repositorio desde Windows.

## Crear Commits

`git commit -m "<mensaje>"`  
Guarda el estado actual del repositorio incluyendo los cambios que se encontraban en el stage  

`git commit -am "<mensaje>"`  
Hace lo mismo que _add_ y _commit_ pero en un solo comando.  
  
`git commit --amend -m "<mensaje>"`  
Modifica el mensaje del utlimo commit.  

## Cambios en la historia (reset, reflog)

  Para indicar el commit se debe usar el codigo HASH correspondiente o bien usar la notacion `HEAD^` que significa el commit anterior al actual.  
  Si quiero borrar el commit **n** veces anterior, seria `HEAD^n`. Indicar solo HEAD hace referencia al commit actual.

  `git reset`  
Saca los cambios agregados del stage, actua en modo "mixed" si no se especifica nada. Queda el ultimo commit, el stage vacio, pero los cambios en archivos se mantienen.  

  `git reset --soft <commit>`  
Borra el commit indicado pero no descarta los cambios realizados en el archivo  
  
  `git reset --hard <commit>`  
Elimina el commit indicado junto con los cambios asociados al mismo. Vuelve el sistema al estado del ultimo commit.
  
  `git reflog`  
Permite ver el historico de todos los commits aunque hayan sido borrados con reset. Muestra los HASH de cada instancia por lo que se puede volver a cualquier punto de la historia usando `reset`.  

## Gitkeep y Gitignore

### Gitkeep

Puede crearse un archivo `.gitkeep` dentro de una carpeta vacia para indicarle a git que debe trackearla. Sino por defecto, git no realiza seguimiento de carpetas vacias.

### Gitignore

El archivo `.gitignore` se coloca dentro de una carpeta (tipicamente la raiz del proyecto) e indica que archivos debe ignorar git cuando realiza seguimiento.

Pueden indicarse tanto directorios con su ruta relativa como archivos especificos. Inclusive se pueden ignorar todos los archivos de un tipo, por ej. `*.txt` o `*.log`

## Ramas (Branch)

### branch

  `git branch`  
Muestra las ramas existentes e indica sobre la que estamos parados.  

  `git branch <nombre_rama>`  
Crea una nueva rama con el nombre indicado.  

  `git branch -d <nombre_rama>`  
Elimina la rama indicada.  

  `git branch -d <nombre_rama> -f`  
Elimina la rama indicada a la fuerza (si tenia cambios sin mergear por ejemplo).  

### checkout

  `git checkout <rama>`  
Nos lleva a la rama indicada.  

  `git checkout -b <rama>`  
Si la rama no existe la crea y nos mueve directamente a ella.  

### merge

  `git merge <rama>`  
Parado desde la rama principal (o la que quiero que reciba una rama externa) se indica la rama secundaria que quiero acoplar a la rama donde estoy parado actualmente.  

## Stash y Rebase

### Stash

Actúa como una "variable auxiliar" o un lugar de guardado temporal. Sirve para guardar cambios realizados en el repositorio pero que todavia no estan listos para ser commiteados. Entonces, **el repositorio vuelve al estado estable del commit vigente pero los cambios realizados quedan en stand by (guardados en el stash)**.  

Si estuviera trabajando con una rama separada para desarrollar estos nuevos cambios, el stash no seria necesario. Simplemente cambiamos a la rama master y listo.

  `git stash`  
Guarda los cambios desde el ultimo commit en el stash y lleva el repositorio al ultimo estado estable (ultimo commit).  

  `git stash list`  
Muestra el/los cambios que hay en el/los stash actualmente.  

  `git stash pop`  
Remueve el primer stash disponible de la lista y trae de vuelta los cambios al repositorio. La lista tiene un orden LIFO, el stash@{0} siempre será el ultimo agregado. En este punto, dependiendo del estado del repositorio al traer de vuelta el stash, puede haber conflictos.  

Si hay conflictos, se resuelven igual que en un merge comun. Si lo resuelvo manualmente, el stash va a seguir con la informacion guardada asi que lo debo vaciar a mano.  

  `git stash clear`  
Elimina **TODOS** los cambios guardados en el stash.  

  `git stash apply stash@{n}`  
Aplica los cambios de un determinado stash (n) **SIN** removerlo de la lista (a diferencia de `pop`).  

  `git stash drop stash@{n}`  
Elimina (solo elimina, no aplica) un determinado stash (n) de la lista. Esto se ejecuta automaticamente en el comando `pop`, que sería un conjunto de `apply` + `drop`.  

  `git stash show stash@{n}`  
Muestra las modificaciones correspondientes a un determinado stash (n) de la lista (solo archivo/s y línea/s modificadas).  

  `git stash save "<mensaje>"`  
Crea un stash con un mensaje descriptivo que se muestra al usar el comando `list`.  

### Rebase

Es un comando que sirve para actualizar una rama del proyecto. Lo que hace es mover el punto de bifurcacion más adelante en el tiempo. Suponiendo, la rama se creo a partir del commit 0 del master. Luego en la rama principal se crean los commits 1, 2 y 3. Entonces, si quiero actualizar mi rama secundaria con los cambios del master (es decir, mover el punto de bifurcacion hacia adelante) ahi debo usar rebase.  

Esto me permite adelantar mi rama secundaria hasta el punto que yo quiera, que podria ser el ultimo commit vigente (commit 3) o cualquiera de los siguientes al punto de bifurcacion original. Se podria ver como un merge entre la rama principal y la secundaria pero manteniendolas como ramas independientes, solo actualizando sus estados.  

Tambien existe el rebase interactivo.  

  `git rebase <rama>`  
Parado en la rama secundaria (o la que quiero adelantar su punto de inicio) llamo a la rama principal o la que quiero traerme sus cambios.  

#### Rebase Interactivo

Lo que hace el rebase interactivo es mover los n commits seleccionados a un area temporal de memoria fuera de la rama main y luego los devuelve a ella.

Mientras que se encuentran en ese area temporal nos permite hacer operaciones con ellos.

  `git rebase -i HEAD~<n>`  
Rebase interactivo. Puedo apuntar directamente a HEAD (ultimo commit) o indicar que use los n commits anteriores (por ejemplo, n=4 usa los ultimos 4 commits)  

Esto va a abrir una ventana en la consola con distintos comandos disponibles. Para editar, presionar "a".

  `pick`  
Son los comandos que se van a mover al area temporal. Solo indica eso, en si no hace nada. Se van al area temporal y vuelven sin cambios.  

  `squash`  
Sirve para combinar dos (o más) commits en uno solo. Se indica con la "s" el comando que se desea unir a otro (este va a desaparecer y sus cambios se incluiran en el commit anterior).  

  `reword`  
Se indica en los commits a los cuales les quiero cambiar el texto del mensaje. No se modifica el texto ahi, solo se indica la accion y luego abre una ventana para modificar el/los commits.  

Esto **solo modifica el mensaje**, no los demas datos del commit.  

  `edit`  
Sirve para editar un commit seleccionado. Al salir de la ventana interactiva se entra en un estado de "rebase interactivo manual". Esto puede chequearse con `git status`.  

En este estado, nos encontramos en el momento exacto previo a hacer el commit que estamos editando. Es decir, los cambios que se incluyeron en el commit están **stageados**.

Si queremos modificar el commit, podemos sacar todo del stage mediante `git reset HEAD` y hacer los cambios que necesitemos.

Para terminar, se ejecuta el comando `git rebase --continue`. Es recomendable chequear el estado del repositorio con `log`.  
