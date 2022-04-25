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
Si es necesario podemos crear un directorio con el comando mkdir (**m**a**k**e sub**dir**ectory)
``` console
$ mkdir directorio 
```
Recordad que podemos consultar donde nos encontramos con el comando
``` console
$ pwd
```
### Inicializar Repositorio Git

### Editar Ficheros
