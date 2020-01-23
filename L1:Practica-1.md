![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Portada/Portada.png)

# Sesión Laboratorio 1: Práctica 1-1

* **Tiempo**: 2h
* **Fecha**: Jueves, 23 de Enero de 2020
* **Objetivos de la sesión**:
  * Enunciado de la práctica 1
  * Tener cuenta en github y los repositorios con las plantillas bajados, listos para usarse
  * Aprender a manejar el repositorio desde el Atom
  * Tener el "hola mundo" accesible como página web de github

## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Enunciado de la Práctica 1](#enunciado-de-la-pr%C3%A1ctica-1)  
* [Herramientas](#herramientas)  
* [Actividades guiadas](#actividades-guiadas)  
  * [Previo: Ver la ventana del profesor](#previo-ver-la-ventana-del-profesor)
  * [Introducción a Github](#introducci%C3%B3n-a-github)  
    * [Nuestra cuenta en Github](#nuestra-cuenta-en-github)  
    * [Viendo repositorios](#viendo-repositorios)  
    * [Wikis](#wikis)  
    * [Descargando un repo completo](#descargando-un-repo-completo)
  * [Creando el repositorio de trabajo](#creando-el-repositorio-de-trabajo)  
  * [Atom y Github](#atom-y-github)  
    * [Clonando el repositorio de trabajo](#clonando-el-repositorio-de-trabajo)  
    * [Modificando un fichero](#modificando-un-fichero)  
    * [Descartando cambios](#descartando-cambios)  
    * [Añadiendo un fichero](#a%C3%B1adiendo-un-fichero)  
  * [Visualizando un fichero HTML](#visualizando-un-fichero-html)  
  * [Configurar el respositorio como página web](#configurar-el-repositorio-como-p%C3%A1gina-web)  
* [Ejercicios](#ejercicios)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

En el Laboratorio de la asignatura **Construcción de Servicios y Aplicaciones Audiovisuales en Internet** aprenderemos a usar las **tecnologías web** del lado del **cliente**: HTML, CSS y Javascript 

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/image-01.png)

## Enunciado de la Práctica 1

Crea tu currículum en una **página web estática**, utilizando **HTML5**. Deberás darle estilo usando una **hoja de estilo** (CSS3). La página deberá estar accesible desde los servidores de github (github pages)

Para hacer esta práctica necesitamos aprender **HTML**, **CSS** y saber manejar las herramientas necesarias. Es lo que haremos en las próximas tres semanas

## Herramientas

Las **herramientas** que usaremos serán el [editor Atom](https://atom.io/), el [navegador Firefox](https://www.mozilla.org/es-ES/firefox/) y [Github](https://github.com)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/image-02.png)

## Actividades guiadas

Estas **actividades** se realizan en vivo. Sigue las **indicaciones del profesor**. Muchas de las cosas que se mostrarán en vivo también están documentadas aquí, para que las puedas repasar posteriormente o realizar por tu cuenta

(**NOTA PARA EL PROFESOR**: Para compartir el escritorio hay que ejecutar *share-screen*)

### Previo: Ver la ventana del profesor

* Todo lo que realiza el profesor lo puedes ver en el **proyector** en cualquier momento
* Sin embargo es más cómodo **verlo** directamente en **tu monitor**

Para visualizar el **escritorio del profesor** ejecutar la aplicación **visor de escritorio**
* Pincha en el menu superior: **Actividades**
* En la **caja de búsqueda** escribe "Visor": En la izquierda verás el icono: Pínchalo

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/vnc-01.png)

* Aparece el **visor de escritorio** en blanco:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/vnc-02.png)

Para conectarte haz lo siguiente:
* Pincha en **Conectar** (en la parte superior)
* Selecciona el **protocolo VNC** (si no lo estaba ya)
* Pincha en **Buscar**: Aparecerán todos los equipos a los que te podrás conectar. Busca uno en el que ponga **Escritorio remoto de Obijuan**
* Pincha en **Aceptar**
* y por último en **Conectar**,en la parte inferior derecha

En este GIF animado se resume todo el proceso

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/vnc-03.gif)

**¡Ya ves la pantalla del profesor en tu escritorio!** Mi recomendación es que dejes la ventana del profesor a tu derecha, a **tamaño real** y que uses la parte izquierda para trabajar. El escritorio del profesor es de baja resolución, por estar conectado al proyector. De esta forma verás claramente todos los detalles, y no te perderás nada :-)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/vnc-04.png)

El tener la ventana de profesor en tu escritorio también te permite **tomar pantallazos** en cualquier momento (tecla fn + Impr-Pant), o incluso **grabar vídeos**. ¡Tú decides! :-)

¡Listos para empezar nuestro viaje!

### Introducción a Github

Los **proyectos** de programación actuales tienen **miles** de líneas de código hechas por **cientos** de desarrolladores. Necesitamos herramientas potentes para gestionarlos, conocidos como [Sistemas de Contol de versiones](https://es.wikipedia.org/wiki/Control_de_versiones). Los proyectos se almacenan en lo que llamamos [Repositorios](https://es.wikipedia.org/wiki/Repositorio)

Dos de los **sistemas** de control de versiones **más utilizados** son [Github](https://github.com/) y [GitLab](https://gitlab.com/). Ambos están basados en la herramienta libre [Git](https://es.wikipedia.org/wiki/Git), Desarrollada en el 2005 por [Linux Torvalds](https://es.wikipedia.org/wiki/Linus_Torvalds), el creador del [Kernel de Linux](https://en.wikipedia.org/wiki/Linux_kernel)

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s01_tools/github-logo.png)  
![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s01_tools/GitLab_logo.png)

En esta asignatura nos centramos en el uso de **Github**

#### Nuestra cuenta en github

* **ACCIÓN**: ¡Créate una cuenta en [Github](https://github.com/)! Y no olvides enviarme tu nombre de usuario respondiendo al post que he puesto en Aula Virtual (Esto sólo para estudiantes de la URJC)

Una vez que te tienes la **cuenta creada**, Github te habilita un **enlace** donde está recopilada toda tu información. Entre ella puedes ver un resumen de la acrtividad. Esta es la mía (que se corresponde al usuairo obijuan):

* **Enlace**: https://github.com/obijuan

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-01.png)

En la parte superior, hay una pestaña que pone repositorios. Ahí es donde aparecerán todos los **repositorios**, pero en la página índice que se muestra por defecto aparecen los **repositorios más populares**

#### Viendo repositorios

Para familiarizarnos un poco, vamos a pinchar en el repositorio que pone [3D-parts](https://github.com/Obijuan/3D-parts). Ese es el que uso para subir los diseños que hago en 3D para imprimirlos con al impresora 3D

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-02.gif)

Los diseños están metidos cada uno en su **carpeta**. Los repositorios los podemos organizar **como queramos**, con todos los directorios que queramos. En la parte inferior se ven **imágenes** y **texto**. Se corresponden con el contenido del fichero **README.md**, que opcionalmente podemos colocar en cada repositorio o carpeta  

Seguimos cotilleando. Vamos a meternos por ejemplo en la carpeta [2017-10-09-urjc-logo](https://github.com/Obijuan/3D-parts/tree/master/2017-10-09-urjc-logo)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-03.png)

Vemos que hay **3 ficheros** y **3 carpetas**. Muchos de los ficheros son visibles pinchando directamente en ellos. Por ejemplo, vamos a ver el fichero [Logo_URJC.png](https://github.com/Obijuan/3D-parts/blob/master/2017-10-09-urjc-logo/Logo_URJC.png)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-04.png)

Como es un **fichero png** (imagen), Github nos lo muestra como imagen. Si queremos **bajarlo**, no hay más que pinchar en el botón superior derecho que dice **Download**

Cualquier fichero lo podemos **bajar** del repositorio, y **NO HACE FALTA ESTAR** registrado

Vamos a **visualizar** este otro fichero [logo-urjc.svg](https://github.com/Obijuan/3D-parts/blob/master/2017-10-09-urjc-logo/logo-urjc.svg). Es un dibujo, en formato en formato vectorial [SVG](https://es.wikipedia.org/wiki/Gr%C3%A1ficos_vectoriales_escalables)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-05.png)

Como se trata de un **fichero de texto** (el formato .svg es un texto plano), en vez del botón de Download nos pararece **RAW**. Para **descargarlo** no hay más que apretar con el **botón derecho** y seleccionar la opción de "Guardar enlace como" (Save link as)

Si entramos en el directorio **stl** y vemos el fichero [urjc-coin.stl](https://github.com/Obijuan/3D-parts/blob/master/2017-10-09-urjc-logo/stl/urjc-coin.stl), como se trata de un diseño 3D, Github nos lo renderiza y nos permite **rotarlo** y verlo desde **diferentes ángulos**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-06.png)

En esta **animación** vemos un **resumen** de este paseo por el repositorio

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-07.gif)

#### Wikis

Junto a cada **repositorio**, de manera **opcional**, se puede crear una wiki para añadir documentación, y hacer que la información sea más fácil de mostrar a los usuarios. Así, en el repositorio 3D-parts que vimos estamos viendo, tengo puesto un pequeño **índice** con algunas de las **piezas 3D**

Para acceder a la wiki hay que pinchar sobre la **pestaña wiki**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-08.png)

También disponemos de su enlace ([https://github.com/Obijuan/3D-parts/wiki](https://github.com/Obijuan/3D-parts/wiki)) para acceder como si fuese una página web cualquier. Tiene un **aspecto** como el siguiente

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-09.png)

Ahora podemos navegar normalmente. Esta documentación que están leyendo, del Laboratorio de Construcción de Servicios y Aplicaciones Audiovisuales está alojada en una **wiki de Github** :-)

Desde la [wiki de los objetos 3D](https://github.com/Obijuan/3D-parts/wiki), accedemos al [llavero/moneda URJC](https://github.com/Obijuan/3D-parts/wiki/Llavero-moneda-URJC). Es la misma carpeta a la que hemos accedido antes, pero ahora está en una forma más sencilla para su uso

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-10.png)

En esta **animación** damos un **paseo** por la wiki

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-11.gif)

### Descargando un repo completo

Además de bajarte ficheros individuales, puedes **descargarlos todos de golpe**. Vamos a hacer una prueba con este repositorio: [RISC-V-FPGA](https://github.com/Obijuan/RISC-V-FPGA) (No usamos el de 3D-parts porque es muy grande y nos llevaría más tiempo)

Desde la **página principal del repositorio** pinchamos en el botón verde que pone **Clone or Donwload""

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-15.png)

En la ventana que se despliga, pinchamos en la parte inferior donde pone **DONWLOAD ZIP**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-16.png)

El navegador nos mostrará la ventana con el **fichero a descargar**. Pinchamos en OK

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-17.png)

El proceso lo vemos en esta **animación**: 

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-18.gif)

En la **carpeta de descargas** tendremos el fichero **RISC-V-FPGA.zip** con todos los ficheros y directorios de ese repositorio. Pero **¡OJO!**. ¡Sólo están los ficheros! Lo que nos hemos bajado **NO es el repositorio**, sino su contenido. Toda la información sobre las versiones y cambios no la tenemos

Este fichero lo **descomprimimos** normalmente y ya tenemos acceso a todos los ficheros y carpetas

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-19.gif)

### Creando el repositorio de trabajo

En esta asignatura, las prácticas las guardaréis en un **repositorio de Github**. Lo vamos a crear a partir de un **repositorio plantilla** que ya he configurado yo para vosotros

El repositorio es este: [2019-2020-CSAAI-Practicas](https://github.com/myTeachingURJC/2019-2020-CSAAI-Practicas). Pincha en el enlace para entrar. Esto es lo que aparecerá:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-12.png)

Están las **carpetas** correspondienes a las **5 prácticas** a realizar, así como el fichero **README.md**. Para crearos vuestro repositorio de trabajo a partir de este, pinchar en el botón que pone **Use this template**, en verde

Nos aparece una pantalla nueva para **introducir el nombre del repositorio**. Usaremos el mismo nombre: **2019-2020-CSAAI-Practicas** y pinchamos en **Create repository from Template**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-13.png)

Al cabo de unos segundos ya tendremos el **repo creado**. Lo veremos desde nuestra **página principal de github**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-14.png)

¡Ya tenemos nuestro repo listo para trabajar!

En esta **animnación** se resume el proceso:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-20.gif)

### Atom y Github

Para escribir HTML, CSS y Javascript nos vale **cualquier editor de textos**. En el laboratorio vamos a utilizar [Atom](https://atom.io/), que nos permite manejar Github muy cómodamente, de una forma gráfica, sin tener que usar la línea de comandos. Las sincronizaciones y las subidas al repo se hacen de forma muy ágil

#### Clonando el repositorio de trabajo

Para trabajar con nuestro repositorio necesitamos tener una copia local en nuestro ordenador. Esta operación se denomina **clonar el repositorio**, y se realiza **sólo una vez** por cada máquina en la que vamos a trabajar

Vamos a aprender a **clonar repositorio**s desde el **Atom**. Lo **abrimos** y nos aseguramos que no hay ningún proyecto anterior abierto. Si hubiese algún proyecto que se haya abierto por defecto, pinchamos en **File/New Windows** para que nos aparezca una nueva **ventana limpia**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-01.png)

Como la acción de clonar no se hace con mucha frecuencia (sólo una vez cada vez que trabajamos en un nuevo proyecto), no está disponible de forma directa en la interfaz de Atom. Para acceder a ella hay que hacerlo a través del panel de comandos. Para ello nos vamos a la opción **View/Toggle command Palette** (Ctrl-shit-P)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-02.png)

Se nos habre una **ventana nueva** y escribirmos **clone**. Nos aparece en la parte inferior la opción **Github:Clone**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-03.png)

**Pinchamos** sobre esa opción, y nos aparece una nueva ventana

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-04.png)

Tenemos que introducir en la línea superior el **identificador del repositorio** que queremos clonar. Para obtenerlos nos vamos a nuestra página de github y entramos en nuestro repositorio de trabajo, que hemos creado en el apartado anterior. Pinchamos en el botón **Clone or Download** y luego en el botón de la derecha para **copiar** el identificador

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-05.png)

**¡¡Asegúrate que es TU REPOSITORIO!!** (y NO el mío!!!!). Para ilustrar este ejemplo estoy usando el repositorio que he creado en mi cuenta, pero debes usar el tuyo. Lo reconocerás porque comenzará con tu nombre del usuario en github (en vez de Obijuan)

Ahora volvemos al **ATOM** y pegamos el identificador en la casilla **Clone**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-06.png)

**Asegúrate** otra vez que es el **repo de trabajo correcto**. En vez de Obijuan debe estar **tu usuario de github**. en la parte inferior debe poner el lugar donde quieres que se te clone el repositorio. Por defecto te lo guarda en el **directorio github** en tu carpeta de usuario. Yo lo voy a dejar así, pero pon ahí el directorio que quieras. Luego pincha en **clone**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-07.png)

El contenido del repositorio en github se **copia** a tu **ordenador local** y se abre el proyecto en Atom. En la parte de la izquierda podrás ver todos los ficheros del repositorio. Pero ahora están en tu ordenador

El proceso se resume en esta **animación**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-08.gif)

¡Enhorabuena! ¡Has clonado tu primer proyecto desde Atom! 🙂

#### Modificando un fichero

Vamos a aprender a **modificar un fichero** y **subir** las modificaciones al repositorio de github. Desde el Atom pinchamos en el fichero **README.md** para abrirlo

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-09.png)

**Añadimos** un texto, por ejemplo "*Esto es una frase añadida al fichero Readme.md*", y **guardamos** el fichero (File/Save o dándole a Ctrl-S)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-10.png)

Vemos que el nombre del fichero **Readme.md** ha **cambiado de color**. Ahora es **naranja**. Esto nos está indicando que ese fichero se ha **modificado** con respecto a la última versión que tenemos en el repositorio

Para **subir** estos cambios al repositorio, pinchamos en el botón **Git** que se encuentra en la parte inferior derecha del Atom. Esto nos abre un **nuevo panel** que se sitúa en la parte de la derecha

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-11.png)

En este panel nos saldrán todos los ficheros que ha sufrido alguna **modificación**. Nosotros sólo tenemos uno. El siguiente paso es hacer **doble-click** en los **ficheros modificados** que **queremos subir** al repositorio. Al hacerlo, el fichero pasará a la parte inferior del panel

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-12.png)

Ahora escribimos un comentario en la caja que pone **Commit message**. Este comentario es **obligatorio**, o de lo contrario no podremos meter el cambio en el repositorio. Ponemos "Mi primera modificación"

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-13.png)

Y pulsamos el botón **Commit to master**. Esto hará que nuestra modificación **entre en el repositorio.** Pero... **¡Ojo!** Sólo en el **repositorio local**. Todavía **NO** está subido a github

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-14.png)

En la parte inferior derecha, veremos el comentario que hemos introducido. Ahora el fichero Readme.md es la última versión, y por tanto ya **NO aparece en Naranja**. ¡Los cambios están en el repositorio!

El último paso es subirlo a Github. Para ello pinchamos en **botón inferior** que pone **Push(1)**. Este 1 entre paréntesis nos indica que tenemos 1 cambio pendiente de subir al repositorio

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-15.png)

Si es la primera vez que accedemos, nos pedirá el **login** y **password** de Github. El resto de veces ya lo recordará y no tendremos que introducirlo de nuevo

Cuando ha terminado, veremos que el botón inferior ha cambiado el nombre a **Fetch** (Si pone Push es que no ha sido capaz de subirlo)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-16.png)

Nos vamos a la **web de github** a comprobar si el cambio que hemos hecho está subido

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-17.png)

¡Ya hemos subido a github nuestra primera contribución! 🙂

En esta **animación** se muestra el proceso completo, subiendo **otra modificación**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-18.gif)

#### Descartando cambios

Imagínate que has hecho **cambios** en un fichero, por ejemplo en el Readme.md, y los has grabado.

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-19.png)

 Pero resulta que te **arrepientes**, y quieres volver a la versión que tenías sin esos cambios. Sólo tienes ir al panel de la derecha, pinchar con el **botón derecho**, y seleccionar **Discard Changes**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-20.png)

Se **recuperará** el fichero tal cual estaba en su **última versión**, antes de la modificación. En esta animación se muestra en funcionamiento

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-21.gif)

#### Añadiendo un fichero

Para meter un **fichero nuevo** en el repositorio, primero lo creamos en **local**. Desde el Atom nos vamos a la opción **File/New File**. Metemos cualquier texto, para probar. Por ejemplo: "Este es un fichero nuevo...." y lo guardamos dentro de la **carpeta P1** como **test2.txt**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-22.png)

El fichero nuevo nos aparece en **color Verde**. Esto es para indicar que se trata de un fichero que **NO ESTÁ en el repositorio**. Para subirlo hacemos lo mismo: Hacemos **doble click** en su nombre (en el panel de la derecha) y nos pasa a la zona inferior

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-23.png)

Ahora añadimos un **comentario** y pinchamos en **commit to master** 

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-24.png)

Ahora el fichero **test2.txt** aparece con el **mismo color** que el resto de ficheros del repositorio. Por último, pinchamos en **Push** para subirlo a Github. Nos conectamos a la web para comprobarlo:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-25.png)

¡Hemos añadido nuestro primer fichero! 🙂

### Visualizando un fichero HTML

Las **páginas web** están en **ficheros HTML**. Todavía no sabemos crearlos, pero en el directorio P1 hay uno de ejemplo, muy simple: index.html. Si desde el Atom pinchamos en este fichero, se nos abrirá. Los **elementos HTML** aparecerán **resaltados**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-26.png)

Los ficheros HTML los podemos visualizar directamente desde el Atom. Para ello es necesario instalar la extensión **Atom-html-previw**. Para ello pichamos en **Edit/Preferences**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-27.png)

Pinchamos en la parte inferior donde pone **install** y en la caja de búsqueda escribimos "atom-html"

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-28.png)

Buscamos la extensión llamada **atom-html-preview** y pinchamos en **Install**. Al cabo de unos segundos la tendremos instalada 

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-29.png)

**Cerramos** la pestaña de **Settings** y le damos a la opción **Packages/Preview HTML/Enbable Preview**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-30.png)

Nos aparecerá un **panel nuevo** en la derecha con la **página web** renderizada

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-31.png)

Otra forma de visualizar las páginas web es desde el **gestor de archivos**. Nos vamos a la carpeta P1 y hacemos doble click en el fichero **index.html**. Se nos abrirá directamente en el navegador

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-32.gif)

### Configurar el repositorio como página web

Las **páginas web** que hagamos queremos que sean públicas, y accesibles desde cualquier parte, como cualquier otra web. Para eso tenemos que meterlas en un **servidor web**. Github permite **configurar los repositorios** para se sean páginas webs, y que estén accesible

Para hacerlo vete a tu **repositorio de trabajo** en github y pincha en la opción de Settings que se encuentra en la derecha:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-33.png)

Cambia la opción debajo de Source. Inicialmente está a **None**.  Selecciona **Master branch** y Pulsa **SAVE**

Aparecerá el enlace de la página asociada a tu repositorio:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-34.png)

El enlace de este ejemplo es: https://obijuan.github.io/2019-2020-CSAAI-Practicas/

Para **visualizar la página web** añade al final **P1/index.htm**l. Obtendrás una dirección como esta, pero con tu nombre de usuario en vez de obijuan:  [https://obijuan.github.io/2019-2020-CSAAI-Practicas/P1/index.html](https://obijuan.github.io/2019-2020-CSAAI-Practicas/P1/index.html)

Si pones ese **enlace en el navegador**, verás la **página web**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Atom-35.png)

¡La página web está en el aire! ¡Cualquier puede acceder a ella! 🙂

## Ejercicios

Como **ejercicios** para practicar haz lo siguiente:

1. **Modifica** el texto de la mini-página web por otro. **Visualiza** la página en local para comprobar que ha cambiado
2. **Súbe el nuevo fichero index.html** al repositorio. **Comprueba** que la Web se ha modificado (A veces github tarda unos minutos en actualizar la web)


# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Creditos

* Creado a partir del contenido generado por el profesor [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
