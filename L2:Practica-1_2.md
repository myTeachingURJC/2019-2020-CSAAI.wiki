![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Portada/Portada.png)

# Sesión Laboratorio 2: Práctica 1-2

* **Tiempo**: 2h
* **Fecha**: Jueves, 6 de Febrero de 2020
* **Objetivos de la sesión**:
  * Practicar con el manejo de encabezados (h1,h2...), párrafos (p), enlaces (a), Imágenes (img), listas (ol,ul,li) y secciones genéricas (div, span)
  * Seguir aprendiendo html con los [tutoriales del w3school](https://www.w3schools.com/html/). 
  * Aplicar lo aprendido para la construcción de la estructura de tu cv
  * Practicar con github  

## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Fichero HTML "hola mundo" desde Atom](#fichero-html-hola-mundo-desde-atom)  
* [Etiquetas básicas](#etiquetas-b%C3%A1sicas)
  * [Encabezados](#encabezados)  
  * [Párrafos](#p%C3%A1rrafos)  
  * [Listas](#listas)  
* [Botones](#botones)  
* [Enlaces](#enlaces)  
* [Imágenes](#im%C3%A1genes)
* [Secciones genérias](#secciones-gen%C3%A9ricas)
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces-1)

## Introducción

Para escribir los ficheros HTML utilizaremos el **editor ATOM**. No hace falta que nos sepamos prácticamente nada de memoria, ya que dispone de autocompletado y de *snippets*, que hacen que la **escritura de HTML** sea **muy sencilla**. También podremos **visualizar** las páginas desde el propio **Atom**

## Fichero HTML "hola mundo" desde Atom

Arrancamos el Atom. Abrimos el proyecto que teníamos creado de la sesión 1 del laboratorio (L1). Para ello nos vamos a una ventana nueva de atom (File/New Window) y le damos a la opción **File/Add proyecto folder**. Selecionamos la carpeta donde habíamos clonado nuestro repositorio de trabajo: **2019-2020-CSAAI-Practicas**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/html-01.png)

En el fichero **index.htm**l tenemos las pruebas que hicimos anteriormente. Creamos un **archivo nuevo desde cero** (File/New File), para hacer pruebas. Lo llamamos **L2-test-01.html**. Para guardar el nombre lo grabamos desde **File/Save As...**

Como estamos trabajando en el **repositorio de github**, el nombre del nuevo fichero nos **aparecerá en verde**, indicando que es un archivo nuevo que **NO** se encuentra en el repositorio

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/html-02.png)

Empezamos a escribir código HTML. La **marca** que indica el comiento de código html es **\<html\>**, por ello escribimos directamente html en el editor. Cuando vamos por las dos primeras letras "ht" veremos que nos aparece un **mensaje**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/html-03.png)

Esto es lo que se denomina un snippets (fragmento). Ha detectado que tal vez quieres utilizar un fragmento de código para comenzar una página html. Si pulsas en la tecla de **tabulación** (TAB) aparecera la **plantilla HTML**, compuesta por el **inicio**, **cabeza** y **cuerpo**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/html-04.png)

Además el curso se sitúa en el primer atributo de la marca \<html\>, donde se especifica el **idioma**. Por defecto está puesto el inglés (en). Lo cambiamos a *es*

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/html-05.png)

Volvemos a **pulsar TAB**, y nos pasa al siguiente atributo: *dir*. Se usa para indicar la dirección de escritura del texto. En occidente usamos de **izquierda a derecha** (left-to-right: *ltr*)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/html-06.png)

**Pulsamos TAB** de nuevo y el cursor se nos sitúa automáticamente dentro de la **marca tittle**, en la cabeza, para **escribir el título**. Lo llamamos por ejemplo prueba-1

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/html-07.png)

Y **pulsamos TAB** una última vez. El cursor se sitúa entre las marcas que delimitan el cuerpo. El *snippet** termina aquí. Ahora ya podemos escribir normalmente

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/html-08.png)

En esta **animación** se muestra el proceso completo

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/html-09.gif)

## Etiquetas básicas

Iremos probando algunas de las etiquetas vistas en teoría, practicando desde el **Atom**

### Encabezados

Vamos a hacer pruebas con los **encabezados**. Colocaremos diferentes encabezados dentro del cuerpo. Este es un ejemplo: 

```html
<body>
    <h1>Encabezado h1</h1>
    <h2>Encabezado h2</h2>
    <h3>Encabezado h3</h3>
    <h4>Encabezado h4</h4>
    <h5>Encabezado h5</h5>
    <h6>Encabezado h6</h6>
  </body>
```

**NO hagas copy y paste**. Lo vamos a escribir directamente en el Atom para seguir practicando. Escribimos **h1**, y nos vuelve aparecer un mensaje en la parte inferior

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/html-10.png)

Se trata de un *snippet* para crear los **encabezados H1**. Pulsamos en **TAB**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/html-11.png)

Nos aparecen las marcas **\<h1>** y **\</h1/>** y el cursor en el interior. Escribimos *Encabezado h1*. Vemos que al volver a escribir h1 aparece el mensaje del *snippet*. Simplemente lo ignoramos y **seguimos escribiendo** o bien le damos a la tecla ESC para que desaparezca

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/html-12.png)

En esta **animación** se muestra la colocación de la **etiqueta h1**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/html-13.gif)

Repetimos con el resto de **encabezados**: h2, h3, h4, h5 y h6. Así ha quedado el documento el ejemplo:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/html-14.png)

Ahora pinchamos en la opción **Packages/Preview HTML** para que se abra la ventana de **previsualizar del HTML**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/html-15.png)

Los encabezados se muestran con el **estilo por defecto** del navegador, por lo que según aumenta el número de encabezado, el tamaño disminuye. Pero se puede establecer un estilo diferente: tamaños y colores diferentes según el tipo de encabezado. Lo veremos en las siguientes sesiones

### Párrafos

Practicamos ahora colocando **párrafos**. Estos son tres párrafos de ejemplo que situamos en el ejemplo que vimos en la teroría

```html
<p>Es es un párrafo. Puede ser todo lo extenso que se quiera
    Aunque en el HTML lo coloquemos en varias
    líneas, en el renderizado se coloca según el tamaño
    de la pantalla del navegador</p>

    <p>Este es otro párrafo.
      Se coloca separado del anterior</p>

    <p>Este párrafo tiene 3 líneas
     Pero el navegador las coloca juntas
     Otra líneas
     Y otra</p>
```

Primero creamos un documento nuevo: **L2-test-02.html** desde cero (usando el **snippet html**). Luego, dentro del cuerpo pulsamos la **tecla p**, de párrafo:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/parrafo-01.png)

**Apretamos TAB**. El cursor se nos sitúa entre las dos **marcas** **\<p\>** y **\</p\>**.

En esta **animación** vemos su funcionamento

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/parrafo-03.gif)

Escribimos el **primer párrafo** y lo visualizamos

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/parrafo-02.png)

Lo primero que vemos es que aunque tengamos **varias líneas** en el código HTML del párrafo, el navegador **lo visualiza todo junto**. NO lo separa en líneas. Si la información queremos que esté en una línea nueva, entonces hay que crear un **párrafo nuevo**

Ahora añadimos **dos párrafos nuevos**. Los creamos usando el **snippet p** y los previsualizamos

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/parrafo-04.png)

### Listas

En un archivo nuevo **L2-test-03.html** vamos a crear **dos listas**, una ordenada y otra sin ordenación. Para diferenciarlas usamos dos **elementos h2**. Este es el código que se sitúa en el cuerpo:

```html
<h2>Lista ordenada. Pasos:</h2>
    <ol>
      <li>Conectarse al servidor</li>
      <li>Solicitar documento</li>
      <li>Esperar respuesta</li>
    </ol>
    <h2>Lista no ordenada. Comprar:</h2>
    <li>Leche</li>
    <li>Café</li>
    <li>Pan</li>
```

Para colocar una lista ordenada (*ordered list* en inglés) escribimos las letras **ol** para que apareza el **snippet** correspondiente 

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/lista-01.png)

y pulsamos **TAB**. Nos aparecen las etiquetas **\<ol\>** y **\</ol\>** en líneas separadas, y el cursor en el centro

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/lista-02.png)

Para colocar los diferentes **items** de la lista, usamos las marchas **\<li\>** y **\</li\>**. Escribimos **li** para activar el **snippet** correspondiente

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/lista-03.png)

Pulsamos **TAB** y escribimos el item

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/lista-04.png)

En esta **animación** se muestra el proceso

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/lista-05.gif)

Hacemos lo  mismo para el resto de items. Colocamos 3, por ejemplo. Los previsualizamos

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/lista-06.png)

Cada uno de los items colocados, tiene un número delante, comenzando por el 1

Creamos ahora una **lista no ordenada** de 3 items también. El proceso es exactamente igual, ahora hay que usar las marcas **\<ul\>** y **\</ul\>** (ul = unordered list. Lista no ordenada). Tecleamos **ul** para activar su **snippet**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/lista-07.png)

y apretamos **TAB**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/lista-08.png)

Ahora **introducimos los items** igual que antes, usando el **snipet li**, y previsualizamos

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/lista-09.png)

Como es una **lista no ordeanda**, delante de cada item aparece un círculo (en el estilo estándar del navegador)

### Botones

Los **botones** se colocan con las marcas **\<button\>** y **\</button\>**. Escribimos **but** para que aparezca el **snippet**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/button-01.png)

y pulsamos **TAB**. Nos aparecen las marcas, pero ahora el curso no se sitúa entre ellas, sino que se posiciona en el primer campo de la marca de apertura. Es el **atributo type** que indica el **tipo de botón**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/button-02.png)

Al **pulsar TAB** se pasa al atributo siguiente: **name**, que sirva para identificar el botón, pero que no cambia nada en su renderizado. Lo dejamos como están. Volvemos a **apretar TAB** y escribimos el **texto** que queremos que aparezca **dentro del botón**. Lo previsualizamos

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/button-03.png)

Añadimos un **segundo botón** de la misma forma. Las marcas *button* se pueden colocar en líneas separadas

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/button-04.png)

Observa que a diferencia de los encabezados, párrafos y listas, **los botones se sitúan uno al lado del otro**.  (si hay espacio). Es porque son **elementos de línea** (no bloques)

## Enlaces

Para poner enlaces se usan las etiquetas **\<a\>** y **\</a\>**, y hay que utilizar el **atributo href** para colocar la URL del enlace

En el editor escribir a y nos aparece la sugerencia del **snipet**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/enlaces-01.png)

Pulsamos **TAB** y nos aparece la **plantilla**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/enlaces-03.png)

Borramos el valor que viene por defecto en href (#) y ponemos un **enlace** hacia una página externa. Añadirmos el texto que queremos que figura en el enlace. Lo previsualizamos

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/enlaces-02.png)

En la previsualización podemos **pinchar en el enlace**, y veremos cómo se nos carga la página enlazada

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/enlaces-04.png)

En esta **animación** se muestra el proceso

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/enlace-05.gif)

Los enlaces son **elementos de línea** (inline) por lo que si colocamos otro, por defecto se pondrá a la **derecha del anterior**, siempre que haya espacio:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/enlaces-06.png)


## Imágenes

Para mostrar imágenes se usa una marca especial, que sólo es de inicio:  **\<img /\>**. Al teclease img nos aparece la sugerencia de **snippet**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/img-01.png)

Pulsamos la tecla **TAB** y se nos aparece la **plantilla**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/img-02.png)

En el **atributo src** ponemos el **nombre** o la **URL del fichero**. Si sólo ponemos el nombre accederá a la imagen que se encuentra en el mismo directorio donde se encuentra la página índice (index.html). También podemos poner, opcionalmente, el texto que queremos que aparezca si la imagen no se puede cargar, en el **atributo alt**. **Previsualizamos**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/img-03.png)

Como estamos trabajando en local y **NO** tenemos la imagen guardada, aparece el mensaje indicado en el atributo alt. Nos **bajamos la imagen** y la guardamos en la **carpeta P1**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/download/URJC-logo.jpg)
([Descarga imagen](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/download/URJC-logo.jpg))

Cerramos la ventana de previsualización y abrimos una nueva, para que se **recargue** la página. Ahora sí **vemos la imagen**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/img-04.png)

Con los **atributos width** y **height** podemos cambiar el **tamaño de la imágenes**. Por ejemplo vamos a dejarla en **200 píxeles** de anchura

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/img-05.png)

Las **imágenes** son **elementos de línea** (inline)  por lo que si colocamos otra imagen (por ejemplo la misma), se muestra a la **derecha** de la anterior (si hay hueco)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/img-06.png)

## Secciones genéricas

Hay dos tipos de **secciones genéricas**: **div**, de tipo bloque y **span**, de tipo línea. Usamos las marcas \<div\>\</div\> y \<span\>\</span\> respectivamente

Al escribir **di** nos aparece el **snippet** correspondiente

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/div-01.png)

Pulsamos en **TAB**, como siempre, para que se despliegue la **plantilla**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/div-02.png)

Por defecto aparece el atributo class. Es el que nos permite agrupar secciones genéricas. En este ejemplo No lo vamos a usar. Creamos otro Bloque div en su interior, y otro fuera. Añadimos el texto de ejemplo mostrado en la figura:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/div-03.png)

Como **div** es te de **tipo bloque**, los textos se muestran uno debajo del otro, y todos con el mismo estilo

Ahora dentro del **bloque 2** vamos a meter dos **secciones span**. Tecleamos **sp** y nos aparece la sugerencia de **snippet**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/div-04.png)

Pulsamos en **TAB** para desplegarlo y añadimos texto:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/div-05.png)

Añadimos otra sección **span** debajo y visualizamos

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L02/div-06.png)

Los dos textos dentro de span nos salen a la **derecha del Bloque 2**, porque son elementos de línea

## Actividades NO guiadas

Continúa con la **elaboración de tu CV**. No olvides ir subiendo los cambios al repositorio, y comprobar que puedes acceder a la página web que estás creando

**NOTA**: Y recuerda que el CV **NO** debe contener **datos personales**, ya que es público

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
