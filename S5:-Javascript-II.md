![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/S5/Portada/Portada.png)

# Sesión 5: Javascript

* **Tiempo**: 2h (50 + 50min)
* **Fecha**: Martes, 25-Febrero-2020 
* **Objetivos de la sesión**:
  * Seguimos aprendiendo conceptos básicos de Javascript, que nos permitan hacer las prácticas

## Contenido

* [Introducción](#introducci%C3%B3n)
* [Contando clicks](#contando-clicks)  
  * [Añadiendo los clicks al párrafo](#a%C3%B1adiendo-los-clicks-al-p%C3%A1rrafo)  
* TODO
* [El rincón friki](#el-rinc%C3%B3n-friki)
* [Descargas](#descargas)
* [Autor](#autor)
* [Créditos](#creditos)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

TODO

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
