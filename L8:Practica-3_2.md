![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L07/Portada/Portada.png)

# Sesión Laboratorio 8: Práctica 3-2

* **Tiempo**: 2h
* **Fecha**: Jueves, 19 de Marzo de 2020
* **Objetivos de la sesión**:
  * Lectura de eventos del teclado
  * Movimiento de la raqueta Izquierda
  * Reorganización del código
  
## Contenido

* [Manejando las teclas](#manejando-las-teclas)  
  * [Ejemplo 1: Detectando una tecla](#ejemplo-1-detectando-una-tecla)  
  * [Ejemplo 2: Detectando pulsaciones y liberaciones de teclas](#ejemplo-2-detectando-pulsaciones-y-liberaciones-de-teclas)  
  * [Pong: haciendo el saque con la tecla ESPACIO](#pong-haciendo-el-saque-con-la-tecla-espacio)  
* [Movimiento de la raqueta con las teclas](#movimiento-de-la-raqueta-con-las-teclas)  
* [Rebote de la bola en la raqueta](#rebote-de-la-bola-en-la-raqueta)  
* [Organizando el código](#organizando-el-c%C3%B3digo)  
  * [Agrupar las propiedades de cada objeto](#agrupar-las-propiedades-de-cada-objeto)  
  * [Separar en funciones específicas para cada objeto](#separar-en-funciones-espec%C3%ADficas-para-cada-objeto) 
  * [La clase Bola](#la-clase-bola)  
  * [La clase Raqueta](#la-clase-raqueta)  
* TODO
* [Ejercicios](#ejercicios)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

Partiremos de la última versión del pong de la sesión anterior, aunque seguramente tú ya tendrás una más actualizada. Añadiremos el **movimiento de la raqueta izquierda** con las teclas, el **rebote de la bola** y luego haremos una **primera reorganización del código**

## Manejando las teclas

Todas las **teclas** que se aprietan en la ventana del navegador se pueden detectar desde nuestros programas en javascript accediendo al objeto **window**

Hay dos eventos relacionados con las teclas: **keydown**, cuando se aprieta la tecla y **keyup** cuando se suleta. Así, para que se ejecute un **función de retrollamada** al apretarse una tecla cambiamos el manejador **window.onkeydown**

### Ejemplo 1: Detectando una tecla

En este ejemplo se **cambia el color del fondo** de la página cada vez que se aprieta la **tecla ESPACIO**. El color se modifica al cambiar la activación de la **clase color** 

* Fichero **teclas-01.html:**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Teclas 01</title>
    <script src="teclas-01.js" defer></script>
    <link rel="stylesheet" href="teclas-01.css">
  </head>
  <body>
    <p>Pulsa la tecla ESPACIO</p>
  </body>
</html>
```

* Fichero **teclas-01.css**:

```css
/*
   Clase color. Cambiar el color
   del fondo
*/
.color {
  background: lightblue;
}
```

* Fichero **teclas-01.js**:

```js
console.log("Ejecutando JS...");

//-- Acceder al cuerpo del documento HTML
//-- Es el primer elemento, porque sólo hay un cuerpo
body = document.getElementsByTagName('body')[0]

//-- Funcion de retrollamada de tecla pulsada
window.onkeydown = (e) => {
  
  //-- Comprobar si la tecla es un espacio
  if (e.key == ' ') {

    //-- Cambiar la activación de la clase color
    body.classList.toggle("color");
  }
}
```
Observa cómo para acceder al **cuerpo** estamos usando el método **getElementsByTagName()**. Devuelve un array con **todos los elementos del DOM** cuya etiqueta es el nombre pasado como argumento. También lo podríamos haber hecho como hasta ahora: identificando el cuerpo y llamando a getElementsById()

La tecla pulsada se detecta comprobando el valor de la propiedad **e.key**. Si es igual a un espacio ' ' entonces cambiamos el color

Fíjate en el método **classList.toggle("color")** aplicado sobre body. La primera vez que se llama, añade el **elemento body** a la **clase css "color"**, por lo que el navegador le aplica las propiedades de esa clase: pone el **fondo azul**. La siguiente vez que se llame hace lo contrario: saca a body de la clase color, y el navegador aplica el estilo por defecto, que es sin color de fondo

En esta **animación** se muestra en funcionamiento. Al apretar la tecla ESPACIO cambia de color el fondo, entre blanco y azul claro

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L08/teclas-01.gif)

### Ejemplo 2: Detectando pulsaciones y liberaciones de teclas

Las **teclas** tienen asignado un **nombre** y un **código**, accesibles a través de las propiedades **e.key** y **e.KeyCode**. Además de detectar cuándo se ha **pulsado una tecla**, también podemos detectar cuándo se **ha liberado**. Esto nos será muy útil para un mejor control de las raqueas del pong

En este **ejemplo** se muestra en un párrafo la información de la tecla pulsada: su nombre y su código, y se elimina en cuanto se libera. Este es su **funcionamiento**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L08/teclas-02.gif)

* Fichero **teclas-02.html**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Teclas 2</title>
    <script src="teclas-02.js" defer></script>
  </head>
  <body>
    <p>Pulsa una tecla</p>
    <p id="display"></p>
  </body>
</html>
```

* Fichero: **teclas-02.js**

```js
console.log("Ejecutando JS...");

const display = document.getElementById("display");

//-- Tecla pulsada: Mostrar su información
window.onkeydown = (e)=> {
  display.innerHTML = `Tecla: ${e.key}. Código: ${e.keyCode}`
}

//-- Tecla liberada: Borrar el párrafo
window.onkeyup = (e) => {
  display.innerHTML = ""
}
```
### Pong: Haciendo el saque con la tecla ESPACIO

Partimos de la **última versión** del PONG que teníamos en la sesión anterior. Sustituiremos el **botón de saque** por la **tecla ESPACIO**. Al apretarla, la bola comenzará a moverse. Así es como nos queda:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L08/pong-01.gif)

El **fichero HTML** es similar, pero quitando el botón y colocando un párrafo indicando que se pulse el ESPACIO para sacar

* Fichero **pong-11.html**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <link rel="stylesheet" href="pong.css">
    <script src="pong-11.js" defer></script>
    <title>PONG 11</title>
  </head>
  <body>
    <h1>PONG!</h1>
    <canvas id="canvas" width="600" height = "400"></canvas>
    <p>Pulsa ESPACIO para sacar</p>
  </body>
</html>
```

En el **fichero javascript** hay que añadir la **función de retrollamada** del teclado. Usamos un *case* porque añadiremos más teclas en las siguientes versiones:

```js
//-- Retrollamada de las teclas
window.onkeydown = (e) => {

  //-- Según la tecla se hace una cosa u otra
  switch (e.key) {

    //-- Tecla ESPACIO: Saque
    case " ":
      bola_x = 50;
      bola_vx = 6;
  }
}
```
Por comodida para hacer las pruebas, aquí está el fichero completo:

* Fichero: **pong-11.js**

```js
console.log("Ejecutando JS...");

//-- Obtener el objeto canvas
const canvas = document.getElementById("canvas");

//-- Sus dimensiones las hemos fijado en el fichero
//-- HTML. Las imprimimos en la consola
console.log(`canvas: Anchura: ${canvas.width}, Altura: ${canvas.height}`);

//-- Obtener el contexto para pintar en el canvas
const ctx = canvas.getContext("2d");

//-- Variables para la bola
let bola_x = 50;
let bola_vx = 0;

//-- Pintar todos los objetos en el canvas
function draw() {

  //----- Dibujar la Bola
  ctx.beginPath();
  ctx.fillStyle='white';

  //-- x,y, anchura, altura
  ctx.rect(bola_x, 200, 10, 10);
  ctx.fill();

  //------- Dibujar las raquetas
  ctx.beginPath();
  ctx.fillStyle='white';

  //-- Raqueta izquierda
  ctx.rect(50, 100, 10, 40);

  //-- Raqueta derecha
  ctx.rect(540, 300, 10, 40);

  //-- Pintar!
  ctx.fill();

  //--------- Dibujar la red
  ctx.beginPath();

  //-- Estilo de la linea: discontinua
  //-- Trazos de 10 pixeles, y 10 de separacion
  ctx.setLineDash([10, 10]);
  ctx.strokeStyle = 'white';
  ctx.lineWidth = 2;
  //-- Punto superior de la linea. Su coordenada x está en la mitad
  //-- del canvas
  ctx.moveTo(canvas.width/2, 0);

  //-- Dibujar hasta el punto inferior
  ctx.lineTo(canvas.width/2, canvas.height);
  ctx.stroke();

  //------ Dibujar el tanteo
  ctx.font = "100px Arial";
  ctx.fillStyle = "white";
  ctx.fillText("0", 200, 80);
  ctx.fillText("1", 340, 80);
}

//---- Bucle principal de la animación
function animacion()
{

  //-- Actualizar las posiciones de los objetos móviles

  //-- Comprobar si la bola ha alcanzado el límite derecho
  //-- Si es así, se cambia de signo la velocidad, para
  // que "rebote" y vaya en el sentido opuesto
  if (bola_x >= canvas.width) {
    //-- Hay colisión. Cambiar el signo de la bola
    bola_vx = bola_vx * -1;
  }

  //-- Actualizar coordenada x de la bola, en funcion de
  //-- su velocidad
  bola_x += bola_vx;

  //-- Borrar la pantalla
  ctx.clearRect(0,0, canvas.width, canvas.height);

  //-- Dibujar el nuevo frame
  draw();
}

//-- Arrancar la animación
setInterval(()=>{
  animacion();
},16);

//-- Retrollamada de las teclas
window.onkeydown = (e) => {

  //-- Según la tecla se hace una cosa u otra
  switch (e.key) {

    //-- Tecla ESPACIO: Saque
    case " ":
      bola_x = 50;
      bola_vx = 6;
  }
}
```

## Movimiento de la raqueta con las teclas

Vamos a implementar el **movimiento de la raqueta izquierda**. Usaremos por ejemplo las **teclas 'q'** para ir hacia **arriba** y **'a'** para **bajar**. Cuando no hay ninguna tecla pulsada, la raqueta estará **parada**

En esta **animación** se muestra el resultado final y después comentamos el código 

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L08/pong-02.gif)

**No se detectan** todavía los **impactos** entre la raqueta y la bola, por eso la bola atraviesa la raqueta

Para implementar la raqueta, seguimos el mismo procedimiento que la bola. Necesitamos crear **variables** para contener sus **coordenadas x,y** y otra para su **velocidad**. La raqueta al menos tendrá **tres velocidades**: hacia arriba (negativa), hacia abajo (positiva) y cero (parada) 

```js
//-- Variables para la raqueta izquierda
let raqI_x = 50;
let raqI_y = 100;
let raqI_v = 0;  //-- Velocidad
```

Dentro de la **función draw()**, ahora ya no dibujamos la raqueta en una posición constante, sino en la determianda por sus **variables de coordenada**: raqI_x y raqI_y

```js
//...
//-- Raqueta izquierda
  ctx.rect(raqI_x, raqI_y, 10, 40);
//...
```

En la **función aminacion()** actualizamos la posición de la raqueta en función de su **velocidad**. Si la velociad es cero, su coordenada y No variará

```js
//-- Actualizar la raqueta con la velocidad actual
  raqI_y += raqI_v;
```

En la función de retrollamada **onkeydown()** implementamos el movimiento con las teclas "a" y "q". Para que la raqueta se mueva sólo hay que darle su **velocidad**. Si es positiva irá hacia abajo y si es negativa hacia arriba

```js
//-- Retrollamada de las teclas
window.onkeydown = (e) => {

  switch (e.key) {
    case "a":
      raqI_v = 3;
      break;
    case "q":
      raqI_v = -3;
      break;
    case " ":
      bola_x = 50;
      bola_vx = 6;
    default:
  }
}
```

Y por último, cuando alguna de sus teclas, 'a' o 'q' se **deje de pulsar**, habrá que hacer que la raqueta se **pare**, dándole la **velocidad cero**. Eso lo implementamos en la función de retrollamada **window.onkeyup**

```js
//-- Retrollamada de la liberacion de teclas
window.onkeyup = (e) => {
  if (e.key == "a" || e.key == "q"){
    //-- Quitar velocidad de la raqueta
    raqI_v = 0;
  }
}
```

## Rebote de la bola en la raqueta

Cuando la **bola** alcance **la raqueta**, deberá **cambiar de signo** su velocidad de forma que saldrá disparada en la **direción opuesta**. Una vez implementado este comportamiento, **¡ya podemos jugar al frontón!**. Aunque de momento sólo en una dimensión

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L08/pong-03.gif)

Para **implementar el rebote** hay que añadir la **condición de colisión** entre la bola y la raqueta en la función de **animacion()**. La condición se evalúa de manera independiente para el eje horizontal y para el vertical

En el **eje horizontal** (x) comprobamos si la **componente x** de la bola (bola_x) está **dentro de la raqueta**, es decir, si **bola_x** pertenece al intervalo **[raqI_x, raqI_x + 10]**, ya que la anchura de la raqueta es de 10 píxeles

Y lo mismo para el **eje vertical**: comprobamos que la **componente y** de la bola (bola_y) pertenezca al intervalo **[raqI_y, raqI_y + 40]**, ya que la **altura** de la raqueta es de 40 píxeles

Este es el código a añadir en la función de **animación**:

```js
//-- Comprobar si hay colisión con la raqueta izquierda
  if (bola_x >= raqI_x && bola_x <=(raqI_x+10) &&
      bola_y >= raqI_y && bola_y <=(raqI_y+40)) {
    bola_vx = bola_vx * -1;
  }
```

Este es el código completo, para probarlo

* Fichero **pong-13.js**:

```js
console.log("Ejecutando JS...");

//-- Obtener el objeto canvas
const canvas = document.getElementById("canvas");

//-- Sus dimensiones las hemos fijado en el fichero
//-- HTML. Las imprimimos en la consola
console.log(`canvas: Anchura: ${canvas.width}, Altura: ${canvas.height}`);

//-- Obtener el contexto para pintar en el canvas
const ctx = canvas.getContext("2d");

//-- Variables para la bola
let bola_x = 100;
let bola_y = 200;
let bola_vx = 0;

//-- Variables para la raqueta izquierda
let raqI_x = 50;
let raqI_y = 100;
let raqI_v = 0;  //-- Velocidad

//-- Pintar todos los objetos en el canvas
function draw() {

  //----- Dibujar la Bola
  ctx.beginPath();
  ctx.fillStyle='white';

  //-- x,y, anchura, altura
  ctx.rect(bola_x, bola_y, 10, 10);
  ctx.fill();

  //------- Dibujar las raquetas
  ctx.beginPath();
  ctx.fillStyle='white';

  //-- Raqueta izquierda
  ctx.rect(raqI_x, raqI_y, 10, 40);

  //-- Raqueta derecha
  ctx.rect(540, 300, 10, 40);

  //-- Pintar!
  ctx.fill();

  //--------- Dibujar la red
  ctx.beginPath();

  //-- Estilo de la linea: discontinua
  //-- Trazos de 10 pixeles, y 10 de separacion
  ctx.setLineDash([10, 10]);
  ctx.strokeStyle = 'white';
  ctx.lineWidth = 2;
  //-- Punto superior de la linea. Su coordenada x está en la mitad
  //-- del canvas
  ctx.moveTo(canvas.width/2, 0);

  //-- Dibujar hasta el punto inferior
  ctx.lineTo(canvas.width/2, canvas.height);
  ctx.stroke();

  //------ Dibujar el tanteo
  ctx.font = "100px Arial";
  ctx.fillStyle = "white";
  ctx.fillText("0", 200, 80);
  ctx.fillText("1", 340, 80);
}

//---- Bucle principal de la animación
function animacion()
{

  //-- Actualizar las posiciones de los objetos móviles

  //-- Actualizar la raqueta con la velocidad actual
  raqI_y += raqI_v;

  //-- Comprobar si la bola ha alcanzado el límite derecho
  //-- Si es así, se cambia de signo la velocidad, para
  // que "rebote" y vaya en el sentido opuesto
  if (bola_x >= canvas.width) {
    //-- Hay colisión. Cambiar el signo de la bola
    bola_vx = bola_vx * -1;
  }

  //-- Comprobar si hay colisión con la raqueta izquierda
  if (bola_x >= raqI_x && bola_x <=(raqI_x+10) &&
      bola_y >= raqI_y && bola_y <=(raqI_y+40)) {
    bola_vx = bola_vx * -1;
  }

  //-- Actualizar coordenada x de la bola, en funcion de
  //-- su velocidad
  bola_x += bola_vx;

  //-- Borrar la pantalla
  ctx.clearRect(0,0, canvas.width, canvas.height);

  //-- Dibujar el nuevo frame
  draw();
}

//-- Arrancar la animación
setInterval(()=>{
  animacion();
},16);

//-- Retrollamada de las teclas
window.onkeydown = (e) => {

  switch (e.key) {
    case "a":
      raqI_v = 3;
      break;
    case "q":
      raqI_v = -3;
      break;
    case " ":
      bola_x = 100;
      bola_vx = 6;
    default:
  }
}

//-- Retrollamada de la liberacion de teclas
window.onkeyup = (e) => {
  if (e.key == "a" || e.key == "q"){
    //-- Quitar velocidad de la raqueta
    raqI_v = 0;
  }

}
```

* Fichero: **pong-13.html**:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <link rel="stylesheet" href="pong.css">
    <script src="pong-13.js" defer></script>
    <title>PONG 13</title>
  </head>
  <body>
    <h1>PONG!</h1>
    <canvas id="canvas" width="600" height = "400"></canvas>
    <p>Pulsa ESPACIO para sacar</p>
    <p>Teclas q y a: Mover raqueta izquierda</p>
  </body>
</html>
```

## Organizando el código

Lo que hemos hecho hasta ahora es un **borrador de código**, que nos ha permitido aprender y comprender mejor el problema que estamos solucionando. Pero... es un código un **mal organizado** y **poco reutilizable**. Una buena forma de saber si nuestro código **se puede mejorar**, es hacernos algunas **preguntas**:

* **¿Cómo podría añadir una raqueta nueva?**. Tal y como está código ahora, básicamente habría que hacer un copy&paste de diferentes partes, y cambiar la variable raqI (raqueta izquierda) por raqD (raqueta derecha). Si tenemos que hacer copy & paste, significa que se puede **generalizar**. Lo ideal sería poder ampliarlo fácilmente, sin hacer este copy & paste

* **¿Cómo podría añadir una segunda bola en movimiento?**. Lo mismo. Tal y como está ahora habría que hacer copy&paste. Esto se puede generalizar

* **¿Cómo podría reutilizar la bola en otro juego?**. Habría que navegador por el código sacando partes de la bola de aquí y de allá, e integrarlas en el nuevo juego. Lo ideal sería poder usar la bola en otro juego, muy fácilmente

Vamos a ir **reorganizando** el código, paso a paso

### Agrupar las propiedades de cada objeto

Lo primero es **localizar los objetos principales** de nuestro código. En el caso del pong es muy fácil. Hay dos objetos muy claros: la **bola** y las **raquetas**

Cada objeto tiene sus **propiedades**: posición, velocidad, valores iniciales, tamaño, constantes... Para cada objeto recopilamos **todas sus propiedad** y las centralizamos bajo un único nombre

Así, para nuestra **bola**, el objeto con todas las propiedades que estamos usando hasta el momento quedaría así:

```js
//-- Objeto: Bola
const bola = {

  //-- Constante: Tamaño de la bola
  size : 5,

  //-- Contante: Posicion inicial de la bola
  x_ini : 100,
  y_ini : 200,

  //-- Posicion generica de la bola
  x : 0,
  y : 0,

  //-- Velocidad inicial de la bola
  vx_ini : 6,
  vy_ini : 3,

  //-- Velocidad genérica de la bola
  //-- Inicialmente a cero
  vx : 0,
  vy : 0,
}
```

Y lo mismo para el objeto **raqueta izquierda**:

```js
//-- Objeto raqueta
const raqI = {
  //-- Constante: Tamaño de la raqueta
  width : 10,
  height: 40,

  //-- Constante: Posicion inicial
  x_ini : 50,
  y_ini : 100,

  //-- Constante: Velocidad
  v_ini : 3,

  //-- Velocidad (variable)
  v : 0,
}
```

El resto del código lo **modificamos** para usar los **nuevo objetos**. La funcionalidad seguirá siendo la misma que teníamos antes, pero ahora está todo más **centralizado** y **organizado**. Así, por ejemplo, si queremos cambiar las dimensiones de la raqueta, sólo hay que modificar las constantes width y height del objeto raqI  (raqI.width y raqI.height)

* Fichero **pong-14.js**:

```js
console.log("Ejecutando JS...");

//-- Obtener el objeto canvas
const canvas = document.getElementById("canvas");

//-- Sus dimensiones las hemos fijado en el fichero
//-- HTML. Las imprimimos en la consola
console.log(`canvas: Anchura: ${canvas.width}, Altura: ${canvas.height}`);

//-- Obtener el contexto para pintar en el canvas
const ctx = canvas.getContext("2d");

//-- Objeto: Bola
const bola = {

  //-- Constante: Tamaño de la bola
  size : 5,

  //-- Contante: Posicion inicial de la bola
  x_ini : 100,
  y_ini : 200,

  //-- Posicion generica de la bola
  x : 0,
  y : 0,

  //-- Velocidad inicial de la bola
  vx_ini : 6,
  vy_ini : 3,

  //-- Velocidad genérica de la bola
  //-- Inicialmente a cero
  vx : 0,
  vy : 0,
}

//-- Objeto raqueta
const raqI = {
  //-- Constante: Tamaño de la raqueta
  width : 10,
  height: 40,

  //-- Constante: Posicion inicial
  x_ini : 50,
  y_ini : 100,

  //-- Constante: Velocidad
  v_ini : 3,

  //-- Velocidad (variable)
  v : 0,
}

//-- Pintar todos los objetos en el canvas
function draw() {

  //----- Dibujar la Bola
  ctx.beginPath();
  ctx.fillStyle='white';

  //-- x,y, anchura, altura
  ctx.rect(bola.x, bola.y, bola.size, bola.size);
  ctx.fill();

  //------- Dibujar las raquetas
  ctx.beginPath();
  ctx.fillStyle='white';

  //-- Raqueta izquierda
  ctx.rect(raqI.x, raqI.y, raqI.width, raqI.height);

  //-- Raqueta derecha
  ctx.rect(540, 300, 10, 40);

  //-- Pintar!
  ctx.fill();

  //--------- Dibujar la red
  ctx.beginPath();

  //-- Estilo de la linea: discontinua
  //-- Trazos de 10 pixeles, y 10 de separacion
  ctx.setLineDash([10, 10]);
  ctx.strokeStyle = 'white';
  ctx.lineWidth = 2;
  //-- Punto superior de la linea. Su coordenada x está en la mitad
  //-- del canvas
  ctx.moveTo(canvas.width/2, 0);

  //-- Dibujar hasta el punto inferior
  ctx.lineTo(canvas.width/2, canvas.height);
  ctx.stroke();

  //------ Dibujar el tanteo
  ctx.font = "100px Arial";
  ctx.fillStyle = "white";
  ctx.fillText("0", 200, 80);
  ctx.fillText("1", 340, 80);
}

//---- Bucle principal de la animación
function animacion()
{

  //-- Actualizar las posiciones de los objetos móviles

  //-- Actualizar la raqueta con la velocidad actual
  raqI.y += raqI.v;

  //-- Comprobar si la bola ha alcanzado el límite derecho
  //-- Si es así, se cambia de signo la velocidad, para
  // que "rebote" y vaya en el sentido opuesto
  if (bola.x >= canvas.width) {
    //-- Hay colisión. Cambiar el signo de la bola
    bola.vx = bola.vx * -1;
  }

  //-- Comprobar si hay colisión con la raqueta izquierda
  if (bola.x >= raqI.x && bola.x <=(raqI.x + raqI.width) &&
      bola.y >= raqI.y && bola.y <=(raqI.y + raqI.height)) {
    bola.vx = bola.vx * -1;
  }

  //-- Actualizar coordenada x de la bola, en funcion de
  //-- su velocidad
  bola.x += bola.vx;

  //-- Borrar la pantalla
  ctx.clearRect(0,0, canvas.width, canvas.height);

  //-- Dibujar el nuevo frame
  draw();
}

//-- Inicializa la bola: A su posicion inicial
bola.x = bola.x_ini;
bola.y = bola.y_ini;

//-- Inicializar la raqueta a su posicion inicial
raqI.x = raqI.x_ini;
raqI.y = raqI.y_ini;

//-- Arrancar la animación
setInterval(()=>{
  animacion();
},16);

//-- Retrollamada de las teclas
window.onkeydown = (e) => {

  switch (e.key) {
    case "a":
      raqI.v = raqI.v_ini;
      break;
    case "q":
      raqI.v = raqI.v_ini * -1;
      break;
    case " ":
      bola.x = bola.x_ini;
      bola.vx = bola.vx_ini;
    default:
  }
}

//-- Retrollamada de la liberacion de teclas
window.onkeyup = (e) => {
  if (e.key == "a" || e.key == "q"){
    //-- Quitar velocidad de la raqueta
    raqI.v = 0;
  }

}
```

### Separar en funciones específicas para cada objeto

Además de las propiedades, cada **objeto** realiza **acciones**. Estas acciones las codificamos explícitamente en **funciones** de ese objeto. Así, en la bola, se pueden realizar las siguientes acciones: Dibujar la bola, actualizar su posición, inicializarla...

Estas serían las funciones con las **acciones** para la **bola**:

```js
function bola_draw()
{
  //----- Dibujar la Bola
  ctx.beginPath();
  ctx.fillStyle='white';

  //-- x,y, anchura, altura
  ctx.rect(bola.x, bola.y, bola.size, bola.size);
  ctx.fill();
}

function bola_init()
{
  //-- Inicializa la bola: A su posicion inicial
  bola.x = bola.x_ini;
  bola.y = bola.y_ini;
}

function bola_update()
{
  bola.x += bola.vx;
  bola.y += bola.vy;
}
```

Y estas las **acciones** para la **raqueta izquierda**: 

```js
function raqI_init()
{
  raqI.x = raqI.x_ini;
  raqI.y = raqI.y_ini;
}

function raqI_update()
{
  raqI.y += raqI.v;
}

function raqI_draw()
{
  //------- Dibujar las raquetas
  ctx.beginPath();
  ctx.fillStyle='white';

  //-- Raqueta izquierda
  ctx.rect(raqI.x, raqI.y, raqI.width, raqI.height);

  //-- Pintar!
  ctx.fill();
}
```
Desde el resto del código llamamos a estas funciones. Para que sea más fácil el seguimiento, aquí está el código completo:

* Fichero **pong-15.js**:

```js
console.log("Ejecutando JS...");

//-- Obtener el objeto canvas
const canvas = document.getElementById("canvas");

//-- Sus dimensiones las hemos fijado en el fichero
//-- HTML. Las imprimimos en la consola
console.log(`canvas: Anchura: ${canvas.width}, Altura: ${canvas.height}`);

//-- Obtener el contexto para pintar en el canvas
const ctx = canvas.getContext("2d");

//-- Objeto: Bola
const bola = {

  //-- Constante: Tamaño de la bola
  size : 5,

  //-- Contante: Posicion inicial de la bola
  x_ini : 100,
  y_ini : 200,

  //-- Posicion generica de la bola
  x : 0,
  y : 0,

  //-- Velocidad inicial de la bola
  vx_ini : 6,
  vy_ini : 3,

  //-- Velocidad genérica de la bola
  //-- Inicialmente a cero
  vx : 0,
  vy : 0,
}

function bola_draw()
{
  //----- Dibujar la Bola
  ctx.beginPath();
  ctx.fillStyle='white';

  //-- x,y, anchura, altura
  ctx.rect(bola.x, bola.y, bola.size, bola.size);
  ctx.fill();
}

function bola_init()
{
  //-- Inicializa la bola: A su posicion inicial
  bola.x = bola.x_ini;
  bola.y = bola.y_ini;
}

function bola_update()
{
  bola.x += bola.vx;
  bola.y += bola.vy;
}

//-- Objeto raqueta
const raqI = {
  //-- Constante: Tamaño de la raqueta
  width : 10,
  height: 40,

  //-- Constante: Posicion inicial
  x_ini : 50,
  y_ini : 100,

  //-- Constante: Velocidad
  v_ini : 3,

  //-- Velocidad (variable)
  v : 0,
}

function raqI_init()
{
  raqI.x = raqI.x_ini;
  raqI.y = raqI.y_ini;
}

function raqI_update()
{
  raqI.y += raqI.v;
}

function raqI_draw()
{
  //------- Dibujar las raquetas
  ctx.beginPath();
  ctx.fillStyle='white';

  //-- Raqueta izquierda
  ctx.rect(raqI.x, raqI.y, raqI.width, raqI.height);

  //-- Pintar!
  ctx.fill();
}

//-- Pintar todos los objetos en el canvas
function draw() {

  //----- Dibujar la Bola
  bola_draw();

  //-- Dibunar la raqueta izquierda
  raqI_draw();

  //------- Dibujar la raqueta derecha
  ctx.beginPath();
  ctx.fillStyle='white';

  //-- Raqueta derecha
  ctx.rect(540, 300, 10, 40);

  //-- Pintar!
  ctx.fill();

  //--------- Dibujar la red
  ctx.beginPath();

  //-- Estilo de la linea: discontinua
  //-- Trazos de 10 pixeles, y 10 de separacion
  ctx.setLineDash([10, 10]);
  ctx.strokeStyle = 'white';
  ctx.lineWidth = 2;
  //-- Punto superior de la linea. Su coordenada x está en la mitad
  //-- del canvas
  ctx.moveTo(canvas.width/2, 0);

  //-- Dibujar hasta el punto inferior
  ctx.lineTo(canvas.width/2, canvas.height);
  ctx.stroke();

  //------ Dibujar el tanteo
  ctx.font = "100px Arial";
  ctx.fillStyle = "white";
  ctx.fillText("0", 200, 80);
  ctx.fillText("1", 340, 80);
}

//---- Bucle principal de la animación
function animacion()
{

  //-- Actualizar las posiciones de los objetos móviles

  //-- Actualizar la raqueta con la velocidad actual
  raqI_update();


  //-- Comprobar si la bola ha alcanzado el límite derecho
  //-- Si es así, se cambia de signo la velocidad, para
  // que "rebote" y vaya en el sentido opuesto
  if (bola.x >= canvas.width) {
    //-- Hay colisión. Cambiar el signo de la bola
    bola.vx = bola.vx * -1;
  }

  //-- Comprobar si hay colisión con la raqueta izquierda
  if (bola.x >= raqI.x && bola.x <=(raqI.x + raqI.width) &&
      bola.y >= raqI.y && bola.y <=(raqI.y + raqI.height)) {
    bola.vx = bola.vx * -1;
  }

  //-- Actualizar coordenada x de la bola, en funcion de
  //-- su velocidad
  bola_update()

  //-- Borrar la pantalla
  ctx.clearRect(0,0, canvas.width, canvas.height);

  //-- Dibujar el nuevo frame
  draw();
}

//-- Inicializa la bola: A su posicion inicial
bola_init();

//-- Inicializar la raqueta a su posicion inicial
raqI_init();

//-- Arrancar la animación
setInterval(()=>{
  animacion();
},16);

//-- Retrollamada de las teclas
window.onkeydown = (e) => {

  switch (e.key) {
    case "a":
      raqI.v = raqI.v_ini;
      break;
    case "q":
      raqI.v = raqI.v_ini * -1;
      break;
    case " ":
      //-- Llevar bola a su posicion incicial
      bola_init();

      //-- Darle velocidad
      bola.vx = bola.vx_ini;
    default:
  }
}

//-- Retrollamada de la liberacion de teclas
window.onkeyup = (e) => {
  if (e.key == "a" || e.key == "q"){
    //-- Quitar velocidad de la raqueta
    raqI.v = 0;
  }
}
```

### La clase Bola

Ya lo tenemos listo para poder **reutilizar** la **bola** en otros proyectos, y terminar de organizarlo. Precisamete los **objetos** se usan para **aglutinar** tanto las **propiedades** como **las acciones**. Estas últimas reciben el nombre de **métodos**. La funcionalidad es la misma, pero ahora todo está metido dentro del objeto bola, en vez de estar en funciones y variables separadas. Y ese objeto bola nos lo podemos llevar fácilmente a otros proyectos, o crear arrays bolas, para tener muchas bolas moviéndose a la vez

Todo eso lo definimos con que llamamos una **Clase**. Es una **plantilla** que indica **las propiedades** y los **métodos** que tendrán los objetos de esa clase

Esta clase se puede declarar dentro del mismo fichero, pero para mostrar más claramente cómo esta **nueva organización** nos permite **reutilizar los objetos**, la vamos a crear en un **fichero separado**:

* Fichero: **bola.js**

```js
class Bola {
  constructor(ctx) {
    //-- Guardar el contexto de dibujo
    this.ctx = ctx;

    //-- Constante: Tamaño de la bola
    this.size = 5;

    //-- Contante: Posicion inicial de la bola
    this.x_ini = 100;
    this.y_ini = 200;

    //-- Posicion generica de la bola
    this.x = 0;
    this.y = 0;

    //-- Velocidad inicial de la bola
    this.vx_ini = 6;
    this.vy_ini = 3;

    //-- Velocidad genérica de la bola
    //-- Inicialmente a cero
    this.vx = 0;
    this.vy = 0;

    //-- Inicializar
    this.init();
  }

  draw() {
    //----- Dibujar la Bola
    this.ctx.beginPath();
    this.ctx.fillStyle='white';

    //-- x,y, anchura, altura
    this.ctx.rect(this.x, this.y, this.size, this.size);
    this.ctx.fill();
  }

  init() {
    //-- Inicializa la bola: A su posicion inicial
    this.x = this.x_ini;
    this.y = this.y_ini;
  }

  update() {
    this.x += this.vx;
    this.y += this.vy;
  }
}
```

El método **constructor()** es uno especial de las clases, que se ejecuta cada vez que se **crea** un **objeto nuevo**. En el caso de los objetos bola, como se tienen que dibujar en un cavas, le pasamos al constructor como argumento el **contexto de dibujo** (ctx)

La palabra reservada **this** significa: este objeto. Así, **this.x**, significa: "La propiedad x de ESTE objeto". Se usa cuando estamos definiendo los objetos

Ahora, para crear una **bola nueva**, sólo hay que ejecutar esta instrucción, pasando como argumento el **contexto del dibujo** del canvas:

```js
const bola = new Bola(ctx)
```

Desde el **fichero HTML** cargamos primero el fichero que define la **clase Bola**, y luego el programa principal del juego. **No** es necesario utiliza el atributo **defer** con el fichero **bola.js**, ya que sólo define la clase Bola, pero no ejecuta nada

* Fichero **pong-16.html**:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <link rel="stylesheet" href="pong.css">
    <script src="bola.js"></script>
    <script src="pong-16.js" defer></script>
    <title>PONG 16</title>
  </head>
  <body>
    <h1>PONG!</h1>
    <canvas id="canvas" width="600" height = "400"></canvas>
    <p>Pulsa ESPACIO para sacar</p>
    <p>Teclas q y a: Mover raqueta izquierda</p>
  </body>
</html>
```

Y el **programa principal** del pong nos queda ahora así:

* Fichero **pong-16.js**:

```js
console.log("Ejecutando JS...");

//-- Obtener el objeto canvas
const canvas = document.getElementById("canvas");

//-- Sus dimensiones las hemos fijado en el fichero
//-- HTML. Las imprimimos en la consola
console.log(`canvas: Anchura: ${canvas.width}, Altura: ${canvas.height}`);

//-- Obtener el contexto para pintar en el canvas
const ctx = canvas.getContext("2d");

//-- Objeto raqueta
const raqI = {
  //-- Constante: Tamaño de la raqueta
  width : 10,
  height: 40,

  //-- Constante: Posicion inicial
  x_ini : 50,
  y_ini : 100,

  //-- Constante: Velocidad
  v_ini : 3,

  //-- Velocidad (variable)
  v : 0,
}

function raqI_init()
{
  raqI.x = raqI.x_ini;
  raqI.y = raqI.y_ini;
}

function raqI_update()
{
  raqI.y += raqI.v;
}

function raqI_draw()
{
  //------- Dibujar las raquetas
  ctx.beginPath();
  ctx.fillStyle='white';

  //-- Raqueta izquierda
  ctx.rect(raqI.x, raqI.y, raqI.width, raqI.height);

  //-- Pintar!
  ctx.fill();
}

//-- Pintar todos los objetos en el canvas
function draw() {

  //----- Dibujar la Bola
  bola.draw();

  //-- Dibunar la raqueta izquierda
  raqI_draw();

  //------- Dibujar la raqueta derecha
  ctx.beginPath();
  ctx.fillStyle='white';

  //-- Raqueta derecha
  ctx.rect(540, 300, 10, 40);

  //-- Pintar!
  ctx.fill();

  //--------- Dibujar la red
  ctx.beginPath();

  //-- Estilo de la linea: discontinua
  //-- Trazos de 10 pixeles, y 10 de separacion
  ctx.setLineDash([10, 10]);
  ctx.strokeStyle = 'white';
  ctx.lineWidth = 2;
  //-- Punto superior de la linea. Su coordenada x está en la mitad
  //-- del canvas
  ctx.moveTo(canvas.width/2, 0);

  //-- Dibujar hasta el punto inferior
  ctx.lineTo(canvas.width/2, canvas.height);
  ctx.stroke();

  //------ Dibujar el tanteo
  ctx.font = "100px Arial";
  ctx.fillStyle = "white";
  ctx.fillText("0", 200, 80);
  ctx.fillText("1", 340, 80);
}

//---- Bucle principal de la animación
function animacion()
{

  //-- Actualizar las posiciones de los objetos móviles

  //-- Actualizar la raqueta con la velocidad actual
  raqI_update();


  //-- Comprobar si la bola ha alcanzado el límite derecho
  //-- Si es así, se cambia de signo la velocidad, para
  // que "rebote" y vaya en el sentido opuesto
  if (bola.x >= canvas.width) {
    //-- Hay colisión. Cambiar el signo de la bola
    bola.vx = bola.vx * -1;
  }

  //-- Comprobar si hay colisión con la raqueta izquierda
  if (bola.x >= raqI.x && bola.x <=(raqI.x + raqI.width) &&
      bola.y >= raqI.y && bola.y <=(raqI.y + raqI.height)) {
    bola.vx = bola.vx * -1;
  }

  //-- Actualizar coordenada x de la bola, en funcion de
  //-- su velocidad
  bola.update()

  //-- Borrar la pantalla
  ctx.clearRect(0,0, canvas.width, canvas.height);

  //-- Dibujar el nuevo frame
  draw();
}

//-- Inicializa la bola: Llevarla a su posicion inicial
const bola = new Bola(ctx);
bola.init();

//-- Inicializar la raqueta a su posicion inicial
raqI_init();

//-- Arrancar la animación
setInterval(()=>{
  animacion();
},16);

//-- Retrollamada de las teclas
window.onkeydown = (e) => {

  switch (e.key) {
    case "a":
      raqI.v = raqI.v_ini;
      break;
    case "q":
      raqI.v = raqI.v_ini * -1;
      break;
    case " ":
      //-- Llevar bola a su posicion incicial
      bola.init();

      //-- Darle velocidad
      bola.vx = bola.vx_ini;
    default:
  }
}

//-- Retrollamada de la liberacion de teclas
window.onkeyup = (e) => {
  if (e.key == "a" || e.key == "q"){
    //-- Quitar velocidad de la raqueta
    raqI.v = 0;
  }
}
```

### La clase Raqueta

Lo mismo que hemos hecho con la bola, lo hacemos con la **raqueta**: lo agrupamos todo en la **clase Raqueta**, y creamos **objetos de tipo raqueta**. Esto nos permitirá crear fácilmente las **dos raquetas**, izquierda y derecha

* Fichero **raqueta.js**:

```js
//-- Objeto raqueta
class Raqueta
{
  constructor(ctx) {

    //-- Guardar el contexto
    this.ctx = ctx;

    //-- Constante: Tamaño de la raqueta
    this.width = 10;
    this.height = 40;

    //-- Constante: Posicion inicial
    this.x_ini = 50;
    this.y_ini = 100;

    //-- Constante: Velocidad
    this.v_ini = 3;

    //-- Velocidad (variable)
    this.v = 0;

    //-- Inicializar la raqueta a su posicion inicial
    this.init();
  }

  //-- Inicializar la raqueta a su posicion original
  init()
  {
    this.x = this.x_ini;
    this.y = this.y_ini;
  }

  //-- Actualizar la posición de la raqueta
  update()
  {
    this.y += this.v;
  }

  //-- Dibujar la raqueta
  draw()
  {
    //------- Dibujar las raquetas
    this.ctx.beginPath();
    this.ctx.fillStyle='white';

    //-- Raqueta izquierda
    this.ctx.rect(this.x, this.y, this.width, this.height);

    //-- Pintar!
    this.ctx.fill();
  }
}
```

En nuestro **programa principal** creamos las **dos raquetas**. Como por defecto se inicializan a los mismos valores, modificamos las propiedades de la **raqueta derecha** para colocarla en la parte derecha del canvas:

```js
//-- Crear las raquetas
const raqI = new Raqueta(ctx);
const raqD = new Raqueta(ctx);

//-- Cambiar las coordenadas de la raqueta derecha
raqD.x_ini = 540;
raqD.y_ini = 300;
raqD.init();
```

En el **fichero HTML** incluimos el nuevo fichero raquetas.js:

* Fichero **pong-17.html**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <link rel="stylesheet" href="pong.css">
    <script src="bola.js"></script>
    <script src="raqueta.js"></script>
    <script src="pong-17.js" defer></script>
    <title>PONG 17</title>
  </head>
  <body>
    <h1>PONG!</h1>
    <canvas id="canvas" width="600" height = "400"></canvas>
    <p>Pulsa ESPACIO para sacar</p>
    <p>Teclas q y a: Mover raqueta izquierda</p>
  </body>
</html>
```

Y así es como queda el **programa principal**. Aprovechamos y añadimos el **movimiento de la raqueta derecha**, con las teclas "p" (arriba) y "l" (abajo)

* Fichero: **pong-17.ps**

```js
console.log("Ejecutando JS...");

//-- Obtener el objeto canvas
const canvas = document.getElementById("canvas");

//-- Sus dimensiones las hemos fijado en el fichero
//-- HTML. Las imprimimos en la consola
console.log(`canvas: Anchura: ${canvas.width}, Altura: ${canvas.height}`);

//-- Obtener el contexto para pintar en el canvas
const ctx = canvas.getContext("2d");

//-- Pintar todos los objetos en el canvas
function draw() {

  //----- Dibujar la Bola
  bola.draw();

  //-- Dibujar las raquetas
  raqI.draw();
  raqD.draw();

  //--------- Dibujar la red
  ctx.beginPath();

  //-- Estilo de la linea: discontinua
  //-- Trazos de 10 pixeles, y 10 de separacion
  ctx.setLineDash([10, 10]);
  ctx.strokeStyle = 'white';
  ctx.lineWidth = 2;
  //-- Punto superior de la linea. Su coordenada x está en la mitad
  //-- del canvas
  ctx.moveTo(canvas.width/2, 0);

  //-- Dibujar hasta el punto inferior
  ctx.lineTo(canvas.width/2, canvas.height);
  ctx.stroke();

  //------ Dibujar el tanteo
  ctx.font = "100px Arial";
  ctx.fillStyle = "white";
  ctx.fillText("0", 200, 80);
  ctx.fillText("1", 340, 80);
}

//---- Bucle principal de la animación
function animacion()
{

  //-- Actualizar las posiciones de los objetos móviles

  //-- Actualizar la raqueta con la velocidad actual
  raqI.update();
  raqD.update();

  //-- Comprobar si la bola ha alcanzado el límite derecho
  //-- Si es así, se cambia de signo la velocidad, para
  // que "rebote" y vaya en el sentido opuesto
  if (bola.x >= canvas.width) {
    //-- Hay colisión. Cambiar el signo de la bola
    bola.vx = bola.vx * -1;
  }

  //-- Comprobar si hay colisión con la raqueta izquierda
  if (bola.x >= raqI.x && bola.x <=(raqI.x + raqI.width) &&
      bola.y >= raqI.y && bola.y <=(raqI.y + raqI.height)) {
    bola.vx = bola.vx * -1;
  }

  //-- Actualizar coordenada x de la bola, en funcion de
  //-- su velocidad
  bola.update()

  //-- Borrar la pantalla
  ctx.clearRect(0,0, canvas.width, canvas.height);

  //-- Dibujar el nuevo frame
  draw();
}

//-- Inicializa la bola: Llevarla a su posicion inicial
const bola = new Bola(ctx);

//-- Crear las raquetas
const raqI = new Raqueta(ctx);
const raqD = new Raqueta(ctx);

//-- Cambiar las coordenadas de la raqueta derecha
raqD.x_ini = 540;
raqD.y_ini = 300;
raqD.init();

//-- Arrancar la animación
setInterval(()=>{
  animacion();
},16);

//-- Retrollamada de las teclas
window.onkeydown = (e) => {

  switch (e.key) {
    case "a":
      raqI.v = raqI.v_ini;
      break;
    case "q":
      raqI.v = raqI.v_ini * -1;
      break;
    case "p":
      raqD.v = raqD.v_ini * -1;
      break;
    case "l":
      raqD.v = raqD.v_ini;
      break;
    case " ":
      //-- Llevar bola a su posicion incicial
      bola.init();

      //-- Darle velocidad
      bola.vx = bola.vx_ini;
    default:
  }
}

//-- Retrollamada de la liberacion de teclas
window.onkeyup = (e) => {
  if (e.key == "a" || e.key == "q"){
    //-- Quitar velocidad de la raqueta
    raqI.v = 0;
  }

  if (e.key == "p" || e.key == "l") {
    raqD.v = 0;
  }
}
```


## Ejercicios

Ya tienes todos los elementos para hacer una primera **versión mínima** del pong. 

* Comienza haciendo un **frontón**. Así podrás jugar por tu cuenta más fácilmente y probar los elementos de la física: coliciones, velocidades, etc...

* **Transmite la velocidad de la raqueta a la bola**. Ahora mismo, cuando la bola golpea en la raqueta, cambia de signo su velocidad en el eje horizontal, pero la velocidad vertical no se ve afectada. Prueba a modificar la velocidad vertical según la velocidad a la que se mueve la raqueta. Si está parada, no se trasmite velocidad. Pero si se mueve, transmítele esa velocidad a la bola. Juega con eso

* **Añade el movimiento y la colisión de la raqueta derecha**

* **Añade la cuenta del tanteo**: Si la bola llega al extremo izquierdo, punto para el jugador derecho. Si la bola llega al extremo derecho, punto para el jugador izquierdo

¡A por ello!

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
