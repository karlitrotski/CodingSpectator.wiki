Ideas originales:

- Introducción
A grandes rasgos qué hace el plugin.

- Planificación
Mostrar milestones (3), el cerrado, el de la presentación y el final. Y que tienen fecha e issues (links a issues)

- Cambios
Qué cambios se hicieron (ver qué hablar con las issues).

- Planes
XML por ejemplo (planes para la próxima presentación).

- Demostración

***
***
***


## Presentación 1:

***

### Qué es CodingSpectator

CodingSpectator es un plugin de eclipse que capta ciertas acciones del usuario, cómo cambios en el código o usos de refactoring de eclipse, y lo guarda en un log. El proyecto de desarrollará para Eclipse Indigo SR1.

![CodingSpectator Working](http://i1054.photobucket.com/albums/s499/matpardo/cs_zps5605531e.png)

_CodingSpectator en ejecución, es la pequeña "I" en la parte inferior de eclipse._

Más informaciones en [[About-CodingSpectator]].

***

### Planificación

 - Desde inicio teníamos __ideas__ de desarrollo de Romain Robbes. 
 - Las dividimos y hicimos [__19 issues__](/karlitrotski/CodingSpectator/issues?labels=idea).
 - Cada persona o grupo tomó un issue para investigar. 
   - algunos issues ya están cerrados porqué encontramos que la implementación está buena y no requiere un cambio,
   - algunos issues requieren un desarrollo. 
 - Tenemos [__tres milestones__](/karlitrotski/CodingSpectator/issues/milestones) relacionado a planes del curso
 - __Dificultades__: 
   - Compilar sin errores (50 proyectos).
   - Entender código por la complejidad.
   - No es posible definir complejidad de cada issue. 
   - Entonces es imposible planificar cual issues terminamos para cada milestone.
 - Estrategia:
   - La gente toma issues que les gusta y
   - comienza investigación,
   - sigue desarrollo si es necesario,
   - Nota: En otras palabras no tenemos idea que alcanzamos :-)

### Desarrollo

 - Para cada issue creamos un `branch`,
 - cuando se termina el desarrollo, hacimos `merge` a `master`,
 - `master` tiene que funcionar siempre,
 - cuando terminamos trabajo, borramos el `branch`, porqué no sirve tener estos _punteros_ para siempre. Lo confunde a los programadores futuros. 

#### Cada commit tiene esta forma

__Structure:__

    Short title.
    
    Description.
    Related issues.
    Collaborators (if any).

Example:

    Preparation for new listener registration system.
    
    Pre-factoring of package edu.illinois.codingspectator.listeners.
    It relates to issue karlitrotski/CodingSpectator/#5.
    Pair programming with @cinai.

Más informaciones en [[GitHub mini How To]].

### Lo que hemos hecho

1. [Execution of tests and results](/karlitrotski/CodingSpectator/issues/5)
 - __Antes:__ Teníamos sólo información cómo una prueba (test case) terminó: `OK` (verde). `FAILURE` (amarillo), `ERROR` (rojo), `IGNORED`, `UNDEFINED`.
 - __Ahora__ tenemos:
   - __estado:__  `OK` (verde). `FAILURE` (amarillo), `ERROR` (rojo), `IGNORED`, `UNDEFINED`,
   - __progress state:__ `COMPLETED`, `NOT_STARTED`, `RUNNING`, `STOPPED`
   - __stack trace__ en caso de un fallo
 - Posible mejoras:
   - Eclipse API debería ofrecer `actual result` y `expected result` por cada uno fallo. Ahora está siempre vació. Uno podría cambiar implementación en Eclipse para tener esta información. _Solución parcial:_ por ahora esto puede usuario leer en primera linea de `stack trace`.
   - Podríamos escribir unas pruebas (test cases) para esta nueva funcionalidad pero por ahora se parece demasiado complejo. 

2. [Detect when the development environment looses / gains focus](/karlitrotski/CodingSpectator/issues/17)
   - __Antes:__ sin apoyo
   - __Ahora:__ cuando un usuario comienza a usar otra aplicación o cuando regresa a usar Eclipse, se escribe un el tiempo del cambio al log. 

### En proceso

1. [Runtime errors](https://github.com/karlitrotski/CodingSpectator/issues/2)
   - __Antes:__ sin apoyo
   - __Ahora:__ escribimos resultados cuando una aplicación termina. Enfrentamos __dos problemas__:
      - Eclipse no nos informa siempre cuando una aplicación termina. 
      - Aunque a veces aplicación termina con una excepción, Eclipse dice que la aplicación terminó bien (sin error).

3. [Presence and use of QuickFix](https://github.com/karlitrotski/CodingSpectator/issues/4)
   - __Antes:__ sin apoyo
   _ __Ahora:__ 
     - escribimos cuando se cambia cantidad de _iconos_ (sugerencia cómo arreglar un error)
     - escribimos cuando se ocurre una ventana con Quick-fix posibilidades
   - __Planes:__
     - queremos saber que tipo de _quick-fix_ usuario tomó

4. [Show a List of installed plugins](https://github.com/karlitrotski/CodingSpectator/issues/12)
   - __Antes:__ sin apoyo
   _ __Ahora:__ está en última fase de implementación, ya sabemos dónde obtener esta información.

7. [Write tracked data into XML file](/karlitrotski/CodingSpectator/issues/29)
   - __Antes:__ la versión anterior tiene su propio formato de esta forma:

	l1397332439606#N/WithTestCases/bin/cl#1#1#
	1397332440528#Crun#FactorialTest###0#
	1397332480030#vFactorialTest#WithTestCases#
	1397332480124#wFactorialTest#
	1397332480436#AFactorialTest#cl.uchile.dcc.core.FactorialTest#testFactorial0#
	1397332480436#BFactorialTest#Failure#
	1397332480452#AFactorialTest#cl.uchile.dcc.core.FactorialTest#testFactorial2#
	1397332480452#BFactorialTest#OK#
	1397332480452#yFactorialTest#
	1397332480452#c/WithTestCases/src/cl/uchile/dcc/core/FactorialTest.java#
	1397332489593#

   - __Desventajas:__ 
     - Cada evento tiene su propia letra. Y el conjunto de letras disponibles ya está casi vacío.
     - No es fácil tomar un archivo, importarlo en cualquier aplicación y hacer análisis. 
   _ __Ahora:__ 
     - hacemos refactoring de código para que podemos fácilmente agregar cualquier tipo de _writer_

4. [Using of keyboard shortcuts](/karlitrotski/CodingSpectator/issues/14)

***

- **Cambios**

Aquí deben ir las issues que produjeron algún cambio.
Mencionar algunos problemas.

***

- **Planes**

[Presentación 2](https://github.com/karlitrotski/CodingSpectator/issues?milestone=4&state=open)

Sobre cambio a formato XML

***

- **Demostración**

***