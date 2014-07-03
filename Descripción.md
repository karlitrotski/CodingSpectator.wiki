### Introducción

CodingSpectator es un plugin de eclipse que capta ciertas acciones del usuario, cómo cambios en el código o usos de refactoring de eclipse, y lo guarda en un log. El proyecto de desarrollará para Eclipse Indigo SR1.

![CodingSpectator Working](http://i1054.photobucket.com/albums/s499/matpardo/cs_zps5605531e.png)

_CodingSpectator en ejecución, es la pequeña "I" en la parte inferior de eclipse._

***

### Descripción

CodingSpectator es un plugin creado originalmente por la Illinois University.

El Software en funcionamiento es solo representado por la pequeña "I" cómo se explica en la imagen superior, es bastante discreto y recopila información sin presentar molestias para el usuario de eclipse (el usuario solo nota su ejecución por dicha "I", más allá de eso puede utilizar eclipse cómo lo hace normalmente).

Originalmente el plugin enviaba la información a un servidor de su universidad de origen, pero esto fue cambiado para que solo genere logs localmente. Antes aparecía una ventana pidiendo los datos para el envío al servidor, de la cual se prescindió.

El Software comprende una extensa colección de proyectos java para poder formar el plugin (algunos de estos son específicos para la versión de eclipse para la que se está desarrollando).

A pesar de la basta cantidad de proyectos, el trabajo se enfocó eminencialmente en un par de proyectos, los que contenían lo necesario para agregar nuevas fuentes de información (el trabajo inicial fue localizar estos lugares, pero una vez comprendido el funcionamiento general y dónde había que ejecutar cambias para obtener los resultados adecuados el trabajo se hizo más cómodo).

Se buscó agregar nuevas fuentes de información y modificar el formato del log.

Algunas páginas a visitar:

* [Requerimientos](https://github.com/karlitrotski/CodingSpectator/wiki/Change-request-ideas-for-the-course-Software-engineering-2014,-University-of-Chile)
* [Casos de Uso](https://github.com/karlitrotski/CodingSpectator/wiki/Casos-de-Uso)
* [Manejo del tiempo](https://github.com/karlitrotski/CodingSpectator/wiki/Time%20Management%20for%20course%20Software%20engineering%202014,%20University%20of%20Chile)

Finalmente, se logró agregar exitosamente algunas de las fuentes de información de los requerimientos, además se consiguió que el plugin guardara su log en formato XML además de su formato original, creando un archivo por sesión (inicialmente se tenía un gran archivo general de log).





