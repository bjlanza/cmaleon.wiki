> **Asignatura Entornos de Desarrollo - CMA León**  
> Apuntes de la Unidad Temática 4 - Control de Versiones con Git y GitHub  
# UT4 Control de versiones - Git y Github  

## Recursos
🔗 [Git PRO (Libro en Castellano)](https://git-scm.com/book/es/v2) :blue_book::es:  
🔗 [Hoja de Referencia Git de Github](https://training.github.com/downloads/es_ES/github-git-cheat-sheet/) (versión web)  
🔗 [Hoja de Referencia Git de Github](https://training.github.com/downloads/es_ES/github-git-cheat-sheet.pdf) (versión pdf)  

## Control de Versiones
Para ampliar los conocimientos sobre este área esta las lecciones del libro.  
ℹ️ En la [Wikipedia](https://es.wikipedia.org/wiki/Control_de_versiones) existe información complementaria muy interesante.

## Sobre GIT  
Git es un sistema de control de versiones distribuido y gratuito (open source). Posibilita a los desarrolladores realizar un seguimiento de los cambios de código, a través de "instantáneas" (**confirmaciones**), del estado actual del proyecto, cuando se realizan.  
La utilización de confirmaciones (**commits**) permite a los desarrolladores probar, depurar y crear nuevas características de forma colaborativa.  
Todos los **commits** se guardan en lo que se denominada como un "Repositorio Git". El repositorio se puede alojar de forma local en un ordenador, en servidores privados o en sitios web de código abierto, como es el caso de Github.  
> ℹ️ GIT Fue creado por _Linus Torvald_ como herramienta para facilitar el desarrollo del kernel Linux en 2005.  

### Características:
* Es un sistema de archivos
* Completamente distribuido
* Internamente implementa un Grafo Acíclico Dirigido DAG
* Capaz de manejar grandes proyectos (como el kernel de Linux) eficientemente (velocidad y tamaño de los datos)
* Gran soporte para desarrollo no lineal (miles de ramas paralelas)
* Diseño sencillo

## Instalación  
### Descargar
[Página de Descargas de Git-SCM (Source Code Management)](https://git-scm.com/downloads)  

Para la instalación seguir los pasos indicados en los materiales de la lección.
> ℹ️  Más información en:  
> [Tutorial Instalación Git - Git PRO](https://git-scm.com/book/es/v2/Inicio---Sobre-el-Control-de-Versiones-Instalaci%C3%B3n-de-Git)  
> [Tutorial Instalación Git - Atlassian](https://www.atlassian.com/es/git/tutorials/install-git)


### Windows  
También podéis descargar Git en:  
[Git For Windows](https://gitforwindows.org/)  
> 🟡 No es exactamente la misma versión que la disponible en **Git-SCM**
Verificar que la instalación ha sido correcta con:
``` bash
git --version
```

## Configuración Inicial
Configurar Variables Iniciales de nuestras datos como usuario.  
``` console
git config --global user.name "Tu nombre aquí"
git config --global user.email "user@email.com"
```
Para comprobar la configuración actual:
``` console
git config -–global –list
```  
### 🚩Salir del modo edición "Vim"🚩  
 **Vim** es el editor de código en la línea de comandos (CLI)

Para salir del modo edición de la líneas de comando presionar **:q**, 
en caso de realizar algún cambio sin guardar escribir **:qa**  
**:q!** también sirve para salir sin guardar  

 <details>
  
  <summary> Contenido extra (Alias) ➕ </summary>
  
  ### Alias
    
Los alias se utilizan para crear atajos de comandos, se puede guardar diferentes alias de forma global y quedarán guardados en la configuración de git.
``` javascript
// Guardamos el alias "lg" que ejecutará todo lo que está entre comillas
git config --global alias.lg "log --oneline --decorate --all --graph"
// Para visualizar el archivo config con los alias creados
git config --global -e
```
> Más información de los Alias en Git en:  
[Tutorial de Git Alias - Atlassian](https://www.atlassian.com/es/git/tutorials/git-alias)  
</details>

> Más información en:  
🔗 [Configurando Git por primera vez (Git PRO)](https://git-scm.com/book/es/v2/Inicio---Sobre-el-Control-de-Versiones-Configurando-Git-por-primera-vez)  📘   
🔗 [Configuración de Git - Learntutorials](https://learntutorials.net/es/git/topic/397/configuracion)

## Comandos de Ayuda
Si tenemos alguna duda los comandos suelen tener su propio manual (en Linux):
``` console
man git
```
El comando de ayuda nos da la información precisa de esa opción o parámetro:
``` javascript
// Ayuda sobre los comandos
git help 
```

## Funcionamiento de Git

Git se compone de cuatro tipos de objetos principales:

* **Blobs** almacenan el contenido de los archivos  
* **Tres** almacenan el contenido de los directorios  
* **Commits** almacenan un puntero a un árbol junto con metadatos sobre el commit  
* **Refs** apuntan, o se refieren, a otros objetos en el gráfico usando un nombre amigable  

### Estados de los ficheros en Git
**Modified (Modificado)** - Has modificado archivos  
**Staged (Preparado)** - Has marcado un archivo modificado para que entre en tu próxima instantánea de confirmación  
**Committed (Confirmado)** - Los datos están almacenados de forma segura en tu base de datos local  
> ℹ️ Nota: Todas estas operaciones son mantenidas localmente por Git

Del mismo modo, basándonos en los estados de Git tenemos las secciones correspondientes en Git.  
1. Work Area (Área de trabajo)  
1. Staging Area (Área de preparación)  
1. Local Git Repository (Repositorio Local de Git)   
1. Remote Repository (Repositorio remoto)  

<img src="https://www.davidepermunian.com/blog/wp-content/uploads/2018/01/git-flow.png" alt="Áreas de Trabajo" width="800">


### Comandos Básicos (Porcelana)  

* `git add` coloca los archivos de tu directorio de trabajo en el índice.  
* `git commit` confirma el estado actual del índice en el repositorio.  
* `git checkout <rev>` mueve `HEAD` a `<rev>`.  
* `git checkout -b <branch> <rev>` crea una nueva rama llamada `<branch>` en `<rev>` (o en `HEAD` si no se especifica) y cambia a esa rama.  
* `git reset --hard <rev>` mueve `HEAD` a `<rev>` y reinicia el índice y su directorio de trabajo para que coincida con el contenido del repositorio en `<rev>`.  
* `git reflog <ref>` muestra el reflog de `<ref>` (o de `HEAD` si no se especifica ninguno).  
* `git merge <rev>` fusiona `<rev>` en su rama actual.  
   * Añadir `--no-ff` evitas que Git realice fusiones rápidas.  
   * Añadir "X" te permite especificar una opción para la estrategia de fusión actual, por ejemplo, "X ignore-space-change".  
   * Añadir `-s` permite especificar una estrategia de fusión completamente diferente, por ejemplo, `-s ours`.  
* `git rebase <rev>` repite los commits de `HEAD` a la base de fusión de `HEAD` y `<rev>` encima de `<rev>`, y mueve tu rama actual al commit más reciente creado.  
   * Añadir la bandera `-i` le permite modificar el historial de confirmaciones entre `HEAD` y `<rev>`.  
* `git tag <tag> <rev>` crea una etiqueta no anotada llamada `<tag>` en `<rev>` (o en `HEAD` si no se especifica ninguna).  
   * Añadiendo la bandera "a" se crea una etiqueta con anotaciones.  
* `git cherry-pick <rev>` crea un nuevo commit en `HEAD` que contiene los cambios en `<rev>`.  
  * Si `<rev>` es una confirmación de fusión, debe especificar la opción `-m <n>`, donde `<n>` es el padre a tratar como la línea principal para la fusión.  
* `git bisect` le permite encontrar la confirmación que introdujo un cambio a través de un algoritmo de búsqueda binaria.  
> ℹ️ Plumbing vs Porcelain  
🔗 [Fontanería VS Porcelana](https://git-scm.com/book/es/v2/Los-entresijos-internos-de-Git-Fontaner%C3%ADa-y-porcelana) 
 <details>  
  <summary> Contenido extra (Plumbing vs Porcelain) ➕ </summary>  
 
El término "Porcelana" se aplica a los comandos de alto nivel, con salida:  
* Destinada a ser leída por un humano
* No está pensada para ser analizada (parseada)
* Susceptible de cambios/evoluciones  

Si programamos un script, se debe utilizar, si es posible, comandos de fontanería, con salidas estables. No comandos de porcelana.  
Sin embargo, puede utilizar la salida de un comando de porcelana que tenga la opción --porcelain en el script (ver más abajo), como:  

``` bash
git status --porcelain
git push --porcelain
git blame --porcelain
```
</details> 

## Práctica Inicial   

 <details>  
  <summary> Contenido extra (Navegación Sistema de Ficheros) ➕ </summary>  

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
``` javascript
// Print Working Directory
pwd
```
Para obtener un listado del contenido de un directorio se utiliza el comando _ls_: 
``` console
ls -l
```
Para obtener una estructura de directorios se utiliza el comando _tree_: 
``` console
tree
```
</details>  

### Inicializar Repositorio Git

Para inicializar un repositorio Git es tan fácil como usar el comando _init_:  
``` javascript
// Inicia un nuevo repositorio
// Crea la carpeta oculta .git
git init
```
Al inicializar el repositorio Git, se crea una carpeta oculta, cuyo contenido no debemos manipular directamente.
Para visualizar en Linux su contenido podemos utilizar el comando:

``` bash
tree -L 3 .git
```

 <details>  
  <summary> Contenido extra (Git Init) ➕ </summary>  

  🔗 [Información sobre Git Init - Atlassian](https://www.atlassian.com/es/git/tutorials/setting-up-a-repository/git-init)  
 </details>
  
### Editar Ficheros

El comando **touch** nos permite crear un fichero vacío.
``` bash
touch fichero1.txt
```
Podemos volcar contenido al fichero por ejemplo la salida del comando _echo_:
``` bash
echo "Cabecera Fichero 1" >> fichero1.txt
```
> 🔴Recordad: **Dos** **>>** añade el contenido al fichero; **Uno** sobreescribe todo el contenido del fichero.

Podemos mostrar el contenido del fichero con el comando _cat_:
``` bash
cat fichero1.txt
```

Comprobar el estado actual del repositorio:  
``` javascript
git status
// Podemos obtener la misma información de forma abreviada con:
git status -s
git status --short
```

Añadir ficheros al repositorio o todos a la vez:  
``` gitconfig
git add fichero1.txt fichero2.txt
git add .
```
Podemos confirmar los cambios realizando un commit con el comando:  
``` bash
git commit -am "Texto explicativo del commit"
```
> ℹ️ Más información de Git Commit en: 
🔗 [Tutorial Git Commit - Atlassian](https://www.atlassian.com/es/git/tutorials/saving-changes/git-commit)
 
<details>  
  <summary> Contenido extra (Mensajes Commit) ➕ </summary>  

<img src="https://user-images.githubusercontent.com/4384524/165853604-04eb3221-4000-4814-b8d4-e80d835eae07.png" alt="Mensajes Commit" width="500">  

#### Las siete reglas de un gran mensaje de confirmación de Git  

1. Separe el asunto del cuerpo con una línea en blanco  
1. Limite la línea del asunto a 50 caracteres  
1. Escriba el asunto en mayúsculas  
1. No termine la línea del asunto con un punto  
1. Utilice el modo imperativo en el asunto  
1. Envuelva el cuerpo a 72 caracteres  
1. Utilice el cuerpo para explicar el **qué** y el **por qué** en lugar del **cómo**  


🔗 [Buenas Prácticas para los mensajes de commit](https://cbea.ms/git-commit/) 🏴󠁧󠁢󠁥󠁮󠁧󠁿   
 </details>


### Mostrar el historial de commits
Para visualizar los últimos cambios que se han realizado en el repositorio se utiliza el comando:  
``` bash
git log [<options>] [<revision-range>] [[--] <path>…​]
```
Por defecto, el comando git log lista los commits confirmados en orden cronológico inverso: la suma de comprobación SHA-1, el autor (nombre y dirección de correo electrónico) y la fecha en la que se realizó cada commit. Adicionalmente, se muestra un comentario individual que ayuda para poder buscar rápidamente entre las diferentes versiones.  

|**Parámetros   para git log**|**Descripción**   	|
|---	|---	|
| -p  	| Muestra también los cambios incluidos en un commit |
| -2  	| Enumera solo los dos últimos commits ejecutados  |
| --stat  | Añade una pequeña estadística a cada registro que muestra qué archivos se han modificado y cuántas líneas se han insertado o eliminado  	|
| --pretty  |  Cambia el formato de salida con diferentes posibilidades; por ejemplo, --pretty=online enumera todos los commits en una sola línea 	|
| --abbrev-commit |  Muestra solo los primeros caracteres de una suma de comprobación SHA-1	|
| --relative-date  | Muestra la fecha de un cambio en formato relativo (por ejemplo, “hace dos semanas”)  	|
``` js
git log --oneline
// Muestra en una línea los commit realizados pero más elegante
git log --oneline --decorate --all --graph
```
``` bash
git help config

```
## Revisar o deshacer commits ejecutados  

Tras confirmar los cambios mediante el comando commit, se puede editar el contenido o eliminarlo por completo en cualquier momento posterior. Por ejemplo, un caso muy típico es precipitarse al realizar el commit y olvidarse de algún archivo o configuración importante.  
En este caso, es posible registrar archivos nuevos o modificados a posteriori mediante el comando git add y volver a confirmarlos. Para ello, se añade --amend al comando estándar:  
``` bash
git commit --amend
```
Para **deshacer** el último **commit** confirmado, se utiliza el comando:  
``` bash
git reset --soft HEAD~1
```
Este comando cancela el commit confirmado por última vez en el HEAD.   
Los archivos que contiene se restablecen como cambios planificados para el siguiente commit.
Para eliminar por completo los datos confirmados se ejecuta el siguiente comando en lugar del anterior:  
``` bash
git reset --hard HEAD~1
```

``` bash
git rm fichero1.txt
```

## Diff

```diff
+ this text is highlighted in green
- this text is highlighted in red
```

## Herramientas
### GUI 
🔗 [Tortoise Git](https://tortoisegit.org/)
### Extensiones IDEs

## Contenido Extra  
### Tutoriales
🔗 [Tutorial de Git por Carlo Gilmar](https://carlogilmar.gitbooks.io/git-course/content/)  
🔗 [Tutorial de Git de BluuWeb](https://bluuweb.github.io/tutorial-github/01-fundamentos/)  
🔗 [Tutorial de Git en Ionos](https://www.ionos.es/digitalguide/paginas-web/desarrollo-web/tutorial-de-git/)  
🔗 [Tutorial de Git por Atlassian](https://www.atlassian.com/es/git/tutorials/what-is-git)  
### Cursos  
🔗 [Coursera - Introduction to Git and GitHub - Google](https://www.coursera.org/learn/introduction-git-github)    
🔗 [Coursera - Versión Control with Git - Atlassian](https://www.coursera.org/learn/version-control-with-git)  
### Gamificación
🔗 [Juego Oh My Git!](https://blinry.itch.io/oh-my-git)  
<img src="https://img.itch.zone/aW1hZ2UvODA4ODEwLzUzMjgzMDMucG5n/original/VHUg%2By.png" alt="Juego Oh My Git" width="600">  
🔗 [Visualizing Git (D3)](http://git-school.github.io/visualizing-git/)  
<img src="https://github.com/git-school/visualizing-git/blob/gh-pages/images/viz-rebase.gif" alt="Visualizing Git" width="600">
