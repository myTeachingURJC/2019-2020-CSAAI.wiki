![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/Portada/Portada.png)

# Sesión Laboratorio 3: Práctica 1-3

* **Tiempo**: 2h
* **Fecha**: Jueves, 13 de Febrero de 2020
* **Objetivos de la sesión**:
  * Practicar con los estilos (css)
  * Aplicar el estilo a nuestro CV
  * Es la última clase de la práctica 1

## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Hola mundo con estilo desde Atom](#hola-mundo-con-estilo-desde-atom)
* [Modificando el fichero css y viendo los cambios](#modificando-el-fichero-css-y-viendo-los-cambios)  
* [Practicando con el modelo de caja](#practicando-con-el-modelo-de-caja)
* [Usando el editor de estilos del navegador](#usando-el-editor-de-estilos-del-navegador)  
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces-1)

## Introducción

Para dar estilo a nuestras páginas HTML tenemos que crear archivos CSS. Utilizaremos el **editor ATOM** para crearlos y realizar las previsualizaciones. Para los archivos CSS NO tenemos **snippets** pero sí encontraremos la lista de **todas las propiedades**, con **autocompletado**, lo que nos ayudará mucho 

## "Hola mundo" con estilo, desde Atom

Empezamos escribiendo el **fichero HTML hola mundo**, que ya conocemos. Colocamos un **encabezado H1** y un **párrafo**. 

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Test 01</title>
  </head>
  <body>
    <h1>Encabezado H1</h1>
    <p>Esto es un párrafo</p>
  </body>
</html>
```

Como no hemos definido estilo todavía, al previsualizarlo lo veremos en los **colores por defecto**: letras negras sobre fondo blanco

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/css-01.png)

Vamos a crear el fichero **test-01.css** que contendrá el **estilo**. Creamos un **fichero nuevo** y lo guardamos como test-01.css. Aprovechamos para poner **comentarios**. En **CSS** se ponen igual que en el **lenguaje C**, comenzando por **/\*** y terminando con **\*/**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/css-02.png)

Comenzaremos cambiando el **color del fondo** de la página. Para ello tenemos que asignar un valor a la propiedad **background-color** del **cuerpo** (body). Esta es la **regla**:

```css
body {
  background-color: lightblue;
}
```

Empezamos escribiendo **body**. Antes de terminar nos aparece la sugerencia: la etiqueta body. En la parte inferior nos dice en inglés lo que es: El **selector** para **elementos body**. Es lo que queremos

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/css-03.png)

Le damos al **TAB** y se nos autocompleta. Esto **NO** es un snippet, por lo que no añade nada más. Al color la primera llave (**{**) automáticamente nos aparecerá la **llave de cierre** y el cursor se situará entre ellas:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/css-04.png)

**Pulsamos Enter**. El cursor pasa a la siguiente línea y aplica **automáticamente** un **indentado**. Comenzamos a escribir la **propiedad background-color**, en cuanto hemos escrito las primeras letras nos aparecen las **sugerencias**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/css-05.png)

Fítate también en la letra que está a la izquierda de las sugerencias: **P**. Esto significa que las sugerencias que nos da son **PROPIEDADES**. La propiedad que nos interesa es la segunda. La seleccionamos y le damos al **TAB**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/css-06.png)

Se escribe la propiedad se añaden los dos puntos a la derecha (:). Nos aparece otra sugerencia, que tiene una V en la izquierda. Esto significa que se trata de una sugerencia de Valor. Queremos usar el **color azul claro**, por lo que escribimos **lightblue**. Desafortunadamente **NO** tiene autocompletado para esta palabra clave (seguramente en versiones futuras, esto cambia muy rápido), aunque la detecta correctamente una vez escrita y la pone en **verde**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/css-07.png)

No te olvides del **punto y coma final** (;), que no nos lo agrega automáticamente (todavía). **¡Ya tenemos nuestro primer fichero de estilo!**. En esta **animación** se muestra el proceso completo

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/css-08.gif)

El siguiente paso es **ligar** este **fichero de estilo** con el **docuento HTML**. Nos vamos al fichero HTML y dentro de la **cabeza** escribimos **link**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/css-08.png)

Con sólo escribir **lin** ya nos aparece como sugerencia el **snippets** para la **etiqueta link**. Pulsamos el **TAB**
 
![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/css-09.png)

El **atributo rel** lo dejamos como está. **Pulsamos TAB**. En el **atributo href** ponemos el nombre del fichero css: **test-01.css**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/css-10.png)

Ahora, con el **fichero html seleccionado** en el editor, le damos a la opción de **previsualización** y veremos cómo nos aparece la página hola mundo con el **fondo cambiado**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/css-11.png)

¡Hemos aplicado nuestro primer estilo! 🙂

## Modificando el fichero css y viendo los cambios

Ahora **activamos** en el editor el fichero css. Vamos a cambiar la **propiedad** de **color** del **encabezado H1**, para que en vez de negro, salga en blanco

Añadimos una **nueva regla**:

```css
h1  {
  color: white;
}
```

Y en cuanto **grabamos el fichero** (pulsando por ejemplo **Control-S**) se nos actualizará **automáticamente** **la previsualización**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/css-12.png)

En esta **animación** lo podemos ver:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/css-13.gif)

## Practicando con el modelo de caja

Todos los **elementos de HTML** se presentan dentro de una **caja** rectangular. En el interior está el **contenido**, alrededor el **relleno** (padding), luego el **borde** (border) y finalmente el **margen** (margin). En [este apartado de la sesión de teoría puedes encontrar más información](https://github.com/myTeachingURJC/2019-2020-CSAAI/wiki/S3:-CSS#modelo-de-caja)

Partimos de este **fichero HTML** (box-01.html) que sólo tiene **un párrafo** y que está **ligado** al fichero de estilo **box-01.css**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Modelo de caja 1</title>
  </head>
  <body>
    <p>Estudiando el modelo de caja de un párrafo</p>
  </body>
</html>
```

Ahora creamos la **hoja de estilo** (box-01.css). Empezamos **desactivando** todas las propiedades del model de caja: **sin relleno**, **sin borde** y **sin margen**, tanto para el **cuerpo** como para **el párrafo**

```css
/* Ponemos a cero todas las propiedades del cuerpo */
/* Sin margen, sin relleno y sin borde              */
body {
  padding: 0px;
  margin: 0px;
  border: none;
}

/*  Propiedades de la caja del párrafo
    Ponemos todo a cero
*/
p {
  margin: 0px;
  padding:0px;
  border: none;
}
```

Y lo **previsualizamos**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/box-01.png)

Como no hay margen ni relleno, el párrafo sale pegado a la parte superior y a la izquierda. Ahora activamos el borde, para comprobar qué pinta tiene. Cambiamos la **propiedad border** de **none** a **solid**, en la regla del **párrafo** 

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/box-02.png)

Nos aparece un **borde negro** alrededor del párrafo. Como los párrafos son **elementos de bloque**, el borde ocupa **toda la anchura posible**. Para ver mejor este borde, vamos a cambiar su **color** a **azul**, usando la propiedad **border-color**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/box-03.png)

Distinguimos claramente que **este borde toca los límites** del visualizador. Claro, hemos puesto el margen y el relleno a 0

Añadimos un **segundo párrafo** en el **HTML**. La regla que hemos puesto en la hoja de estilo afecta a **TODOS** los párrafos, por lo que este nuevo párrafo tendrá el **mismo estilo**: ningún margen, ni relleno y un borde azúl

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/box-04.png)

Añadimos un **relleno** de **5 píxeles** (5px). El relleno es la distancia interior, la que hay desde el párrafo a su borde. Cambiamos la **propiedad padding** de la **regla p**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/box-05.png)

El **relleno** de ambos párrafos se **agranda**. Hay más distancia desde las letras al borde

**Activamos** el **borde del cuerpo**, y cambiamos su **color a rojo** para diferenciarlo

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/box-06.png)

Este borde está **tocando** los **bordes del visualizador** y también los **bordes de los párrafos**. Esto es porque los párrafos tienen **margen 0** y porque el cuerpo tiene **relleno 0**

Aplicamos un **margen de 5 píxeles** al cuerpor. El borde se **separa** de los bordes del visualizador, aunque sigue tocando los bordes de los párrafos. Ahora hay un especio de 5px **alrededor** del marco rojo

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/box-07.png)

Damos ahora un **relleno de 10 píxeles** al **cuerpo**. El borde rojo ya **NO** toca ni a la ventana de previsualización ni tampoco a los bordes de los párrafos

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/box-08.png)

Por último añadimos un **márgen de 5px** a los párrafos. Ahora ya los bordes no se tocan entre ellos

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/box-09.png)

## Usando el editor de estilos del navegador

Los navegadores integran herramientas para **trabajar con ficheros HTML** y para **examinar** y **editar el estilo**. Vamos a comprobarlo. Abrimos la última versión de la **página anterior** (box-01.html) en el *Firefox**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-01.png)

Pinchamos en el botón del menú de la parte superior derecha y en la ventana que se despliega seleccionamos la opción de **Web developer**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-02.png)

Y ahora pinchamos en **Inspector**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-03.png)

Nos aparece un **panel inferior** con las **herramientas de desarrollo**. A mi particularmente me gusta más tener este panel en **la zona de la derecha**. Para **moverlo** hay que apretar en el **botón** que tiene **los tres puntos**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-04.png)

Y en la nueva ventana pinchamos en **Dock to right**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-05.png)

Ahora ya nos aparece en la derecha. Fíjate que la pestaña que está activa es al del **Inspector**. Debajo vemos el código HTML y tenemos **seleccionada** la **etiqueta body**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-06.png)

En la parte **inferior derecha** nos aparece el **modelo de caja** del elemento seleccionado, en este caso el **cuerpo**. Vemos que el **margen** vale **5**, y está dibujado en amarillo. Si pasamos el ratón por esa zona veremos **resaltado** el margen en la página web

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-07.png)

Lo mismo con el **borde** del cuerpo. Si ponemos el ratón encima, se resalta en la página web. Vemos que el borde tiene un **ancho** de **3 píxeles**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-08.png)

Repetimos para el **relleno** del cuerpo, que es de **10 píxeles**. Ponemos el ratón encima y vemos el resaltado

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-09.png)

En esta **animación** lo vemos en acción

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-10.gif)

Si colocamos el cursor en el panel de la izquierda del modelo de caja vemos la regla que se está aplicando al estilo del cuerpo. Podemos **activar** y **desactivar** las **asignación** a las propiedades, así como cambiar sus valores

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-11.png)

**Desactivamos** el **borde del cuerpo**, pinchando en la **casilla de verificación** correspondiente

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-12.png)

También podemos **editar** el **código css** desde el navegador. Para ello pinchamos en la pestaña **Style Editor**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-13.png)

Se nos abre un editor donde vemos el css. La **línea 6** está **comentada**: es porque hemos **deshabilitado** el borde del cuerpo anteriormente

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-14.png)

**Modificamos** el **color** del borde los párrafos. Lo ponemos por ejemplo en **verde**, cambiando la propiedad **border-color** directamente en el css. Vemos cómo cambia en el navegador

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-15.png)

Ahora lo grabamos, pinchando en **Save**, y comprobamos que también se nos actualiza en el **Atom**. Si pulsamos **Control-S** se actuliza el previsualizador

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L03/firefox-16.png)

De esta forma podemos trabajar en **paralelo** con el **Atom** y el **navegador**

## Actividades NO guiadas

Continua con la creación de tu CV. Ya tienes todos los ingredientes. Tienes esta semana para terminar la práctica 1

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
