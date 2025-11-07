# Instalamos Git

### Vamos a la pagina de Git.
https://git-scm.com/

![alt text](image.png)

### Instalamos el git que sea adecuado para nuestro sistema opertivo.

![alt text](image-1.png)

### Aca tenemos nuestro instalador, lo seleccionasmos e iniciamos la instalación.

![alt text](image-2.png)

### Dejamos todo por defaul, en mi caso ya lo tengo instalado.

![alt text](image-3.png)

### Con el siguiente comando podemos ver la versión de git instalada

git --version

![alt text](image-4.png)

### Este comando nos permite ver todos los directorios que tenemos en nuestro pc

ls

![alt text](image-5.png)

### El siguite comando nos permite desplazar a un directorio

cd documents

### Con este comando podemos salir del directorio al que entramos

cd ..

![alt text](image-6.png)

### Este comando meda la ubicación del directorio en el que estoy

pwd

![alt text](image-7.png)

### Comando para crear una caperta

mkdir "test"

![alt text](image-8.png)

### Los siguientes comandos nos permiten ver que usuario esta configurado a nivel global en el equipo

![alt text](image-9.png)

### Con touch "nombre" del fichero podemos crear un archivo

![alt text](image-10.png)

### El siguiente comando nos permite crear un nuevo repositorio de manera local

git init

![alt text](image-12.png)

### Comando para ver el estado de nuestro proyecto

git status

![alt text](image-11.png)

### Comando para agregar archivos al area de preparación

git add "nombre"

![alt text](image-13.png)

### Comando para guardar los cambios en el historial del repositorio

git commit -m "practica"

![alt text](image-14.png)

### lista los commits con autor, fecha y mensaje.

git log

![alt text](image-15.png)

### Comando para restaurar una rama o eliminar cambios de un archivo antes de hacer una nueva versión:

git checkout Hello2.py

![alt text](image-16.png)

### Este comando nos permite ver una versión anterior

git reset

![alt text](image-17.png)

### Comando para crear atajos 

git config --global alias.cm "commit -m"

![alt text](image-18.png)

### Comando para crear una carpeta que ignore archivos o carpetas

touch .gitignore

![alt text](image-19.png)

### Muestra los cambios antes de hacer commit.

git diff

![ ](image-20.png)

### Comando para volvel a un commit anterior

git log          # copiamos el ID del commit anterior
git reset --hard ID_COMMIT
git reflog       # Nos muestra todos los movimientos de HEAD


### Con este comando marcamos versiones anteriore

git tag v1.0
git tag

### SComando para crear y cambiar de ramas:

git branch nueva-rama
git switch nueva-rama

### Comando para fusionar una rama con la principal

git switch main
git merge nueva-rama

### Comando para guardar cambios temporales

git stash
git stash list
git stash apply


### Creando un repositorio remoto podemos conectar con git hub:

git remote add origin https://github.com/usuario/repositorio.git
git remote -v

### Con este comando suvimos cambios:

git push origin main


### Comando para traer actualizaciones:

git pull origin main


### Comando para ver sin combinar

git fetch origin


### Clonamos un repositorio:

git clone https://github.com/usuario/repositorio.git

### Traer un commit específico:

git cherry-pick + ID de commit que implementemos


### Con este comando reorganizamos commits:

git rebase main