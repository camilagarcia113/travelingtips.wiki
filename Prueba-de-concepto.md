### Alcance
Como usuario quiero poder marcar mi viaje en un mapa y guardarlo.

### Pasos a seguir
1. Simulando la entrada de un usuario a la aplicación, click en el mapa para agregar marcadores (que representan los puntos por donde se paso en un viaje).
2. Click en el botón guardar.
3. Finalmente para probar si se guardo correctamente el viaje, ir a una base de datos y hacer los siguientes selects para ver que se guardo el viaje y sus respectivas coordenadas:

`SELECT * FROM COORDINATE;`  
`SELECT * FROM TRAVEL;`  
`SELECT * FROM TRAVEL_COORDINATES;`  

**Extra:** Agregue una base de datos embebida a la aplicación que puede ser accedida mediante un browser para tener mayor comodidad para poder trabajar en maquinas distintas y por practicidad al momento de chequear los datos guardados.

