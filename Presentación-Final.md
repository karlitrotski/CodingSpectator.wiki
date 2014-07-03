## Introducción

### Métricas de este proyecto
 - 10 Integrantes
 - 59 sub-proyectos
 - 5360 java archives (clases and interfaces)
 - 363.414 lineas de código únicas, 1.531.905 lineas de código en total

### Áreas de nuestro avance

 - navegación
   - en código
   - en otras pestañas (Package Browser, Outline, ...)
 - uso de Eclipse
   - uso de menú, iconos, shortcuts
   - Plug-ins instalados
 - errores en código
   - resultados de JUnit tests
   - Uso de Quick-Fix
 - manutención
   - nuevo formato de log
   - mejoras de Unit Tests
   - instalación por internet

## Lo que hemos hecho en la última etapa

### [Write tracked data into XML file] (/karlistrotski/CodingSpectator/issues/29)
- __Objetivo:__ Escribir el log de salida de CodingSpectator en formato XML para hacerlo más legible. Además de generar un archivo de log por sesión y escribir en varios formatos a la vez.

- __Antes:__ En la presentación anterior se logró escribir en formato XML (en vertical). Solo se soportaba un formato a la vez y se generaba un solo log.

- __Ahora:__
  - Se ponen los atributos de forma horizontal y los tag en forma vertical.
  - Se soporta la escritura de varios formatos a la vez. Por ahora XML y el formato de CodingSpectator original.
  - Se genera un archivo por sesión de Eclipse. Estos archivos se guardan en su respectiva carpeta con el nombre del formato.

Nuevas Carpetas y Archivos generados:

![Carpetas](https://cloud.githubusercontent.com/assets/7001295/3473256/dbf99982-02d5-11e4-8d90-c1978e947dca.png)
![Archivos](https://cloud.githubusercontent.com/assets/7001295/3473260/e9dfb4dc-02d5-11e4-8f8c-c3699fe477e2.png)

### [Source Code Navigation](/karlitrotski/CodingSpectator/issues/32)
- __Objetivo:__ Registrar la navegación en las _View Part_. Escribir en el log el nombre de la _View Part_ seleccionada, y escribir la sección de la _View Part_ seleccionada. 
- __Antes:__ Sin soporte. Registrar el nombre de la _View Part_ es análogo al registro de las _Edit Part_.
- __Ahora:__ 
  - Se registra el cambio en la visualización de _View Parts_. 
    
    Se creó la clase `ViewPartOperation` que registra los cambios de estado de las _View Parts_, con el siguiente formato: `%state#title#timestamp`. 
  
    State puede ser "ACTIVATED", "OPENED","HIDDEN" o "VISIBLE".
    - Ejemplo:

    ![selection1](https://cloud.githubusercontent.com/assets/6993759/3472940/d7e7c020-02d1-11e4-88df-b1260a9867d3.png)
    
    Registro en log:
    ```
    #%ACTIVATED#Project Explorer#1404383687452#R1404383693941#
    ```
    Registro en XML:
    
    ![xml1](https://cloud.githubusercontent.com/assets/6993759/3472682/9925bb10-02ce-11e4-8e6f-58d5cf0c69e1.png)
  
  - Se registran los cambios de la selección dentro de las  _View Parts_ y parcialmente dentro de las _Edit Parts_. 
  
    Se creó la clase `SelectionChangeOperation` que registra los cambios de selección en las _View Parts_, con el siguiente formato: `*sourceName#numOfSel#selection#timestamp`. 
  
    Esta clase también registra los cambios de selección en las _Edit Parts_ cuando outline está abierto ([Define where in source code is cursor](/karlitrotski/CodingSpectator/issues/34)).
    - Ejemplo:

    ![selection2](https://cloud.githubusercontent.com/assets/6993759/3472898/643104fc-02d1-11e4-91cc-bb873bb963c2.png)
    Registro en log:
    ```
#%ACTIVATED#Outline#1404384979928
#*class org.eclipse.jdt.internal.ui.javaeditor.JavaOutlinePage$JavaOutlineViewer#1
#cl.uchile.dcc.core.FactorialTest.testFactorial1() : void - WithTestCases/src#1404384980030#
    ```
    Registro en XML:

    ![xml2](https://cloud.githubusercontent.com/assets/6993759/3472682/9925bb10-02ce-11e4-8e6f-58d5cf0c69e1.png)
### [Quick-Fix Invocation](/karlitrotski/CodingSpectator/issues/39)
__Objetivo:__ Extender la información almacenada en el log cuando ocurre una invocación a quick-fix.
La invocación a quick-fix se la realiza haciendo click sobre un marcador de error en la regla.
   - __Antes (presentación 1):__ cuando un usuario hace clic sobre un marcador de error se escribe en el log el símbolo que representa que hubo una invocación (S) y el timestamp.

      ![quickfix2](https://cloud.githubusercontent.com/assets/6946322/2824938/b21c8fcc-cf3e-11e3-8540-b0f767f953ef.jpg)

   - __Ahora:__ cuando un usuario hace clic sobre un marcador de error se escribe en el log el símbolo generado, la descripción del error, el texto donde ocurre el error, el offset del texto en el documento y el timestamp.

![screen shot 2014-07-02 at 12 49 24](https://cloud.githubusercontent.com/assets/6946322/3459387/2e41c414-020c-11e4-9fdc-d8807631cae2.png)

   Y también el XML:

![screen shot 2014-07-02 at 13 18 27](https://cloud.githubusercontent.com/assets/6946322/3459466/f704b596-020c-11e4-9090-87dd85721f7c.png)

### [Quick-Fix Usage](/karlitrotski/CodingSpectator/issues/37)
__Objetivo:__ Guardar en el log la corrección utilizada por el usuario de la lista de correcciones propuestas por quick-fix.

![screen shot 2014-07-02 at 13 23 03](https://cloud.githubusercontent.com/assets/6946322/3459671/90a3774e-020f-11e4-9e20-b792b8f9cec6.png)

   - __Antes:__ sin soporte.
   - __Ahora:__ cuando un usuario hace doble clic sobre una corrección proporcionada por quick-fix, se escribe en el log el símbolo generado, corrección seleccionada y el timestamp.

![screen shot 2014-07-02 at 13 26 27](https://cloud.githubusercontent.com/assets/6946322/3459686/ab220ac2-020f-11e4-8958-207814f4b554.png)

Y también en XML:

![screen shot 2014-07-02 at 13 28 21](https://cloud.githubusercontent.com/assets/6946322/3459693/be7a9814-020f-11e4-8c65-5fd6269fcff2.png)

***

### [Usage of menu, context menu, and icons](/karlitrotski/CodingSpectator/issues/33)

__Objetivo:__  
- Escribir nombre de MainMenu, Context Menu, icons ToolBar, commad Name y CommandId.
- También se debe escribir  el nombre del views  o editor donde se ejecuta el context Menu.
- __Antes:__ sin soporte.
- __Ahora:__ Cuando un usuario uso de los menus o context menu e iconos del toolbar se escribe en el log y formato xml y el timestamp. 
(Format log)
![](https://cloud.githubusercontent.com/assets/7002877/3238365/1cabe774-f0f6-11e3-8ddf-6419dcb6479d.png)

(format xml)

![format xml](https://cloud.githubusercontent.com/assets/7002877/3464750/6d2405ae-0255-11e4-93eb-e2e39bc605aa.png)

### [Plugin Usage](/karlitrotski/CodingSpectator/issues/13)

__Objetivo:__
Monitorear el estado de los plugins.
- __Antes:__ sin soporte.
- __Ahora:__ monitorea el estado cada 150 segundos y guarda los cambios en el log.

![holi](https://cloud.githubusercontent.com/assets/5553999/3473625/2498fad0-02da-11e4-91ab-aae9c3dd053d.png)

### [Testing and Code Cleaning](/karlitrotski/CodingSpectator/issues/35)
__Objetivo:__ 
- Mejorar la cobertura de los test: Para esto se usa SWTBot, el cual permite testear funciones de interfaz.
- Limpiar código
- Reparar errores y hacer los refactoring necesarios.

## Lo que hemos hecho este semestre

_sólo brevemente, para sumar este semestre_

   - __Quick-Fix:__ 
      - Registrar eventos de creación y eliminación de marcadores de error que suponen errores en el código introducidos por el programador.
      - Registrar invocaciones a quick-fix a través de marcadores de error, que nos dan una idea de que el programador está consultando las propuestas de corrección de quick-fix, así no las use.
      - Registrar el uso de quick-fix que nos indica cuándo un programador acepta una corrección de quick-fix y no corrige manualmente.
   - __Browsing in the code:__
      - Registrar cambios en la visualización de _Edit Parts_ y _View Parts_.
      - Registrar cambios en la selección en _Edit Parts_ y _View Parts_.
   - __Plugins:__
      - Registrar plugins de Eclipse
      - Monitorear estados de los plugins de Eclipse



***

## Posible mejoras, cosas pendientes
   - __Quick-Fix:__ 
      - Se consideró marcadores de error y se trabajó con ellos (que son un tipo de anotación), pero también existen anotaciones de texto, donde también se invoca a quick-fix, es una posible mejora incluir esta fuente de información.
      - Existen más tipos de marcadores como los de advertencia o bookmarks cuyo uso se podrían incluir.
      - Registrar el uso del asistente de contenido (content assist).
   - __Browsing in the code:__
      - Reparar la duplicación de eventos al cambiar la selección.
      - Reparar la perdida de información cuando Outline está cerrado.
   - __Usage of menu:__
      - __Sub Menu:__  No ha sido factible escribir el nombre de los sub menús de los View.
      - __Icons:__  No ha sido factible escribir el nombre de los iconos de los View(No ejecuta ningún comando).
      - __buton:__ Escribir el nombre de los boton, de las subventanas(sugerencia de @rrobbes).
   - __Testear el 100% de las nuevas propiedades__

***
## Demostración