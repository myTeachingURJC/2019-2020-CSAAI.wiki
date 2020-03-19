![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L07/Portada/Portada.png)

# Sesión Laboratorio 8: Práctica 3-3

* **Tiempo**: 2h
* **Fecha**: Jueves, 26 de Marzo de 2020
* **Objetivos de la sesión**:
  * 
  
## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Añadiendo sonidos](#a%C3%B1adiendo-sonidos)  
  * [Ejemplo: Botones sonoros](#ejemplo-botones-sonoros) 
  * [Sonidos de rebote en el Pong](#sonidos-de-rebote-en-el-pong)  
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

Los **ficheros de audio **son los siguientes. Descárgarlo y colócalos en el mismo directorio donde esté el fichero html y el javascript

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
