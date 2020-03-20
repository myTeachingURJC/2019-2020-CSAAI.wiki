![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L07/Portada/Portada.png)

# Sesión Laboratorio 9: Práctica 3-3

* **Tiempo**: 2h
* **Fecha**: Jueves, 26 de Marzo de 2020
* **Objetivos de la sesión**:
  * 
  
## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Añadiendo sonidos](#a%C3%B1adiendo-sonidos)  
  * [Ejemplo: Botones sonoros](#ejemplo-botones-sonoros) 
  * [Sonidos de rebote en el Pong](#sonidos-de-rebote-en-el-pong)  
* [Añadiendo estados al juego](#a%C3%B1adiendo-estados-al-juego)  
* TODO
* [Ejercicios](#ejercicios)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

Partiremos de la última versión del pong de la sesión anterior. Añadiremos **sonido** y una **máquina de estados** muy simple para controlar la **evolución del juego**

## Añadiendo sonidos

Para reproducir sonidos utilizamos el **elemento Audio**. Haremos primero un ejemplo "hola mundo" sencillo y luego incluiremos sonidos en nuestro pong

### Ejemplo: Botones sonoros

Para probar haremos un programa con **dos botones**. Al pulsarlos, cada uno emitirá un **sonido** obtenido de un **fichero de audio** (mp3)

Los **ficheros de audio** son los siguientes. Descárgarlo y colócalos en el mismo directorio donde esté el fichero html y el javascript

* [click.mp3](https://github.com/Obijuan/2019-2020-CSAAI-Practicas/raw/master/P3/L9/click.mp3)  
* [what.mp3](https://github.com/Obijuan/2019-2020-CSAAI-Practicas/raw/master/P3/L9/what.mp3)

En el **fichero HTML** simplemente se colocan los **botones** y se carga el javascript

* Fichero **sonidos-01.html**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <script src="sonidos-01.js" defer></script>
    <title>Sonidos 01</title>
  </head>
  <body>
    <p>Prueba de sonidos</p>
    <button id="click">Click</button>
    <button id="what">What</button>
  </body>
</html>
```

Desde javascript obtenemos los botones y creamos dos objetos de audio a partir de los ficheros mp3

* Fichero **sonidos-01.js**

```js
console.log("Ejecutando JS...");

//--Obtener los botones
const click = document.getElementById("click")
const what = document.getElementById("what");

//-- Crear los elementos de sonido
const click_sound = new Audio('click.mp3');
const what_sound = new Audio('what.mp3');

click.onclick = () => {
  click_sound.currentTime = 0;
  click_sound.play();
}

what.onclick = () => {
  what_sound.currentTime = 0;
  what_sound.play();
}
```

Cada vez que se pulsa un botón se **inicializa el tiempo** a 0 (por si ya estuviese reproduciéndose el sonido) mediante el atributo **currentTime** y se llama al método **play()** para que suene

Lo podemos probar directamente desde el **previsualizador del Atom**. Los sonidos se escucharán también

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L09/sonidos-01.png)

## Sonidos de rebote en el pong

Añadiremos los **sonidos del rebote** de la pelota en la raqueta y en las paredes. Los **sonidos del juego original** están en estos archivos (aunque puedes utilizar otros si quieres)

* [Pong-raqueta.mp3](https://github.com/Obijuan/2019-2020-CSAAI-Practicas/raw/master/P3/L9/pong-raqueta.mp3)
* [Pong-rebote.mp3](https://github.com/Obijuan/2019-2020-CSAAI-Practicas/raw/master/P3/L9/pong-rebote.mp3)
* [Pong-tanto.mp3](https://github.com/Obijuan/2019-2020-CSAAI-Practicas/raw/master/P3/L9/pong-tanto.mp3)

El fichero HTML es similar a los de la sesión anterior:

* Fichero **pong-18.html**:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <link rel="stylesheet" href="pong.css">
    <script src="bola.js"></script>
    <script src="raqueta.js"></script>
    <script src="pong-18.js" defer></script>
    <title>PONG 18</title>
  </head>
  <body>
    <h1>PONG!</h1>
    <canvas id="canvas" width="600" height = "400"></canvas>
    <p>Pulsa ESPACIO para sacar</p>
    <p>Teclas q y a: Mover raqueta izquierda</p>
  </body>
</html>
```

Lo primero es leer los **archivos mp3** con los sonidos:

```js
//-- Obtener Sonidos
const sonido_raqueta = new Audio("pong-raqueta.mp3");
const sonido_rebote = new Audio("pong-rebote.mp3");
```

Luego se reproducen igual que en el ejemplo anterior, usando **currentTime** y **play()**, en el momento adecuado


* Fichero **pong-18.js**

```js
console.log("Ejecutando JS...");

//-- Obtener el objeto canvas
const canvas = document.getElementById("canvas");

//-- Sus dimensiones las hemos fijado en el fichero
//-- HTML. Las imprimimos en la consola
console.log(`canvas: Anchura: ${canvas.width}, Altura: ${canvas.height}`);

//-- Obtener el contexto para pintar en el canvas
const ctx = canvas.getContext("2d");

//-- Obtener Sonidos
const sonido_raqueta = new Audio("pong-raqueta.mp3");
const sonido_rebote = new Audio("pong-rebote.mp3");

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
    //-- Reproducir sonido
    sonido_rebote.currentTime = 0;
    sonido_rebote.play();
  }

  //-- Comprobar si hay colisión con la raqueta izquierda
  if (bola.x >= raqI.x && bola.x <=(raqI.x + raqI.width) &&
      bola.y >= raqI.y && bola.y <=(raqI.y + raqI.height)) {
    bola.vx = bola.vx * -1;

    //-- Reproducir sonido
    sonido_raqueta.currentTime = 0;
    sonido_raqueta.play();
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

      //-- Reproducir sonido
      sonido_raqueta.currentTime = 0;
      sonido_raqueta.play();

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

Puedes **probar** el ejemplo desde este **enlace**, para escucharlo: [https://obijuan.github.io/2019-2020-CSAAI-Practicas/P3/L9/pong-18.html](https://obijuan.github.io/2019-2020-CSAAI-Practicas/P3/L9/pong-18.html)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L09/pong-01.png)

## Añadiendo estados al juego

Por último, tenemos que dotar al juego de **estados**. Un estado será el de JUGANDO. Mientras esté la bola en juego, si apretamos ESPACIO, la bola no volverá a su situación original, sino que seguirá moviéndose. Una vez que el tanto ha terminado, es cuando podemos volver a sacar

Esto lo controlamos mediante una **variable de estado**, que nos indica en qué estado se encuentra el juego. Como ejemplo, utilizaremos **tres estados**. Este es el **diagrama de estados**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L09/pong-02.png)

* **INIT**: Estado inicial. En este estado aparece en la pantlla el mensaje "Pulsa Start". Al apretar el botón de start, el juego comenzará. Mientras el juego esté en este estado inicial, las raquetas NO se pueden mover con las teclas. Ni tampoco se debe visualizar la bola

* **SAQUE**. Estado de saque. El juego ha comenzado, pero se está esperando a que el jugador saque. Para ello deberá apretar la tecla espacio. Las raquetas sí se pueden mover con las teclas, pero no hay bola todavía. En cuanto se aprieta el botón de Espacio, se pasa al siguiente estado: JUGANDO

* **JUGANDO**. Hay un tanto en curso. La bola está en movimiento. Las raquetas se pueden mover con las teclas, pero la tecla de Espacio no debe funcionar. Si se aprieta se ignora. Cuando finaliza el tanto se vuelve al estado de SAQUE

Además del **botón de Start**, se añade otro de Terminación, para salir del juego en cualquier momento, y volver al **estado inicial**

En esta **animación** se muestra un ejemplo de uso

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L09/pong-03.gif)

Desde este enlace se puede probar: [https://obijuan.github.io/2019-2020-CSAAI-Practicas/P3/L9/pong-19.html](https://obijuan.github.io/2019-2020-CSAAI-Practicas/P3/L9/pong-19.html)

La **tecla de saque** se ha cambiado por la **s**. En cualquier momento, si se aprieta **Stop** se vuelve al **estado inicial**, y la partida acaba

En el programa principal añadimos un **objeto** para **definir** los tres estados, y una **variable de estado**, inicializada a **ESTADO.INIT**

```js
//-- Estados del juego
const ESTADO = {
  INIT: 0,
  SAQUE: 1,
  JUGANDO: 2,
}

//-- Variable de estado
//-- Arrancamos desde el estado inicial
let estado = ESTADO.INIT;
```
En diferentes puntos de nuestro programa principal **comprobamos el estado** en el que está el juego, y activaremos unas acciones o desactivaremos otras

Así, en la **función draw()**, se debe sacar un mensaje de "Pulsa Start!" sólo si estamos en el **estado inicial**. Añadimos este código:

```js
  //-- Dibujar el texto de comenzar
  if (estado == ESTADO.INIT) {
    ctx.font = "40px Arial";
    ctx.fillStyle = "green";
    ctx.fillText("Pulsa Start!", 30, 350);
  }
```

Si el juego está en el **estado de SAQUE**, se escribirá otro mensaje:

```js
  //-- Dibujar el texto de sacar
  if (estado == ESTADO.SAQUE) {
    ctx.font = "40px Arial";
    ctx.fillStyle = "yellow";
    ctx.fillText("Saca!", 30, 350);
  }
```

En la misma función de **draw()**, la **bola** sólo se dibujará si estamos en el estado **JUGANDO**:

```js
  //----- Dibujar la Bola
  //-- Solo en el estado de jugando
  if (estado == ESTADO.JUGANDO) {
    bola.draw();
  }
```

TODO

## Ejercicios

TODO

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
