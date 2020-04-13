![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L10/Portada/Portada.png)

# Sesión Laboratorio 10: Práctica 4-1

* **Tiempo**: 2h
* **Fecha**: Martes, 14 de Abril de 2020
* **Objetivos de la sesión**:
  * 
  
## Contenido

* TODO
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado Práctica 4

**Realizador de TV**. El objetivo de esta práctica es aprender a manejar **vídeo** y **audio** en los clientes javascript. Se propone realizar una aplicación web para un **realizador de televisión**, que tiene 3 **fuentes de vídeo** disponibles y debe **seleccionar** en cada momento qué mostrar en la señal de **vídeo final** que se está retransmitiendo

En este **esquema** se muestra la idea. El cuadro superior representa el **vídeo seleccionado**, que es el que se está **emitiendo en directo**. Los recuadros inferiores scontienen las tres fuentes de vídeo, que se están reproduciendo (sin audio)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L10/realizador-01.png)

Mediante tres botones, se **selecciona** la fuente a mostrar. Deberá indicarse mediante un recuadro la fuente que se está visualizando actualmente

Sólo se escuchará el audio de la fuente seleccionada

### Mejoras

* **Modo automático**: Mediante un botón se activará el modo automático. Si se está en este modo, se retransmiten 3 segundos de cada fuente y se pasa a la siguiente. Los pulsadores de selección no deberán funcionar en este modo. Al apretar el pulsador de modo manual, se vuelve al modo normal

* **Reproducción en bucle**: Si se activa este modo, cada vez que se selecciona una fuente, se reproduce sólo durante 2 segundos y se vuelve atrás (2 segundos), repitiéndose ese trozo de dos segundos en bucle, constantemente. Mientras está activo ese modo se debe poder cambiar la fuente de vídeo (y el bucle se hará con la nueva fuente)

* **Imagen estática**: Añadir un cuarto canal que permita mostrar una imagen estática, con un mensaje que ponga "Emisión en Pruebas". Este canal se podrá seleccionar en cualquier momento


## Actividades guiadas

### Preparar práctica 4

* Créate en el github un repositorio con este nombre:  **2018-19-CSAAI-Video**
* **¡Importante!**. Al crear el repo inicialízalo con un **README**
* Cambia las **propiedades** del repo para que sea accesible como un **página web**

### Eventos de ratón

El **movimiento del ratón** sobre los diferentes elementos de la **página web** genera eventos que podemos capturar desde nuestros **programas javascript**, de igual manera que hicimos con las teclas. Se puede encontrar más información sobre estos eventos en este enlace: [Eventos de raton: W3school](https://www.w3schools.com/jsref/obj_mouseevent.asp)

#### Detectando el ratón sobre un elemento

Para detectar cuándo el ratón se ha situado sobre un elemento usamos el **evento mouseover**. Vamos a probarlo con un ejemplo. En el **fichero HTML** ponermos un **párrafo**, identificado como parrafo

```html
<!DOCTYPE html>
<html lang="s" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Mouse 01</title>
    <script src="mouse-01.js"></script>
  </head>
  <body onload="main();">
    <p id="parrafo">Pasa el ratón por encima de este párrafo</p>
  </body>
</html>
```

Desde el **fichero javascript** establecemos una **función de retrollamada** para que se imprima en la **consola** un mensaje cada vez que **el ratón pasa por encima del párrafo**

```javascript
function main()
{
  console.log("Probando...")

  parrafo = document.getElementById('parrafo')

  parrafo.onmouseover = () => {
    console.log("Mouse over!!")
  }
}
```

Lo probamos desde el **navegador**. Este es el resultado. El evento sólo se activa cuando **el ratón entra en el párrafo**. Una vez dentro no se vuelve a producir hasta que el ratón sale y vuelve a entrar

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L09-practica-4-1/raton-01.gif)

#### Detectando cuándo el ratón sale de un elemento

Para saber cuándo **el ratón ha abandonado un elemento**, usamos el **evento mouseout**. Haremos el mismo ejemplo, pero cambiando el color del fondo del párrafo al entrar con el ratón y se restaurándolo al salir. El **fichero javascript** es el siguiente:

```javascript
function main()
{
  console.log("Probando2...")

  parrafo = document.getElementById('parrafo')

  parrafo.onmouseover = () => {
    console.log("Mouse over!!")
    parrafo.style.backgroundColor = "red"
  }

  parrafo.onmouseout = () => {
    console.log("Mouse out!!")
    parrafo.style.backgroundColor = ""
  }
}
```
Este es el **resultado** al probarlo en el **navegador**:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L09-practica-4-1/raton-02.gif)

### Reproducción de vídeo local

Para hacer pruebas con vídeo es muy útil utilizar **ficheros .mp4** de vídeo almacenados localmente, ya que pueden tener un tamaño mayor. Para reproducirlo se usa la etiqueta **\<video\>** a la que se agregan **atributos**. Puedes encontrar la lista de todos los atributos en este enlace: [Atributos vídeo html5 (w3school)](https://www.w3schools.com/tags/tag_video.asp)

Los **atributos** que vamos a usar en este **ejemplo** son:

* **autoplay**: El vídeo arranca al cargarse la página
* **loop**: El vídeo se reproduce en bucle: en cuanto acabe vuelve a empezar
* **muted**: Silenciar el vídeo. El audio no se reproduce

Este es el **fichero html**:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Video 01</title>
    <script src="video-01.js"></script>
  </head>
  <body onload="main();">
    <p>Prueba de video</p>
    <video id="video1" autoplay loop muted>
      <source src="video-src-01-robot.mp4"/>
    </video>
  </body>
</html>
```

El fichero con el vídeo que se está empleando es este: [video-src-01-robot.mp4](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L09-practica-4-1/examples/video-src-01-robot.mp4)

El **programa en javascript** escribe una traza en la **consola** para comprobar que se está ejecutando correctamente y establece el **tamaño** del vídeo a **200x100 píxeles**

```javascript
function main()
{
  console.log("Video 01...")

  //-- Obtener el elemento de video
  video1 = document.getElementById("video1")

  //-- Establecer el tamaño del vídeo
  video1.width = 200;
  video1.height= 100;
}
```

Al **probarlo** en el navegador **obtenemos** esto:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L09-practica-4-1/video-01.gif)

### Especificando una fuente remota de vídeo

Para la **reproducción del vídeo** se puede indicar cualquier **fuente remota**, situada en algún servidor de internet. Simplemente hay que por la **URL** en el **atributo src** de la etiqueta **\<source\>** dentro del elemento vídeo

En este ejemplo no se especifica ninguna fuente en el fichero HTML. Se ha colocado un **botón** para visualizar el vídeo. Cuando se aprieta se selecciona una **fuente de vídeo remota**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Video 02</title>
    <script src="video-02.js"></script>
  </head>
  <body onload="main();">
    <p>Prueba de video</p>
    <video id="video1" autoplay loop muted></video>
    <br>
    <button type="button" id="play">VER VIDEO</button>
  </body>
</html>
```

Este es el **programa javascript**:

```javascript
function main()
{
  console.log("Video 02...")

  //-- Obtener el elemento de video
  video1 = document.getElementById("video1")

  //-- Establecer el tamaño del vídeo
  video1.width = 200;
  video1.height= 100;

  //-- Boton de Play
  ver = document.getElementById('play')

  //-- Al apretar el boton de ver video
  ver.onclick = () => {
    console.log("Ver!")

    //-- Indicar la fuente del vídeo
    video1.src ="https://gsyc.urjc.es/jmplaza/csaai/realizador-fuente1.mp4"
  }
}
```

Cuando se carga la página no aparece nada, porque no hay ningún vídeo seleccionado. Al **apretar el botón** se añade la fuente en el **atributo src** del elemento video1 y el vídeo aparece y se empieza a **reproducir**

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/L09-practica-4-1/video-02.gif)


## Actividades no guiadas

* Empieza con la práctica 4
* Para las fuentes de vídeo puedes usar las que quieras. Aquí hay tres fuentes que se grabaron con estudiantes del curso 2016-2017. Están alojadaas en los servidores de la escuela:
  * [https://gsyc.urjc.es/jmplaza/csaai/realizador-fuente1.mp4](https://gsyc.urjc.es/jmplaza/csaai/realizador-fuente1.mp4)
  * [https://gsyc.urjc.es/jmplaza/csaai/realizador-fuente2.mp4](https://gsyc.urjc.es/jmplaza/csaai/realizador-fuente2.mp4)
  * [https://gsyc.urjc.es/jmplaza/csaai/realizador-fuente3.mp4](https://gsyc.urjc.es/jmplaza/csaai/realizador-fuente3.mp4)  
* Puedes encontrar más información sobre cómo usar el vídeo en javascript en estos enlaces:
  * [CSAAI Teoría. Sesión 6: elementos de audio y vídeo](https://github.com/myTeachingURJC/2018-19-CSAAI/wiki/S6:-Elementos-de-audio-y-v%C3%ADdeo#elemento-v%C3%ADdeo)
  * [Tutorial de vídeo en el W3School](https://www.w3schools.com/html/html5_video.asp)
  * [Tutorial de Audio en el W3School](https://www.w3schools.com/html/html5_audio.asp)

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
