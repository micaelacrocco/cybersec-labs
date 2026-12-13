## Descripción

Refleja la búsqueda en una página que usa AngularJS. La entrada se procesa como una expresión del framework y no como texto común, lo que permite demostrar ejecución incluso con la restricción de no usar cadenas literales (comillas).

## Proof of Concept

1. Abrir el blog y hacer una búsqueda normal con hola123.

![01](evidence/01.png)

2. Revisar el código fuente de la página con view-source. La búsqueda se asigna a $scope.query y AngularJS evalúa esa expresión con $parse, mostrando el resultado en {{value}}. Por eso el contexto es distinto al de una reflexión HTML común.

![02](evidence/02.png)

3. En la URL armar un payload que evade el filtro de comillas del lab construyendo el string necesario con toString().constructor.fromCharCode en vez de escribirlo literal.

Payload usado:

search=1&toString().constructor.prototype.charAt=[].join;[1]|orderBy:toString().constructor.fromCharCode(120,61,49,125,32,125,32,125,59,97,108,101,114,116,40,49,41,47,47)=1

fromCharCode(120,61,49,125,32,125,32,125,59,97,108,101,114,116,40,49,41,47,47) arma el string x=1} } };alert(1)// sin usar comillas, y el filtro orderBy lo evalúa como expresión de AngularJS, escapando el sandbox.

![03](evidence/03.png)

4. Lab solved!

![04](evidence/04.png)

## Mitigación

El problema de base es que la aplicación evalúa datos controlados por el usuario como expresiones de AngularJS. La solución correcta es evitar ese patrón, actualizar el framework, evitar compilación dinámica de plantillas y codificar las entradas antes de mostrarlas.