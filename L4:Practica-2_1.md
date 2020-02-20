![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/Portada/Portada.png)

# Sesión Laboratorio 4: Práctica 2-1

* **Tiempo**: 2h
* **Fecha**: Jueves, 20 de Febrero de 2020
* **Objetivos de la sesión**:
  * Enunciado de la práctica 2
  * Manejo de la consola del navegador
  * Primeros ejemplos en Javascript, desde el Atom
  
## Contenido

* [Enunciado de la Práctica 1](#enunciado-de-la-pr%C3%A1ctica-1)  
* [Introducción](#introducci%C3%B3n)  
* [Consola Javascript en el navegador](#consola-javascript-del-navegador)
  * [Ejecutando el programa hola mundo](#ejecutando-el-programa-hola-mundo)  
  * [Creando una variable](#creando-una-variable)  
* [Hola mundo desde un fichero](#hola-mundo-desde-un-fichero)  
  * [Fichero HTML hola mundo](#fichero-html-hola-mundo)  
  * [Probando el fichero en el navegador](#probando-el-fichero-en-el-navegador)  
* [Accediendo a los elementos del DOM](#accediendo-a-los-elementos-del-dom)  
* [Manejando eventos](#manejando-eventos)  
* [Usando el depurador](#usando-el-depurador)  
* [Ejercicios](#ejercicios)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado de la Práctica 2

Programar una **calculadora** en Javascript. Para la interfaz se usará un fichero **HTML** y otro de estilo **CSS**, y el código **Javascript** estará en otro separado. La calculadora tendrá **botones** para introducir los dígitos 0,1...9, un **display** donde se muestra lo introducido, los botones para realizar las operaciones: suma, resta, producto y división, y el **botón de =** para calcular el resultado 

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/intro-01.png)

(Imagen de la calculadora de Marta Quintana portales. Curso 2018-2019)

En esta **animación** la puedes ver en funcionamiento

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/intro-02.gif)

## Introducción

Para programar **aplicaciones web** en **javascript**, primero aprenderemos a usar **las herramientas** y a hacer pequeños **ejemplos** que nos ayuden a comprender el funcionamiento. Utilizaremos el editor **Atom** para el javascript, HTML y CSS y el **navegador Firefox** para **depurar** y usar la **consola** de los desarrolladores

## Consola Javascript del navegador

En esta asignatura estamos trabajando en el **cliente**. Los programas javascript que hagamos se ejecutarán en el **navegador**, y tendrán acceso a los elementos definidos en los documentos **HTML** y de **estilo** que carguemos

Para **depurar** y comprobar que nuestros programas funcionan, utilizaremos la **consola del navegador**. Ahí tendremos acceso directo al **intérprete de javascript**, y podremos **ejecutar instrucciones** y **ver las variables**

### Ejecutando el programa "Hola mundo"

Ya sabemos que el programa **hola mundo** en **javascript** es el siguiente:

```js
console.log("Hola mundo!!")
```

Lo que hace es imprimir el mensaje indicado en la **consola del navegador**. Así que abrimos el **navegador** y pinchamos en la opción de **Web developer**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/developer-01.png)

y pinchamos en **Web Console** 

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/developer-02.png)

Nos aparecerá la **consola**. En la sesión pasada vimos cómo configurar las herramientas para que aparezca en la zona de la **derecha** en vez de abajo, que es donde sale por defecto

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/developer-03.png)

Ya podemos **escribir** instrucciones en javascript. Empezamos a escribir el hola mundo

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/developer-04.png)

Cuando hemos escrito las primeras letras, nos aparecen las **sugerencias** de lo que podemos escribir. Si está seleccionada la que queremos (console) le damos al **TAB** y se nos **autocompleta**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/developer-05.png)

Ahora colocamos el punto y nos ocurre lo mismo: nos aparecen las **sugerencias** con todos los métodos a los que podemos acceder. Elegimos **log** y damos al **Tab**. Luego escribimos el mensaje a imprimir y pulsamos **Enter**.  El mensaje se escribe en **negro** en la segunda línea. En la primera vemos en **gris** la palabra **undefined**. Esto significa que la función console.log() **NO** ha devuelto **ningún valor**

**¡Ya hemos ejecutado nuestro primer programa en javascript!**

En esta **animación** se muestra el proceso completo

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/developer-06.gif)

### Creando una variable

Podemos poner todas las **instrucciones** que queramos. También podemos **definir variables** y luego usarlas. Para declarar una variable no hay más que poner su **nombre** y asignarle un **valor**. Por ejemplo le asignamos a la variable mi_variable el valor 73:

```js
mi_variable = 73
```

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/developer-07.png)

Una vez **definina una variable**, con escribir su nombre en la consola podemos obtener su **valor**. Pero lo que es más interesante: nos aparece la variable como **sugerencia**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/developer-08.png)

Ahora pulsamos **TAB** y luego **Enter**. Se imprime su valor:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/developer-09.png)

También podemos **imprimir la variable** usando console.log():

```js
console.log(mi_variable)
```
![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/developer-10.png)

## Hola mundo desde un fichero

Abrimos el **Atom**. Vamos a escribir el programa **hola mundo*** y lo guardaremos en el fichero **hola-mundo.js**. Para guardar los ejemplos de esta sesión crear la **carpeta L4** dentro **P2**

Creamos el fichero **hola-mundo.js** en blanco y lo **guardamos**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/hola-mundo-01.png)

Empezamos **escribiendo comentarios**. En **javascript** usamos lo mismo que en **C**. Si queremos poner comentarios de sólo **una línea**, usamos **//**. Si queremos poner **varias líneas** usamos **/\*** para abrir y **\*/** para cerrar

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/hola-mundo-02.png)

Para escribir la instrucción console.log() usamos el **snippet** correspondiente. En este caso es la 'l', de **log**. Con solo escribir la l ya nos **sugiere** ese snippet

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/hola-mundo-03.png)

Le damos al **TAB** y nos aparece un precioso **console.log();** con el cursor dentro de los paréntesis para empezar a escribir

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/hola-mundo-04.png)

Escribimos el mensaje "Hola Mundo!!!!!". Ya tenemos listo el programa

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/hola-mundo-05.png)

### Fichero HTML hola mundo

Nuestro código javascript se referenciará desde el **HTML**. Escribimos el siguiente **código HTML** en el fichero **hola-mundo.html**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Hola Mundo</title>
    <script src="hola-mundo.js" defer>
    </script>
  </head>
  <body>
    <h1>Hola Mundo</h1>
    <p>Mira en la consola...</p>
  </body>
</html>
```

En la cabeza hemos puesto la **etiqueta <script\>** con el atributo **src** para **ligar el HTML** con el **código javascript**. También fíjate en que hemos añadido el atributo **defer**. Lo pondremos siempre para que nuestro código javascript se ejecute en cuanto se **haya terminado** de procesar el **fichero HTML completo**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/hola-mundo-06.png)

### Probando el fichero en el navegador

Abrimos el **fichero html** desde el **navegador** y activamos la **consola**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/hola-mundo-07.png)

**¡Nuestro programa se ha ejecutado!** En la consola vemos la cadena. Además vemos el nombre del fichero que se ha ejecutado: **hola-mundo.js**

## Accediendo a los elementos del DOM

Probaremos el **ejemplo 1** visto en la **sesión 4 de teoría**. En el **fichero HTML** (ejemplo-01.html) creamos un **párrafo de prueba**, identificado con el **id "test"**. Cargamos el fichero **ejemplo-01.js**, con el atributo **defer**:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Ejemplo 1</title>
    <script src="ejemplo-01.js" defer>
    </script>
  </head>
  <body>
    <p id="test">Este es un párrafo de prueba</p>
  </body>
</html>
```

* Este el fichero **ejemplo-01.js**: Se accede al párrafo con su **identificador** y se imprime en la consola su **contenido**

```js
const test = document.getElementById('test')

console.log("Texto del párrafo: ");
console.log(test.innerHTML);

```

Lo cargamos en el **navegador**. En la consola, efectivamente vemos el **contenido del párrafo**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/dom-01.png)

Desde la consola tenemos accedo a la variable **test**. Escribimos su nombre en la consola y pulsamos **ENTER**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/dom-02.png)

Vemos el elemento: es un **párrafo** (p), identificado con el **id "test"**. Si pasamos el **ratón** por el icono de la derecha, se nos **resalta el elemento** en la **página web**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/dom-03.png)

En la **animación** se aprecia mejor el funcionamiento **interactivo**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/dom-04.gif)

El **contenido del párrafo test** está accesible mediante su propiedad **innerHTML**. Desde la consola también tenemos acceso a ella:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/dom-05.png)

y por supuesto también podemos **cambiar el valor** y poner uno nuevo. Al hacer, el párrafo de la ***página web** también **cambiará**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/dom-06.png)

Y También tenemos acceso a las **propiedades del estilo**, a través del **atributo style**. Con el siguiente comando cambiamos el color a **azul**:

```
test.style.color="blue"
```

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/dom-07.png)

## Manejando eventos

Vamos a experimentar con el **evento click**. Cada vez que **pulsemos** sobre el **párrafo de prueba**, imprimiremos un **mensaje en la consola** y cambiaremos **el color** de fondo del párrafo

* Fichero **ejemplo-02.html**:

```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Probando eventos</title>
    <script src="ejemplo-02.js" defer>
    </script>
  </head>
  <body>
    <p id="test">Haz click en este párrafo</p>
  </body>
</html>
```

* Fichero **ejemplo-02.js**:

```js
console.log("Ejecutando JS...");

// -- Acceder al párrafo de prueba
const test = document.getElementById('test');

//-- Funcion de retrollamada
test.onclick = () => {
  console.log("Click!");

  //-- Cambiar el color de fondo
  //-- Si no tenia color asignado, poner amarillo
  if (test.style.backgroundColor=="") {
    test.style.backgroundColor = "yellow";

  //-- Ya tiene color: quitarselo
  } else {
    test.style.backgroundColor = "";
  }
}
```

Lo cargamos en el **navegador** y abrimos **la consola**. Comprobamos que **el programa ha arrancado** porque vemos el mensaje inicial

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/evento-01.png)

Ahora hacemos **click en párrafo**. Vemos la nueva **traza** que aparece en la consola y cómo **el párrafo** ha cambiado a **color amarillo**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/evento-02.png)

Si volvemos a hacer **click** en el párrafo, vuelve a su **color original**, pero no vemos un mensaje nuevo. En realidad sí que ha salido, pero como es igual que el anterior, la consola lo mantiene e incrementa **un contador** que está a su derecha

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/evento-03.png)

En esta **animación** lo vemos en funcionamiento

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/evento-04.gif)

## Usando el depurador

Con el ejemplo anterior cargado, si pinchamos en el nombre del programa en js, en la parte de la derecha...

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/debugger-02.png)

accedemos al **código js**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/debugger-03.png)

Se puede hacer **click** en los **números de línea** de la izquierda para establecer **puntos de ruptura** (Breakpoints). Ponemos uno en la **línea 8**, por ejemplo. Vemos que **cambia el color**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/debugger-04.png)

Ahora, cuando se vaya a ejecutar esa línea, el programa se **detendrá**. Lo comprobamos haciendo **click** en el párrafo

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/debugger-05.png)

Vemos el mensaje de que el programa se ha detenido. Está en la línea 8. Esa línea todavía no se ha ejecutado. Pinchamos en el icono de **Step Over** en la parte inferior

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/debugger-06.png)

La instrucción se **ejecuta** y se marca la **siguiente instrucción** a ejecutar. A esta acción de ejecutar una instrucción y pasar a la siguiente se le denomina dar **un paso**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/debugger-08.png)

Si ahora pinchamos en la **pestaña de la consola**, veremos que efectivamente se ha impreso el **mensaje "Click!"**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/debugger-07.png)

Volvemos al depurador. Avanzamos un par de pasos, pinchando en STEP OVER, y el fondo del párrafo se pone amarillo

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/debugger-09.png)

Para **continuar** con la ejecución pulsamos el botón triangular

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/debugger-10.png)

El **breakpoint** sigue en la línea 8, por lo que cuando se reciba otro evento de click se volverá a detener. Para **quitarlo** volvemos a pinchar en la línea 8

En esta **animación** se muestra el proceso completo:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/debugger-11.gif)

## Ejercicios

Para seguir practicando te proponemos que hagas los siguientes ejercicios:

* Pon un boton y que al pulsarlo saque un valor en la consola
* Modifícalo para que imprima un texto (el que quieras) en un párrafo
* Modifícalo para que añada un número al texto por ejemplo el 1
* Coloca otro botón y que añada otro número diferente al pulsarlo (por ejemplo el 2)

Esto todavía no es una calculadora, pero se va acercando 🙂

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
