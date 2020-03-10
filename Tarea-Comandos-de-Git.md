# LISTA DE COMANDOS DE GIT

## CONFIGURAR HERRAMIENTAS
###   $ git config --global user.name "[name]"
Establece el nombre que desea esté anexado a sus transacciones de commit
###  $ git config --global user.email "[email address]"
Establece el e-mail que desea esté anexado a sus transacciones de commit
###  $ git config --global color.ui
 autoHabilita la útil colorización del producto de la línea de comando

## CREAR REPOSITORIOS
### $ git init [project-name]
Crea un nuevo repositorio local con el nombre especificado
### $ git clone [url]
Descarga un proyecto y toda su historia de versión

## EFECTUAR CAMBIOS
### $ git status
Enumera todos los archivos nuevos o modificados que se deben confirmar
### $ git add [file]
Toma una instantánea del archivo para preparar la versión
### $ git reset [file]
Mueve el archivo del área de espera, pero preserva su contenido
### $ git diff
Muestra las diferencias de archivos que no se han enviado aún al área de espera
### $ git diff --staged
Muestra las diferencias del archivo entre el área de espera y la última versión del archivo
### $ git commit -m "[descriptive message]"
Registra las instantáneas del archivo permanentemente en el historial de versión

## CAMBIOS GRUPALES
### $ git branch
Enumera todas las ramas en el repositorio actual
### $ git branch [branch-name]Crea una nueva rama
### $ git checkout [branch-name]
Cambia a la rama especificada y actualiza el directorio activo
### $ git merge [branch]
Combina el historial de la rama especificada con la rama actual
### $ git branch -d [branch-name]
Borra la rama especificada

## NOMBRES DEL ARCHIVO DE REFACTORIZACIÓN
Reubica y retira los archivos con versión
### $ git rm --cached [file]
Retira el archivo del control de versiones, pero preserva el archivo a nivel local
### $ git rm [file]
Borra el archivo del directorio activo y pone en el área de espera el archivo borrado
### $ git mv [file-original] [file-renamed]
Cambia el nombre del archivo y lo prepara para commit

## GUARDAR FRAGMENTOS
Almacena y restaura cambios incompletos
### $ git stash
Almacena temporalmente todos los archivos tracked modificados
### $ git stash list
Enumera todos los sets de cambios en guardado rápido
### $ git stash pop
Restaura los archivos guardados más recientemente
### $ git stash drop
Elimina el set de cambios en guardado rápido más reciente

## REPASAR HISTORIAL
Navega e inspecciona la evolución de los archivos de proyecto
### $ git log
Enumera el historial de la versión para la rama actual
### $ git log --follow [file]
Enumera el historial de versión para el archivo, incluidos los cambios de nombre
### $ git diff [first-branch]...[second-branch]
Muestra las diferencias de contenido entre dos ramas
### $ git show [commit]
Produce metadatos y cambios de contenido del commit especificado

## REHACER COMMITS
Borra errores y elabora historial de reemplazo
###  $ git reset [commit]
Deshace todos los commits después de [commit], preservando los cambios localmente 
###  $ git reset --hard [commit]
Desecha todo el historial y regresa al commit especificado

## SINCRONIZAR CAMBIOS
Registrar un marcador de repositorio e intercambiar historial de versión
### $ git fetch [bookmark]
Descarga todo el historial del marcador del repositorio
###  $ git merge [bookmark]/[branch]
Combina la rama del marcador con la rama local actual
###  $ git push [alias] [branch]
Carga todos los commits de la rama local al GitHub
###  $ git pull
Descarga el historial del marcador e incorpora cambios


## OTROS COMANDOS
### $ git help
Muestra una lista con los comandos más utilizados en GIT.
### $ git init
Podemos ejecutar ese comando para crear localmente un repositorio con GIT y así utilizar todo el funcionamiento que GIT ofrece.  Basta con estar ubicados dentro de la carpeta donde tenemos nuestro proyecto y ejecutar el comando.  Cuando agreguemos archivos y un commit, se va a crear el branch master por defecto.
### $  git add + path
Agrega al repositorio los archivos que indiquemos.
###  $ git add -A
Agrega al repositorio TODOS los archivos y carpetas que estén en nuestro proyecto, los cuales GIT no está siguiendo.
###  $ git commit -m "mensaje" + archivos
Hace commit a los archivos que indiquemos, de esta manera quedan guardados nuestras modificaciones.
###  $ git commit -am "mensaje"
Hace commit de los archivos que han sido modificados y GIT los está siguiendo.
###  $ git checkout -b NombreDeBranch
Crea un nuevo branch y automaticamente GIT se cambia al branch creado, clonando el branch desde donde ejecutamos el comando.
### $  git branch
Nos muestra una lista de los branches que existen en nuestro repositorio.
###  $ git checkout NombreDeBranch
Sirve para moverse entre branches, en este caso vamos al branch que indicamos en el comando.
### $ git merge NombreDeBranch
Hace un merge entre dos branches, en este caso la dirección del merge sería entre el branch que indiquemos en el comando, y el branch donde estémos ubicados.
###  $ git status
Nos indica el estado del repositorio, por ejemplo cuales están modificados, cuales no están siendo seguidos por GIT, entre otras características.
### $ git clone URL/name.git NombreProyecto
Clona un proyecto de git en la carpeta NombreProyecto.
### $ git push origin NombreDeBranch
Luego de que hicimos un git commit, si estamos trabajando remotamente, este comando va a subir los archivos al repositorio remoto, específicamente al branch que indiquemos.
### $ git pull origin NombreDeBranch
Hace una actualización en nuestro branch local, desde un branch remoto que indicamos en el comando.
