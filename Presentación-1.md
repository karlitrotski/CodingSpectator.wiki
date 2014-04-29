### Qué es CodingSpectator

CodingSpectator es un plugin de eclipse que capta ciertas acciones del usuario, cómo cambios en el código o usos de refactoring de eclipse, y lo guarda en un log. El proyecto se desarrollará para Eclipse Indigo SR1.

![CodingSpectator Working](http://i1054.photobucket.com/albums/s499/matpardo/cs_zps5605531e.png)

_CodingSpectator en ejecución, es la pequeña "I" en la parte inferior de eclipse._

Más informaciones en [[About CodingSpectator]].

***

### Planificación

 - En un comienzo teniamos __ideas__ de desarrollo de Romain Robbes. 
 - Estas ideas fueron divididas e hicimos [__19 issues__](/karlitrotski/CodingSpectator/issues?labels=idea).
 - Cada persona o grupo tomó un issue para investigar. 
   - Algunos issues ya están cerrados porque encontramos que la implementación está buena y no requiere un cambio.
   - Algunos issues requieren desarrollo. 
 - Tenemos [__tres milestones__](/karlitrotski/CodingSpectator/issues/milestones) relacionado a planes del curso.
 - __Dificultades:__ 
   - Compilar sin errores (50 proyectos).
   - Entender código por la complejidad.
   - No es posible definir complejidad de cada issue. 
   - Es muy difícil planificar cuales issues asignamos para cada milestone.
 - __Estrategia:__
   - Cada persona toma la issues que prefiera.
   - Realiza una investigación.
   - Hace desarrollo si es necesario.
   - Nota: En otras palabras no tenemos idea del alcance exacto :-)

***

### Desarrollo

 - Para cada issue creamos un `branch`,
 - Cuando se termina el desarrollo, hacemos `merge` a `master`,
 - `master` debe funcionar siempre.
 - Cuando se termina el trabajo borramos el `branch`, porque no es de utilidad tener estos _punteros_ para siempre y podrían confundir a futuros programadores. 

#### Cada commit tiene el siguiente formato:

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

***

### Lo que hemos hecho

1) [Execution of tests and results](/karlitrotski/CodingSpectator/issues/5)

   ![junit](https://cloud.githubusercontent.com/assets/465505/2823674/baf5d7dc-cf22-11e3-86cd-582fe849836e.png)

   - __Antes:__ Teníamos sólo información del termino de una prueba (test case): `OK` (verde). `FAILURE` (amarillo), `ERROR` (rojo), `IGNORED`, `UNDEFINED`.
   - __Ahora__ tenemos:
     - __estado:__  `OK` (verde). `FAILURE` (amarillo), `ERROR` (rojo), `IGNORED`, `UNDEFINED`,
     - __progress state:__ `COMPLETED`, `NOT_STARTED`, `RUNNING`, `STOPPED`
     - __stack trace__ en caso de un fallo.
   - Posible mejoras:
     - Eclipse API debería ofrecer `actual result` y `expected result` por cada fallo. Ahora está siempre vacío. Se podría cambiar implementación en Eclipse para obtener esta información. _Solución parcial:_ por ahora esto puede ser leído por el usuario en la primera linea de `stack trace`.
     - Podríamos escribir unas pruebas (test cases) para esta nueva funcionalidad pero por ahora se parece demasiado complejo. 

2) [Detect when the development environment looses / gains focus](/karlitrotski/CodingSpectator/issues/17)
   - __Antes:__ sin soporte.
   - __Ahora:__ cuando un usuario comienza a usar otra aplicación o cuando regresa a usar Eclipse, se escribe el tiempo del cambio en el log. 

   ![Gain / Lost Eclipse focus](https://cloud.githubusercontent.com/assets/7002877/2824368/8d8a5f6c-cf30-11e3-9a4e-afd61291f4a4.png)

3) [Show a List of installed plugins](https://github.com/karlitrotski/CodingSpectator/issues/12)
   - __Antes:__ sin soporte.
   - __Ahora:__ Al iniciar eclipse se buscan todos los plug-ins actualmente instalados y escribe la lista en el log.
   - __Posibles mejoras:__ Mostrar los plug-ins organizados de alguna forma, por ejemplo por proveedor.

   ![Lista de Plug-ins](https://cloud.githubusercontent.com/assets/465505/2830192/3db77a0c-cfac-11e3-837c-b2538d6133f1.png)

### En proceso (Planes)

1. [Runtime errors](https://github.com/karlitrotski/CodingSpectator/issues/2)
   - __Antes:__ sin soporte.
   - __Ahora:__ escribimos resultados cuando una aplicación termina. Enfrentamos __dos problemas__:
      - Eclipse no nos informa siempre cuando una aplicación termina. 
      - Aunque a veces aplicación termina con una excepción, Eclipse dice que la aplicación terminó bien (sin error).

2. [Presence and use of QuickFix](https://github.com/karlitrotski/CodingSpectator/issues/4)

   ![quickfix](https://cloud.githubusercontent.com/assets/465505/2823673/baf5b856-cf22-11e3-8447-24d9431a3d67.png)


   ![quickfix2](https://cloud.githubusercontent.com/assets/6946322/2824938/b21c8fcc-cf3e-11e3-8540-b0f767f953ef.jpg)

   - __Antes:__ sin soporte.
   - __Ahora:__ 
     - escribimos cuándo cambia la cantidad de _íconos_ (sugerencia cómo arreglar un error)
     - escribimos cuándo ocurre una ventana con Quick-fix en sus opciones
   - __Planes:__
     - queremos saber qué tipo de _quick-fix_ el usuario usó

3. [Write tracked data into XML file](/karlitrotski/CodingSpectator/issues/29)
   - __Antes:__ la versión anterior tiene su propio formato de esta forma:

     ```
     <código de evento>#más informaciones sobre el evento>...#<tiempo>#
     l1397332439606#
     N/WithTestCases/bin/cl#1#1#1397332440528#
     Crun#FactorialTest###0#1397332480030#
     vFactorialTest#WithTestCases#1397332480124#
     wFactorialTest#1397332480436#
     AFactorialTest#cl.uchile.dcc.core.FactorialTest#testFactorial0#1397332480436#
     BFactorialTest#Failure#1397332480452#
     AFactorialTest#cl.uchile.dcc.core.FactorialTest#testFactorial2#1397332480452#
     BFactorialTest#OK#1397332480452#
     yFactorialTest#1397332480452#
     c/WithTestCases/src/cl/uchile/dcc/core/FactorialTest.java#1397332489593#     
     ```

   - __Desventajas:__ 
     - Cada evento tiene su propia letra y además el conjunto de letras disponibles ya está casi vacío.
     - No es fácil tomar un archivo de log, importarlo en cualquier aplicación y hacer análisis. 
   - __Ahora:__ hay en progreso un proceso de refactoring de código para que podamos fácilmente agregar cualquier tipo de _writer_. Formato de documento podría ser en esta forma:

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <document formatVersion="1" pluginVersion="1.1" releaseDate="2014-05-01">
       <applicationStart timestamp="1397332439606" />
       <!-- otros eventos -->
   </document>
   ```

4. [Using of keyboard shortcuts](/karlitrotski/CodingSpectator/issues/14)
   - __Antes:__ sin soporte.
   - __Ahora:__ en proceso de investigación.
 
*** 

### Demostración

Ahora una demostración :-)