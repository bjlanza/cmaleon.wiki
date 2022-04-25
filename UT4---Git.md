> **Asignatura Entornos de Desarrollo - CMA León**  
> Apuntes de la Unidad Temática 4 - Control de Versiones con Git y GitHub  
# UT4 Control de versiones - Git y Github  

## Recursos
:link: [GIT PRO (Libro en Castellano)](https://git-scm.com/book/es/v2) :blue_book::es: 

## Sobre GIT  
Git es un sistema de control de versiones distribuido y gratuito (open source). Posibilita a los desarrolladores realizar un seguimiento de los cambios de código, a través de "instantáneas" (**confirmaciones**), del estado actual del proyecto, cuando se realizan.  
La utilización de confirmaciones (**commits**) permite a los desarrolladores probar, depurar y crear nuevas características de forma colaborativa.  
Todos los **commits** se guardan en lo que se denominada como un "Repositorio Git". El repositoriose puede alojar de forma local en un ordenador, en servidores privados o en sitios web de código abierto, como es el caso de Github.  
> GIT Fue creado por Linus Torvald como herramienta para facilitar el desarrollo del Kernel Linux en 2005.  

### Características:
* Es un sistema de archivos
* Completamente distribuido
* Internamente implementa un Grafo Acíclico Dirigido DAG
* Capaz de manejar grandes proyectos (como el kernel de Linux) eficientemente (velocidad y tamaño de los datos)
* Gran soporte para desarrollo no lineal (miles de ramas paralelas)
* Diseño sencillo

## Instalación  

### Windows  
## Áreas de Trabajo de Git
<img src="https://www.davidepermunian.com/blog/wp-content/uploads/2018/01/git-flow.png" alt="Áreas de Trabajo" width="800">


## Práctica Inicial   
### Navegación por directorios y comandos básicos :open_file_folder:  
Navegar por los directorios hasta la carpeta de nuestro proyecto.  
  
Linux:    
``` console
$ cd /home/user/my_project
```
macOS:  
``` console
$ cd /Users/user/my_project
```
Windows:  
``` console
$ cd C:/Users/user/my_project
```
Si es necesario podemos crear un directorio con el comando _mkdir_ (**m**a**k**e sub**dir**ectory):  
``` console
mkdir directorio 
```
Recordad que podemos consultar donde nos encontramos dentro del sistema de ficheros con el comando _pwd_:  
``` console
pwd
```
Para obtener un listado del contenido de un directorio usad el comando _ls_: 
``` console
ls -l
```
Para obtener una estructura de directorios usad el comando _tree_: 
``` console
tree
```


### Inicializar Repositorio Git

Para inicializar un repositorio Git es tan fácil como usar el comando _init_:  
``` bash
git init
```


```diff
+ this text is highlighted in green
- this text is highlighted in red
```
### Editar Ficheros

El comando **touch** nos permite crear un fichero vacío.
``` bash
touch fichero1.txt
```
Podemos volcar contenido al fichero por ejemplo la salida del comando _echo_:
``` bash
echo "Cabecera Fichero 1" >> fichero1.txt
```
> 🔴Recordad: Dos **>>** añade el contenido al fichero, uno solo sobreescribe todo el contenido del fichero.

Podemos mostrar el contenido del fichero con el comando _cat_:
``` bash
cat fichero1.txt
```

Comprobar el estado actual del repositorio:  
``` bash
git status
```
Añadir ficheros al repositorio o todos a la vez:  
``` gitconfig
git add fichero1.txt fichero2.txt
git add.
```
Podemos confirmar los cambios realizando un commit con el comando:  
``` bash
git commit -am "Texto explicativo del Commit"
```

``` bash
git log
git log --oneline
```
``` bash
git --version
```