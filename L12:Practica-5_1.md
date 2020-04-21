![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L12/Portada/Portada.png)

# Sesiones de Laboratorio 12 y 13: Práctica 5-1, 5-2

* **Tiempo**: 2h
* **Fecha**: Martes 21 y Jueves 23 de abril de 2020
* **Objetivos de las sesiones**:
  * Presentar la práctica 5
  * Aprender a acceder a los píxeles de las imágenes
  * Hacer nuestro primer filtro
  * Aprender a usar los deslizadores para introducir umbrales
  
## Contenido

* [Enunciado práctica 5](#enunciado-pr%C3%A1ctica-5)
  * [Mejoras](#mejoras)
* [Manipulación de imágenes y seguridad](#manipulaci%C3%B3n-de-im%C3%A1genes-y-seguridad)  
* [Copiando una imagen al canvas](#copiando-una-imagen-al-canvas)  
* [Accediendo a los píxeles de la imagen](#accediendo-a-los-p%C3%ADxeles-de-la-imagen)  
* [Pintando un pixel rojo](#pintando-un-pixel-rojo)  
* [Eliminar el canal rojo de toda la imagen](#eliminar-el-canal-rojo-de-toda-la-imagen)
* [Manejando un deslizador](#manejando-un-deslizador)
* [Umbral de color](#umbral-de-color-rojo)  
* [Filtro de grises](#filtro-de-grises)  
* [Prácticas terminadas](#pr%C3%A1cticas-terminadas)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado Práctica 5

El objetivo será practicar con la **manipulación de imágenes** en el **canvas**. Diseñar una aplicación en javascript en el navegador que muestra **una imagen**, la original. A esta imagen se le aplicará un filtro, que se seleccionará entre **dos filtros** disponibles y se generará una **segunda imagen** con el resultado.  

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L12/intro-01.png)

Los filtros se seleccionarán mediante dos botones. Uno transformará la imagen a escala de grises. El otro es un **filtro de color**, por umbrales. Dispondrá de **3 barras deslizantes** para seleccionar los umbrales de cada color: rojo, verde, azul. Un umbral de 0 hace que ese color en concreto desaparezca 

### Mejoras

Se deja a tu **creatividad** la inclusión de mejoras en la práctica. Da **rienda suelta a tu imaginación** e implementa las que quieras. No olvides explicar en el **README** las mejoras que hayas añadido

Estas son **algunas propuestas**:

* Aplicación de los filtros a **diferentes imágenes**. Tener en una parte dos o más imágenes iniciales. El filtro se aplicará a la imagen que esté seleccionada (y sólo a ella)
* Filtro adicional: **Imagen especular**. Dar la vuelta a la imagen, horizontalmente
* Filtro adicional: **Imagen boca abajo**
* Filtro adicional: Añadir **ruido**. Sumar o restar valores pequeños generados aleatoriamente para cada uno de los píxeles. De esta forma, cada pixel varía aleatoriamente (y ligeramente) sus valores

## Manipulación de imágenes y seguridad

Para **manipular imágenes** desde nuestros programas javascript utilizaremos el **Canvas**. Mediante la función **getImageData()** obtendremos los datos en crudo de la imagen y podremos leerla y modificarla. Este método, sin embargo, puede ser usado para provocar ataques [XSS](https://es.wikipedia.org/wiki/Cross-site_scripting). Por ello, este método está **protegido** y genera **excepciones de seguridad** cuando se usa con imágenes no autorizadas. Este es el típico **mensaje de ERROR** que se obtieneen la **consola del navegador**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L12/intro-02.png)

A efectos prácticas, esto significa que **No podemos** ejecutar el **código javascritpt** que use **getImageData()** directametne desde el navegador (bien directametne desde el Atom, con el previsualizador, o abriendo directamente el html con el protocolo file://), como hemos hecho hasta ahora, sino que las imágenes a usar **sólo pueden estar en el mismo servidor** en el que se encuentra la web

La solución para **trabajar en local** es **lanzar nuestro propio servidor web** desde la carpeta donde tenemos nuestros **ficheros html**  y **js** de nuestra práctica. Esto lo podemos hacer fácilmente usando el **servidor** que viene integrado con en uno de los **módulos de python**. Así, hay que abrir un **terminal** y ejecutar:

```
python -m http.server
```

Esto es válido para **cualquier sistema operativo** (Linux, Max, Windows), pero es necesario tener **python instalado**. Al ejecutar este comando se lanza el servidor. Para ver en el navegador nuestra práctica hay que acceder a esta URL: [http://0.0.0.0:8000/](http://0.0.0.0:8000/)

### Nota sobre Windows

Si lo estás probando en una **máquina windows**, usa este comando para **lanzar el servidor**:

```
python -m http.server --bind 127.0.0.1 8000
```

y la URL será esta:  http://127.0.0.1:8000

## Copiando una imagen al canvas

Comenzaremos con un **ejemplo** muy sencillo en el que se muestra la **imagen original** y se **copia** en un **canvas**. Es en el canvas donde accederemos a los **pixeles** de la imagen para realizar las manipulaciones

En los ejemplos utilizaremos el **logo de la URJC**, pero puedes usar la que tú quieras: [logoURJC.png](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L011-Practica-5-1/examples/logoURJC.png)

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L011-Practica-5-1/examples/logoURJC.png)

 Es importante que te la **descargues** y la coloques en el **mismo directorio** que los ficheros html, css y js de tu práctica

 Este es el código **HTML** usado en este ejemplo

* **Fichero HTML**: filtro.html

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Filtro</title>
    <link rel="stylesheet" href="filtro.css">
    <script src="filtro-1.js" defer></script>
  </head>
  <body>
    <p>Imagen original</p>
    <img src="logoURJC.png" id="imagesrc">
    <p>Imagen manipulada</p>
    <canvas id="canvas"></canvas>
  </body>
</html>
```

En la **hoja de estilo** simplemente se cambia el **fondo a gris** para que las imágenes, que tienen fondo blanco, resalten más

* **Fichero CSS**: filtro.css

```css
body {
  background-color: grey;
}
```

El código **javascript** establece el **tamaño** del canvas para que sea igual al de la imagen original e inserta la imagen en él

* **Fichero**: filtro-1.js

```js
console.log("Ejecutando JS....")

//-- Obtener elementos del DOM
const canvas = document.getElementById('canvas');
const img = document.getElementById('imagesrc')
const ctx = canvas.getContext('2d');

//-- Función de retrollamada de imagen cargada
//-- La imagen no se carga instantaneamente, sino que
//-- lleva un tiempo. Sólo podemos acceder a ella una vez
//-- que esté totalmente cargada
img.onload = function () {

  console.log("Imagen cargada");

  //-- Se establece como tamaño del canvas el mismo
  //-- que el de la imagen original
  canvas.width = img.width;
  canvas.height = img.height;

  //-- Situar la imagen original en el canvas
  //-- No se han hecho manipulaciones todavia
  ctx.drawImage(img, 0,0);
};

console.log("Fin...");
```

Ahora, para probarlo, **lanzamos primero el servidor** para evitar los problemas de seguridad (No hace falta lanzarlo cada vez, se ejecuta una vez y permanecerá ahí hasta que salgamos pulsando **Ctrl-C**)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L12/filtro-01.png)

Desde el **navegador** nos conectamos esta URL: [http://0.0.0.0:8000/filtro.html](http://0.0.0.0:8000/filtro.html). Abrimos **la consola del desarrollador** para ver lo que está ocurriendo

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L12/filtro-02.png)

En la parte superiore está la **imagen original**. Y en la parte inferior está la **imagen copiada** en el **canvas**. Esta será la que manipularemos

También nos fijaremos en el **orden** en el que aparecen las **trazas** en la **consola**. Vemos que el mensaje "Fin" que se ha situado en el código en la parte final, **NO** es lo último que aparece. Lo último es el mensaje que hemos situado en la **función de retrollamada** de la **carga de la imagen**. Esto es debido a que la imagen tarda un tiempo en cargarse. Sólo cuando se ha **terminado de cargar**, se ejecuta su función de retrollamada (callback), que es justo  lo que queríamos

¡Ya lo tenemos todo listo para empezar a manipularla! 

### Accediendo a los píxeles de la imagen

Las **imágenes** está formadas por unos puntitos muy pequeños, llamados [píxeles](https://es.wikipedia.org/wiki/P%C3%ADxel). Cada píxel está formado a su vez por tres **componentes**, una roja, una azul y una verde. La mezcla de esos colores primarios genera el resto de colores

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L011-Practica-5-1/filtro-02.png)

Cada componente se indica mediante un **byte**, por lo que tiene valores entre **0 y 255**. Además se añade una cuarta componente, el **grado de transparencia**, también de un byte. Por ello, cada **píxel** de la imagen se representa **4 bytes**: 3 para las componentes roja, verde y azul y uno adicional para el grado de transparencia

Para acceder a la información de los **píxeles** usamos el método **getImageData()** del contexto del **canvas**. Se le pasan como parámetros la esquina superior izquierda y la inferior derecha de la región que queremos **leer**. Para leer la **imagen completa** del canvas usaremos esta instrucción

```js
let imgData = ctx.getImageData(0, 0, canvas.width, canvas.height);
```

El objeto creado, **imgData**, es el que contiene el array **data** con la información de todos los píxeles. Para acceder más fácilmente lo situamos en una variable nueva, que llamaremos también **data**:

```js
let data = imgData.data
```
Las primeras cuatro posiciones del array (0,1,2 y 3) se corresponden con el **pixel (0,0)**, situado en la esquina superior izquierda, las siguientes cuatro con el situado a su derecha, en (1,0) y así sucesivamente hasta llegar al último elemento, que es el pixel de la esquina inferior derecha

En esta figura se muestran las **posiciones del array** correspondientes a la **imagen de prueba**, que tiene 400x179 píxeles

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L12/filtro-03.png)

Puesto que cada pixel tiene **4 bytes**, en las posiciones ***múltiplo de 4** se encuentran los canales rojos (data[i*4)), en las siguientes (data[i*4 + 1]) los verdes, luego los azules (data[i*4 + 2) y finalmete la transparencia (data[i*4 +3)

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L011-Practica-5-1/src/filtros-03.svg)

En este **código de ejemplo** se accede al **array data** de la imagen y se muestran en la consola su **tamaño**. Además, se muestran la **altura** y la **anchura** de la imagen, el **total de píxeles** y se calcula el tamaño que debería tener data para comprobar, que es correcto. Así, el **número total de píxeles** se obtiene multiplicando la altura por la anchura. Como cada pixel ocupa 4 bytes, en total el **tamaño del array de datos** debería ser de 4 por el número total de píxeles

* **Fichero**: filtro-2.js

```js
console.log("Ejecutando JS....")

//-- Obtener elementos del DOM
const canvas = document.getElementById('canvas');
const img = document.getElementById('imagesrc')
const ctx = canvas.getContext('2d');

//-- Función de retrollamada de imagen cargada
//-- La imagen no se carga instantaneamente, sino que
//-- lleva un tiempo. Sólo podemos acceder a ella una vez
//-- que esté totalmente cargada
img.onload = function () {

  //-- Se establece como tamaño del canvas el mismo
  //-- que el de la imagen original
  canvas.width = img.width;
  canvas.height = img.height;

  //-- Situar la imagen original en el canvas
  //-- No se han hecho manipulaciones todavia
  ctx.drawImage(img, 0,0);

  //-- Obtener la imagen del canvas en pixeles
  let imgData = ctx.getImageData(0, 0, canvas.width, canvas.height);

  //-- Obtener el array con todos los píxeles
  let data = imgData.data

  //-- Obtener el numero total de elementos en el array
  console.log("Tamaño de data: " + data.length)

  //-- El número total de pixeles es la altura por la anchura
  npixels = canvas.width * canvas.height
  console.log("Anchura (en pixeles): " + canvas.width)
  console.log("Altura (en pixeles): " + canvas.height)
  console.log("Pixeles totales: " + npixels)

  //-- Puesto que cada pixel ocupa 4 bytes, el array de píxeles
  //-- tiene un tamaño de 4 * numero de pixeles
  console.log("Total de datos de la imagen: " + npixels * 4)
};

console.log("Fin...");

```

Al **ejecutarlo** en el navegador obtenemos esta **información** en la consola:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L12/filtro-04.png)

Efectivamente, el tamaño del array data **coincide** con los cálculos hechos: **286400 posiciones**

## Pintando un pixel rojo

Llega el momento de manipular la imagen: cambiaremos un **pixel al color rojo**. Para ello tenemos que elegir un pixel de una posición, por ejemplo el **(200, 50)** y cambiar sus canales. Pondremos el **canal rojo a tope** (255) y los **canales verde** y **azul** a **0**. El de la transparencia lo dejaremos como esté

Primero calculamos la posición del pixel en el array. Es el pixel de la posición (200, 50): Hay 50 líneas de una anchura igual a canvas.width. En total 50*canvas.width píxeles. A esto le sumamos los 200 pixeles de la posición horizontal:

```js
let i = 200 + 50*canvas.width;
```

Y ahora **cambiamos los valores** del pixel que está a partir de la **posición i** del array:

```js
data[i*4] = 255;   //-- Canal rojo
data[i*4 + 1] = 0; //-- Canal verde
data[i*4 + 2] = 0; //-- Canal azul
```

Por último **actualizamos la imagen del canvas** con los nuevos datos. Esto lo hacemos ejecutando el método **putImageData()**

```js
ctx.putImageData(imgData, 0, 0);
```

El **código** completo es el siguiente:

* **Fichero**: filtro-3.js

```js
console.log("Ejecutando JS....")

//-- Obtener elementos del DOM
const canvas = document.getElementById('canvas');
const img = document.getElementById('imagesrc')
const ctx = canvas.getContext('2d');

//-- Función de retrollamada de imagen cargada
//-- La imagen no se carga instantaneamente, sino que
//-- lleva un tiempo. Sólo podemos acceder a ella una vez
//-- que esté totalmente cargada
img.onload = function () {

  //-- Se establece como tamaño del canvas el mismo
  //-- que el de la imagen original
  canvas.width = img.width;
  canvas.height = img.height;

  //-- Situar la imagen original en el canvas
  //-- No se han hecho manipulaciones todavia
  ctx.drawImage(img, 0,0);

  //-- Obtener la imagen del canvas en pixeles
  let imgData = ctx.getImageData(0, 0, canvas.width, canvas.height);

  //-- Obtener el array con todos los píxeles
  let data = imgData.data

  //-- data[0] es el canal rojo del pixel de la posición 0,0
  //-- data[1] es el canal verde del pixel 0,0
  //-- data[2] es el canal azul del pixel 0,0
  //-- data[3] es el canal de transparencia del pixel 0,0
  //-- data[4] es el canal ROJO del pixel 1,0
  //-- ....
  //-- En general, para el pixel i
  //-- data[4*i] es el canal rojo
  //-- data[4*i + 1]: Canal verde
  //-- data[4*i + 2]: Canal azul
  //-- data[4*i + 3]: Canal de transparencia

  //-- Colocar un pixel rojo en (200,50)

  //-- Obtener el numero de pixel a partir de su posicion
  let i = 200 + 50*canvas.width;

  //-- Pixel rojo: canal rojo a tope. Resto de colores a 0
  //-- La transparencia no se modifica
  data[i*4] = 255;    //-- Canal Rojo
  data[i*4 + 1] = 0;  //-- Canal Verde
  data[i*4 + 2] = 0;  //-- Canal azul

  //-- Poner la imagen modificada en el canvas
  ctx.putImageData(imgData, 0, 0);
};

console.log("Fin...");

```
Al ejecutarlo en el navegador veremos un **pixel rojo** en la zona  blanca. Es **un pixel muy pequeño**, hay que fijarse bien para verlo:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L12/filtro-05.png)

**¡Nuestra primera manipulación de imagen!**

### Eliminar el canal rojo de toda la imagen

Haremos nuestro **primer filtro**. Uno que **elimine toda la componente roja** de la imagen original. Para ello sólo hay que **recorrer** todos los píxeles del array poniendo a cero el rojo y dejando el resto igual. Sabemos que esta componente está en las posiciones 0, 4, 8... i * 4  así que sólo hay que usar un **bucle for** que recorra estos valores y lo tendremos listo

```js
for (let i = 0; i < data.length; i+=4) {
    data[i] = 0; //-- Canal rojo a 0
  }
```
 
El **código** completo es este:

* **Fichero**: filtro-4.js

```js
console.log("Ejecutando JS....")

//-- Obtener elementos del DOM
const canvas = document.getElementById('canvas');
const img = document.getElementById('imagesrc')
const ctx = canvas.getContext('2d');

//-- Función de retrollamada de imagen cargada
//-- La imagen no se carga instantaneamente, sino que
//-- lleva un tiempo. Sólo podemos acceder a ella una vez
//-- que esté totalmente cargada
img.onload = function () {

  //-- Se establece como tamaño del canvas el mismo
  //-- que el de la imagen original
  canvas.width = img.width;
  canvas.height = img.height;

  //-- Situar la imagen original en el canvas
  //-- No se han hecho manipulaciones todavia
  ctx.drawImage(img, 0,0);

  //-- Obtener la imagen del canvas en pixeles
  let imgData = ctx.getImageData(0, 0, canvas.width, canvas.height);

  //-- Obtener el array con todos los píxeles
  let data = imgData.data

  //-- Eliminar el canal Rojo:recorrer el array de datos
  //-- eliminado el canal rojo y dejando el resto igual que
  //-- estaba
  for (let i = 0; i < data.length; i+=4) {
    data[i] = 0; //-- Canal rojo a 0
  }

  //-- Poner la imagen modificada en el canvas
  ctx.putImageData(imgData, 0, 0);

  console.log("hola....");
};

console.log("Fin...");
```
Al ejecutarlo en el **navegador** obtenemos esto:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L12/filtro-06.png)

Observamos que la **corona** encima de la U se ha transformado en **negro**. El **fondo**, que era blanco, ahora es **azul claro**: sólo tiene componentes verde y azul. Lo que era negro lo sigue siendo (el negro no tiene componente roja)

### Manejando un deslizador

Los **deslizadores** son **elementos de entrada** que nos permiten introducir muy rápidamente un **número** dentro de un rango determinado. Nosotros los usaremos para establecer los umbrales de color entre 0 y 255

Los **deslizadores** se crean con la **etiqueta \<input\>** indicando el valor "range" en el atributo **type**:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>DESLIZADOR 1</title>
    <script src="deslizador.js" defer></script>
  </head>
  <body>
    <input type="range" id="deslizador" min="0" max="255" value="0"/>
    <p id="display">00</p>
  </body>
</html>
```

En este ejemplo colocamos un **deslizador**, y debajo pondremos su **valor**. Cada vez que se mueve con el ratón, se activará el **evento input**, que podemos capturar desde nuestros programas javascript:

```js
console.log("Deslizador... main")

const deslizador = document.getElementById('deslizador')
const display = document.getElementById('display')

deslizador.oninput = () => {
    display.innerHTML = deslizador.value
}
```

El **valor del deslizador** se encuentra en el atributo **value**. Cada vez que lo movemos, situamos su valor en el párrafo **display** para visualizarlo:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L011-Practica-5-1/filtro-07.gif)

### Umbral de color rojo

Haremos un **filtro** usando el **deslizador** para variar el **umbral de color rojo**. Todos aquellos píxeles cuyo nivel de rojo esté por **encima del umbral**, se limitarán al valor de este umbral. O dicho de otra manera, el umbral determina el **nivel máximo de rojo** permitido 

Este es el nuevo **fichero HTML**. Estamos utilizando [esta imagen](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L011-Practica-5-1/examples/FPGA.jpg) y debajo de ella se sitúa el deslizador. La **imagen original** está **oculta**. Sólo se muestra la final

* **Fichero**: filtro-5.html

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Filtro 5</title>
    <link rel="stylesheet" href="filtro-5.css">
    <script src="filtro-5.js" defer></script>
  </head>
  <body>
    <canvas id="canvas"></canvas>
    <img src="FPGA.jpg" id="imagesrc">
    <p>Establece el umbral de rojo:</p>
    <input type="range" id="deslizador" min="0" max="255" value="255"/>
    <p id="range_value">00</p>
  </body>
</html>
```

En el **fichero de estilo** indicamos que la imagen identificada como **imagesrc** no esté visible:

* **Fichero**: filtro-5.css

```css
#imagesrc {
  display:none;
}
```

El **filtrado** se realiza con este **bucle**:

```js
  //-- Filtrar la imagen según el nuevo umbral
    for (let i = 0; i < data.length; i+=4) {
      if (data[i] > umbral)
        data[i] = umbral;
    }
```

El **código completo** en javascript es el siguiente:

* Fichero: filtro-5.js

```js
console.log("Ejecutando JS....")

//-- Obtener elementos del DOM
const canvas = document.getElementById('canvas');
const img = document.getElementById('imagesrc');
const ctx = canvas.getContext('2d');

//-- Acceso al deslizador
const deslizador = document.getElementById('deslizador');

//-- Valor del deslizador
const range_value = document.getElementById('range_value');

//-- Función de retrollamada de imagen cargada
//-- La imagen no se carga instantaneamente, sino que
//-- lleva un tiempo. Sólo podemos acceder a ella una vez
//-- que esté totalmente cargada
img.onload = function () {

  //-- Se establece como tamaño del canvas el mismo
  //-- que el de la imagen original
  canvas.width = img.width;
  canvas.height = img.height;

  //-- Situar la imagen original en el canvas
  //-- No se han hecho manipulaciones todavia
  ctx.drawImage(img, 0,0);

  console.log("Imagen lista...");
};


//-- Funcion de retrollamada del deslizador
deslizador.oninput = () => {
  //-- Mostrar el nuevo valor del deslizador
  range_value.innerHTML = deslizador.value;

  //-- Situar la imagen original en el canvas
  //-- No se han hecho manipulaciones todavia
  ctx.drawImage(img, 0,0);

  //-- Obtener la imagen del canvas en pixeles
  let imgData = ctx.getImageData(0, 0, canvas.width, canvas.height);

  //-- Obtener el array con todos los píxeles
  let data = imgData.data

  //-- Obtener el umbral de rojo del desliador
  umbral = deslizador.value

  //-- Filtrar la imagen según el nuevo umbral
  for (let i = 0; i < data.length; i+=4) {
    if (data[i] > umbral)
      data[i] = umbral;
  }

  //-- Poner la imagen modificada en el canvas
  ctx.putImageData(imgData, 0, 0);
}

console.log("Fin...");
```

En esta **animación** lo vemos en acción:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L12/filtro-07.gif)


## Filtro de grises

Un filtro para eliminar los colores y quedarse sólo con el **nivel de grises** se hace de una forma parecida. Hay que obtener los **niveles de color** y calcular el **brillo** usando esta **ecuación**:

```
brillo = (3 * r + 4 * g + b)/8
```
Luego hay que asignar este valor a los tres canales (para que todos tengan el mismo)

## Prácticas terminadas

En cuanto termines la práctica 5, ya habrás **completado el laboratorio**, y ¡tendrás la asignatura dominada!  

Espero que te haya resultado interesante, y que te sirva de utilidad para tu vida profesional  
¡Que las aplicaciones web te acompañen!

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
