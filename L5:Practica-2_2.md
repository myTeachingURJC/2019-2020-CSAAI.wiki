![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/Portada/Portada.png)

# Sesión Laboratorio 5: Práctica 2-2

* **Tiempo**: 2h
* **Fecha**: Jueves, 27 de Febrero de 2020
* **Objetivos de la sesión**:
  * Praticar con ejemplos
  * Implementar una primera calculadora "cutre"
  * Dar las ideas de cómo implementar la calculadora usando máquinas de estados
  
## Contenido

* [Probando el contador de incremento/decremento](#probando-el-contador-de-incrementodecremento)  
  * [Incremento automático](#incremento-autom%C3%A1tico)  
* [Calculadora versión 0](#calculadora-versi%C3%B3n-0)
  * [La función eval](#la-funcion-eval)  
  * [Calculadora de dos dígitos](#calculadora-de-dos-d%C3%ADgitos)  
  * [Leyendo el elemento target de los eventos](#leyendo-el-elemento-target-de-los-eventos)  
  * [Agrupando botones en la misma clase](#agrupando-botones-en-la-misma-clase)  
* [Calculadora versión 1: Estados](#calculadora-versi%C3%B3n-1-estados)  
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autor](#autor)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Probando el contador de incremento/decremento

En la **sesion de teoría** vimos diferentes maneras de hacer un **contador** con dos botones, uno de incremento y otro de decremento. Vamos a probarlo en el **laboratorio**

* **Fichero counter-04.html**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Contador 04</title>
    <script src="counter-04.js" defer></script>
  </head>
  <body>
    <p id="display">0</p>
    <button type="button" id="boton_inc">INC</button>
    <button type="button" id="boton_dec">DEC</button>
  </body>
</html>
```

* **Fichero counter-04.js**

```js
console.log("Ejecutando JS...");

//-- Crear objeto gui, con los elementos de la interfaz gráfica
//-- Al tenerlo agrupado podemos pasarlo como parámetro o asignárselo
//-- a otro objeto
const gui = {
  display: document.getElementById("display"),
  boton_inc: document.getElementById("boton_inc"),
  boton_dec: document.getElementById("boton_dec")
}

//-- Objeto contador: Contiene el valor y el método para incrementarse
const counter = {
  valor: 0,
  inc : function(value) {
    this.valor += value;
    gui.display.innerHTML = this.valor;
  }
}

//-------- Accciones:
//-- Incrementar contador
gui.boton_inc.onclick = () => {
  counter.inc(1);
}

//-- Decrementar contador
gui.boton_dec.onclick = () =>{
  counter.inc(-1);
}
```

Desde el **previsualizador** del **Atom** podemos probar los programas javascript. Lo que no tenemos es la consola ni el depurador, pero para pruebas rápidas está muy bien

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L05/contador-01.png)

En esta **animación** lo vemos en acción:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L05/contador-02.gif)

### Incremento automático

Si además de incrementar decrementar con los botones, queremos que se **incremente automáticamente**, por ejemplo cada segundo, usamos la **función setInterval()**. En el código javascript añadirmos lo siguiente:

```js
//-- Incrementar el contador automáticamente
//-- cada segundo (1000 ms)
setInterval(()=>{
  counter.inc(1);
}, 1000);
```

## Calculadora Versión 0

Como en cualquier **reto de programación**, existen **infinitas** soluciones para resolver el mismo problema. En esta sección daremos algunas pinceladas de cómo se puede implementar una **calculadora muy básica**

### La funcion eval
Un enfoque sencillo para implementar la calculadora es usar la función **eval()**. Lo que hace es evaluar la expresión contenida en la cadena que se le pasa como parámetro y devolver el número calculo

Así, si invocamos a la función eval() sobre la cadena **"1+2"**, nos devuelve el 3. Lo comprobamos en la **consola javascript** del navegador

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L05/calc0-01.png)

El problema de la calculadora se reduce ahora a ser capaces de **generar una cadena** con la **expresión** que queremos luego evaluar

### Calculadora de dos dígitos

Vamos a crear una **calculadora mini** con sólo dos dígitos: el **1** y el **2**. Además añadimos la tecla de **sumar (+)**, la tecla para calcular el **resultado (=)** y una para poner **inicializar** todo a 0 y comenzar una nueva expresión: en total **5 teclas**

Este es el fichero HTML: **calc0-01.html**:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Calculadora 0</title>
    <script src="calc0-01.js" defer></script>
  </head>
  <body>
    <p id="display">0</p>
    <button type="button" id="boton1">1</button>
    <button type="button" id="boton2">2</button>
    <button type="button" id="suma">+</button>
    <br>
    <br>
    <button type="button" id="clear">AC</button>
    <button type="button" id="igual">=</button>
  </body>
</html>
```

* Fichero javacript: **calc0-01.js**

```js
console.log("Ejecutando JS...");

display = document.getElementById("display")
boton1 = document.getElementById("boton1")
boton2 = document.getElementById("boton2")
suma = document.getElementById("suma")
igual = document.getElementById("igual")
clear = document.getElementById("clear")

// -- Insertar digito 1
boton1.onclick = () => {
  display.innerHTML += "1";
}

//-- Insertar digito 2
boton2.onclick = () => {
  display.innerHTML += "2";
}

//-- Insertar simbolo de sumar
suma.onclick = () => {
  display.innerHTML += "+";
}

//-- Evaluar la expresion
igual.onclick = () => {
  display.innerHTML = eval(display.innerHTML);
}

//-- Poner a cero la expresion
clear.onclick = () => {
  display.innerHTML = "0";
}
```

Al apretarse las teclas 1,2 y suma, se insertan en el **párrafo display** cada uno de sus símbolos correspondientes: el 1, el 2 ó el "+". Se utiliza el operador **"+="** para **añadirlos al final**

El **botón de igual** es el que llama a la **función de evaluación**, leyendo la expresión insertada en el párrafo y colocando el resultado

Y finalmente el **botón de AC** lo que hace es elminar la expresión que hubiese sustituyéndola por el carácter "0"

Lo **previsualizamos** en el Atom y lo probamos

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L05/calc0-02.png)ç

En esta **animación** lo vemos en funcionamiento

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L05/calc0-03.gif)

Todavía hay que pulir muchos detalles, pero con muy poquitas líneas de código hemos conseguido tener algo que empieza a comportarse como una calculadora 🙂

### Usando el atributo value de los botones

Los **botones de HTML** tienen un atributo que se llama **value**. Su función es asignar un valor a cada botón. Este valor lo podemos **leer** en cualquier momento. Lo vamos a utilizar para dar un **valor a cada tecla**. Así, las teclas numéricas tendrán un valor igual a su número. La tecla de la suma tendrá un valor igual a **"+"** 
Modificamos el HTML:  

* Fichero **calc0-02.html**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Calculadora 0</title>
    <script src="calc0-02.js" defer></script>
  </head>
  <body>
    <p id="display">0</p>
    <button type="button" id="boton1" value="1">1</button>
    <button type="button" id="boton2" value="2">2</button>
    <button type="button" id="suma" value="+">+</button>
    <br>
    <br>
    <button type="button" id="clear">AC</button>
    <button type="button" id="igual">=</button>
  </body>
</html>
```

* Fichero **calc0-02.j2**

```js
console.log("Ejecutando JS...");

display = document.getElementById("display")
boton1 = document.getElementById("boton1")
boton2 = document.getElementById("boton2")
suma = document.getElementById("suma")
igual = document.getElementById("igual")
clear = document.getElementById("clear")

// -- Insertar digito 1
boton1.onclick = () => {
  display.innerHTML += boton1.value;
}

//-- Insertar digito 2
boton2.onclick = () => {
  display.innerHTML += boton2.value;
}

//-- Insertar simbolo de sumar
suma.onclick = () => {
  display.innerHTML += suma.value;
}

//-- Evaluar la expresion
igual.onclick = () => {
  display.innerHTML = eval(display.innerHTML);
}

//-- Poner a cero la expresion
clear.onclick = () => {
  display.innerHTML = "0";
}
```

Ahora no tenemos "valores mágicos" para  las **funciones de retrollamada** de los botones, sino que el valor a introducir en el párrafo display se lee directamente del **valor del botón**. Es una pequeña mejora, pero que nos permitirá **simplificar** la configuración de las retrollamdas en las mejoras siguientes

### Leyendo el elemento target de los eventos

Hasta ahora no lo hemos usado, pero cuando ocurre el **evento de click**, el navegador prepara un **objeto** llamado **ev** que contiene **información** sobre ese **evento**. En concreto, la propiedad **ev.target** contiene el **elemento html** sobre el que se ha hecho click

Esto nos permite **unificar** el código javascrip un poquito más, haciendo que la **implementación** de las **retrollamadas** de los botones 1, 2 y "+" sea **exactamente igual**:

```js
// -- Digito 1
boton1.onclick = (ev) => {
  display.innerHTML += ev.target.value;
}

//-- Digito 2
boton2.onclick = (ev) => {
  display.innerHTML += ev.target.value;
}

//-- Simbolo de sumar
suma.onclick = (ev) => {
  display.innerHTML += ev.target.value;
}
```

### Agrupando botones en la misma clase

Si **agrupamos** en una **misma clase** todos los botones que son **dígitos**, podremos obtener un **Array** de todos ellos, y lo podremos recorrer con un bucle. De esta forma podemos asignar sus funciones de retrollamada de forma más compacta

En el **HTML** metemos a los botones 1 y 2 en dentro de la **clase dígito**:

```HTML
  <button type="button" id="boton1" value="1" class="digito">1</button>
  <button type="button" id="boton2" value="2" class="digito">2</button>
```

Y en el **programa javascript** usamos el método **getElementsByClassName()** para obtener el Array de todos los botones de tipo dígito:

```js
console.log("Ejecutando JS...");

display = document.getElementById("display")
suma = document.getElementById("suma")
igual = document.getElementById("igual")
clear = document.getElementById("clear")

//-- Crear un array con todos los elementos
//-- de la clase digito
digito = document.getElementsByClassName("digito")

for (i=0; i<digito.length; i++) {
  digito[i].onclick = (ev) => {
    display.innerHTML += ev.target.value;
  }
}

//-- Insertar simbolo de sumar
suma.onclick = (ev) => {
  display.innerHTML += ev.target.value;
}

//-- Evaluar la expresion
igual.onclick = () => {
  display.innerHTML = eval(display.innerHTML);
}

//-- Poner a cero la expresion
clear.onclick = () => {
  display.innerHTML = "0";
}
```

Como en este ejemplo sólo tenemos 2 botones de dígito, no se nota mucho la diferencia. Pero ahora este código nos vale para **cualquier número de dígitos** (10 para decimal, y 16 para hexadecimal)

Esto mismo lo podemos hacer con los **botones de tipo operación**: suma, resta, producto y división. Los agrupamos en una clase y asignamos sus funciones de retrollamada con un bucle

## Calculadora Versión 1: Estados

En la calculadora no sólo es importante **qué teclas** se aprieta, sino **cúando** se aprieta. El **orden importa** mucho. Por ejemplo, tras el reset (botón AC) hay que introducir un número. No sería válido introducir un operador. En este **estado inicial**, las entradas de **operadores** se deben ignorar. También la entrada de la tecla "=", porque no hay nada que calcular todavía

Una forma de resolver este tipo de problemas es usando una **máquina de estados**. Definimos los **estados posibles** de la calculadora y las **transiciones** entre unos y otros según las entradas recibidas. Así, por ejemplo, si estamos en el **estado inicial** y llega un dígito, cambiamos al **estado Operando 1**: en el que se espera la llegada del primer operando completo

Esto lo dibujamos en un **diagrama de estados**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L05/calc1-01.png)

En el programa en javascript, los estados de la máquina los implementamos mediante un objeto cuyas propiedades son los estados, y a los que asinamos un número diferente:

```js
//-- Estados de la calculadora
const ESTADO = {
  INIT: 0,
  OP1: 1,
  OPERATION: 2,
  OP2_INIT: 3,
  OP2: 4,
}
```

Necesitamos tener **tres funciones de retrollamada**: una para los **dígitos**, otra para los **operandos** y otra para la **tecla igual**, que calcula el **resultado final**

Este sería un fragmento de la función de retrollamada de cuando llega un dígito:

```js
//-- Ha llegado un dígito
function number(num)
{
  //-- Segun el estado hacemos una cosa u otra
  if (estado == ESTADO.INIT) {
    display.innerHTML = num;
    estado = ESTADO.OP1;
  } 
  // .......... Resto del código
}
```

Implementando el diagrama de estados logramos que la calculadora sólo permita la entrada de expresiones correctas

## Actividades no guiadas

Ya tienes **todos** los **ingredientes** para poder hacer tu calculadoras. **¡A por ello!**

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
