# - Actores:

1. Eclipse
2. Otras Fuentes de Información
3. Programador
4. Servidor/Almacenamiento de datos
5. Observador de Datos

# - Esquema

![CondingSpectator Use cases](http://i1054.photobucket.com/albums/s499/matpardo/unnamed_zpsaeebd41a.jpg)

# - Casos de Uso

***
## Caso de Uso: Visualizar Información
### Actores:
- Observador de Datos
- Almacenamiento de Datos/Servidor

### Descripción:
Un Observador de Datos desea ver los Datos que ha recolectado CodingSpectator,
(o parte de ellos) de una forma que pueda entender el Observador.

### Datos:
Información almacenada por CodingSpectator

### Estímulos:
Algún botón o comando accionado por el Observador.

### Respuesta:
Actualización/Visualización de los Datos que el Observador desea ver.

### Comentarios:
La visualización de datos dependerá del desarrollo del resto de la aplicación,
en referencia a que sí solo se muestra texto o se logra desarrollar una
interfaz gráfica. Depende del tiempo y estado de avance.

***


***
## Caso de Uso: Consultar Datos
### Actores:
- Almacenamiento de Datos/Servidor
- Observador de datos

### Descripción:
Un Observador de Datos consulta datos específicas entregadas a partir de la recolección
de datos hecha por CodingSpectator.

### Datos:
Información almacenada por CodingSpectator

### Estímulos:
Algún botón o comando accionado por el Observador.

### Respuesta:
Datos solicitados por el Observador de Datos.

### Comentarios:
Los datos disponibles a consultar serán definidos con el avance de la aplicación,
y  se harán con los datos observados que se logren extraer (que ya lo haga o que 
lo desarrolle el equipo). La forma de consulta de los mismos también está por definir.

***
