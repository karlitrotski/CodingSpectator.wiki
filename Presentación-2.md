## Lo que hemos hecho

### [Runtime errors](/karlitrotski/CodingSpectator/issues/2)

- __Antes:__ Sin soporte.
- __Ahora:__ Escribimos resultados cuando una aplicación termina con el símbolo `S`, con el siguiente formato: `SlaunchMode#launchName#application#product#useProduct#exitValues#timestamp`.

  Para esto se creo la clase `TerminatedApplicationOperation` que extiende la clase ya existente `LaunchedApplicationOperation`.
- __Ejemplo:__
   Con código como esto:
```java
	public static void main(String[] args) {
		int [] values = {1, 2, 3};
		int value = values[4]; // <-- java.lang.ArrayIndexOutOfBoundsException
		System.out.println(value);
	}
```
   se escribe en el log: `Srun#RuntimeErrorExample###0#__1__#1401189177819#`. La parte `__1__` (sin símbolos `_`) indica un error. Número `0` indica que aplicación terminó correctamente, orto número indica un error.

- __Posible mejoras:__
    - Escribir pruebas (test cases) para esta funcionalidad.
    - Retornar stack traces para valores de salida distintos de `0`.

***

### [Browsing in the code](/karlitrotski/CodingSpectator/issues/10)

- __Antes:__ Estaba implementado el registro de:
  - La edición de un archivo, que se guarda con el símbolo `e` en el log.
  - El cierre de un archivo, que se guarda con el símbolo `c` en el log.
  - Guardar un archivo, que se registra con el símbolo `s` en el log.

- __Ahora:__ Se guarda el cambio de visualización de archivos abiertos.

  ![eclipse structure](https://cloud.githubusercontent.com/assets/465505/3091539/e069a772-e59e-11e3-9b30-ff2f8a79dff4.png)

  _Conceptos importantes: Workbench Page, Editor Part y View Part._ 

  Se creó la clase `PartOperation` que registra los cambios de estado de las Editor Parts, con el siguiente formato:
	`@state#path#timestamp` 

  State puede ser "ACTIVATED", "OPENED","HIDDEN" o "VISIBLE".

- __Ejemplo:__
	
  - Registro cuando se abre una archivo y no hay otros archivos abiertos:
    
    ```
@OPENED#/WithTestCases/src/cl/uchile/dcc/core/Factorial.java#1400965747384#
@VISIBLE#/WithTestCases/src/cl/uchile/dcc/core/Factorial.java#1400965747385#
@ACTIVATED#/WithTestCases/src/cl/uchile/dcc/core/Factorial.java#1400965747462#
```
  - Registro cuando se abre un archivo y hay otros archivos abiertos:
    
    ```
@OPENED#/WithTestCases/src/cl/uchile/dcc/core/FactorialTest.java#1400962362709#
@HIDDEN#/WithTestCases/src/cl/uchile/dcc/core/RunTimeErrorExample.java#1400962362731#
@VISIBLE#/WithTestCases/src/cl/uchile/dcc/core/FactorialTest.java#1400962362733#
@ACTIVATED#/WithTestCases/src/cl/uchile/dcc/core/FactorialTest.java#1400962362838#
```
- __Posible mejoras:__
  - Crear pruebas (test case) para la funcionalidad añadida.
  - Registrar navegación desde entidades hacia sus referencias.
  - Registrar navegación en las View Parts.

***

### [Presence and use of QuickFix](/karlitrotski/CodingSpectator/issues/4)

__Objetivo:__ Registrar en el log cuando se genera/elimina un nuevo marcador de error.

Un marcador de error es un ícono en el editor de eclipse que indica que existe un error en el código. Eclipse asocia el marcador a posibles correcciones que son ofrecidas al programador a través de la funcionalidad de QuickFix.
   - __Antes:__ sin soporte.
   - __Ahora:__ cuando un marcador de error aparece o desaparece se escribe en el log esta acción y se indica además la línea en la que ocurrió el error, el nombre del marcador, la descripción que muestra eclipse al programador y la ruta al archivo donde se registra este marcador.

![untitled](https://cloud.githubusercontent.com/assets/6946322/3076023/6ea86d04-e3a9-11e3-8eb4-e809e329bf0b.jpg)

   - __Ejemplo:__
Inicialmente en el archivo game.java, que se encuentra guardado, existe un marcador de error sobre el identificador StringBuffer3.

![presentation2_1](https://cloud.githubusercontent.com/assets/6946322/3078521/d65ce840-e475-11e3-9e07-9698d0fe7dd5.jpg)

El programador realiza un cambio sobre el método Game4 generando un nuevo marcador (StringBuffer4).

![presentation2_2](https://cloud.githubusercontent.com/assets/6946322/3078538/b9986fa8-e476-11e3-9621-cc3252418985.jpg)

Al momento de guardar el archivo, en el log se registra el nuevo marcador agregado. Además debido a que Eclipse recrea totalmente la lista de marcadores existentes en el log esto se verá como una eliminación y creación inmediata del marcador existente (StringBuffer3).

`Log:`
`U`
`2#7#1:StringBuffer3#StringBuffer3 cannot be resolved to a type#/RefactoringWorkbook/ch14-ttt/Game.java#`
`2#11#1:StringBuffer4#StringBuffer4 cannot be resolved to a type#/RefactoringWorkbook/ch14-ttt/Game.java#`
`1#7#1:StringBuffer3#StringBuffer3 cannot be resolved to a type#/RefactoringWorkbook/ch14-ttt/Game.java#`
`1400974543105#`

***

### [Show a List of installed plugins](/karlitrotski/CodingSpectator/issues/12)

   - __Antes:__ Sin soporte.
   - __Presentación 1:__ Al iniciar eclipse se buscan todos los plug-ins actualmente instalados y se escribe la lista en el log.
   - __Ahora:__ El despliegue de los plug-ins se encuentra organizado por grupos ordenados alfabéticamente de acuerdo con su desarrollador y dentro de cada grupo, los plug-ins también se presentan en orden alfabético.

Un ejemplo de lo mostrado por el log:

![Log_issue_12](http://i59.tinypic.com/ddhrau.jpg)

***

###[Uso de los shortcuts ](/karlitrotski/CodingSpectator/issues/14)

__Objetivo:__ Registrar en el log cuando se utiliza los ShortCuts y el nombre del comando que se ejecuta.

   - __Antes:__ sin soporte.
   - __Ahora:__ Cuando un programador utiliza los ShortCuts se escribe en el log el Símbolo "W" y seguidamente el ShortCut, el nombre del comando que se ejecuto ejemplo:"Crl+C->Copy"

***

### [Write tracked data into XML file](/karlitrotski/CodingSpectator/issues/29)

__Objetivo:__  Escribir el log de salida de CodingSpectator en formato XML, y de esta forma hacerlo mas legible.

   - __Antes:__ sin soporte.
   - __Ahora:__ Se estudio la idea de hacer un refactoring para no solo agregar XML, si no que poder agregar fácilmente cualquier tipo de formato. Se concluyó que sin hacer un remodelamiento completo a la forma de escribiera imposible lograr esto, pues significaría un gran retroceso. Ademas habría que desechar el trabajo hecho en otros issues que se basaron en el formato anterior. Para la solución final se agregó 2 métodos a cada UserOperation: "generateXMLText" y "populateXMLTextChunk", para que funcionen de forma análoga a los actuales "generateSerializationText" y "populateTextChunk".

Un ejemplo de lo mostrado por el log:

![Log_issue_29](http://i61.tinypic.com/nf2xqu.png)

***

## En proceso (Planes)

### [Presence and use of QuickFix](/karlitrotski/CodingSpectator/issues/4)

 - Capturar y registrar en log las correcciones de QuickFix utilizadas por el programador.

### [Plug-in usage](/karlitrotski/CodingSpectator/issues/13)

 - __Objetivo:__ Detectar los plug-ins que se encuentran activos y los que dejan de estarlo.
 - __Ciclo de vida de un Bundle:__

![CicloDeVidaBundle](http://eclipsesource.com/blogs/wp-content/uploads/2013/01/osgi-lifecycle.png)

 - Según lo conversado, se hará monitoreará el inicio del funcionamiento de los plug-ins y el final, con el fin de notificar únicamente en el caso que un plug-in inicie o cuando se detenga.
 - El intervalo de tiempo entre cada monitoreo se fijó en 150 segundos, de acuerdo a lo investigado y considerando que solo se escribirá de ser necesario.

***

## Planes para la última parte

 Una propuesta de actividades que queremos consultar con @rrobbes:

 - terminar lo que está en proceso y incluir todo listo a `master`
   - __definir dónde terminamos__ porqué siempre podríamos algo mejorar
   - @rrobbes dice: __La importancia en navegación en código__
 - limpiar los issues y escribir ideas de desarrollo futuro
 - limpiar páginas de wiki
 - limpiar código
 - __agregar pruebas__ (Test Cases, SWTBot) para tener mejor cobertura de nuevo código

## Demostración 

 - demostración de lo que hemos hecho