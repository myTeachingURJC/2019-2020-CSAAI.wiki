![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L10/Portada/Portada.png)

# Sesiones de Laboratorio 12 y 13: Práctica 5-1, 5-2

* **Tiempo**: 2h
* **Fecha**: Martes 21 y Jueves 23 de abril de 2020
* **Objetivos de las sesiones**:
  * Presentar la práctica 5
  * Aprender a acceder a los píxeles de las imágenes
  * Hacer nuestro primer filtro
  * Aprender a usar los deslizadores para introducir umbrales

  
## Contenido

* [Enunciado práctica 4](#enunciado-pr%C3%A1ctica-4) 
  * [Mejoras](#mejoras)  
* [Especificando una fuente remota de vídeo](#especificando-una-fuente-remota-de-v%C3%ADdeo)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado Práctica 4

**Realizador de TV**. El objetivo de esta práctica es aprender a manejar **vídeo** y **audio** en los clientes javascript. Se propone realizar una aplicación web para un **realizador de televisión**, que tiene 3 **fuentes de vídeo** disponibles y debe **seleccionar** en cada momento qué mostrar en la señal de **vídeo final** que se está retransmitiendo

En este **esquema** se muestra la idea. El cuadro superior representa el **vídeo seleccionado**, que es el que se está **emitiendo en directo**. Los recuadros inferiores contienen las **tres fuentes de vídeo**, que se están reproduciendo (sin audio)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L10/realizador-01.png)

Mediante tres botones, se **selecciona** la fuente a mostrar. Deberá indicarse mediante un recuadro la fuente que se está visualizando actualmente

Sólo se escuchará el audio de la fuente seleccionada

### Mejoras

* **Modo automático**: Mediante un botón se activará el modo automático. Si se está en este modo, se retransmiten 3 segundos de cada fuente y se pasa a la siguiente. Los pulsadores de selección no deberán funcionar en este modo. Al apretar el pulsador de modo manual, se vuelve al modo normal

* **Reproducción en bucle**: Si se activa este modo, cada vez que se selecciona una fuente, se reproduce sólo durante 2 segundos y se vuelve atrás (2 segundos), repitiéndose ese trozo de dos segundos en bucle, constantemente. Mientras está activo ese modo se debe poder cambiar la fuente de vídeo (y el bucle se hará con la nueva fuente)

* **Imagen estática**: Añadir un cuarto canal que permita mostrar una imagen estática, con un mensaje que ponga "Emisión en Pruebas". Este canal se podrá seleccionar en cualquier momento

## Especificando una fuente remota de vídeo

Para la práctica utilizaremos **vídeos** situados en cualquier servidor de internet. **No** uses ficheros de video almacenados en el repositorio de la propia práctica. Si bien para las pruebas puedes tener ficheros locales, para la práctica final sustitúyelos por **URLs de vídeos remotos**. Esto es para que el repositorio ocupe menos espacio y **facilitar la corrección** de la práctica

Aquí tienes **3 fuentes de vídeo** grabadas en la Escuela, con estudiantes del curso 2016-2017, para que puedas hacer **pruebas** (en la práctica que entregues puedes usar los vídeos que quieras, siempre que sean remotos)

* [https://gsyc.urjc.es/jmplaza/csaai/realizador-fuente1.mp4](https://gsyc.urjc.es/jmplaza/csaai/realizador-fuente1.mp4)
* [https://gsyc.urjc.es/jmplaza/csaai/realizador-fuente2.mp4](https://gsyc.urjc.es/jmplaza/csaai/realizador-fuente2.mp4)
* [https://gsyc.urjc.es/jmplaza/csaai/realizador-fuente3.mp4](https://gsyc.urjc.es/jmplaza/csaai/realizador-fuente3.mp4)  

Este es un **ejemplo** de reproducción de un vídeo. En el **HTML** se define el **elemento vídeo** junto a dos botones, uno para **comenzar** la reproducción y otro para **pararla**

* Fichero: **video-01.html**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>VIDEO 01</title>
    <script src="video-01.js" defer></script>
  </head>
  <body>
    <p>Prueba de vídeo</p>
    <video loop id="video1"></video>
    <br>
    <button id="play">Ver!</button>
    <button id="stop">Parar</button>
  </body>
</html>
```

Este es el **programa javascript**

* Fichero: **video-01.js**

```js
console.log("Ejecutando JS...");

//----- Obtener elemento de video y configurarlo
const video1 = document.getElementById("video1")
video1.width=200;  //-- Tamaño de la pantalla de video
video1.height=100;

//-- Imagen estática a mostrar cuando el video no
//-- ha arrancado
video1.poster="https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L10/test.png";

//-- Obtener los botones
const play = document.getElementById("play")
const stop = document.getElementById("stop")

//-- Función de retrollamada del botón de ver
play.onclick = () => {
  console.log("Click!");
  video1.src="https://gsyc.urjc.es/jmplaza/csaai/realizador-fuente1.mp4"
  video1.play();
};

//-- Funcion de retrollamada del boton de parar
stop.onclick = () => {
  video1.pause();

  //-- Quitar la fuente de video, para que se muestre la
  //-- imagen definida en el atributo poster
  video1.src=null;
}
```

Con el atributo poster se especifica la imagen a colocar en el visualizador del vídeo cuando no se está reproduciendo

En esta **animación** se muestra en funcionamiento. Al arrancar se visuliza la imagen del **poster**. Al apretar el botón de **ver**, empiza a visualizarse el vídeo. Si se vuelve a apretar otra vez en ver, el vídeo comienza desde el principio. Con el **botón de parar** el vídeo se detiene, y se muestra la imagen fija del poster


![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L10/realizador-02.gif)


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
