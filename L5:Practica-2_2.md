![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L04/Portada/Portada.png)

# Sesión Laboratorio 5: Práctica 2-2

* **Tiempo**: 2h
* **Fecha**: Jueves, 27 de Febrero de 2020
* **Objetivos de la sesión**:
  * 
  
## Contenido

* [Probando el contador de incremento/decremento](#probando-el-contador-de-incrementodecremento)  
* TODO
* [Ejercicios](#ejercicios)
* [Autores](#autores)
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


## Ejercicios

Para seguir practicando te proponemos que hagas los siguientes ejercicios:

* Pon un boton y que al pulsarlo saque un valor en la consola
* Modifícalo para que imprima un texto (el que quieras) en un párrafo
* Modifícalo para que añada un número al texto por ejemplo el 1
* Coloca otro botón y que añada otro número diferente al pulsarlo (por ejemplo el 2)

Esto todavía no es una calculadora, pero se va acercando 🙂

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
