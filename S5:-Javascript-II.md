![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/S6/Portada/Portada.png)

# Sesión 5: Javascript

* **Tiempo**: 2h (50 + 50min)
* **Fecha**: Martes, 25-Febrero-2020 
* **Objetivos de la sesión**:
  * Seguimos aprendiendo conceptos básicos de Javascript, que nos permitan hacer las prácticas
  * Manejando variables
  * Trabajando con objetos
  * Temporizaciones
  * Arrays
  * Agrupando elementos
  

## Contenido

* [Introducción](#introducci%C3%B3n)
* [Contando clicks](#contando-clicks)  
  * [Añadiendo los clicks al párrafo](#a%C3%B1adiendo-los-clicks-al-p%C3%A1rrafo)  
* [Creando objetos](#creando-objetos)  
  * [Añadiendo un botón de decremento](#a%C3%B1adiendo-un-bot%C3%B3n-de-decremento)  
  * [Constructores](#constructores)  
* [Cronometrando con setinterval](#cronometrando-con-setinterval)  
  * [Ejemplo: cronómetro](#ejemplo-cron%C3%B3metro)  
* [Arrays](#arrays)  
* [Calculadora](#calculadora)
  * [Agrupando los botones por clase](#agrupando-los-botones-por-clase)  
  * [Estableciendo la misma función de retrollamada para todos los miembros de una clase](#estableciendo-la-misma-funci%C3%B3n-de-retrollamada-para-los-miembros-de-una-clase) 
* [El rincón friki](#el-rinc%C3%B3n-friki)
* [Descargas](#descargas)
* [Autor](#autor)
* [Créditos](#creditos)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

Aprenderemos **conceptos de javascript** mediante **ejemplos** que iremos poco a poco ampliando

## Contando clicks

Vamos a hacer un programa en javascript que lleve la **cuenta** de las veces que hacemos **click** sobre un **botón**. En el fichero **HTML** tenemos un párrafo que hace las veces de **display**, y un **botón** para incrementar el contador

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Contador 1</title>
    <script src="counter-01.js" defer>
    </script>
  </head>
  <body>
    <p id="display">0</p>
    <button type="button" id="boton">INC</button>
  </body>
</html>
```

Este es el **fichero javascript** que arrancará en cuanto el **DOM esté listo**, gracias al **atributo defer**


```javascript
//-- Contador de clicks de boton

console.log("Ejecutando JS...");

//-- Acceder a los elementos del DOM
const display = document.getElementById("display");
const boton = document.getElementById("boton");

//-- Contador de clicks
let cont = 0;

//-- Configurar retrollamada del boton
boton.onclick = () => {
  console.log("Click!");

  //-- Incrementar contador
  cont += 1;

  //-- Actualizar el display
  display.innerHTML = cont;
}
```

Primero obtenemos todos los elementos de la **interfaz gráfica** que necesitamos: el **display** y el **pulsador**. Luego definimos una **variable contador**, inicializada a **0**. Finalmente modificamos la **función de retrollamada** del botón para que cada vez que se apriete se **incremente el contador** y se introduzca su valor en el display

Lo **lanzamos** en el navegador, y tras darle cuatro veces al pulsador tendríamos lo siguiente:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S05-Javascript/contador-01.png)

Y en esta **animación** lo vemos en **acción**:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S05-Javascript/contador-02.gif)

### Añadiendo los clicks al párrafo

Haremos lo mismo que antes: un **contador de clicks**, pero ahora en vez de meter el nuevo valor machacando el que había antes, lo **añadiremos al párrafo** a continuación del anterior. Basta con usar el **operador de añadir** cadenas **+=**

```js
//-- Contador de clicks de boton

console.log("Ejecutando JS...");

//-- Acceder a los elementos del DOM
const display = document.getElementById("display");
const boton = document.getElementById("boton");

//-- Contador de clicks
let cont = 0;

//-- Configurar retrollamada del boton
boton.onclick = () => {
  console.log("Click!");

  //-- Incrementar contador
  cont += 1;

  //-- Añadir el numero al párrafo
  display.innerHTML += " " + cont;
}
```

Lo que veremos en el párrafo es similar a esto. Cada vez que hacemos click el **contador se incrementa** y se **añade** al párrafo, por lo que va **creciendo**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/S5/cont-01.png)

En esta **animación** lo vemos en acción:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/S5/cont-02.gif)

## Creando objetos

Los **objetos** en javascript son **contenedores** que almacenan pares **nombre:valor**.  Se puede tratar bien de **datos**, denominados **atributos**, o bien de **acciones** (funciones) que se denominan **métodos**

Partimos del ejemplo anterior del **contador** y lo rehacemos de la siguiente manera. Por un lado, **agrupamos** los dos elementos de la **interfaz** en el objeto **gui**. A través de gui tenemos acceso a todo lo relacionado con la interfaz gráfica, en vez que tenerlo disperson en elmentos aislados. Esto es muy cómodo porque el **objeto gui** lo podemos pasar como parámetro a otras **funciones**

Por otro lado, el elemento **contador** lo convertimos en un **objeto** que contiene por un lado su **valor** y por otro el método **inc** para incrementarlo

El **fichero HTML** sigue siendo el mismo que antes:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Contador 03</title>
    <script src="counter-03.js" defer></script>
  </head>
  <body>
    <p id="display">0</p>
    <button type="button" id="boton">INC</button>
  </body>
</html>
```

y este es el fichero **javascript**:

```js
console.log("Ejecutando JS...");

//-- Crear objeto gui, con los elementos de la interfaz gráfica
//-- Al tenerlo agrupado podemos pasarlo como parámetro o asignárselo
//-- a otro objeto
const gui = {
  display: document.getElementById("display"),
  boton: document.getElementById("boton"),
}

//-- Objeto contador: Contiene el valor y el método para incrementarse
const counter = {
  valor: 0,
  inc : function(value) {
    this.valor += value;
    gui.display.innerHTML = this.valor;
  }
}

//-- Acciones: Ligar el boton al contador
gui.boton.onclick = () => {
  counter.inc(1)
}
```

La **función de retrollamada** del botón ahora sólo tiene que llamar al método **counter.inc(1)** para incrementarlo. Hemos añadido el parámetro para poder hacer, en el siguiente ejemplo, que también se **decremente**, sin más que cambiar el parámetro por -1. El funcionamiento es exactamente igual que el del ejemplo anterior

Las **funciones en javascript** se tratan como cualquier otro **objeto**, y por tanto se pueden usar para meterlas dentro de otros objeto, en un array, pasarlo como parámetro a otra función, etc...

### Añadiendo un botón de decremento

Ahora queremos añadir un **nuevo botón** para **decrementar** el contador cada vez que se pulse. Por un lado **modificamos el HTML** para añadir el nuevo elemento:


```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Contador 04</title>
    <script src="counter-04.js" defer></script>
  </head>
  <body>
    <p id="display">0</p>
    <button type="button" id="boton_inc">INC</button>
    <button type="button" id="boton_dec">DEC</button>
  </body>
</html>
```

En el **código javascript** añadimos el nuevo elemento dentro del objeto **gui** y establecemos una **nueva función de retrollamada** que invocará a **counter.inc(-1)**. El **objeto contador queda exactamente igual**: lo hemos podido reutilizar

```js
console.log("Ejecutando JS...");

//-- Crear objeto gui, con los elementos de la interfaz gráfica
//-- Al tenerlo agrupado podemos pasarlo como parámetro o asignárselo
//-- a otro objeto
const gui = {
  display: document.getElementById("display"),
  boton_inc: document.getElementById("boton_inc"),
  boton_dec: document.getElementById("boton_dec")
}

//-- Objeto contador: Contiene el valor y el método para incrementarse
const counter = {
  valor: 0,
  inc : function(value) {
    this.valor += value;
    gui.display.innerHTML = this.valor;
  }
}

//-------- Accciones:
//-- Incrementar contador
gui.boton_inc.onclick = () => {
  counter.inc(1);
}

//-- Decrementar contador
gui.boton_dec.onclick = () =>{
  counter.inc(-1);
}
```

En la interfaz aparecen ahora los **dos botones**:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S05-Javascript/contador-03.png)

Y el nuevo **funcionamiento** se muestra en esta **animación**: incrementamos y decrementamos el contador

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S05-Javascript/contador-4.gif)

### Constructores

El **objeto contador** lo hemos declarado como un **objeto literal**: sólo hay uno. Se suele hacer así cuando hay que estructurar un elemento que es único. Sin embargo, lo normal es tener que crear **varios objetos**. Modificaremos el ejemplo anterior para tener **2 contadores**, cada uno controlado por sus 2 teclas de incremento y decremento. Los constructores se definen como **funciones**, y se crean usando la palabra reservada **new**

El fichero **HTML** es:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Contador 05</title>
    <script src="counter-05.js" defer></script>
  </head>
  <body>
    <p id="display1">0</p>
    <button type="button" id="boton_inc1">INC</button>
    <button type="button" id="boton_dec1">DEC</button>
    <p id="display2">0</p>
    <button type="button" id="boton_inc2">INC</button>
    <button type="button" id="boton_dec2">DEC</button>
  </body>
</html>
```

Y este es el nuevo **javascript**. La **función counter** es el **constructor**. Devuelve un objeto contador. Como argumento se le pasa el **display** a usar para cada contador creado. Se almacena en el interior del objecto y se usa cada vez que se llama al **método inc** para modificar su valorjs


```js
console.log("Ejecutando JS...");

//-- Crear objeto gui, con los elementos de la interfaz gráfica
//-- Al tenerlo agrupado podemos pasarlo como parámetro o asignárselo
//-- a otro objeto
const gui = {

  //-- Elementos gui del contador 1
  display1: document.getElementById("display1"),
  boton_inc1: document.getElementById("boton_inc1"),
  boton_dec1: document.getElementById("boton_dec1"),

  //-- Elementos gui del contador 2
  display2: document.getElementById("display2"),
  boton_inc2: document.getElementById("boton_inc2"),
  boton_dec2: document.getElementById("boton_dec2"),
}

//-- Constructor del objeto contador
//-- Se le pasa como parametro su display
function counter(display)
{
  this.valor = 0;

  //-- Almacenar su display
  this.display = display;

  //-- Actualizar el contador
  //-- y mostrarlo en el display
  this.inc = (value) => {
    this.valor += value;
    this.display.innerHTML = this.valor;
  }
}

//-- Crear los dos objetos contadores
const c1 = new counter(gui.display1);
const c2 = new counter(gui.display2);

//-------- Accciones:
//-- Contador 1: Incrementar contador
gui.boton_inc1.onclick = () => {
  c1.inc(1);
}

//-- Decrementar contador
gui.boton_dec1.onclick = () =>{
  c1.inc(-1);
}

//-- Contador 2: Incrementar contador
gui.boton_inc2.onclick = () => {
  c2.inc(1);
}

//-- Decrementar contador
gui.boton_dec2.onclick = () =>{
  c2.inc(-1);
}

```
Esta es la pinta que tiene la **interfaz**

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S05-Javascript/contador-05.png)

y en esta **animación** se muestra su **funcionamiento**

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S05-Javascript/contador-06.gif)

Tenemos **dos contadores** independientes, pero con su estructura definida en un **constructor único**

## Cronometrando con setInterval

En javascript podemos ejecutar **acciones temporizadas** por medio de la función **setinterval**, que llama a una función cada cierto **tiempo**

El siguiente programa se puede **probar directamente** en la **consola** de javascript del navegador. Primero definimos la funcion que queremos que se ejecute cada cierto tiempo. La podemos llamar como queramos:

```javascript
function timer() {
  console.log("Tic")
}
```

Simplemente haremos que salga un **mensaje** por la consola cada vez que se llama. Ahora la activamos con setInterval para que se ejecute cada **segundo** (1000 milisegundos)

```javascript
t1 = setInterval(timer, 1000)
```

Al hacerlo, veremos cómo la consola se actualiza **cada segundo**:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S05-Javascript/contador-07.gif)

Para **desactivarlo** hay que llamar a la **funcion clearInterval** y pasarle como argumento el **temporizador** obtenido en su creación:

```javascript
clearInterval(t1)
```

### Ejemplo: Cronómetro

Vamos a usar **setInterval** para crear un **cronómetro con dos botones**, uno para **arrancar** y otro para **parar**. Para ponerlo a cero hay que **recargar la página**. Empezamos por el **html**:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Cronometro 1</title>
    <script src="crono-01.js" defer></script>
  </head>
  <body>
    <p id="display">0</p>
    <button type="button" id="start">Start</button>
    <button type="button" id="stop">Stop</button>
  </body>
</html>
```

Sólo definimos un párrafo que hace de **display**, y los **dos botones**, identificador como **start** y **stop**. El código **javascript** es el siguiente:

```js
//-- Cronometro
console.log("Ejecuitando JS...");

//-- Elementos de la gui
const gui = {
  display : document.getElementById("display"),
  start : document.getElementById("start"),
  stop : document.getElementById("stop"),
}

//-- Objeto cronometro
const crono = {

  //-- Elemento donde mostrar el cronometro
  display : gui.display,

  //-- Tiempo
  cent : 0,  //-- Centesimas
  seg: 0,    //-- Segundos
  min: 0,    //-- Minutos

  //-- Temporizador
  timer : null,

  //-- Funcion que se ejecuta cada centesima
  tic : function() {

    //-- Incrementar en una centesima
    this.cent += 1;

    //-- 100 centésimas hacen 1 segundo
    if (this.cent == 100) {
      this.seg += 1;
      this.cent = 0;
    }

    //-- 60 segundos hacen un minuto
    if (this.seg == 60) {
      this.min = 1;
      this.seg = 0;
    }

    //-- Mostrar el valor actual
    this.display.innerHTML = this.min + ":" + this.seg + ":" + this.cent
  },

  start : function() {
    if (!this.timer) {
      //-- Lanzamos el temporizador
      this.timer = setInterval(()=>{this.tic()}, 10);
    }
  },

  stop : function() {
    if (this.timer) {
      clearInterval(this.timer);
      this.timer = null;
    }
  }

}

//-- Arranque del cronometro
gui.start.onclick = () => {
  console.log("Start!!");
  crono.start();
}

//-- Detener el cronómetro
gui.stop.onclick = () => {
  console.log("Stop!");
  crono.stop();
}

```

Creamos el objeto **gui** que contine a todos los elementos de la interfaz html: el display y los dos botones. Luego creamos el **objeto crono** que almacena las propiedades **cent**, **seg** y **min** con las centésimas, segundos y minutos transcurridos. Este objeto también almacena el **identificador del temporizador** (timer) devuelto por setInterval. Esto nos permitirá **desactivarlo**

El objeto crono tiene tres métodos: 
* **tic()**, que es el que se ejecuta cada **centésima** (10 milisegundos), y es el que recalcula el tiempo, además de actualizar el **display** con el nuevo valor
* **start()**: Arrancar el cronómetro. Se encarga de llamar a **setInterval**, pero sólo una vez. e usa el atributo timer para saber si ya estaba en marcha o no
* **stop()**: Parar el cronómetro. Se elimina el temporizador, si es que estaba lanzado

Este es un ejemplo de **funcionamiento**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/S5/crono-01.gif)

## Arrays

Los arrays nos permiten **agrupar** elementos heterogéneos, y **enumerarlos**. A diferencia de otros lenguajes, los elementos almacenados en un array pueden ser **cualquier objeto javascript**: una cadena, una función, un objecto...

Este es un ejemplo de **array de cadenas**:

```javascript
var identificador = ["display", "boton1", "boton2"];
```

Accedemos a los elementos usando su **índice**. El primer elemento es el 0. Así, el elemento identificador[0] representa a la cadena "display". El atributo **length** nos da su tamaño

Los arrays los podemos **recorrer** de diversas formas. Este ejemplo recorre los tres identificadores anteriores e imprime sus cadenas

```javascript
for (i=0; i<identificador.length; i++) {
  console.log(identificador[i])
}
```

Otras forma es con **forEach**. Es un método que invoca a la función de retrollamada para cada uno de los elementos

```javascript
function mi_funcion(value) 
{
  console.log(value);
}
identificador.forEach(mi_funcion);
```

Esto se puede poner de forma **más compacta** así:

```javascript
identificador.forEach((value) => {console.log(value)})
```

* **Más información** sobre los arrays en [El tutorial del W3School](https://www.w3schools.com/js/js_arrays.asp)

## Calculadora

Vamos a ver algunas cosas **útiles** para hacer la calculadora de la práctica 2

### Agrupando los botones por clase

Las **funciones de retrollamada** de los **botones** de la calculadora se pueden establecer como ya sabemos: asignamos un **identificador único** (id) a cada botón y utilizamos el método **document.getElementByID()** para acceder al componente

Sin embargo, en aplicaciones en las que hay **muchos botones**, este método es poco recomendable. Es mejor automatizarlo, haciendo un **bucle** que lea todos los botones y que establezca sus funciones de retrollamada

Así, todos los botones que representan **números** en nuestra calculadora, lo podemos agrupar en la **clase dígito**

Además, la **etiqueta button** permite usar el **atributo value** para asignar un valor a cada botón

En este **fichero HTML** tenemos definidos dos botones para los **dígitos** 1 y 2 respectivamente

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Prueba de Botones</title>
    <script src="botones-01.js" defer></script>
  </head>
  <body>
    <p id="display">0</p>
    <button type="button" value="1" class="digito">1</button>
    <button type="button" value="2" class="digito">2</button>
  </body>
</html>
```

Este **programa javascript**  recorre los dos botones y muestra sus valores:

```js
console.log("Ejecutando JS...");

const botones = document.getElementsByClassName("digito")

for (i=0; i<botones.length; i++) {
  console.log("Boton " + i+ "--> Valor: " + botones[i].value);
}
```

Al **ejecutarlo**, vemos en la **consola** sus valores:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/S5/botones-01.png)

### Estableciendo la misma función de retrollamada para los miembros de una clase

Ahora que sabemos recorrer todos los elementos de la misma clase, basta con **establecer la función de retrollamada** dentro del **bucle**. Así conseguimos que se llame a esa función cuando se pulse cualquier de los botones de la misma clase

La **función de retrollamada** del evento **click** recibe el **argumento ev**, que tiene una **propiedad** llamada **target** que es el botón que ha sido pulsado. Invocamos a la **función digito()** pasándole el valor del botón, obtenido de **ev.target.value**

```js
console.log("Ejecutando JS...");

const botones = document.getElementsByClassName("digito")

//-- Función de retrollamada de los botones
//-- botones de la clase dígito
function digito(value)
{
  console.log("Valor: " + value);
}

for (i=0; i<botones.length; i++) {

  //-- Establecer la funcion de llamada del boton i
  //-- El parámetro ev.target contiene el boton
  //-- que ha recibido el click
  botones[i].onclick = (ev) => {
    digito(ev.target.value)
  }
}
```

Al ejecutarlo se muestra en la **consola** el valor del botón apretado

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/S5/botones-02.png)

Lo interesante de este método, es que ahora podemos **añadir otro botón** de la misma clase dígito en el **HTML** y se mostrará también su valor en la consola **sin modificar** el programa **javascript**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Prueba de Botones</title>
    <script src="botones-02.js" defer></script>
  </head>
  <body>
    <p id="display">0</p>
    <button type="button" value="1" class="digito">1</button>
    <button type="button" value="2" class="digito">2</button>
    <button type="button" value="3" class="digito">3</button>
  </body>
</html>
```

Simplemente hemos añadido un nuevo botón en el HTML. Ahora **recargamos** la página y probamos:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/S5/botones-03.png)

# Descarga
* Transparencias de la asigntura de Tecnologías web de la **Universidad de Alicante**
  * [Introducción a Javascript](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/downloads/intro%20a%20js.pdf)
  * [Javascript DOM](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/downloads/javascript-dom.pdf)
  * [Javascript eventos](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/downloads/js%20eventos.pdf)

# El rincón Friki

* Calcando diseños con Inkscape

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
