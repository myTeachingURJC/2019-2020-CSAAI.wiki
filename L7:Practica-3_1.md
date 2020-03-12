![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L07/Portada/Portada.png)

# Sesión Laboratorio 7: Práctica 3-1

* **Tiempo**: 2h
* **Fecha**: Jueves, 12 de Marzo de 2020
* **Objetivos de la sesión**:
  * Ayudar a la contención del Corona virus
  * Presentar la práctica 3
  * Experimentar con el canvas
  * Aprender a hacer las primeras animaciones
  * Lectura de eventos del teclado
  
## Contenido
* [Enunciado práctica 3](#enunciado-pr%C3%A1ctica-3)
  * [Mejoras (opcionales)](#mejoras-opcionales)
  * [Directorios y preparación](#directorios-y-preparaci%C3%B3n)  
* [Configurando la pantalla gráfica: Canvas](#configurando-la-pantalla-gr%C3%A1fica-canvas)  
  * [Pintando elementos en el canvas](#pintando-elementos-en-el-canvas)  
  * [Dibujando la bola](#dibujando-la-bola)  
  * [Dibujando las raquetas](#dibujando-las-raquetas)  
  * [Dibujando la red](#dibujando-la-red)  
  * [Dibujando el tanteo](#dibujando-el-tanteo)  
* [Haciendo animaciones](#haciendo-animaciones)  
  * [Reorganizando el código](#reorganizando-el-c%C3%B3digo)
  * [Bucle principal de la animación](#bucle-principal-de-la-animaci%C3%B3n)  
* [Animando la bola](#animando-la-bola)  
  * [Animación manual](#animaci%C3%B3n-manual)  
* TODO
* [Actividades NO guiadas](#actividades-no-guiadas)
* TODO
* [Ejercicios](#ejercicios)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado Práctica 3

Programar en **javascript**, en el navegador, el juego retro [Pong](https://es.wikipedia.org/wiki/Pong). En este [vídeo de youtube](https://www.youtube.com/watch?v=fiShX2pTz9A) puedes ver un ejemplo de cómo era el juego original (1972)

[![Click to see the youtube video](http://img.youtube.com/vi/fiShX2pTz9A/0.jpg)](https://www.youtube.com/watch?v=fiShX2pTz9A)

El juego está pensado para **2 jugadores**. Cada jugador moverá su **raqueta** con **dos teclas**: arriba y abajo. Habrá una tecla adicional para el **saque**. Inicialmente sacará el jugador 1. Los siguientes saques los hace el jugador que ha perdido el punto. Cuando un jugador gana el punto, se incrementa su **puntuación** en 1

En la **versión básica**, el **ángulo de la pelota** se puede dejar constante (por ejemplo a 45 grados: mismo incremento horizontal que vertical). Al chocar contra la raqueta simplemente cambia de signo su incremento horizontal

En esta versión básica, tampoco hace falta que tenga sonido

### Mejoras (Opcionales)

* Implementa la **lógica** necesaria para que una de la raquetas del **jugador 2** la **controle el ordenador**. De manera que se pueda jugar contra la máquina
* **Cambio del ángulo de rebote**: posibilidad de que la pelota salga de la raqueta con un ángulo diferente al de entrada, dependiendo de la parte de la raqueta en la que choque o de la velocidad vertical de la raqueta
* **Introducción de sonidos**: pitidos cuando se produzcan los golpes de la raqueta o los rebotes de la bola en el campo
* **Velocidad y ángulo aleatorios de la bola en el saque**: Al sacar, tanto el ángulo como la velocidad de la bola serán aleatorios (dentro de un rango), haciendo el saque más impredecible
* **Añadir un cronómetro** de la duración del juego: Al sacar se pone en marcha. Con cada tanto anotado se para
* ¿Se te ocurren otras mejoras? ¡Adelante! ¡Usa tu **creatividad** para añadir nuevas funcionalidades a tu juego retro!

### Directorios y preparación

La **práctica** deberá estar dentro del **directorio P3** del **proyecto 2019-2020-CSAAI-Practicas**, y alojada en tu cuenta de **github**, como las prácticas anteriores

Todas las **pruebas** y experimentos que hagas durante **esta sesión** guárdalos en el **directorio P3/L7**. Súbelos también a github. Son una prueba de que has estado trabajando

## Configurando la pantalla gráfica: Canvas

Toda la parte **gráfica** del juego estará **dibujada** en un elemento de tipo **Canvas**. 

En [la sesión 6 de teoría](https://github.com/myTeachingURJC/2019-2020-CSAAI/wiki/S6:-HTML:-audio-y-v%C3%ADdeo#elemento-canvas-dibujando-gr%C3%A1ficos-2d) vimos el **funcionamiento del canvas**. Aprovecha para repasarla, y **probar los ejemplos** allí presentados

Comenzaremos **desde cero**, diseñando el juego y aprendiendo a la vez. Lo primero será definir el fichero HTML con la estructura y las dependencias. Tendremos un **fichero de estilo**, uno con el **javascript** y otro con el **HTML**

Para las primeras pruebas, en el **fichero HTML** colocamos un **canvas** de dimensiones **600x400**, identificado como "canvas", y un título

* Fichero **pong-01.html**:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <link rel="stylesheet" href="pong.css">
    <script src="pong-01.js" defer></script>
    <title>PONG 01</title>
  </head>
  <body>
    <h1>PONG!</h1>
    <canvas id="canvas" width="600" height = "400"></canvas>
  </body>
</html>
```

En el fichero **pong.css** definimos el **estilo inicial**: fondo **azul claro** para el cuerpo, y el canvas queremos que sea **negro**, ya que el **juego original** del pong tenía **fondo negro**

* Fichero **pong.css**:

```css
/* Fondo de la página */
body {
    background-color: lightblue;
}

/* Estilo para el canvas: Negro */
#canvas {
  background-color: black;
}
```

El **código javascript** irá evolucionado. Empezamos por uno muy simple, situado en el **fichero pong-01.js**. Lo único que haremos será obtener el **elemento canvas** del **DOM** e imprimir en la consola sus dimensiones: Altura y anchura

* **Fichero pong-01.js**:

```js
console.log("Ejecutando JS...");

//-- Obtener el objeto canvas
const canvas = document.getElementById("canvas");

//-- Sus dimensiones las hemos fijado en el fichero
//-- HTML. Las imprimimos en la consola
console.log(`canvas: Anchura: ${canvas.width}, Altura: ${canvas.height}`);
```

Lo probamos desde el **navegador** (ya que en Atom no veremos la consola). Veremos el **canvas negro** y las **dimensiones** en la consola:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L07/pong-01.png)

Aprovechamos para aprender una cosa nueva de Javascript. Es posible definir **cadenas de texto** con **variables** en su interior: se denominan [Plantillas de cadenas de texto](https://developer.mozilla.org/es/docs/Web/JavaScript/Referencia/template_strings). El texto se incluye entre el símbolo de **comillas invertidas** (`) y las variables o expresiones a incrustar se colocan entre **llaves** {} precedidas por el **símbolo $**

En la **consola de javascript** del navegador podemos hacer pruebas. Escribimos esto:

```js
x = 1
`x=${x}, x incrementada:${x+1}`
```

Veremos que aparece la cadena:

```
"x=1, x incrementada:2"
```

## Pintando elementos en el canvas

En el canvas tenemos **tres elementos móviles**: la **bola** y dos **raquetas**. Y dos estáticos: el **tanteo** y **la red**, que permanecen siempre en la misma posición

Dado que cada elemento tendrá su propio estilo, el dibujo de cada uno de ellos lo comenzamos invocando al [método beginPath()](https://developer.mozilla.org/es/docs/Web/API/CanvasRenderingContext2D/beginPath)

Para poder **dibujar** en el canvas, tenemos que obtener su **contexto 2D**. Esto lo hacemos con esta instrucción:

```js
const ctx = canvas.getContext("2d");
```

### Dibujando la bola

La **bola** del pong es muy **básica**: un cuadrado **blanco**. El cuadrado lo dibujamos con el [método rect()](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/rect) al que se le pasan **4 argumentos**: las coordenadas de la **esquina superior izquierda** del cuadrado, su **anchura** y su **altura**. En nuestro caso, al ser un **cuadrado**, la altura y la anchura serán iguales, con un valor de por ejemplo 10 píxeles. Para su **posición en pantalla** de momento usamos una **fija**: por ejemplo (100, 200)

* Fichero **pong-02.js**:

```js
console.log("Ejecutando JS...");

//-- Obtener el objeto canvas
const canvas = document.getElementById("canvas");

//-- Sus dimensiones las hemos fijado en el fichero
//-- HTML. Las imprimimos en la consola
console.log(`canvas: Anchura: ${canvas.width}, Altura: ${canvas.height}`);

//-- Obtener el contexto para pintar en el canvas
const ctx = canvas.getContext("2d");

//----- Dibujar la Bola
ctx.beginPath();
ctx.fillStyle='white';

//-- x,y, anchura, altura
ctx.rect(100, 200, 10, 10);
ctx.fill();
```

Esto es lo que veremos en la **previsualización** desde Atom

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L07/pong-02.png)

Prueba a **jugar** con el estilo de relleno: cambia el **color**: "red", "yellow", "#76ac47". ¿Qué ocurre si metes un valor incorrecto?. Exacto! Que la bola **NO** se dibuja! Pero **no sale ningún mensaje de error** en el navegador (aunque sí podrás verlo en la consola). Una simple errata hace que tu programa deje de funcionar. Tenlo en cuanta al **depurarlo**. Si te deja de funciona, casi con toda seguridad que estás escribiendo alguna palabra incorrecta. Búscalo. Este proceso se llama depuración, y te puede llevar más tiempo encontrar los errores que escribir el propio programa. Por eso siempre debes escribir código poco a poco, probando. El **copy&paste** es muy **traicionero**.

Modifica también la **anchura** y la **altura** de la bola, así como su **posición**. Observa que si el objeto lo sitúas en unas **coordenadas fuera del canvas** (por ejemplo 1000, 1000), no se dibuja nada, y tampoco obtendrás **ningún mensaje de error** 

### Dibujando las raquetas

Las **raquetas** son los elementos donde la bola **rebotará**. En el pong original son también **rectángulos**, de color **blanco**. Por ello las dibujaremos usando el **mismo patrón que la bola**: Lo comenzamos con el método **beginPath()**, el método **rect()** y finalmente llamando a **fill()** para que se dibujen

Las dos raquetas tienen el **mismo tamaño**. Por ejemplo 10 de anchura y 40 de altura. Las situaremos a unos 50 píxeles del fondo, y a una altura cualquiera de momento: (50, 100) y (540,300)

* Fichero: **pong-03.js**

```js
console.log("Ejecutando JS...");

//-- Obtener el objeto canvas
const canvas = document.getElementById("canvas");

//-- Sus dimensiones las hemos fijado en el fichero
//-- HTML. Las imprimimos en la consola
console.log(`canvas: Anchura: ${canvas.width}, Altura: ${canvas.height}`);

//-- Obtener el contexto para pintar en el canvas
const ctx = canvas.getContext("2d");

//----- Dibujar la Bola
ctx.beginPath();
ctx.fillStyle='white';

//-- x,y, anchura, altura
ctx.rect(100, 200, 10, 10);
ctx.fill();

//------- Dibujar las raquetas
ctx.beginPath();
ctx.fillStyle='white';

//-- Raqueta izquierda
ctx.rect(50, 100, 10, 40);

//-- Raqueta derecha
ctx.rect(550, 300, 10, 40);

//-- Pintar!
ctx.fill();
```

Y así es como nos aparecerá:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L07/pong-03.png)

Prueba a **cambiar el color** de las raquetas, para que sea diferente al de la bola. También juega con su **tamaño** y sus **posiciones**

### Dibujando la red

La **red** es una **línea vertical** que parte el canvas en dos mitades iguales. Se trata de una **línea discontinua**. Esto lo establecemos en sus propiedades, llamando al [método setLineDash()](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/setLineDash). Como argumento pasamos un **array** con dos elementos: la **distancia** de los **trazos continuos** y la **separación** entre ellos. Usamos por ejemplo las mismas distancias [10, 10]

La **anchura de la línea** se establece con la [propiedad lineWidth](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineWidth)

Para dibujar la línea primero tenemos que **situar el pincel** en el **punto superior central**, cuyas coordenadas serán (300, 0). La **anchura del canvas** la tenemos en la propiedad **canvas.width**, por lo que las coordenadas de este punto serán (canvas.width/2, 0). Usamos el [método moveTo()](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/moveTo)

Las **coordenadas** del **punto medio inferior** son (canvas.width/2, canvas.height). La **línea** la dibujamos con el [método lineTo()](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineTo)

* Fichero: **pong-04.js**

```js
console.log("Ejecutando JS...");

//-- Obtener el objeto canvas
const canvas = document.getElementById("canvas");

//-- Sus dimensiones las hemos fijado en el fichero
//-- HTML. Las imprimimos en la consola
console.log(`canvas: Anchura: ${canvas.width}, Altura: ${canvas.height}`);

//-- Obtener el contexto para pintar en el canvas
const ctx = canvas.getContext("2d");

//----- Dibujar la Bola
ctx.beginPath();
ctx.fillStyle='white';

//-- x,y, anchura, altura
ctx.rect(100, 200, 10, 10);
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
```

Al dibujar la red esto ya se va parenciendo mucho al Pong!  🙂

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L07/pong-04.png)

**Juego** con los argumentos pasados a **SetLineDash()**. Prueba por ejemplo con [10, 5] y luego con otros valores. Cambia también su **grosor**, cambiando el valor de **lineWidth**. Modifica su color. Cómo harías para que la línea fuese más corta, con una distancia menor a la altura del canvas?

### Dibujando el tanteo

Cada vez que un jugador **gane** un punto, se apuntará en su **marcador** en la parte superior de su campo. Esto lo dibujaremos usando el [método fillText()](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/fillText). Se pasan como **argumentos** el **texto** a escribir y las coordenadas de la pantalla donde colocar su **esquina inferior izquierda**

El **tipo de letra** y su **tamaño** se establecen con la [propiedad font](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/font). Por ejemplo asignándole este valor: "100px Courier"

* Fichero: **pong-05.js**

```js
console.log("Ejecutando JS...");

//-- Obtener el objeto canvas
const canvas = document.getElementById("canvas");

//-- Sus dimensiones las hemos fijado en el fichero
//-- HTML. Las imprimimos en la consola
console.log(`canvas: Anchura: ${canvas.width}, Altura: ${canvas.height}`);

//-- Obtener el contexto para pintar en el canvas
const ctx = canvas.getContext("2d");

//----- Dibujar la Bola
ctx.beginPath();
ctx.fillStyle='white';

//-- x,y, anchura, altura
ctx.rect(100, 200, 10, 10);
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
```

Esta es la **pinta** que tiene hasta ahora:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L07/pong-05.png)

Prueba a dibujar otros **textos** y a cambiar el **tipo de letra** y su **tamaño**. Fíjate que la coordenada que se usa para el texto es el punto inferior izquierdo. Practica cambiando la **posición del tanteo**, por ejemplo para que aparezca en la **parte inferior**

## Haciendo animaciones

El proceso para hacer **animaciones**, y que se aprecie cómo los objetos se mueven **suavemente** por la pantalla consiste en estos pasos:

* **Actualizar** las posiciones de los objetos. Cada objeto móvil tendrá unas coordenadas que van evolucionando con el tiempo. Hay que calcular sus nuevas posiciones
* **Borrar** el canvas
* **Pintar** en el canvas todos los objetos visibles
* **Repetir**

Este proceso se debe realizar al menos **60 veces** por segundo (frecuencia de 60Hz). Es decir, que se dispone de unos **17ms** para realizar los **cálculos** y pintar el **nuevo frame**

### Reorganizando el código

La **acción de pintar** los objetos en el **canvas** se debe repetir, por lo que todas las instrucciones de pintar en el canvas las metermos dentro una **función**, que llamaremos **draw()**

```js
//-- Pintar todos los objetos en el canvas
function draw() {

  //----- Dibujar la Bola
  ctx.beginPath();
  ctx.fillStyle='white';

  //-- x,y, anchura, altura
  ctx.rect(50, 200, 10, 10);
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
```
### Bucle principal de la animación

Las instrucciones del **bucle principal** de la animación la metemos en otra función, que llamaremos **animacion()**. Esta es la función que debe repetirse con una **frecuencia de 60Hz**

```js
//---- Bucle principal de la animación
function animacion()
{
  //-- Borrar el canvas
  ctx.clearRect(0,0, canvas.width, canvas.height);

  //-- Dibujar el nuevo frame
  draw();
}
```

Para **borrar** el canvas se utiliza el [método clearRect()](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/clearRect). Como **argumentos** le pasamos la **esquina superior izquierda** de nuestro canvas (0,0) así como su **altura** y su **anchura**. Queremos **borrarlo completamente**

Una vez borrado, llamamos a la función **draw()** para dibujar el nuevo escenario

```js
//---- Bucle principal de la animación
function animacion()
{

  //-- Actualizar las posiciones de los objetos móviles
  //-- De moento no lo estamos haciendo

  //-- Borrar la pantalla
  ctx.clearRect(0,0, canvas.width, canvas.height);

  //-- Dibujar el nuevo frame
  draw();

  //-- Mostrar actividad en la consola
  console.log("Frame!");
}
```

Ahora necesitamos que la **función animacion()** se llame **periódicamente**, con una frecuencia de **60Hz** (unos 17ms). Usamos la [función setInterval()](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/setInterval) que ya conocemos

* Fichero: **pong-06.js** (no se muestra el código completo de draw())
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
  //-- Codigo de la funcion Draw()...
  //-- ......
}

//---- Bucle principal de la animación
function animacion()
{

  //-- Actualizar las posiciones de los objetos móviles
  //-- De momento no lo estamos haciendo

  //-- Borrar la pantalla
  ctx.clearRect(0,0, canvas.width, canvas.height);

  //-- Dibujar el nuevo frame
  draw();

  //-- Mostrar actividad en la consola
  //-- Para comprobar que "está vivo",
  //-- aunque no se mueva nada en la pantalla
  //-- todavía
  console.log("Frame!");
}

//-- Arrancar la animación
setInterval(()=>{
  animacion();
},16);

//-- OJO! Como no estamos actualizando las posiciones de
//-- ningún objeto, no veremos nada moverse todavía
```

Al ejecutarlo veremos que la **imagen permanece estática**. No hay movimiento de ningún objeto, todavía. Es porque **lo estamos pintando todo en las mismas posiciones**. No estamos actualizando ninguna posición todavía

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L07/pong-06.png)

Sin embargo, si abrimos la consola veremos cómo el mensaje "Frame!" que se está imprimiendo en la función de animación. **¡Ya lo tenemos todo listo para empezar a mover objetos!**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L07/pong-07.gif)

## Animando la bola

Vamos a **mover la bola**. Lo haremos **paso a paso**, para comprender bien todos los detalles, y aprender cómo ir organizando el código para que sea **más general** y **reutilizable**

Tal cual tenemos el código ahora, para que la bola **cambie su posición** lo que tenemos que hacer es pintarla en una **posición genérica**, definida por **variables**. Al cambiar el valor de estas variables, la bola se moverá

### Animación manual

Comenzaremos con un **movimiento manual de la bola**. Cada vez que apretemos un **botón**, la bola **avanzará** 5 pixeles. Primero añadimos el botón en el **fichero HTML**:

* Fichero **pong-07.html**:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <link rel="stylesheet" href="pong.css">
    <script src="pong-07.js" defer></script>
    <title>PONG 07</title>
  </head>
  <body>
    <h1>PONG!</h1>
    <canvas id="canvas" width="600" height = "400"></canvas>
    <button id="paso">Paso</button>
  </body>
</html>
```

Lo hemos denominado como **Paso**, para indicar que cada vez que lo pulsemos, la bola avanza un paso hacia la derecha

Sólo modificaremos la **coordenada x** de la bola, para que se mueva horizontalmente, hacia la derecha, cada vez que apretemos el botón. Definimos la **variable bola_x**, que contendrá su coordenada x. La inicializamos con el valor que estamos usando ahora: 50

```js
//-- Variables para la bola
let bola_x = 50;
```

Dentro de la **función draw()** dibujamos el rectángulo de la bola usando la variable **bola_x** como primer argumento del método **rect()**:

```
ctx.rect(bola_x, 200, 10, 10);
```

Por último, hay que leer el **elemento botón** y añadir su **función de retrollamada**, que hará que **bola_x** se incremente en **5 píxeles** cada vez que se pulse:

```js

//-- Obtener el boton
const paso = document.getElementById("paso");

//-- Botón de dar un Paso: Cada vez que lo apretamos
//-- la bola avanza 5 píxeles
paso.onclick = () => {
  //-- Incrementar la posicion x de la bola
  bola_x += 5;
  console.log("Paso!");
}
```

Y así quedaría el **código completo**:

* Fichero **pong-07.js**:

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
  //-- De momento no lo estamos haciendo

  //-- Borrar la pantalla
  ctx.clearRect(0,0, canvas.width, canvas.height);

  //-- Dibujar el nuevo frame
  draw();
}

//-- Arrancar la animación
setInterval(()=>{
  animacion();
},16);

//-- Obtener el boton de dar un "paso"
const paso = document.getElementById("paso");

//-- Botón de dar un Paso: Cada vez que lo apretamos
//-- la bola avanza 5 píxeles
paso.onclick = () => {
  //-- Incrementar la posicion x de la bola
  bola_x += 5;
  console.log("Paso!");
}
```

Al **ejecutarlo** veremos esto. En la parte inferior está el **botón de Paso**. Fíjate en la **posición inicial** de la bola

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L07/pong-08.png)

**Pulsa** ahora el **botón de paso**. Verás que la bola se mueve un poquito hacia la **derecha**. También verás en la consola que ha aparecido el mensaje "Paso!"

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L07/pong-09.png)

**Aprieta** varias veces el **botón de paso**, para ver **cómo avanza** la bola, manualmente. En esta **animación** se muestra su funcionamiento:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L07/pong-10.gif)

**¡¡La bola se mueve!!** 🙂

* Para **experimentar**: Cambia el valor de **incremento** de la posición, por ejemplo a 10. Prueba también con un valor negativo: **-2**. Añade **otro botón**. Uno hará que se incremente su posición x. El otro que se decremente, por lo que podrás mover manualmente la bola hacia adelante y atrás 

### Movimiento automático

TODO

### Botón de saque: control de velocidad

TODO

## Actividades guiadas

TODO

### Animando la bola-old

**CUIDADO** Desde aquí hasta el final es todavía un borrador. No lo uses!  En breve pondré la versión estable

Haremos un ejemplo para **animar la bola**, siguiendo el ejemplo que vimos de la [animación de un cubo](https://github.com/myTeachingURJC/2018-19-CSAAI/wiki/S6:-Elementos-de-audio-y-v%C3%ADdeo#ejemplo-9-movimiento-horizontal-de-un-rect%C3%A1ngulo), pero en nuestro **canvas**

En el **fichero html** colocamos un **botón** para **sacar**

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="utf-8">
    <title>Bola</title>
    <link rel="stylesheet" href="pelota.css">
    <script src="pelota.js"> </script>
  </head>
  <body onload="main();">
   <p>Mi juego del pong...</p>
   <canvas id="display"></canvas>
   <br>
   <button type="button" id="sacar">Sacar</button>
  </body>
</html>
```

Y este es el fichero **javascript**. Hemos definido el **objeto bola** que contiene sus **propiedades**: Posición, velocidad, posición inicial, dimensiones, velocidad y contexto. Los métodos definidos son:

* **Reset**: Llevar la bola a su posición inicial
* **Init**: Inicializar la bola, pasándole como argumento el contexto del canvas
* **Draw**: Dibujar la bola
* **Update**: Actualizar el estado de la bola

```javascript
function main()
{

  //-- Crear el canvas
  var canvas = document.getElementById('display')
  canvas.width = 600;
  canvas.height = 400;

  //-- Obtener el contexto del canvas
  var ctx = canvas.getContext("2d");

  //-- Definir el objeto BOLA
  var bola = {
    //-- Posición inicial de la pelota
    x_ini: 50,
    y_ini: 50,

    //-- Dimensiones de la Bola
    width: 5,
    height: 5,

    //-- Coornenadas
    x : 0,
    y : 0,

    //-- Velocidad
    vx : 4,
    vy : 1,

    //-- Contexto
    ctx: null,

    //-- Inicializar la bola
    init: function(ctx) {
      this.ctx = ctx;
      this.reset();
    },

    //-- Dibujar
    draw: function () {
      this.ctx.fillStyle = 'white';
      this.ctx.fillRect(this.x, this.y, this.width, this.height)
    },

    //-- Update
    update: function () {
      this.x += this.vx;
      this.y += this.vy;
    },

    //-- Reset: Set the ball to the initial state
    reset: function() {
      this.x = this.x_ini;
      this.y = this.y_ini;
    }
  }

  //-- Inicializar y pintar la bola
  bola.init(ctx)
  bola.draw()

  //-- Crear timer para la animación
  //-- Inicialmente a null
  var timer = null;

  //-- Boton de salcar
  var sacar = document.getElementById('sacar')

  //-- Función de retrollamda del botón de sacar.
  //-- ¡Que comience la animación!
  sacar.onclick = () => {

    //-- Si la bola ya se está animando,
    //-- no hacer nada
    if (!timer) {

      //-- Lanzar el timer. Su funcion de retrollamada la definimos
      //-- en su primer parámetro
      timer = setInterval(()=>{

        //-- Esto se ejecuta cada 20ms

        //-- Actualizar la bola
        bola.update();

        //-- Borrar el canvas
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        //-- Dibuar la bola
        bola.draw();

        //-- Si la bola llega a la parte derecha del canvas:
        //-- Terminar
        if (bola.x > canvas.width) {

          //-- Eliminar el timer
          clearInterval(timer)
          timer = null;

          //-- Bola a su posicion inicial
          bola.reset();

          //-- Dibujar la bola en pos. inicial
          bola.draw();
        }
      },20); //-- timer
    }
  } //-- Fin onclick
}
```

En el **navegador** veremos lo siguiente:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L06-Practica-3-1/pong-04.png)

y en esta **animación** se muestra su funcionamiento

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L06-Practica-3-1/pong-05.gif)

### Movimiento con teclas

Podemos detectar la **pulsación de teclas** en la ventana actual de nuestro navegador. Tenemos acceso a los eventos de la ventana activa mediante el **objeto window**. Hay dos eventos relacionados con las teclas: **keydown**, cuando se aprieta la tecla y **keyup** cuando se suleta. Así, para que se ejecute un función de retrollamada al apretarse una tecla cambiamos el manejador **window.onkeydown()**

#### Ejemplo: Detectando la tecla espacio

Cada vez que se aprieta la **tecla espacio**, se cambia el **color del fondo** de un párrafo. Este es el **fichero HTML**

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="utf-8">
    <title>Teclas 01</title>
    <script src="teclas-01.js"></script>
  </head>
  <body onload="main();">
    <p id="texto">Prueba de lectura de teclas:</p>
    <p>Pulsa la tecla ESPACIO</p>
  </body>
</html>
```

En el código javascript establecemos la función de retrollamada para el evento keydown. Esta función se invoca con el parámetro e, que tiene definido el atributo key con el carácter recibido. Para detectar el **espacio** se usa la comdición **e.key == ' '**

```javascript
function main()
{
  console.log("Teclas: Main: Start!")

  //-- Obtener el párrafo
  texto = document.getElementById('texto')

  //-- Función de retrollamada de la pulsación de una tecla
  window.onkeydown = (e) => {

    //-- Eliminar el comportamiento por defecto de la tecla
    e.preventDefault();

    //-- Detectar si es la tecla Espacio
    if (e.key == ' ') {

      //-- Cambiar el fondo del texto. Si no tenía se pone
      //-- rojo. Si ya era rojo se quita
      if (texto.style.backgroundColor == "") {
        texto.style.backgroundColor = "red"
      } else {
        texto.style.backgroundColor = ""
      }
    }
  }
}
```
Al **ejecutarlo** vemos esto en el **navegador**:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L06-Practica-3-1/pong-06.png)

Y en esta **animación** lo vemos el funcionamiento. Se está **apretando la tecla espacio** para ver qué ocurre

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L06-Practica-3-1/pong-07.gif)

#### Ejemplo: Detectando Pulsaciones y liberaciones de teclas

Para detectar la **liberación de una tecla** se usa el **evento keyup**. En este ejemplo se muestra la información de la **tecla apretada**: su nombre y su código, mientras se mantiene apretada. Al **liberarla** se elimina esta info. El **fichero HTML** es este:

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="utf-8">
    <title>Teclas 02</title>
    <script src="teclas-02.js"></script>
  </head>
  <body onload="main();">
    <p>Pulsa una tecla</p>
    <p id="texto"></p>
  </body>
</html>
```

Este es el **código javascript**. En la propieda **e.keyCode** se encuentra el código de la tecla

```javascript
function main()
{
  console.log("Teclas: Main: Start!")

  //-- Obtener el parrafo donde mostra la info
  texto = document.getElementById('texto')

  //-- Evento: Tecla pulsada
  window.onkeydown = (e) => {

    //-- Eliminar comportamiento predeterminado de la tecla
    e.preventDefault();

    //-- Mostrar la info de la tecla: Nombre y código
    texto.innerHTML = "Tecla apretada: " + e.key + ' ' +
                      "Código: " + e.keyCode
  }

 //-- Evento: Tecla liberada
  window.onkeyup = (e) => {

    //-- Eliminar la info
    texto.innerHTML = ""
  }
}
```

En esta **animación** se muestra en funcionamiento. Se aprietan **diferentes teclas** para ver lo que ocurre

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L06-Practica-3-1/pong-08.gif)

## Actividades no guiadas

* Empieza con la práctica 3
* Empieza haciendo un programa javascript que haga que **una bola rebote por el canvas**. Modela la bola para que sea un **objeto**, que luego reutilizarás en tu juego
* Haz otro programa que permita **mover una raqueta** mediante las **teclas**. Modélalo también como un **objeto**, para luego reutilizarlo en tu juego como una de las raquetas
* Tu juego tendrá al menos **tres objetos definidos**: la bola, la raqueta y el tablero. Piensa en sus propiedades y métodos. Al menos habrá 2 raquetas, por lo que tendrás que crearlas con la función constructora. Sólo hay 1 bola, pero es un mejor diseño si también la creas con otra función constructora
* Combínalo todo para crear la primera versión del juego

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
