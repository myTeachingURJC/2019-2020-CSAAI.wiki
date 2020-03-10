![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/S07/Portada/Portada.png)

# Sesión 7: Protocolo HTTP

* **Tiempo**: 2h (50 + 50min)
* **Fecha**: Martes, 10-Marzo-2020 
* **Objetivos de la sesión**:
  * Repaso del funcionamiento del protocolo HTTP

## Contenido

* [Introducción](#introducci%C3%B3n)
  * [Definiciones](#definiciones)
  * [Sobre HTTP](#sobre-http)
  * [Ejemplo: Página web de varios objetos](#ejemplo-p%C3%A1gina-web-de-varios-objetos)
* [Conexión TCP en HTTP](#conexi%C3%B3n-tcp-en-http)
  * [Modelo de tiempo de respuesta](#modelo-de-tiempo-de-respuesta)
  * [Conexiones NO persistentes](#conexiones-no-persistentes)
  * [Conexiones persistentes](#conexiones-persistentes)
    * [Sin pipelining](#sin-pipelining)
    * [Con pipelining](#con-pipelining)
  * [Ejemplo: Comparativa](#ejemplo-comparativa)
* [Mensajes HTTP](#mensajes-http)
  * [Mensajes de solicitud](#mensajes-de-solicitud)
  * [Mensajes de respuesta](#mensajes-de-respuesta)
* [El rincón friki](#el-rinc%C3%B3n-friki)
* [Descargas](#descargas)
* [Autor](#autor)
* [Créditos](#creditos)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

La **web** está cobrando cada vez más importancia. Uno de los motivos es su **sencillez**: sólo necesitamos tener instalado un **navegador**, en cualquier plataforma: ordenador, tablet, móvil...  Los dos actores principales de la web son el **navegador** (cliente) y el **servidor**. Hablan entre sí mediante el **protocolo HTTP**

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S07-HTTP/http-01.png)

### Definiciones

* [HTTP](https://es.wikipedia.org/wiki/Protocolo_de_transferencia_de_hipertexto): (Hyper Text Transfer Protocol): Protocolo entre navegadores y servidores web para transferir documentos hipermedia

* [URL](https://es.wikipedia.org/wiki/Localizador_de_recursos_uniforme): (Uniform Resource Locator): Interfaz común para acceder a diferentes tipos de servicios/documentos en la web a través de un sistema de nombres

* [HTML](https://es.wikipedia.org/wiki/HTML): (HyperText Markup Language): Lenguaje que permite incluir en documentos enlaces a otros documentos mediante URLs

## Sobre HTTP

* HTTP se utiliza para **transferir páginas web** del servidor al navegador
* Sigue el modelo **Cliente-Servidor**:
  * **Cliente**: Es el navegador. Pide páginas y se las muestra la usuario
  * **Servidor**: Aloja las páginas y se las entrega a los clientes que lo solicitan
  * Funciona sobre **TCP**
  * Por defecto HTTP escucha en el **puerto 80**
  * HTTP sirve tanto para **contenido estático** (ficheros) como **contenido dinámico** (el resultado de ejecutar programas en el servidor)
  * Una página web consta de uno o varios **objetos**
  * Un objeto es un **archivo** (fichero HTML, foto JPG, programa javascript, hoja de estilo...) **direccionable** a través de su URL
  * La mayoría de **páginas web** están formadas por un **archivo HTML base** y diversos **objetos** referenciados dentro del archivo como parte de la misma página

## Ejemplo: Página web de varios objetos

Tenemos la siguiente página web, cuyo **fichero HTML** base es el siguiente:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>MI TIENDA</title>
    <link rel="stylesheet" href="mi-css.css">
     <script src="mi-js.js"></script>
  </head>
  <body onload="main();">
    <p>BIENVENIDO A MI WEB</p>
    <img src="logo-urjc.png" alt="NOPE" id="logo">
    <br>
  </body>
</html>
```

La **página completa** está formada por el **archivo HTM**L en sí, el **fichero de estilo** (mi-css.css), el **programa javascript** (mi-js.js) y la **imagen** (logo-urjc.png)

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S07-HTTP/http-02.png)

Para mostrar la página, el cliente hace en total **4 peticiones** al servidor: primero el html, luego la hoja de estilo, después el programa javascript y por último la imagen (el orden es el que está definido en el html)

## Ejercicio

Completamos el fichero HTML anterior con más etiquetas. ¿Cuantos objetos forman ahora la página web? ¿Cuántas peticiones realiza el cliente al servidor ahora?

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>MI TIENDA</title>
    <link rel="stylesheet" href="mi-css.css">
     <script src="mi-js.js"></script>
  </head>
  <body onload="main();">
    <p>BIENVENIDO A MI WEB</p>
    <img src="logo-urjc.png" alt="NOPE" id="logo">
    <br/>
    <a href="mi_fichero.pdf">Descargar</a>
    <br/>
    <a href="galeria.html">Acceso a la galería de fotos</a>
  </body>
</html>
```
## Conexión TCP en HTTP

El **protocolo HTTP** utiliza **conexiones TCP** para la conexión entre el cliente y el servidor. Es siempre el cliente el que abre estas conexiones, y el servidor las cierra

El protocolo HTTP **NO mantiene estado**. El servidor **NO** guarda información sobre las peticiones anteriores hechas por un cliente

Los **pasos** para la conexión entre el cliente y el servidor son: 

* El cliente **abre** una **conexión TCP** con el servidor
* El cliente envía un **mensaje de petición**, solicitando un recurso al servidor
* El servidor envía un **mensaje de respuesta**
* El servidor **cierra** la conexión TCP

### Modelo de tiempo de respuesta

Para analizar los **tiempos de respuestas** de las diferentes versiones de **HTTP**, utilizaremos las siguientes **definiciones**:

* **RTT**: Tiempo necesario para enviar un paquete "pequeño" desde el cliente al servidor y otro de vuelta del servidor al cliente

* **Tiempo de respuesta**: Tiempo desde que se solicitua al servidor un objeto y se recibe en el cliente

### Conexiones NO persistentes

* Se envía **un objeto** como máximo por **cada conexión TCP**
* Es el **comportamiento por defecto** de la versión 1.0 de HTTP:  **HTTP/1.0**
* Utilizaremos de ejemplo el fichero HTML del apartado anterior: en total el cliente recibe **4 objetos**: el html + 3 ficheros adicionales

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S07-HTTP/TCP-01.png)

1. El navegador **abre una conexión TCP** (Tardará un tiempo igual a RTT)
2. Pide el **primero objeto**: El archivo HTML. Envía un **mensaje de solicitud** al servidor
3. El servidor prepara el **mensaje de respuesta**, con el fichero HTML solicitado. Lo envía
4. El servidor **cierra la conexión TCP**
5. El cliente **recibe el mensaje de respueta**, que contiene el fichero HTML. **Analiza** el fichero y comprueba que tiene que **pedir 3 fichero más**: el css, el js y la imagen
6. Repite los **pasos 1-4** con el **fichero CSS**
7. Repite los **pasos 1-4** con el **fichero JS**
8. Repite los **pasos 1-4** con la **imagen**
9. La página web está **completa**, y se puede mostrar totalmente al usuario

### Conexiones Persistentes

* **HTML/1.1** utiliza por defecto conexiones persistentes
* Se permite enviar **más de un objeto** por una sola **conexión TCP**

Tenemos dos **formas** de utilizar las **conexiones persistentes**: con y sin pipelining

#### Sin pipelining

* La **conexión TCP** sólo se establece con la **primera petición**
* Se **espera** a recibir un fichero antes de solicitar el siguiente

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S07-HTTP/TCP-02.png)

#### Con pipelining

* Por defecto en **HTTP/1.1**
* El cliente realiza la petición encuanto encuentra la referencia del objeto (No espera)

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S07-HTTP/TCP-03.png)

#### Ejemplo: Comparativa

En este ejemplo, con la conexión no persistente necesitamos un total de **8 RTTs**. Con la persistente sin pipelining **5 RTTs**, mientras que con la persistente con pipelining **3 RTTs**

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S07-HTTP/TCP-04.png)

## Mensajes HTTP

* Hay **dos tipos** de mensajes: de **solicitud** y de **respuesta**

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S07-HTTP/msg-01.png)

* Ambos tienen el **mismo formato**:
  * Caracteres **ASCII planos**
  * Líneas terminadas en **\r\n**
  * **Estructura**: Línea inicial + cabeceras + línea en blanco + cuerpo (opcional)

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S07-HTTP/msg-02.png)

### Mensajes de solicitud

Este es el formato de un **mensjae de solicitud**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/S07/req-01.png)

La **línea inicial** consta de tres partes separadas por un espacio:

* **Método**: Nombre del método de acceso al servidor. Hay tres: GET, POST, HEAD
  * **GET**: Solicitar un objeto al servidor, mediante su Path
  * **POST**: Enviar datos al servidor. Los datos se colocan en el cuerpo
  * **HEAD**: Es igual que GET, pero sólo pide las cabeceras. Permite saber si ha habido modificaciones en el objeto sin necesidad de transferirlo
* **Path**: El el nombre del objeto que se quiere obtener del servidor, o al que se quieren enviar datos
* **Versión**: Versión del protocolo HTTP usada. Es de la forma: HTTP/x.y

Un **ejemplo** de línea inicial es:

```
GET /directorio/otro/fichero.html HTTP/1.0
```

Este es un **ejempo** de un **mensaje de solicitud completo**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/S07/req-02.png)

### Mensajes de respuesta

Este es el formato de un **mensaje de respuesta**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/S07/response-01.png)

La **línea inicial** consta de tres partes separadas por un espacio:
* **Versión**: Versión de HTTP. De la forma HTTP/x.6
* **Código de estado**: Número que indica lo que ha ocurrido con la petición
  * 200 --> OK
  * 404 --> Not Found
  * 304 --> Not modified
* **Estado**: Información sobre el estado, pero en texto

**Ejemplo** de línea de inicial:

```
HTTP/1.0 200 OK
```

Este es un **ejempo** de un **mensaje de respuesta completo**:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/S07/response-02.png)

# Descargas

* [Dispositivas: HTTP](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S07-HTTP/download/urjc--http.pdf)

# El rincón Friki

Componentes web que usan la API **WebSerial**, en los que estoy trabajando

* [Panel con un LED](https://fpgawars.github.io/LOVE-FPGA/Web-panels/01-One-LED/panel.html). Conexión directa a la FPGA (Alhambra II) ([Panel-test.ice](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/01-One-LED/Panel-test.ice))
* [Panel con un Ojo pequeño](https://fpgawars.github.io/LOVE-FPGA/Web-panels/One-EYE/panel.html)

Estos paneles son de prueba, no necesitan conexión hardware:

* [Ojo y botón](https://fpgawars.github.io/LOVE-FPGA/Web-components/Eye/eye.html)
* [Dos leds](https://fpgawars.github.io/LOVE-FPGA/Web-components/Led/led.html)  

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
