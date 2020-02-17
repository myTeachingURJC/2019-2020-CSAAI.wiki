![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/S04/Portada/Portada.png)

# Sesión 4: Javascript

* **Tiempo**: 2h (50 + 50min)
* **Fecha**: Martes, 17-Febrero-2020 
* **Objetivos de la sesión**:
  * Introducción al lenguaje Javascript
  * Acceso a los elementos HTML
  * Acceso al estilo

## Contenido

* [Introducción](#introducci%C3%B3n)
* [Usos de Javascript](#usos-de-javascript)
* [JS en el cliente](#js-en-el-cliente)
  * [Programa hola mundo](#programa-hola-mundo)
  * [Ejecutando JS desde nuestros documentos HTML](#ejecutando-js-desde-nuestros-documentos-html)
    * [Desde las etiquetas HTML](#desde-las-etiquetas-html)
    * [Usando la etiqueta <script>](#usando-la-etiqueta-script)
    * [Javascript en un fichero externo](#javascript-en-un-fichero-externo)
  * [Punto de entrada al cargar la página: main()](#punto-de-entrada-al-cargar-la-p%C3%A1gina-main)
  * [Plantilla para nuestros proyectos](#plantilla-para-nuestros-proyectos)
* [Accediendo a los elementos HTML](#accediento-a-los-elementos-html)
  * [Ejemplo 1: Leyendo un párrafo](#ejemplo-1-leyendo-un-p%C3%A1rrafo)
* [Eventos](#eventos)
  * [Ejemplo 2: Detectando un click](#ejemplo-2-detectando-un-click)
  * [Ejemplo 3: Manejador compacto](#ejemplo-3-manejador-compacto)
  * [Ejemplo 4: Notación => ()](#ejemplo-4--notaci%C3%B3n--)
* [Modificando elementos HTML](#modificando-elementos-html)
  * [Ejemplo 5: Escribiendo texto en un párrafo](#ejemplo-5-escribiendo-texto-en-un-p%C3%A1rrafo)
* [El rincón friki](#el-rinc%C3%B3n-friki)
* [Descargas](#descargas)
* [Autor](#autor)
* [Créditos](#creditos)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

* Sintáxis derivada de C y Java. No tiene nada que ver con Java
* Aparición 1995. Netscape. Lenguaje de scripts para navegadores
* 1997 sale el primer estándar: ECMAScript 
* Javascript está en el top 1 de lenguajes más usados, en github ([Octoverse, 2019](https://octoverse.github.com/#top-languages))

## Usos de Javascript

Hay un **nucleo de js** común a todos los usos: la propia definición del lenguaje (ECMAscript 6)

Los **usos** son:

* **JS en cliente**. Se ejecuta en el navegador
  * Interactuar con el navegador
  * Interactuar con los documentos HTML
  * Dibujar en la página
  * El código se ejecuta **dentro del navegador**
* **JS en servidor**: node.js. Es un lenguaje que se **ejecuta sobre la máquina** (y por tanto se tiene acceso a todos los recursos)
* **Programas de ordenador con interfaz web**: [electron](https://electronjs.org/). Aplicaciones multiplataforma (que en realidad son webs locales)

## JS en el cliente

En esta asignatura nos centraremos en usar **JS** para desarrollar la **parte del cliente** y crear **páginas web interactivas**

### Programa Hola Mundo

El programa **hola mundo** en Javascript es el siguiente:

```javascript
console.log("¡¡Hola Mundo!!")
```

Al ejecutarlo muestra el mensaje "**¡¡Hola mundo!!**" en la consola del navegador. Para probarlo abrimos el navegador (Por ejemplo Firefox) y en el menú superior derecho pinchamos abrimos la opción de **web developer/Web console**

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/js-01.gif)

Esto nos abre una console con el **intérprete de Javascript** listo. Ahí escribimos nuestro código javascript para probarlo

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/js-02.png)

### Ejecutando JS desde nuestros documentos HTML

Existen **tres formas** de enlazar nuestro código javascript con el HTML

#### Desde las etiquetas HTML

El código javascript lo podemos empotrar directamente en las etiquetas HTML. Por un lado podemos **ejecutar el código** cuando ocurra un **evento**, como un **click** de ratón (onclick).  Por otro lado podemos ejecutarlo al **pinchar sobre un enlace**. En este documento se muestran ambas posibilidades:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Hello-01</title>
  </head>
  <body>
    <p onclick="console.log('Pulsado sobre Párrafo')">Haz click aquí....</p>
    <a href="javascript:console.log('Pulsado sobre enlace')">Haz click aqui....</a>
  </body>
</html>
```
Dentro del cuerpo se han definido un **párrafo** y un **enlace**. En el párrafo se ha cambiado el valor del atributo **onclick**:

```
onclick="console.log('Pulsado sobre Párrafo')"
```
Esto significa que cada vez que se genere el **evento click** sobre este **párrafo**, se ejecutará el código javascript que está entrecomillado

Para probarlo lo **abrimos en el navegador**, y sacamos la **consola**

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/js-03.png)

Al hacer **click** sobre el párrafo y sobre el enlace obtenemos los mensajes en la consola

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/js-04.gif)

Aunque podemos incluir javascript dentro del HTML, **NO ES BUENA PRÁCTICA HACERLO**. Nosotros siempre situaremos nuestro código en un **fichero separado**. Este estilo empotrado sólo lo utilizaremos una vez en nuestros código: para **llamar a nuestro programa principal** (main)

#### Usando la etiqueta <script> 

El navegador ejecutará **cualquier código javascript** delimitado por las etiquetas **<script>** y **</script>**. En este ejemplo se ha incluido **código javascript** en el **cuerpo del HTML** (pero se puede poner también en la cabeza) que muestra un par de mensajes en la **consola**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Hello-02</title>
  </head>
  <body>
    <p>Esto es un párrafo</p>

    <!-- Aquí ponemos el código javascript -->
    <script>
      console.log("Mensaje 1....")
      console.log("Mensaje 2....")
      //-- Resto de código javascript...
    </script>

  </body>
</html>
```
Al **ejecutarlo** y abrir la **consola** vemos esto

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/js-05.png)

Igual que hemos comentado en el caso anterior, **NO ES UNA BUENA PRÁCTICA** colocar código dentro del HTML. Es preferible situar el código javacript en un fichero separado

#### Javascript en un fichero externo

Esta es la forma recomendada de hacer: Situar el código javascript en un **fichero separado**. Usamjos el **atributo src** de la etiqueta <script> para especificar el fichero javascript. En este ejemplo HTML se invoca el código javascript que está situado en el fichero **hello-03.js**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Hello-03</title>
    <script src="hello-03.js"></script>
  </head>
  <body>
    <p>Esto es un párrafo del ejemplo 3</p>
  </body>
</html>
```

El **código javascript** es el siguiente:

```javascript
// Programa javascript fuera del HTML
console.log("Estoy fuera del HTML")
console.log("Se recomienda hacerlo así")
console.log("-----")
```

Al **ejecutarlo** y ver la **consola** obtenemos lo siguinte

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/js-06.png)

### Punto de entrada al cargar la página: main

Para evitar problemas, conviene que nuestro **código javascript** se **ejecute** una vez que se **ha cargado la página**. Esto lo logramos haciendo que se llame a una **función de nuestro código** cuando ocurre el **evento load**, que indica que la página ya está cargada. Esta primera función de entrada la denominaremos **main()**, y la llamamos usando el atributo **onload** en la etiqueta **body**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Main 1</title>
    <!-- Código javascript -->
    <script src="main-1.js"></script>
  </head>
  <!-- Punto de entrada a nuestro código: en cuanto se haya
       cargado la página se llama a main() -->
  <body onload="main()">
    <p>Párrafo del ejemplo MAIN 1</p>
  </body>
</html>

```

Observa la siguiente línea. Es ahí donde enlazamos con el código en javascript: **nuestro punto de entrada**

```
<body onload="main()">
```

En el **fichero** javascript **externo** definimos la función **main()**

```javascript
//-- Punto de entrada: una vez cargada la página se llama a esta
//-- funcion: ahí comienza nuestro programa principal
function main()
{
  console.log("La página ya está cargada")
  console.log("Ahora es seguro ejecutar el código js")
}

```

Lo **ejecutamos** y abrimos la **consola**:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/js-07.png)

### Usando el atributo defer

Otra forma de hacer lo mismo, es definir el fichero javascript en la **cabeza del HTML** y utilizar el **atributo defer**. Esto retrasa la ejecución del javascritp hasta que se ha leido el fichero HTML completo

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Main 1</title>
    <!-- Código javascript -->
    <!-- Este script se ejecutará una vez
         leido y procesado el html completo -->
    <script src="main-1.js" defer></script>
  </head>
  <body>
    <p>Párrafo del ejemplo MAIN 1</p>
  </body>
</html>
```
Y este es el código **javascript**

```js
console.log("La página ya está cargada")
console.log("Ahora es seguro ejecutar el código js")
console.log("defer....")
```

### Plantilla para nuestros proyectos

TODO: Cambiar para usar el atributo defer

Nuestros proyectos tendrán un fichero **HTML** con la estructura y contenido, otro **CSS** con el estilo y un tercero **JS** con el código. La **plantilla HTML** es la siguiente:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Plantilla</title>

    <!-- Hoja de estilo -->
    <link rel="stylesheet" href="plantilla.css">

    <!-- Código javascript -->
    <script src="plantilla.js" defer></script>
  </head>

  <body>
    <h2>Proyecto plantilla</h2>
    <p>Plantilla mínima para nuestros proyecos, que tendrán un fichero HTML,
       uno CSS para la hoja de estilo, y otro para el código JS. Todos
       por separado
      </p>
  </body>
</html>
```

Esta plantilla carga una **hoja de estilos** y un **código javascript** desde ficheros exteriores

El resto del fichero HTML lo haremos como hasta ahora: colocando etiquetas con sus identificadores **id** y agrupándolas en clases con **class**

La **hoja de estilos** usada en la plantilla es esta:

```css
body {
  background-color: lightblue;
}

h2 {
  color:blue;
}

p {
  color: green;
}

```

y el **codigo javascript** este:

```javascript

//-- Punto de entrada: una vez cargada la página se llama a esta
console.log("Aquí comienza tu código JS...")
console.log("¡Que comiencen los juegos del JS!")
```

Al **ejecutarlo** en el navegador y **abrir la consola** vemos estos:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/js-08.png)

## Accediento a los elementos HTML

Desde el **código javascript** tenemos acceso a todos los elementos del árbol HTML mediante el [DOM](https://es.wikipedia.org/wiki/Document_Object_Model): **Modelo de Objetos del documento**

### Ejemplo 1: Leyendo un párrafo

Partimos de este **fichero HTML** donde hay un párrafo identificado como "test". Vamos a leerlo desde javascript

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Ejemplo 1</title>
    <!-- Código javascript -->
    <script src="ejemplo-1.js"></script>
  </head>

  <!-- Punto de entrada a nuestro código: en cuanto se haya
       cargado la página se llama a main() -->
  <body onload="main()">
    <p id="test">Esto es un párrafo de prueba</p>
  </body>
</html>
```

El **nodo raiz** del documento HTML es el objeto **document**, que tiene una serie de **propiedades** y **métodos** que podemos usar para navegar por los elemento HTML, leerlos y modificarlos. Para localizar el párrafo identificado como **"test"** usamos el método **getElementById('test')**. El texto contenido en un elemento HTML es accesible mediante la **propiedad innerHTML**

Este es el código **javascript** de ejemplo, que se invoca una vez cargada la página. Lo primero que hacemos es **localizar** el párrafo test, y luego **imprimimos su texto**

```javascript
//-- Punto de entrada: una vez cargada la página se llama a esta
//-- funcion: ahí comienza nuestro programa principal
function main()
{
  //-- Leer el párrafo identificado como test
  test = document.getElementById('test')

  //-- Mostrar en la consola el contenido del párrafo
  //-- (es la propiedad innerHTML)
  console.log("Párrafo test leido. Dice:")
  console.log(test.innerHTML)
}
```

Al **ejecutarlo** en el navegador y abrir la **consola** vemos lo siguiente:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/js-09.png)

Efectivamente, al ejecutarse el código javascript, ha impreso en la consolalo mismo que había en el párrafo en el HTML

## Eventos

Javascript es un **lenguaje orientado a eventos**, pensado para **ejecutar acciones** cada vez que ocurren cosas, como un click del ratón, la pulsación de una tecla, la carga de una página, etc

Las funciones que atienden a esos eventos se denominan **manejadores**. Los elementos HTML tiene unos atributos para definir estos manejadores. Ya conocemos dos: **onclick** y **onload**

### Ejemplo 2: Detectando un click

Vamos a **configurar un manejador** para que cada vez que se haga **click** sobre el párrafo identificado como **test** se imprima un **mensaje en la consola**. El **código HTML** es el siguiente (es similar al del ejemplo 1)

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Ejemplo 2</title>
    <!-- Código javascript -->
    <script src="ejemplo-2.js"></script>
  </head>

  <!-- Punto de entrada a nuestro código: en cuanto se haya
       cargado la página se llama a main() -->
  <body onload="main()">
    <p id="test">Esto es un párrafo de prueba</p>
  </body>
</html>
```
El **código javascript** es el siguiente. Definimos la función **manejador_parrafo()** para que se ejecute con cada click de ratón. En el **main()** configuramos el manejador

```javascript
//-- Manejador del evento click sobre el párrafo test
//-- Cada vez aue se hace click en el se invoca a esta funcion
function manejador_parrafo()
{
  console.log("Click sobre el párrafo...")
}

//-- Punto de entrada: una vez cargada la página se llama a esta
//-- funcion: ahí comienza nuestro programa principal
function main()
{
  console.log("En función main()...")

  //-- Leer el párrafo identificado como test
  test = document.getElementById('test')

  //-- Configurar el manejador para el evento de
  //-- pulsación de botón: que se ejecute la
  //-- funcion manejador_parrafo()
  test.onclick = manejador_parrafo;

}
```
**FIJATE** en la línea:

```javascript
test.onclick = manejador_parrafo;
```
Estamos usando la **función manejador_parrafo** como un **objeto**, y por eso NO usamos manejador_parrafo() con los paréntesis al final. Si se ponen los paréntesis lo que se hace es llamar a la función primero y asignar a onclick el valor devuelto por ella. Es un **ERROR MUY COMUN**

Lo **ejecutamos** en el navegador y **abrimos la consola**

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/js-10.png)

En esta **animación** lo vemos en funcionamiento. Se hace un click **4 veces**. La primera aparece el mensaje, y en las restantes aparece un número a la izquierda del texto, indicando que se repite el número de veces indicado por el número

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/js-11.gif)

Si **recargamos** la página, se hace un **reset** y se ejecuta el programa otra vez desde el comienzo

### Ejemplo 3: Manejador compacto

En Javascript se usan tanto los eventos, que no hace falta definir una nueva función externa, sino que se puede **crear en la propia asignación del manejador**. Así, el código javascript del ejemplo anterior se podría escribir de esta manera:

```javascript
//-- Punto de entrada: una vez cargada la página se llama a esta
//-- funcion: ahí comienza nuestro programa principal
function main()
{
  console.log("En función main()...")

  //-- Leer el párrafo identificado como test
  test = document.getElementById('test')

  //-- Configurar el manejador para el evento de
  //-- pulsación de botón
  test.onclick = function () {
    console.log("Click sobre el párrafo...")
  }
}
```
La **función manejador_párrafo()** ha desaparecido, y se ha incluido directamente en la asignación a test.onclick:

```javascript
  test.onclick = function () {
    console.log("Click sobre el párrafo...")
  }
```

El **comportamiento** es **exactamente el mismo** que antes: cada vez que se hace click sobre el párrafono, se ejecuta el código console.log("Click sobre el párrafo..."). La diferencia es que esta **notación** es **más compacta**, y nos **ahorramos** el tener que definir el nombre de una función. Lo cual tiene mucho sentido, porque esta función nunca será llamada desde otro lugar, sino que sólo se ejecuta al hacer click en el párrafo

### Ejemplo 4:  Notación () => 

Existe todavía otra notación más compacta para definir los manejadores, que nos ahorra escribir la palabra clave **function**. Este ejemplo es igual que los dos anteriores, pero usando esta nueva notación

```javascript
//-- Punto de entrada: una vez cargada la página se llama a esta
//-- funcion: ahí comienza nuestro programa principal
function main()
{
  console.log("En función main()...")

  //-- Leer el párrafo identificado como test
  test = document.getElementById('test')

  //-- Configurar el manejador para el evento de
  //-- pulsación de botón
  test.onclick = () => {
    console.log("Click sobre el párrafo...")
  }
}
```

## Modificando elementos HTML

Una vez que hemos localizado el **elemento html**, no sólo podemos **leer sus propiedades**, sino que las **podemos modificar**. He incluso se pueden **añadir nuevos elementos HTML** para que se incorporen al **árbol**

### Ejemplo 5: Escribiendo texto en un párrafo

Haremos un ejemplo que **cambie el texto** de un párrafo al hacer click sobre otro párrafo. En el **HTML** definimos **dos párrafos**, identificados como **test1** y **test2**:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Ejemplo 5</title>
    <!-- Código javascript -->
    <script src="ejemplo-5.js"></script>
  </head>

  <!-- Punto de entrada a nuestro código: en cuanto se haya
       cargado la página se llama a main() -->
  <body onload="main()">
    <p id="test1">Este es el párrafo test1</p>
    <p id="test2">Haz click aquí para modificar el párrafo 1</p>
  </body>
</html>
```
Desde el código javascript definimos el **manejador** para que se ejecute al hacer **click** sobre el **párrafo 2**. Dentro del manejador, obtenemos el elemento párrafo 1 y cambiamos su texto asignando uno nuevo a través de la propiedad **innerHTML**

```javascript
//-- Punto de entrada: una vez cargada la página se llama a esta
//-- funcion: ahí comienza nuestro programa principal
function main()
{
  console.log("En función main()...")

  //-- Leer el elemento párrafo test2
  test2 = document.getElementById('test2')

  //-- Configurar el manejador para el evento de
  //-- pulsación de botón
  test2.onclick = () => {
    console.log("Click sobre el párrafo 2...")

    //-- Obtener el elemento párrafo 1 para modificarlo
    test1 = document.getElementById('test1')

    //-- Cambiar su texto
    test1.innerHTML = "¡TEXTO CAMBIADO!"
  }

}
```
Ejecutamos el código en el navegador, con la consola abierta. Al hacer click en el párrafo inferior, el texto del párrafo superior cambia:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/js-12.png) 

En esta **animación** vemos el proceso completo. Al hacer una **recarga** de la página aparece el **texto original**

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/js-13.gif)

# Descarga
* Transparencias de la asigntura de Tecnologías web de la **Universidad de Alicante**
  * [Introducción a Javascript](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/downloads/intro%20a%20js.pdf)
  * [Javascript DOM](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/downloads/javascript-dom.pdf)
  * [Javascript eventos](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/downloads/js%20eventos.pdf)

# El rincón Friki

TODO

# Descargas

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
